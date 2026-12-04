# 微信小程序与 Android 演示

“某某工作台”展示查看企业待办、打开详情和处理采购审批的操作。

[文档目录](README.md) · [功能全景](features.md) · [核心功能 UI](showcase.md) · [企业应用与 AI 协作](enterprise.md)

AI Builder 负责生成工程、编写业务功能和构建，人工补充指令、选择 Android 构建环境，并在独立模拟器中安装和验收。

| 目标端 | 实际运行方式 | 已验证的行为 |
| --- | --- | --- |
| 微信小程序 | AI Builder 构建并启动平台内微信开发者工具游客预览。 | 打开详情、填写意见、批准到待交付、返回首页核对状态与统计。 |
| Android | AI Builder 构建 APK；人工将平台返回的构建 APK 安装到专属模拟器。 | 安装启动、详情、批准到待交付、统计更新、避免重复审批、重启后保留状态。 |

## 微信小程序

工作台把 AI Builder、应用工程与小程序游客预览放在同一页面。

![Buildploy 工作台中的小程序工程与游客预览](../assets/screenshots/builder-miniapp-system.png)

![AI Builder 生成的小程序：首页待办与审批后统计](../assets/screenshots/builder-miniapp-preview.png)

![小程序审批结果：意见已保留，申请进入待交付](../assets/screenshots/builder-miniapp-approval.png)

AI Builder 在游客预览里填写意见并批准了一条演示采购申请。人工复验时，申请进入待交付，首页的待审批、待交付和已处理统计均为 1。

## Android 应用

AI Builder 创建 Android 工程并构建 APK。工作台截图展示项目和构建记录，以下运行画面来自人工安装 APK 后使用的独立 Android 模拟器。

![Buildploy 系统中的 Android AI Builder 工程与执行记录](../assets/screenshots/builder-android-system.png)

![在独立 Android 模拟器中打开待办首页](../assets/screenshots/builder-android-preview.png)

![Android 申请详情：批准后进入已批准待交付状态](../assets/screenshots/builder-android-detail.png)

人工在独立模拟器中打开待办详情并批准一条演示申请，待审批、待交付和已处理统计由 3／0／0 更新为 2／1／0。复验覆盖了防止重复审批与重启后保留状态。

## 从预览继续交付

应用页按目标提供检查、测试、构建和运行入口，结合原操作的日志、产物与目标端画面核对结果。验证通过后，小程序可按配置上传微信开发版，Android 可交付 APK；目标端环境和能力分别验收。

从需求开始构建，见[快速入门](quick-start.md)。本地工具接入见[桌面版支持](desktop.md)，扫码预览、上传和登录配置见[微信小程序配置指南](wechat-miniapp-configuration.md)，其他凭据和资源见[模型及资源自主接入](model-and-resource-access.md)。
