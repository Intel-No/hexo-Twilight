---
title: "iOS安装旧版应用"
category: 系统与工具实践
tags:
  - iOS
  - iTunes
  - 爱思助手
slug: ios_install_older_apps
translationKey: ios_install_older_apps
published: 2026-11-22
---

## 前言

> 本教程通过保留 App Store 功能的 **iTunes 12.6.5.3** 发起应用下载，再使用 **iOS 旧版应用下载工具**拦截下载请求，选取需要的历史版本并下载 IPA 安装包，最后通过 **爱思助手**将应用安装到 iPhone
>
> **整体流程：** 配置 iTunes → 找到目标应用 → 选择历史版本并拦截下载请求 → 下载 IPA 安装包 → 使用爱思助手导入手机

下面以 **My Classic**（复古播放器）为例，介绍从下载旧版应用到导入手机的完整操作过程

## 一、准备工作

### 所需设备与软件

- 一台 Windows 电脑
- 一部 iPhone，以及用于连接电脑的数据线
- 用于登录 iTunes、下载应用的 Apple 账户（Apple ID）
- iTunes 12.6.5.3、iOS 旧版应用下载工具 v8.4，以及爱思助手

三个工具分别负责不同的步骤：**iTunes 发起下载，旧版应用下载工具选择版本并拦截下载请求，爱思助手将 IPA 安装包导入手机**

### 软件下载

> **iTunes 12.6.5.3：** [点我下载](https://secure-appldnld.apple.com/itunes12/091-87819-20180912-69177170-B085-11E8-B6AB-C1D03409AD2A6/iTunes64Setup.exe)
>
> **iOS 任意版本号 APP 下载 v8.4：** [点我下载](https://wwbte.lanzn.com/b014xqh4qd)，密码：`2s41`
>
> **爱思助手：** [点我下载](https://www.i4.cn/pros/pc.html)

### 安装前的注意事项

- 本文使用的 iTunes 版本为 **12.6.5.3**，后续截图和操作均以这个版本为例
- 操作前先备份手机中目标应用的重要数据，若后续需要卸载当前版本，请确认数据已备份后再操作
- 能否下载并使用某个历史版本，还需要以实际下载、安装和启动结果为准

## 二、安装并配置 iTunes

### 安装 iTunes 12.6.5.3

打开下载好的 iTunes 安装程序，进入安装选项时，按下图取消勾选这两个选项：

- 「将 iTunes 用作音频文件的默认播放器」
- 「自动更新 iTunes 和 Apple 软件」

其中，取消默认播放器选项是为了避免修改电脑原有的播放习惯；取消自动更新选项则是为了保留本文使用的 iTunes 版本

![iTunes 安装选项，取消默认播放器与自动更新](./photos/ios_install_older_apps_1.png)

安装完成后，取消勾选启动 iTunes 的选项，再点击「结束」

![完成 iTunes 安装并取消立即启动](./photos/ios_install_older_apps_2.png)

这里建议先重启一次电脑，再打开 iTunes 进行后续操作

### 登录 Apple 账户

重新打开 iTunes，同意相关协议，出现下图的提示时，点击「不，谢谢」

![首次打开 iTunes 时选择不谢谢](./photos/ios_install_older_apps_3.png)

随后登录自己的 Apple 账户

![登录 iTunes 的 Apple 账户](./photos/ios_install_older_apps_4.png)

### 启用"应用"菜单并进入 App Store

登录完成后，点击左上角的「音乐」下拉菜单，再点击「编辑菜单」

![打开 iTunes 编辑菜单](./photos/ios_install_older_apps_5.png)

勾选「应用」，然后点击「完成」

![在菜单中勾选应用](./photos/ios_install_older_apps_6.png)

再次打开左上角的下拉菜单，切换到「应用」，然后点击「App Store」

![切换到应用并进入 App Store](./photos/ios_install_older_apps_7.png)

进入后，可以看到下图所示的应用商店页面

![iTunes 中的 App Store 页面](./photos/ios_install_older_apps_8.png)

## 三、找到需要下载的应用

接下来需要先在 iTunes 中打开目标应用的页面，这里有三种查找方式，选择适合自己的方式即可

### 方法一：通过已购记录查找

如果这个账户以前下载过目标应用，可以通过已购记录找到它，再打开应用页面

![通过 iTunes 已购记录查找应用](./photos/ios_install_older_apps_9.png)

如果已购应用比较多，或者想通过应用链接直接打开页面，也可以使用下面的方法

### 方法二：通过 App Store 网页链接打开

打开 [App Store 官方网页](https://apps.apple.com/cn/iphone/apps)，搜索需要下载的应用名称

![打开 App Store 官方网页](./photos/ios_install_older_apps_10.png)

例如，这里搜索 **My Classic**，进入对应的应用详情页

![在 App Store 网页中查找 My Classic](./photos/ios_install_older_apps_11.png)

选中浏览器地址栏中的完整网址，然后将网址拖拽到 iTunes 窗口中，即可打开对应的应用页面

![将 App Store 应用链接拖拽到 iTunes](./photos/ios_install_older_apps_12.png)

### 方法三：通过旧版应用下载工具自动打开

使用 **iOS 旧版应用下载工具 v8.4** 时，也可以在工具中搜索目标应用，然后双击搜索结果中的应用，工具会尝试自动跳转到 iTunes，并打开对应的应用下载页面

这样就不需要手动查找已购记录，也不需要从浏览器拖拽 App Store 链接

> **注意：** 这个方法不保证所有应用都能正常跳转，部分应用可能会打开失败，或者页面一直加载不出来，遇到这种情况，可以改用方法一或方法二

确认 iTunes 已经打开正确的应用页面后，再继续选择需要下载的历史版本

## 四、下载指定版本的应用

### 搜索应用并选择历史版本

打开下载好的 **iOS 旧版应用下载工具 v8.4**，在「APP 搜索」中搜索目标应用，并核对应用名称，确认与 iTunes 中打开的是同一个应用，如果前面已经通过方法三搜索并打开了应用，可以直接在当前结果中继续操作

![在旧版应用下载工具中搜索应用](./photos/ios_install_older_apps_13.png)

双击搜索结果中的目标应用，查看它的历史版本

![查看应用的历史版本列表](./photos/ios_install_older_apps_14.png)

### 拦截 iTunes 下载请求

在历史版本列表中，双击需要下载的版本，当工具显示「拦截中，请前往 iTunes 下载！」后，再回到 iTunes，点击目标应用的「下载」

![选定历史版本并等待拦截下载请求](./photos/ios_install_older_apps_15.png)

在本文演示的过程中，iTunes 此时会出现下载停止的提示，右侧工具则会显示「发现数据，修改成功」以及「停止拦截成功」等信息

**先确认工具已成功修改下载请求，再点击 iTunes 下载窗口中的「继续下载」** 如果只看到 iTunes 报错，而工具没有成功拦截的提示，需要先检查前面的操作是否完成

![确认请求修改成功后在 iTunes 中继续下载](./photos/ios_install_older_apps_16.png)

随后等待应用下载完成

### 找到 IPA 安装包

下载完成后，回到旧版应用下载工具，点击「安装管理」，找到刚刚下载的应用

![在安装管理中查看已下载的应用](./photos/ios_install_older_apps_17.png)

点击「打开 APP 目录」，即可找到对应的 `.ipa` 安装包，记下文件所在位置，后面导入手机时需要用到

![打开 APP 目录并找到 IPA 安装包](./photos/ios_install_older_apps_18.png)

## 五、使用爱思助手安装应用

### 安装爱思助手与所需驱动

打开爱思助手安装程序，可以根据自己的实际情况修改安装路径，然后完成安装

![安装爱思助手并选择安装路径](./photos/ios_install_older_apps_19.png)

按提示安装所需驱动，完成后再进行下面的操作

![安装爱思助手所需的驱动](./photos/ios_install_older_apps_20.png)

### 连接 iPhone 并确认设备识别成功

使用数据线将 iPhone 连接到电脑，并解锁手机，如果手机出现「信任此电脑」提示，按提示完成确认

打开爱思助手，确认左侧已经显示自己的设备，再进入「应用」页面

### 导入 IPA 安装包

在「应用」页面点击「导入」，选择前面下载好的 `.ipa` 文件，然后点击「打开」，等待安装完成

这里以下载好的 `My Classic 3.12.ipa` 为例

![使用爱思助手导入 My Classic 的 IPA 安装包](./photos/ios_install_older_apps_21.png)

如果安装过程中提示需要先卸载手机上的现有版本，请先确认重要数据已经备份，再决定是否继续操作

## 六、检查安装结果

安装完成后，在 iPhone 上找到并打开目标应用，确认能够正常启动，再通过应用内的版本信息或爱思助手中的应用信息，检查是否为刚刚选择的版本

如果希望继续使用这个版本，也可以根据需要检查手机上的 App 自动更新设置，避免后续又自动更新到新版
