---
name: kami-研见录设计系统
description: 为研见录公开材料聚合产品生成一致的运营审核与材料阅读界面。
user-invocable: true
---

# kami 设计系统使用技能

Claude Design skill package checklist: What is inside; Source context; When to use; How to use; design-system highlights.

## What is inside

本包包含：`DESIGN.md` 权威视觉与交互规则、`colors_and_type.css` 核心令牌、`preview/` 聚焦预览卡、`ui_kits/app/` 应用套件、`context/provenance.md` 证据记录，以及 `assets/`、`build/`、`source-examples/` 资源归档说明。

This package contains the design system rules, color and type tokens, focused review previews, an applied UI kit, provenance notes, and preserved source-context indexes.

## Source context

源项目是“研见录项目目标梳理”（id `691753af-628a-4591-b429-af83d4b71607`）。设计依据为根目录 `PRD.md` 与 `product-design.md`：原生微信小程序 + Python watchdog + Supabase，材料经过稳定性检测、类型校验、SHA-256 去重和人工审核后才发布。

Source context is intentionally explicit: the copied PRD and product-design documents are the evidence for the product boundary, states, surfaces, and component language.

## When to use

当任务涉及公开材料聚合、材料审核、已发布材料阅读、文件来源状态、内容筛选或微信小程序 companion UI 时使用本技能。

Use this skill when creating or refining the review queue, published material reader, material detail, source status, or filter interactions.

## How to use

先读 `DESIGN.md` 与 `colors_and_type.css`，再从 `preview/manifest.md` 选择最接近的参考卡。需要应用组合时复用 `ui_kits/app/components/` 和 `ui_kits/app/components.css`，不要重新发明颜色、状态或来源文案。新页面需要挂载 `../../colors_and_type.css`，并为页面区域、标题、CTA、控件和重复卡片添加唯一 `data-od-id`。

How to use: load the root token stylesheet, reuse the modular component files, follow the state boundary in DESIGN.md, then review the focused preview cards before delivery.

## design-system highlights

纸白底、墨色正文、朱砂唯一强调点；衬线展示字与无衬线正文分工；4px 间距尺度；6px/10px 组件圆角；细边框、低幅度纸张阴影；审核状态靠近材料标题。只展示 `published` 材料给小程序用户，来源缺省为“微信文件目录”，不声称识别微信群。

Design-system highlights are paper-like surfaces, ink text, one vermilion action color, serif display type paired with sans-serif body type, a 4px spacing scale, restrained borders and shadows, and visible material states.

## Delivery rules

- 真实数据未知时使用“待补充 / 尚未配置”等诚实占位，不编造材料数量、下载量或更新时间。
- `pending_review`、`rejected`、`duplicate` 只能在运营审核语境中出现。
- 移动端不得横向滚动；触控目标至少 44px；焦点环不可省略。
- 每个页面只保留一个主要动作；状态与动作同时文字化。
