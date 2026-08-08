# 研见录 kami 设计系统

这是由源项目“研见录项目目标梳理”生成的可复用 Claude Design 包，设计系统 id 保持为 `kami`，不新建产品或替代源项目。

Claude Design package guide checklist: Product Overview; Product Context; Package Contents; Preview manifest; preserved assets, fonts, build artifacts, source examples; `ui_kits/app/`; Package reuse guide.

## Product Overview

研见录将微信文件目录中的 PDF/Word 材料经过稳定性检测、类型校验、SHA-256 去重和人工审核后，发布到微信小程序供用户浏览。主要产品表面是运营审核队列、已发布材料阅读页、材料详情与文件状态反馈。

Product overview: the package supports the review queue and the published-material reading surface, with clear file-state feedback and source attribution.

## Product Context

一期方案为原生微信小程序 + Python watchdog + Supabase。目录监听器不操作微信窗口、不采集聊天文本、不识别微信群；所有候选文件先进入 `pending_review`，运营审核通过后才变为 `published`，小程序只读取已发布材料。

Product context is source-backed by the copied PRD and process document; it is not a generic dashboard template.

## Source and context references

- `context/source-context.md`：源项目、设计系统 id、复制文件与生成契约。
- `PRD.md`：一期需求、状态边界、审核规则与不做事项。
- `product-design.md`：采集器、Supabase、运营审核、小程序之间的职责与主流程。
- `context/provenance.md`：颜色、字体、资源和设计推断的证据边界。

## Package Contents

| 路径 | 内容 |
|---|---|
| `DESIGN.md` | 产品上下文、视觉基础、颜色、字体、间距、布局、组件、动效、语气与反模式 |
| `colors_and_type.css` | OKLCH 令牌、字体栈、基础按钮、输入、焦点状态 |
| `SKILL.md` | 可发现、可复用的 Claude Design 使用技能 |
| `preview/` | 颜色、字体、间距、组件、品牌资产和应用界面预览 |
| `ui_kits/app/` | 审核队列应用套件与模块化组件文件 |
| `assets/` | 源项目资源归档说明；当前无源图片、logo 或字体 |
| `build/` | 运行时构建资源归档说明；当前无运行时图标 |
| `source-examples/` | 源项目高信号实现索引；原始需求文件保留在根目录 |

Package contents are intentionally split into design rules, tokens, previews, preserved-resource notes, source evidence, and an applied UI kit.

## Preview manifest

按此顺序 review：

1. `preview/colors-primary.html`：纸张、墨色、朱砂与状态色。
2. `preview/typography-specimens.html`：展示字、正文、辅助信息与 mono。
3. `preview/spacing-tokens.html`：4px 间距、圆角与纸张阴影。
4. `preview/components-buttons.html`：按钮与状态标签。
5. `preview/assets.html`：明确显示当前没有可加载的源资产。
6. `preview/applied-surface.html`：审核队列的应用级组合。
7. `ui_kits/app/index.html`：可操作的筛选与审核台示例。

完整索引见 `preview/manifest.md`。预览直接加载根令牌或应用组件样式，不维护第二套颜色。

Preview manifest: colors, typography, spacing, components, brand assets, applied surface, and the interactive app entry are all listed above for review.

## Preserved assets, fonts, build artifacts, and source examples

源项目未提供 logo、app icon、tray icon、头像、图片、字体或 substantial implementation snapshots，因此没有虚构资源或 tiny stub 冒充原始代码。`assets/README.md`、`build/README.md` 与 `source-examples/README.md` 记录了当前缺失状态；真实需求与流程证据仍保留为根目录 `PRD.md` 和 `product-design.md`。

## ui_kits/app

`ui_kits/app/index.html` 加载 `../../colors_and_type.css`、`components.css` 和三个模块组件文件，并挂载一个包含导航、关键词筛选、分类筛选、状态标签、空状态与审核对话框的组合界面。组件源文件位于 `ui_kits/app/components/`，使用说明见 `ui_kits/app/README.md`。

## Package reuse guide

1. 先读 `DESIGN.md`，确认产品状态和来源边界。
2. 加载 `colors_and_type.css`，再从 `ui_kits/app/components/` 组合材料卡、筛选条和状态标签。
3. 以 `preview/manifest.md` 的聚焦卡片逐项检查颜色、字体、间距、组件与应用表面。
4. 新增界面时同步更新 `DESIGN.md`、`SKILL.md`、预览清单与 `ui_kits/app/README.md`。
5. 交付前运行 `design-system-package-audit --path . --fail-on-warnings`。

Package reuse guide: start from the product context, load the shared tokens, compose the modular components, inspect the focused previews, and keep the package documents synchronized after changes.

This Claude Design package guide includes source/context references, package contents, preview cards, preserved assets, fonts, build artifacts, source examples, `ui_kits/app/`, and a concrete reuse or review workflow.

## Reuse workflow

Review the source context first, reuse the token stylesheet and modular UI kit, inspect every focused preview card, then run the package audit before delivery.
