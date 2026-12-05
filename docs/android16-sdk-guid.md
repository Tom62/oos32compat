# 磁力播 1.7.0 在 Android 16 上无法新建下载任务 —— 根因分析与修复

> 适用范围：磁力播 1.7.0（`com.laisi.magent.player`），内置迅雷下载 SDK
> 问题系统：Android 16（API 36）
> 修复方式：两处 smali 补丁，无需 root、无需 Magisk、无需外部文件

---

## 一、问题现象

在 Android 16 设备上：

| 环节 | 表现 |
|---|---|
| 磁力解析 | ✅ 正常，能显示完整文件列表 |
| 新建下载任务 | ✅ 任务出现在下载列表 |
| 实际下载 | ❌ **1 秒内变成"下载失败"，进度 0.00 B / 0%** |

同样的 APK、同样的磁力链接：

| 设备 | 系统 | 结果 |
|---|---|---|
| 某 Android 12 设备（原生 32 位） | 12 | ✅ 正常下载 |
| 某 Android 16 设备（原生 32 位） | 16 | ❌ 立即失败 |
| 某 Android 16 设备（32 位兼容层） | 16 | ❌ 立即失败 |

**→ 与 CPU 架构、32 位兼容层均无关，唯一变量是 Android 版本。**

---

## 二、定位过程

### 2.1 打开 SDK 日志

迅雷 SDK 内置日志系统 `XLLog`，默认关闭。开启方式：

在 `/sdcard/` 放置 `xunlei_ds_log.ini`：

```ini
LOG_LEVEL=verbose
LOG_FILE=xunlei_sdk.log
LOG_DIR=/sdcard/xunlei_log
LOG_DESTINATION_TYPE=3
LOG_FILE_SIZE=20971520
```

`LOG_DESTINATION_TYPE`：`1` = 写文件，`2` = 输出到 logcat，`3` = 两者。

SDK 在 `XLDownloadManager` 初始化时会调用 `XLLog.init()`，此时读取该配置。

### 2.2 关键日志

启动后 logcat 中出现：

```
I XLDownloadManager: Peerid:MDIwMDAwMDAwMDAwMDA0Vg==
I XLDownloadManager: Guid:MDAwMDAwMDAwMDAwMDAwXzAyMDAwMDAwMDAwMA==
I XLDownloadManager: Start the GetGuidTimer
```

Base64 解码后：

```
Peerid = 020000000000004V
Guid   = 000000000000000_020000000000     ← 全零
```

`Start the GetGuidTimer` 说明 SDK 认为设备身份不完整，启动了重试定时器。

### 2.3 追踪 Guid 生成逻辑

`com.xunlei.downloadlib.XLDownloadManager.getGuid()`：

```java
GuidInfo info = XLUtil.generateGuid(context);
if (info.mType != GUID_TYPE.ALL) {
    XLLog.i(TAG, "Start the GetGuidTimer");
    startGetGuidTimer();     // 每 60 秒重试一次
}
return info.mGuid;
```

`com.xunlei.downloadlib.android.XLUtil.generateGuid()`：

```java
String imei = getIMEI(context);
if (TextUtils.isEmpty(imei)) {
    imei = "000000000000000";        // 15 个 0
    type = GUID_TYPE.DEFAULT;
} else {
    type = GUID_TYPE.JUST_IMEI;
}

String mac = getMAC(context);
if (TextUtils.isEmpty(mac)) {
    mac = "000000000000";            // 12 个 0
} else {
    if (type == GUID_TYPE.JUST_IMEI) type = GUID_TYPE.ALL;
    else                              type = GUID_TYPE.JUST_MAC;
}

guid = imei + "_" + mac;
```

### 2.4 为什么 IMEI 拿不到

`XLUtil.getIMEI()` 原本的实现：

```java
// 1. 先读配置文件 Identify.txt 里的 IMEI
String cached = sConfigFile.get(context, "IMEI");
if (!TextUtils.isEmpty(cached)) return cached;

// 2. 读不到才去问系统
TelephonyManager tm = (TelephonyManager) context.getSystemService("phone");
String imei = tm.getDeviceId();          // ← 这一行在 Android 16 抛异常

// 3. 拿到了就写回配置文件
sConfigFile.set(context, "IMEI", imei);
```

**Android 6 起 `getDeviceId()` 就需要 `READ_PHONE_STATE` 权限，Android 10 起普通应用直接拿不到返回值，Android 16 上直接抛 `SecurityException`。**

`XLUtil.getMAC()` 同理：`getWifiMacAddress()` 从 Android 6 起就固定返回 `02:00:00:00:00:00`。

**结果：**

```
IMEI → 空 → 补 "000000000000000"
MAC  → "020000000000"（伪造的）
Guid → "000000000000000_020000000000"
type → JUST_MAC（不是 ALL）
     → SDK 判定设备身份不完整
     → 新建下载任务被服务端/本地逻辑拒绝
```

### 2.5 交叉验证

**旧任务正常，新任务全废：**

```
某 11 月建的下载任务 → 显示"已完成" ✓
今天新建的下载任务   → 立即"下载失败" ✗
```

这与"SDK 能读旧任务记录，但无法为新任务生成合法身份"完全吻合。

---

## 三、修复

修改类：`com.xunlei.downloadlib.android.XLUtil`

### 补丁 1：`getIMEI`

```smali
.method public static getIMEI(Landroid/content/Context;)Ljava/lang/String;
    .locals 1

    const-string v0, "860123456789012"

    return-object v0
.end method
```

### 补丁 2：`getMAC`

```smali
.method public static getMAC(Landroid/content/Context;)Ljava/lang/String;
    .locals 1

    const-string v0, "02aabbccddee"

    return-object v0
.end method
```

**注意：两个方法必须同时改。只改 `getIMEI` 不够 —— 此时 `type` 会停在 `JUST_IMEI`，仍然不等于 `ALL`，SDK 仍会拒绝建任务。**

改完后：

```
IMEI → "860123456789012"（15 位）
MAC  → "02aabbccddee"（12 位）
Guid → "860123456789012_02aabbccddee"
type → ALL ✓
     → 新建下载任务正常
```

---

## 四、验证结果

| 项目 | 结果 |
|---|---|
| 解析磁力 | ✅ 正常 |
| 新建任务 | ✅ 正常 |
| 下载速度 | ✅ 峰值约 9.7 MB/s |
| 是否需要外部文件 | ❌ 不需要 |
| 是否需要 root | ❌ 不需要 |
| 是否需要 Magisk | ❌ 不需要 |

**应用首次启动后会自己在 `/data/data/com.laisi.magent.player/files/Identify.txt` 写一行 `peerid=02aabbccddee004V` —— 这是从补丁的 MAC 派生的，说明 SDK 完全接受了这个身份。**

---

## 五、为什么其他方法无效

在定位过程中尝试过以下方案，全部失败：

| 尝试 | 为什么无效 |
|---|---|
| 修改 app key 的版本字节 | key 不参与下载权限判定 |
| 绕过 `XLAppKeyChecker.verify()` | 同上，SDK 能启动但任务仍失败 |
| 删除 `XLTaskHelper` 里的 `startDcdn` 调用 | 云加速不是卡点 |
| 修改 `setTaskLxState` 参数 | 离线状态不是卡点 |
| 把 `stopTask` 改成空操作 | 连带 `releaseTask` 也不执行，任务反而建不起来 |
| 只改 `getIMEI` | MAC 仍是伪造值，`type` 不等于 `ALL` |
| 手动写 `Identify.txt` | 能用，但需要 root、重装即失效 |

---

## 六、复现与验证方法

### 开日志

```bash
adb shell "echo 'LOG_LEVEL=verbose
LOG_FILE=sdk.log
LOG_DIR=/sdcard/xunlei_log
LOG_DESTINATION_TYPE=2
LOG_FILE_SIZE=20971520' > /sdcard/xunlei_ds_log.ini"
adb shell mkdir -p /sdcard/xunlei_log
```

### 看 Guid

```bash
adb logcat -d | grep -E "Peerid:|Guid:"
```

- 修复前：`Guid=000000000000000_020000000000` + `Start the GetGuidTimer`
- 修复后：`Guid=860123456789012_02aabbccddee`，且没有 `GetGuidTimer`

---

## 七、附：相关类与方法清单

| 类 | 方法 | 作用 |
|---|---|---|
| `XLUtil` | `getIMEI(Context)` | 取设备 IMEI（先读 Identify.txt） |
| `XLUtil` | `getMAC(Context)` | 取设备 MAC |
| `XLUtil` | `generateGuid(Context)` | 拼出 `<IMEI>_<MAC>` 并判断 type |
| `XLUtil$ConfigFile` | `readFromFile` / `writeToFile` | 读写 `Identify.txt`（`openFileInput`，应用私有目录） |
| `XLDownloadManager` | `getGuid()` | 取 Guid，type≠ALL 时启动重试定时器 |
| `XLDownloadManager` | `startDcdn` / `stopTask` / `releaseTask` | 任务控制 |
| `XLLog` | `init()` | 读取 `/sdcard/xunlei_ds_log.ini` 开启日志 |

---

## 八、结论

**这不是迅雷服务端封禁，也不是 32 位兼容层的问题，而是 Android 6 以来逐步收紧的设备标识权限，最终在 Android 16 上让这个 2019 年的 SDK 彻底拿不到设备身份。**

**SDK 用一个全零的 Guid 去建下载任务，服务端不认，任务就秒失败。**

**修复只需要让 `getIMEI()` 和 `getMAC()` 返回固定值 —— 两个方法，四行 smali。**
