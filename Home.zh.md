[English](Home) · **中文**

# codegraph

给 DeepSeek Harness 的结构化代码智能。两个工具 —— `codegraph` 和 `codegraph_index` —— 回答 **这个符号在哪定义**、**谁在调它**、**改它会影响什么**、**一个符号怎么走到另一个**，全部来自预建的本地图，而不是文本搜索。

```sh
dsh plugin --profile web add dsh-plugin-codegraph
```

## 为什么不用 grep、不用 LSP

- **grep** 会匹配到注释、字符串和同名标识符里的名字，而且根本回答不了「谁在调它」。
- **LSP** 精确，但每种语言要起一个 server、要工作区索引已热、而且按**光标位置**而不是按名字查。

符号图用一次廉价查询把这些全答了，而且这个插件把两半都带上了：查图的 store 和建图的 indexer，新工作区不需要任何外部工具。

## `codegraph` 的十个操作

| 操作 | 回答 | 需要 |
|---|---|---|
| `search` | 这个符号在哪定义 | `query` |
| `node` | 一个符号 + 它的直接调用方与被调用方 | `symbol` |
| `callers` | 谁调它 | `symbol` |
| `callees` | 它调谁 | `symbol` |
| `impact` | 改它能波及什么 | `symbol` |
| `trace` | 一个符号怎么走到另一个 | `from`、`to` |
| `files` | 索引了哪些文件（目录或 glob） | — |
| `status` | 索引多大、多新 | — |
| `explore` | 若干相关声明连同源码 | `query` |
| `context` | 与某个任务相关的全部内容，连同源码 | `task` |

`codegraph_index` 是**独立的工具**，不是第十一个操作：大仓建索引要几分钟，一次查询只要毫秒，而工具超时是注册时固定的。`status` 是唯一在没索引时正常回答的操作，其余全部报错 —— 免得把「没建索引」当成「索引是空的」。

## 索引

- **路径**：`<projectRoot>/.codegraph/codegraph.db`，**schema v4**
- **互通**：和 [`@colbymchenry/codegraph`](https://github.com/colbymchenry/codegraph) CLI 写的是同一个文件 —— 已有的 CLI 索引直接能用，CLI 也仍然读得懂这份
- **语言**：内置 18 种 grammar，按需懒加载（TypeScript、TSX、JS、JSX、Python、Go、Java、Kotlin、Dart、C、C++、C#、PHP、Rust、Ruby、Zig、Swift、Scala）
- **入仓的构建产物按形态跳过**（`.min.` 路径，或平均行长超过 500），检查进仓库的 `dist/` 不会污染解析

## 自动建图

三件事让图自己保持最新：

1. **会话一开就有图**：在从未建过索引（或索引超过十分钟）的工作区开会话，会通过宿主 job 注册表在后台建一份
2. **默认开 watcher**：每个在范围内的目录都经宿主文件系统 seam 监视，变更去抖后触发重建；空变更不排期
3. **重索引只解析变了的文件**：每轮把逐文件抽取结果存下来，下一轮按 mtime+size 确认后复用

## 速度

| | 之前 | 之后 |
|---|---|---|
| 解析 + 抽取，336 文件 | 727 ms（WASM） | **110 ms**（Rust 内核） |
| 重复建索引，337 文件工作区 | 991 ms | **45 ms**（解析缓存） |

Rust 内核目前覆盖 TypeScript、TSX、JavaScript、JSX，其余语言走 JS 抽取器。边始终在整张图上重建 —— 唯一名规则是全局的，一个文件里新加的符号可能让指向另一个从未改动文件的边失效。

## 给人的入口

- `/codegraph status | index | files` —— 不花模型回合
- **设置 → 代码图谱** —— 索引状态（文件数、声明数、关系数、未解析数、建图时间、跳过的产物数）、路径输入框、重建按钮

## 链接

- [GitHub](https://github.com/CC19990113/dsh-plugin-codegraph)
- [npm](https://www.npmjs.com/package/dsh-plugin-codegraph)
- [README](https://github.com/CC19990113/dsh-plugin-codegraph#readme) / [中文](https://github.com/CC19990113/dsh-plugin-codegraph/blob/main/README.zh.md)
