# Buildploy

### 让想法，成为可运行的应用。

与 AI 一起构建 **Web、微信小程序与 Android 应用**，连接业务数据和处理流程，在对应目标端预览、验证与交付。企业还可以构建通过自然语言使用业务能力的企业应用，并按需选择 **云端服务或私有化部署**。

也可以让 AI Builder 直接制作办公文档，把选好的文件发布到同一个内容站点。[看看一条指令生成的 PPT、Excel 和 Word 文件](docs/showcase.md#用-ai-制作并分享办公文档)。

[产品能力](docs/features.md) · [整体架构](docs/architecture.md) · [快速入门](docs/quick-start.md) · [AI Builder 使用](docs/ai-builder.md) · [更新日志](docs/updates/README.md)

[在线文档](https://www.buildploy.com/docs/) · [进入工作台](https://code.buildploy.com/) · [访问官网](https://www.buildploy.com/) · [反馈问题](https://github.com/zbw911/buildploy/issues/new/choose)

[![Buildploy Studio 工作区中的 AI Builder 会话、项目源码与小程序预览](assets/screenshots/ai-builder-workspace-preview.png)](docs/showcase.md)

*在同一工作区查看 AI Builder 会话、项目源码与小程序预览。[查看核心功能 UI →](docs/showcase.md)*

## 从需求到应用，在一处连起来

| 你想完成的事 | Buildploy 提供的能力 |
| --- | --- |
| 把业务想法变成应用 | 用自然语言与 AI 协作，查看和调整项目源码，逐步完善页面与功能。 |
| 制作和分享办公文档 | 生成演示文稿、表格、文档和 PDF，在「作品」中找回文件，预览、下载原件或发布分享。 |
| 让页面连接业务 | 通过数据源、业务工作流与 API，把界面操作和业务处理接起来。 |
| 预览并交付多端应用 | 在 Web、微信小程序与 Android 的对应环境中预览应用、验证关键操作，再按目标打包交付。 |
| 使用自己的工程与工具 | 通过 Windows 桌面版接入本地 Git 工程，结合 Android、微信等原生工具推进开发。 |
| 帮助企业实现 AI 化 | 构建带有业务助手的企业应用，让员工通过自然语言调用授权业务工具，连接查询分析、业务办理与人工协作。 |
| 选择适合企业的部署方式 | 使用云端平台服务，或在企业私有环境部署平台；业务应用也可部署到云端或企业内网。 |

围绕 **Web、微信小程序、Android 和业务接口**组织应用能力；各目标端的可用操作与运行环境见[功能全景](docs/features.md)。

通过浏览器进入在线工作台，也可以使用 [Windows 桌面版](docs/desktop.md)连接本地工程与工具。面向企业 AI 化的应用架构与场景案例，见[企业应用与 AI 协作](docs/enterprise.md)；平台与业务应用的部署选择见[云端与私有化部署](docs/enterprise.md#云端与私有化部署)。

## 认识 Buildploy

| 从这里了解 | 你将看到 |
| --- | --- |
| [功能全景](docs/features.md) | 从需求表达、协作开发到运行验证和交付的完整路径。 |
| [整体架构](docs/architecture.md) | 工作台、AI、项目工程、业务资源与交付目标如何连接。 |
| [核心功能 UI](docs/showcase.md) | 打开办公文档实例，查看企业应用、小程序和工作台的实际界面。 |
| [小程序与 Android 演示](docs/mobile-preview.md) | 查看小程序游客预览和 Android 模拟器里的界面与操作。 |
| [桌面版支持](docs/desktop.md) | Windows 客户端、本地 Git 工程、工具检测与原生目标端验证。 |
| [企业应用与 AI 协作](docs/enterprise.md) | 用图解和案例了解 AI 如何连接企业数据、业务工具、权限和人工流程。 |

## 小程序与 Android 预览演示

查看“某某工作台”在微信小程序游客预览和 Android 模拟器里的待办与采购审批流程。

<table>
<tr><th>微信小程序</th><th>Android 应用</th></tr>
<tr><td align="center"><a href="docs/mobile-preview.md#微信小程序"><img src="assets/screenshots/builder-miniapp-preview.png" alt="某某工作台小程序游客预览" width="240" /></a></td><td align="center"><a href="docs/mobile-preview.md#android-应用"><img src="assets/screenshots/builder-android-preview.png" alt="某某工作台在独立 Android 模拟器中的待办首页" width="240" /></a></td></tr>
</table>

[查看多端演示与交互 →](docs/mobile-preview.md)

## 让 AI 进入企业的日常工作

AI Builder 帮助团队编写企业业务应用。在电脑更换示例中，业务助手查询设备、提交申请并提供记录详情入口。

[![业务助手在演示环境中查询设备](assets/screenshots/builder-enterprise-assistant.png)](docs/enterprise.md)

[查看电脑更换申请演示 →](docs/enterprise.md#电脑更换申请演示)

## 开始体验

打开[在线工作台](https://code.buildploy.com/)，登录后按照[快速入门](docs/quick-start.md)构建一个小需求，再通过实际操作检查运行效果。需要使用自己的模型、数据库或交付凭据时，阅读[模型及资源自主接入](docs/model-and-resource-access.md)。

[使用文档](docs/README.md) · [常见问题](docs/faq.md) · [路线图](docs/roadmap.md) · [已有 Issues](https://github.com/zbw911/buildploy/issues) · [反馈与文档贡献](CONTRIBUTING.md)

---

本仓库统一维护 Buildploy 官网、公开使用文档与问题反馈入口，不包含平台完整源码或通用安装包。云端与企业私有化部署按对应方案使用和交付，具体能力以所部署版本及目标环境为准。
