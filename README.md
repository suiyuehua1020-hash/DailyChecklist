# 每日任务 Android 项目

一个轻量级的每日打卡清单 App，使用 WebView 加载本地 HTML，数据仅保存在手机本地。

## 功能

- **任务列表**：鸣潮亚服日常、鸣潮国服日常、异环日常、好游快爆签到、多邻国打卡、脚本养号、每日肌酸、美团币任务
- **打卡**：点击「确定 / 已完成」切换状态，自动本地保存
- **每日重置**：以手机本地时间 **05:00** 为分界线，跨天自动清空
- **通知提醒**：首次启动后会安排每天 **09:00** 的任务提醒（Android 13+ 需要允许通知权限）
- **开机恢复**：重启手机后自动重新安排提醒
- **数据安全**：仅使用 WebView 的 localStorage，不联网、不上传

## 导入 Android Studio

1. 解压本项目
2. 打开 Android Studio
3. **Open** → 选择 **`android`** 文件夹（注意：不是最外层文件夹）
4. 等待 Gradle Sync 完成（第一次可能需要下载依赖）
5. 连接手机或启动模拟器
6. 点击运行按钮，或菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**

生成的 Debug APK 位置：
```
android/app/build/outputs/apk/debug/app-debug.apk
```

## 项目结构

```
DailyChecklist/
├── README.md
├── .github/workflows/build-apk.yml   # GitHub Actions 自动编译（可选）
└── android/                          ← 用 Android Studio 打开这里
    ├── build.gradle
    ├── settings.gradle
    ├── gradle.properties
    └── app/
        ├── build.gradle
        └── src/main/
            ├── AndroidManifest.xml
            ├── assets/index.html
            └── java/com/dailychecklist/app/
                ├── MainActivity.java
                ├── ReminderScheduler.java
                ├── ReminderReceiver.java
                └── BootReceiver.java
```

## 修改任务列表

编辑 `android/app/src/main/assets/index.html` 里的 `tasks` 数组即可。

## 修改提醒时间

编辑 `ReminderScheduler.java` 里的：
```java
c.set(Calendar.HOUR_OF_DAY, 9);  // 改成你想要的小时
c.set(Calendar.MINUTE, 0);
```

## 使用 GitHub Actions 编译（无需本地 SDK）

1. 把整个项目推到 GitHub 仓库
2. 进入 Actions → 选择 “Build Daily Checklist APK”
3. 点击 “Run workflow”
4. 构建完成后在 Artifacts 下载 APK
