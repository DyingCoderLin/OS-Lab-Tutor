# OS Lab Tutor

**简体中文** · [English](README-en.md)

## 用途

面向操作系统实验的 AI 导师，内置 ChCore Lab1 至 Lab6 的指引。作为一个 skill（一组供 AI 工具读取的指导文件），它帮助你理解实验、独立完成代码和报告，培养分析与调试能力。

## 特性

- **逐步推进**：按实验讲义与任务依赖安排进度，每次聚焦一个任务。
- **按需讲解**：解释具体概念与命令，提供由你执行的 GDB 调试指引。
- **自主完成**：你编写代码、报告并修复问题，导师按需解释和引导。
- **Lab1 辅助**：读取材料与已提交的尝试，由你运行命令和调试。
- **Lab2 实现思路辅导**：可以询问 TODO 函数的实现思路、需要哪些步骤，以及每一步做什么、为什么需要。导师可结合现有接口和数据结构讲解，但不提供代码、伪代码或逐行照抄的文字实现，也不直接定位和修复你的代码错误。
- **Lab2 操作支持**：导师可运行已有编译和测试、解释输出、导出真实日志并打包提交材料。你负责核心 TODO 和代码修改，GDB 仍由你操作。修订后的 Lab2 保留练习1的 `split_chunk`、`merge_chunk`，练习4的 `query_in_pgtbl`，以及练习10中 `handle_trans_fault` 的三处填空，共4个函数、6处填空。练习9的 `find_vmr_for_va` 已由教师补全。思考题5、6和挑战题7、11无需完成，其余相关代码已提供。以现有基础评分项合计100分为完成标准，提交代码和真实对话，不要求实验报告。环境安装和修复按课程现有要求处理。
- **Lab3 操作支持**：导师可讲解实现思路、运行已有编译和测试、解释输出、导出真实日志并打包提交材料。你负责核心 TODO 和代码修改，GDB 由你操作。练习 1 创建进程权利组（7 处），练习 3 初始化线程上下文（1 处），练习 5 处理未预期异常（1 处），练习 6 保存与恢复异常状态并切换内核栈（3 处），练习 8 实现用户态输出（1 处），共 13 处填空。五项评分各 20 分，合计 100 分为完成标准。提交修改后的代码和真实 AI 对话记录，无需实验报告。环境安装和修复按课程现有要求处理。
- **Lab4 多核调度与 IPC**。课堂只做练习 6、7，各两处填空。你可以请导师讲解整个 TODO 函数的步骤和原因、运行已有构建和评分、解释输出、导出真实对话与日志并打包。代码和 GDB 调试由你完成，六个评分项合计 100 分。
- **Lab5 虚拟文件系统**。先读练习 1，再完成练习 3 中 `resolve_mount` 的两处填空。导师可讲思路、运行构建与评分、解释输出、导出真实记录并打包。学生自己写代码、定位问题和调试。提交评分截图、代码包与完整对话，无需报告。
- **Lab6 并发同步原语与多线程**。采用按需参考的 TODO 驱动流程（无前置长文阅读墙），在 `user/tests/sync_lab/my_sync.c` 依次完成排队自旋锁（`my_ticket_lock`/`my_ticket_unlock`）、三态 Futex 睡眠互斥锁（`my_mutex_lock`/`my_mutex_unlock`）和有界生产者-消费者缓冲区（`my_bbuf_push`/`my_bbuf_pop`）三项 TODO。导师可讲思路、运行构建与评分、解释输出、导出真实记录并打包；学生自己写代码、定位问题和调试。五项评分（10/20/15/30/25）合计 100 分，提交评分截图、代码包与完整对话（`agent_logs/`），无需报告。

当前开发版本为 **0.7.23-dev**，尚未发布版本标签。

## 安装

先安装 [Node.js](https://nodejs.org/) 22.20 或更高版本，再运行：

```bash
npx skills add DyingCoderLin/OS-Lab-Tutor -g
```

该命令通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装本仓库的 `tutor`，按提示选择 AI 工具。`-g` 表示所有项目可用；去掉它则只安装到当前项目。

安装后新建对话，选择 `tutor` 技能开始。在 Codex 中需主动选择技能或输入 `$tutor`，例如：

```text
$tutor 带我学习 ChCore Lab2，从当前进度开始。
```

基于 [TuTor](https://github.com/kevinnio/tutor) · [MIT 许可证](LICENSE)

## 课程项目接入

Lab1 使用 `templates/AGENTS.lab1.md` 和 `templates/CLAUDE.lab1.md`，Lab2 使用对应的 `templates/AGENTS.lab2.md` 和 `templates/CLAUDE.lab2.md`。课程维护者将它们分别放到实验目录的 `AGENTS.md` 和 `CLAUDE.md` 中。这些入口会要求 AI 工具读取完整技能和当前实验指引。

Lab2 需要包含 `references/lab2-guide.md` 的技能副本。使用课程提供的本地新版时，入口支持直接读取同级 `DyingCoderLin_OS-Lab-Tutor` 仓库。远端安装命令获取的是远端内容，本地改动需要同步到远端后才会随该命令安装。

Lab3 使用 `templates/AGENTS.lab3.md` 和 `templates/CLAUDE.lab3.md`，搭配[实验三教学指南](references/lab3-guide.md)。

Lab4 使用 `templates/AGENTS.lab4.md` 和 `templates/CLAUDE.lab4.md`，搭配[实验四教学指南](references/lab4-guide.md)。

Lab5 使用 `templates/AGENTS.lab5.md` 和 `templates/CLAUDE.lab5.md`，搭配[实验五教学指南](references/lab5-guide.md)。

Lab6 使用 `templates/AGENTS.lab6.md` 和 `templates/CLAUDE.lab6.md`，搭配[实验六教学指南](references/sync-guide.md)。
