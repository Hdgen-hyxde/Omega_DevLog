# Project Omega · Devlog

> An infinite-world factory game built around data, mods and simulation.
> 一个以无限世界、数据驱动和硬核模拟为核心的自建工厂游戏。

**状态：极早期。** 目前还在引擎层，基本没有可玩画面。这个仓库记录架构决策和开发进度。

## 现在能跑什么

- JSON 数据注册器：items / biomes / machines，支持 Mod 覆盖与依赖检查
- 区块生成：噪声群系，整数坐标与缓存键
- 区块加载：分帧队列，避免一次性生成造成卡顿
- 区块卸载 / pin 接口
- 环境槽位池骨架

## 技术栈

Godot 4.7 · GDExtension · C++17 · GDScript · JSON

核心模拟和数据都在 C++，GDScript 只负责可见性判断和渲染调度。

## 仓库结构

| 文件 | 内容 |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 架构的“瞭望塔”，会随实现修订 |
| [ROADMAP.md](ROADMAP.md) | 里程碑和当前状态 |
| [DEVLOG.md](DEVLOG.md) | 开发日志，按时间倒序 |

## 讨论与反馈

代码仓库暂时不公开，但讨论可以在这里进行：

- [Issues](../../issues)：bug、想法、提问
- [Discussions](../../discussions)：更长的讨论、设计取舍

如果 Discussions 还没启用，先用 Issues。

## 为什么没有截图

渲染层还在最简陋的阶段。甚至还没有基于群系的真正的地形生成，等世界能跑出像样的画面，会补 GIF。

## 许可证

文档采用 [CC BY 4.0](LICENSE)。将来公开代码时会单独选择代码许可证。
