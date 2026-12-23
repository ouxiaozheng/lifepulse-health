# LifePulse · Muse-structure Personal Health Assistant

按 [Muse](https://muse.ai) 产品界面与流程构造的**个人健康助理**交互 Mock：聊天记餐、主动 Feed、Ideas 委托、Goals 追踪、Library 产物，并用**轻量健康图鉴贴纸**做激励（无积分排行）。

## 快速预览

用浏览器直接打开：

```text
mock/index.html
```

试玩路径：Onboarding（一次选定男女档案）→ Ideas 点「解锁」→ 看 Toast「解锁图鉴」→ Library 看贴纸亮起。

## 仓库结构

```text
mock/index.html          # 可点的完整 Muse 同构 Mock（含图鉴激励）
docs/                    # 调研映射、功能方案、简历写法
screenshots/             # Onboarding / Tab / 图鉴解锁截图
```

## 产品骨架（照抄 Muse IA）

| 入口 | 健康场景怎么填 |
|---|---|
| Chat | 主对话：记餐、追问、改建议 |
| Feed | 值得知道的健康变化（非任务推销） |
| Ideas | 值得委托的下一件事 |
| Goals | 热量 / 睡眠 / 步数 + 档案目标 |
| Library | 日志、体检对比、周报 + **健康图鉴** |
| 头像工作台 | Activity / Upcoming / Approvals / Memory |

## 激励：轻量图鉴

- 完成记餐、散步、补水/训练等真实小事 → 解锁一张贴纸
- 图鉴住在 Library：已收集亮起 / 未解锁虚线问号
- **不做**：积分战、稀有度逼氪、排行榜、断签惩罚

## 文档

- [Muse 调研 → 健康助理映射](docs/Muse调研_映射健康助理.md)
- [功能方案：男女通用健康助理](docs/功能方案_男女通用健康助理.md)
- [简历写法](docs/简历写法_个人健康助理.md) · [输入输出与评测](docs/简历写法_输入输出评测.md)

## 状态

当前为 **Mock-first** 交付：交互与信息架构可演示。后续可接 Apple Health / 快捷指令、GitHub Pages 托管与评测集。

## License

MIT（演示内容可自由 fork；公开 Demo 请隐藏周期等敏感细节）
