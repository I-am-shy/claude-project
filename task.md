# claude 基本项目模板

> 错误示例(帮我做 xxx ):   帮我做一个精美的网站。

## 需求确认

1. 目标

用 {xx 工具} 开发一个 {具体产品和相应功能}，现在帮我完成这个需求文档。

2. 输入

{现有的项目环境，能力和工具。如果没有可以忽略，空项目}

3. 输出

在项目目录下生产需求文档 --- project.md 

4. 步骤

请使用提问的方式帮我确定需求，不要猜测我的意图，任何不明确、存在疑问的地方都要向我提问。

## 设计方案

根据 project.md 中的需求生成一个详细的设计方案文档 project-design.md 。要求：精准分割每个模块，并记录每个模块的具体作用和相互之间的流程。

## 划分任务（plan）

为每个模块划分最小可执行任务。参考  project.md 和 project-design.md 划分任务模块 .tasks/<module-name>/task.md(每个模块对应一个) 和任务的总体进度记录 ./tasks/progress.md(总体进度)

- 为每一个模块生成 Vibe Coding 使用的最小任务。
- 每个模块对应一个 .tasks/<module-name>/。
- progress.md 中 用 check list 表示模块是否已经完成。

## 开发提示词

1. 目标

生成Vibe Coding用的Prompt

2. 输入

- 需求文档 project.md
- 详细设计 project-design.md
- 任务划分 .tasks/

3. 输出

实现项目最终提示词 prompt.md ，包含所有 Agent 的任务和如何执行

4. 步骤

- 阅读输入信息，了解当前要实现的工程生成 prompt.md 作为 Vibe Coding 的起始 Prompt
- 主 Agent，用来跟踪整体的进度
- 主 Agent 生成子 Agent，用来实现每一个模块。每个子 Agent 的任务是完成每一个模块和测试模块功能，整个过程不会有人工参与。
- 代码必须有完整单元测试

**注意**：生成 prompt.md 过程中，如果有任何不明确的地方都必须都向我提问

## 开发实现

请按照 {prompt.md} 帮我实现 {需求}
