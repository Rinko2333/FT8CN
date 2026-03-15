# FT8CN 在 Ubuntu 24 上编译运行教程

## Ubuntu 24 Build & Run Guide

---

## 目录 / Table of Contents

- [1. 环境要求 / Prerequisites](#1-环境要求--prerequisites)
- [2. 安装 JDK / Install JDK](#2-安装-jdk--install-jdk)
- [3. 安装 Android SDK / Install Android SDK](#3-安装-android-sdk--install-android-sdk)
- [4. 配置环境变量 / Configure Environment Variables](#4-配置环境变量--configure-environment-variables)
- [5. 下载源码 / Clone Repository](#5-下载源码--clone-repository)
- [6. 编译项目 / Build the Project](#6-编译项目--build-the-project)
- [7. 在真机上运行 / Run on Physical Device](#7-在真机上运行--run-on-physical-device)
- [8. 在模拟器上运行 / Run on Emulator](#8-在模拟器上运行--run-on-emulator)
- [9. 常见问题 / Troubleshooting](#9-常见问题--troubleshooting)

---

## 1. 环境要求 / Prerequisites

| 软件 | 版本要求 | 说明 |
|------|---------|------|
| Ubuntu | 24.04 LTS | 操作系统 |
| JDK | 17（推荐）或 11 | Java 开发工具包 |
| Android SDK | API 33 | Android 软件开发工具包 |
| Android Build Tools | 33.0.x | 构建工具 |
| Gradle | 7.5（Wrapper 已内置）| 构建系统（无需手动安装）|
| Git | 任意版本 | 版本控制工具 |
| 磁盘空间 | ≥ 10 GB | SDK + 构建缓存 |
| 内存 | ≥ 4 GB | 编译所需 |

---

## 2. 安装 JDK / Install JDK

```bash
# 更新软件包列表
sudo apt update

# 安装 OpenJDK 17（推荐，与 Android Gradle Plugin 7.4.1 兼容）
sudo apt install -y openjdk-17-jdk

# 验证安装
java -version
# 期望输出: openjdk version "17.x.x" ...

# 确认 JAVA_HOME 路径
update-java-alternatives --list
```

如果系统中有多个 JDK 版本，可以通过以下命令切换：

```bash
sudo update-alternatives --config java
```

---

## 3. 安装 Android SDK / Install Android SDK

### 方式一：命令行工具安装（推荐，无需 Android Studio）

#### 3.1 安装依赖

```bash
sudo apt install -y wget unzip curl
```

#### 3.2 下载 Android 命令行工具

```bash
# 创建 SDK 目录
mkdir -p ~/android-sdk/cmdline-tools

# 下载最新版命令行工具（访问 https://developer.android.com/studio 获取最新链接）
cd ~/android-sdk/cmdline-tools
wget https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip -O cmdline-tools.zip

# 解压并重命名目录（必须命名为 latest）
unzip cmdline-tools.zip
mv cmdline-tools latest
rm cmdline-tools.zip
```

> **注意**：如果上方链接失效，请访问 https://developer.android.com/studio#command-tools 获取最新下载链接。

#### 3.3 配置 sdkmanager 并安装所需组件

```bash
# 设置临时环境变量
export ANDROID_HOME=~/android-sdk
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools

# 接受 SDK 许可证（全部输入 y 接受）
yes | sdkmanager --licenses

# 安装 Android API 33 平台（compileSdk 版本）
sdkmanager "platforms;android-33"

# 安装构建工具
sdkmanager "build-tools;33.0.2"

# 安装 platform-tools（包含 adb）
sdkmanager "platform-tools"
```

#### 3.4 （可选）安装模拟器所需组件

```bash
# 安装模拟器
sdkmanager "emulator"

# 安装 x86_64 系统镜像（用于创建 AVD 模拟器）
sdkmanager "system-images;android-33;google_apis;x86_64"
```

### 方式二：通过 Android Studio 安装（图形界面）

1. 从 https://developer.android.com/studio 下载 Android Studio Linux 版本
2. 解压并运行 `bin/studio.sh`
3. 按向导完成 SDK 安装（选择 API 33）
4. Android Studio 默认将 SDK 安装到 `~/Android/Sdk`

---

## 4. 配置环境变量 / Configure Environment Variables

将以下配置添加到 `~/.bashrc` 或 `~/.zshrc` 末尾：

```bash
# Android SDK 环境变量
export ANDROID_HOME=~/android-sdk
# 如果使用 Android Studio 安装的 SDK，路径通常为：
# export ANDROID_HOME=~/Android/Sdk

export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
```

使配置生效：

```bash
source ~/.bashrc
# 或
source ~/.zshrc
```

验证配置：

```bash
adb version
# 期望输出: Android Debug Bridge version x.x.x

sdkmanager --list_installed
```

---

## 5. 下载源码 / Clone Repository

```bash
# 安装 Git（如未安装）
sudo apt install -y git

# 克隆仓库
git clone https://github.com/N0BOY/FT8CN.git

# 进入项目目录
cd FT8CN
```

---

## 6. 编译项目 / Build the Project

### 6.1 进入 Android 项目目录

```bash
cd ft8cn
```

### 6.2 设置 ANDROID_HOME（如果尚未在环境变量中设置）

```bash
export ANDROID_HOME=~/android-sdk
```

### 6.3 赋予 Gradle Wrapper 执行权限

```bash
chmod +x gradlew
```

### 6.4 编译 Debug 版本 APK

```bash
./gradlew assembleDebug
```

> **首次编译**会自动下载 Gradle 7.5 及项目依赖（约需 5-15 分钟，取决于网络速度）。

### 6.5 查找编译产物

编译成功后，APK 文件位于：

```
ft8cn/app/build/outputs/apk/debug/app-debug.apk
```

### 6.6 （可选）编译 Release 版本

```bash
# Release 版本（未签名）
./gradlew assembleRelease
```

Release APK 位于：

```
ft8cn/app/build/outputs/apk/release/app-release-unsigned.apk
```

### 6.7 编译所有变体

```bash
./gradlew build
```

---

## 7. 在真机上运行 / Run on Physical Device

### 7.1 在 Android 设备上开启开发者选项

1. 进入手机 **设置 → 关于手机**
2. 连续点击 **版本号** 7次，直到提示"开发者模式已开启"
3. 返回 **设置 → 开发者选项**
4. 开启 **USB 调试**

### 7.2 通过 USB 连接设备

```bash
# 用 USB 数据线连接手机和电脑
# 手机上选择"文件传输"或"MTP"模式
# 允许电脑调试（点击手机弹出的授权提示）

# 查看已连接设备
adb devices
# 期望输出:
# List of devices attached
# XXXXXXXX	device
```

### 7.3 安装并启动应用

```bash
# 安装 APK 到已连接设备
adb install ft8cn/app/build/outputs/apk/debug/app-debug.apk

# 或使用 Gradle 直接部署
cd ft8cn
./gradlew installDebug
```

---

## 8. 在模拟器上运行 / Run on Emulator

> **注意**：FT8CN 需要麦克风和音频输出才能正常工作，模拟器音频功能有限，建议使用真实 Android 设备进行完整测试。

### 8.1 创建 Android 虚拟设备 (AVD)

```bash
# 列出可用的系统镜像
sdkmanager --list | grep system-images

# 安装系统镜像（如未安装）
sdkmanager "system-images;android-33;google_apis;x86_64"

# 创建 AVD
avdmanager create avd \
  --name FT8CN_Test \
  --package "system-images;android-33;google_apis;x86_64" \
  --device "pixel_5"

# 列出已创建的 AVD
avdmanager list avd
```

### 8.2 启动模拟器

```bash
# 启动模拟器（$ANDROID_HOME/emulator/emulator）
$ANDROID_HOME/emulator/emulator -avd FT8CN_Test &

# 等待模拟器完全启动后，查看设备列表
adb devices
```

### 8.3 安装应用到模拟器

```bash
cd ft8cn
./gradlew installDebug
```

---

## 9. 常见问题 / Troubleshooting

### Q1: `ANDROID_HOME` 未设置导致编译失败

**错误信息**：`SDK location not found. Define location with an ANDROID_HOME environment variable or by setting the sdk.dir path in your project's local.properties file.`

**解决方法**：

```bash
# 方法一：设置环境变量
export ANDROID_HOME=~/android-sdk

# 方法二：在 ft8cn/ 目录下创建 local.properties 文件
echo "sdk.dir=$HOME/android-sdk" > ft8cn/local.properties
```

---

### Q2: 许可证未接受导致下载失败

**错误信息**：`Failed to install the following Android SDK packages as some licences have not been accepted.`

**解决方法**：

```bash
yes | sdkmanager --licenses
```

---

### Q3: Gradle 下载超时（网络问题）

**解决方法**：为 Gradle 配置代理，在 `~/.gradle/gradle.properties` 中添加：

```properties
# HTTP 代理（根据实际情况修改）
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=7890
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=7890
```

或使用国内镜像加速，在 `ft8cn/build.gradle` 的 `repositories` 中添加：

```groovy
maven { url 'https://maven.aliyun.com/repository/google' }
maven { url 'https://maven.aliyun.com/repository/public' }
```

---

### Q4: Java 版本不兼容

**错误信息**：`Unsupported class file major version` 或 `requires Java 11+`

**解决方法**：

```bash
# 确认使用 JDK 17
java -version

# 如果版本不对，切换 JDK
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

---

### Q5: `adb: no devices/emulators found`

**解决方法**：

```bash
# 确认 USB 调试已开启
# 重启 adb 服务
adb kill-server
adb start-server
adb devices

# 检查 USB 权限（Linux 可能需要配置 udev 规则）
sudo usermod -aG plugdev $USER
# 然后重新插拔设备
```

---

### Q6: 编译时内存不足 (OOM)

**解决方法**：增大 Gradle JVM 堆内存，在 `ft8cn/gradle.properties` 中修改：

```properties
org.gradle.jvmargs=-Xmx4096m -Dfile.encoding=UTF-8
```

---

## 完整快速参考 / Quick Reference

```bash
# ===== 一次性安装（Ubuntu 24）=====

# 1. 安装 JDK 17
sudo apt update && sudo apt install -y openjdk-17-jdk wget unzip git

# 2. 安装 Android SDK 命令行工具
mkdir -p ~/android-sdk/cmdline-tools && cd ~/android-sdk/cmdline-tools
wget https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip -O cmdline-tools.zip
unzip cmdline-tools.zip && mv cmdline-tools latest && rm cmdline-tools.zip

# 3. 配置环境变量
echo 'export ANDROID_HOME=~/android-sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools' >> ~/.bashrc
source ~/.bashrc

# 4. 安装 SDK 组件
yes | sdkmanager --licenses
sdkmanager "platforms;android-33" "build-tools;33.0.2" "platform-tools"

# 5. 克隆并编译
git clone https://github.com/N0BOY/FT8CN.git
cd FT8CN/ft8cn
chmod +x gradlew
./gradlew assembleDebug

# 6. 安装到设备
adb install app/build/outputs/apk/debug/app-debug.apk
```

---

## 参考资料 / References

- [Android 开发者文档 - 命令行工具](https://developer.android.com/studio/command-line)
- [Android Gradle Plugin 发行说明](https://developer.android.com/studio/releases/gradle-plugin)
- [sdkmanager 文档](https://developer.android.com/studio/command-line/sdkmanager)
- [avdmanager 文档](https://developer.android.com/studio/command-line/avdmanager)
- [FT8CN 项目主页](https://github.com/N0BOY/FT8CN)
