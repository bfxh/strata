# Strata · Rust 程序化地形工作台

用同一套地形生成规则，从远处看山脉，再靠近地面看局部起伏。当前可以运行地形视口，观察镜头移动时不同精度的地形怎样衔接。

```bash
cargo run -p strata-app
```

**生成**决定一个位置的地形高度。**显示**决定此刻要画多细：多层 clipmap 在相机附近保留更多细节，远处用较粗的网格覆盖更大范围。移动镜头时，地形生成规则不需要跟着换。

**侵蚀**会改变地形本身，例如让水流冲刷出沟谷。它列在 M2 计划中，不属于下方 M0–M1 的实测结果。节点编辑、界面风格和 Python 桥的设计也分别列在文档里，具体进度见[现状](#现状)。

## 文档索引

| 文档 | 内容 |
|---|---|
| [01-market-pain-points.md](docs/01-market-pain-points.md) | 热门地形软件（Gaea / World Machine / Houdini / UE Landscape / World Creator / Instant Terra）遇到的问题清单，逐条给出处 |
| [02-papers-tech-map.md](docs/02-papers-tech-map.md) | 论文→技术的映射：每个痛点对应的学术解法与我们采用的方案 |
| [03-architecture.md](docs/03-architecture.md) | Rust 工作区划分、数据模型、DAG 执行器、LOD/精度体系 |
| [04-ui-liquid-glass.md](docs/04-ui-liquid-glass.md) | UI 设计规范：磨砂玻璃分层、"方便易用不繁杂"的硬约束 |
| [05-python-bridge.md](docs/05-python-bridge.md) | PyO3 双向桥：Python 接物理引擎与渲染导出 |
| [06-ci-cd-gates.md](docs/06-ci-cd-gates.md) | 严苛 CI/CD 门禁线（含变异门与 golden image） |
| [07-roadmap.md](docs/07-roadmap.md) | 里程碑：先把地形搞好，再搞其他 |

## 现状

- 里程碑：M0–M1 已完成（多层 clipmap 漫游、位确定生成核、237fps@1280×720、RSS 243MB）；M2 侵蚀待启动
- CI/CD：GitHub Actions 三平台矩阵（`cargo xtask gate` 全链 = 本地同一入口），14 项检查已实现 9 项，每项都有应当失败的对照样例
- 本地跑：`cargo run -p strata-app`（视口）｜`cargo xtask gate`（本地检查）｜`cargo run -p strata-app -- --bench-render 90`（性能自检）

