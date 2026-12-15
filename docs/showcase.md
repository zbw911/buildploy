# 核心功能 UI

打开 AI 制作的办公文档，试用网页桌面，或通过企业应用、小程序和订单运营台了解工作台的使用方式。

[文档目录](README.md) · [整体架构](architecture.md) · [功能全景](features.md)

## 用 AI 制作并分享办公文档

为了向同事介绍 Buildploy，我们用一条指令生成了 7 页 PPT、列有 13 项功能的 Excel 清单和 2 页 Word 简介。

<a href="https://p5zsc6qxhce-web-a07706bef763039a32f11ced.runapp.buildploy.com/previews/6dd1d4974e57b24257262392b255181b2b3cc608-pptx.pdf" target="_blank" rel="noopener noreferrer">预览 PPT</a> · <a href="https://p5zsc6qxhce-web-a07706bef763039a32f11ced.runapp.buildploy.com/previews/6c8324b7067bfc372afa72406ba02107d0ca75ec-xlsx.html" target="_blank" rel="noopener noreferrer">查看 Excel 清单</a> · <a href="https://p5zsc6qxhce-web-a07706bef763039a32f11ced.runapp.buildploy.com/previews/384d8ac138e7c7068bfe798d0d25cadb1904620c-docx.pdf" target="_blank" rel="noopener noreferrer">阅读 Word 简介</a>

在 AI Builder 新会话中写明主题和每份文件的用途。

> 请制作一份介绍 Buildploy 系统功能的 PPT，大约 7 页。同时生成一个 Excel 表格，列出系统功能清单，再制作一份 Word 文档，用于简要介绍这个系统。

<p style="display:flex;align-items:center;gap:2%">
  <img src="../assets/screenshots/office-works.png" alt="项目资源中的作品列表，包含 Excel 功能清单、PPT 系统介绍和 Word 系统简介" width="32.4%">
  <img src="../assets/screenshots/office-result-cards.png" alt="AI Builder 会话中的 PPT 封面和三份文件的预览、下载、发布入口" width="65.6%">
</p>

在会话里点击 PPT 封面可翻页查看，点击文件卡片上的「下载」可保存原件。离开会话后，仍能在「项目资源 → 作品」中找到这三份文件。

打开 Excel 清单，可以切换「功能清单」和「阅读说明」两个工作表。要给每项功能分配负责人，可以在原会话里说「在功能清单最后加一列负责人，留空待填。其他文件保持原样」。

最后，我们在「项目发布」中勾选了三份文件，发布到同一个内容站点。读者可以通过上方链接分别预览，也可以从站点目录下载原件。

[从新会话开始制作](ai-builder.md#从新会话开始) · [查看文档预览方式](preview-and-delivery.md#预览作品) · [了解内容站点的发布范围](preview-and-delivery.md#发布内容站点)

## 多 Agent 协作搭建网页桌面

这个案例用 AI Builder 把桌面界面设计做成可在浏览器里操作的网页。项目指令为一个主 Agent 和三个子 Agent 约定了分工。

<a href="../assets/downloads/multi-agent-web-desktop/AGENTS.md" download="AGENTS.md">下载案例 AGENTS.md</a> · <a href="https://puc9cqlan15.runapp.buildploy.com/apps/windows-desktop/" target="_blank" rel="noopener noreferrer">打开网页桌面演示</a>

| 角色 | 分工 |
| --- | --- |
| 唐僧（主 Agent） | 确定任务范围、协调分工并整合结果。 |
| 孙悟空 | 负责把设计图做成桌面界面。 |
| 猪八戒 | 负责菜单、窗口和应用等交互。 |
| 沙悟净 | 对照设计检查整合后的效果，操作主要流程并复验修复。 |

![网页桌面演示中打开的开始菜单和任务栏](../assets/screenshots/multi-agent-web-desktop.png)

在演示里可以打开开始菜单，搜索并启动记事本，然后在窗口里输入文字。[了解多 Agent 协作](ai-builder.md#使用技能与多-agent)

## 企业应用演示

AI Builder 在企业工作台模板上编写员工设备查询和电脑更换申请功能。人工初始化模板、准备账号和运行环境，并完成验收。

![企业工作台演示中的设备列表和申请入口](../assets/screenshots/builder-enterprise-system.png)

在验收中，业务助手查询了设备、创建了一条演示申请，并在回复中提供了记录入口。

![企业业务助手查询演示设备](../assets/screenshots/builder-enterprise-assistant.png)

[查看电脑更换申请流程](enterprise.md#电脑更换申请演示)

## 微信小程序演示

AI Builder 根据人工补充的指令生成并构建“某某工作台”小程序，在平台内以游客身份预览待办、详情和状态处理。

![工作台中的微信小程序工程和游客预览](../assets/screenshots/builder-miniapp-system.png)

![某某工作台小程序游客预览画面](../assets/screenshots/builder-miniapp-preview.png)

审批后保留意见，事项进入待交付，首页统计随之更新。[查看小程序演示](mobile-preview.md#微信小程序)

## 1. 围绕同一个项目协作

在工作台中提出业务目标，同时查看项目资源和源码。需求、源码与运行入口保留在同一个工作空间，便于边观察结果边调整实现。

![Studio 工作台：订单演示工程、源码与 AI 协作区域](../assets/screenshots/studio-overview.png)

## 2. 从需求到可交互的应用

订单运营台提供概览指标、订单列表、搜索、状态筛选和详情，并可以创建订单、确认发货。统计随演示操作更新，刷新后保留本地状态。

![订单运营台：统计概览、趋势与订单管理](../assets/screenshots/orders-app.png)

## 3. 理解业务处理流程

Workflow 将业务处理写在源码中，流程图从源码派生，帮助查看步骤与关系。图与源码沿同一来源维护，方便理解订单处理等业务逻辑。

![Workflow：订单处理源码与派生流程图](../assets/screenshots/workflow.png)

## 4. 查看业务数据与结构

在数据源界面组织连接信息、查看表结构与数据。连接生产数据前，可以先用测试数据核对字段、访问权限和查询需求。

![数据源：示例订单表结构与数据浏览](../assets/screenshots/datasource.png)

配置方法见[资源接入指引](model-and-resource-access.md)。

## 5. 预览并检查实际效果

从应用入口查看可交互画面，围绕搜索、筛选、详情等关键操作检查结果。需要定位问题时，结合当前执行记录、日志和产物继续处理。

![应用预览：在工作台中查看订单运营台](../assets/screenshots/application-preview.png)

## 6. 选择交付内容与目标

交付入口将应用、业务接口与目标配置组织在一起。根据业务需要选择内容和目标，再查看实际任务、产物与访问入口。

![交付中心：应用、业务接口和交付目标配置](../assets/screenshots/delivery.png)

微信小程序与 Android 的运行画面见[多端演示](mobile-preview.md)。Windows 客户端的本机接入见[桌面版支持](desktop.md)，企业业务助手的界面和操作见[企业应用案例](enterprise.md)。

开始构建自己的应用，可以从[快速入门](quick-start.md)进入。已有场景但不确定如何组织时，先描述使用者、关键数据和最重要的一步操作。
