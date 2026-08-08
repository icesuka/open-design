# 研见录应用界面套件

这是研见录公开材料聚合产品的可复用 Claude Design 应用套件。它服务运营审核队列与已发布材料阅读，不模拟真实数据库写入。

## What is inside

`index.html` 是组合入口，`components.css` 绑定根令牌并提供布局，`components/` 保存材料卡、筛选条和状态标签三个模块化组件。

## Source context

套件依据根目录 `PRD.md` 和 `product-design.md`：候选文件先进入 `pending_review`，运营审核后变为 `published`，微信小程序只读取已发布材料；来源默认是“微信文件目录”。

## Applied kit structure

- `index.html`：完整审核队列入口，包含导航、关键词搜索、分类筛选、材料卡、空状态和审核说明对话框。
- `components.css`：共享令牌引用、应用布局、按钮、输入、状态、材料卡和响应式规则。
- `components/`：可单独复用的材料卡、筛选条、状态标签 HTML 片段。

## Component files

- `components/material-card.html`：标题、摘要、来源、发布时间、哈希和状态。
- `components/filter-bar.html`：关键词输入、分类选择和待处理数量。
- `components/status-badge.html`：`待审核` 状态标签；其他状态复用同一形状与语义色。

## Usage workflow

先加载 `../../colors_and_type.css`，再加载 `components.css`；从组件文件组合页面，并保留唯一 `data-od-id`。审核仍使用 Supabase Table Editor，本套件只呈现界面状态。

## Design notes

侧栏承载运营导航，内容区承载审核队列；卡片只表达材料和状态，不填充虚构指标。移动端侧栏收缩为三项导航，筛选器改为单列，页面不产生横向滚动。主动作是“打开审核台”，筛选和返回使用辅助样式。

## Source basis

材料状态、来源文案、哈希信息和“只在审核通过后进入小程序”的边界均来自源项目证据。示例材料使用源 PRD 的业务语境，未添加下载量或用户量等虚构指标。

## How to use

复用流程是：阅读 `DESIGN.md`，加载根令牌，组合 `components/` 模块，检查响应式应用界面，再同步根 `README.md` 与本文件。

## Reuse guide

This Claude Design package guide documents the applied kit structure, component files, usage workflow, design notes, and source basis so future agents can reuse the interface safely.

ui_kits/app/README.md documents the applied kit structure, component files, usage workflow, design notes, and source basis so future agents can reuse it like a Claude Design package.

## Components

The reusable components are the material card, filter bar, and status badge listed under `components/`.

## Usage

Load `../../colors_and_type.css`, then compose the components through `components.css` and review the mounted `index.html` surface.

## Design

The kit preserves the paper-archive visual language, restrained action hierarchy, and explicit review-to-published state boundary.

## Source

The kit is grounded in `PRD.md` and `product-design.md`, which remain preserved at the package root.
