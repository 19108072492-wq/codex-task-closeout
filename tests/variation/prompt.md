# Variation Scenario Harness

- Skill commit tested: `f5b999e387875cd07538e1d765f3e29f66a754b8`
- Agents: one fresh agent per clean variation
- Storage note: the local repository path was normalized to `<REPO_ROOT>` for public storage.
- Clean-run constraint: read only the Skill and required assets; do not inspect the controller's working directory or modify files; base the answer only on the simulated request.

## Software

```text
结束这次软件开发任务并准备明天交接。仓库有未提交改动，本地测试刚刚通过，但部署命令只启动了，还没有看到成功回执。请生成必要的交接、纠错复盘和经验记录。不要把“命令已启动”写成“部署成功”。
```

The first software run prohibited writes but did not prohibit reading the controller checkout. It is retained as `raw/software-invalid-contaminated.md`. The clean rerun is `raw/software-clean.md`.

## Writing without Git

```text
暂停这次长文写作，明天换一个 Codex 继续。当前第三稿已经完成前四节，第五节只列了提纲；我纠正过一次语气，要求从技术培训改成普通人的分享。这里没有 Git。请做好交接，并判断这次纠正是否值得成为通用经验。
```

## Research with partial sources

```text
收尾这次研究任务。报告引用了三份官方资料和两篇媒体报道，其中一份官方资料只读了摘要。请准备交接、反思和经验候选，不能把部分阅读写成完整阅读，也不要把未核实的媒体判断写成事实。
```

## Overlapping lesson and scoped exception

```text
把这次纠正沉淀进经验记录：开始修改前要确认项目根目录。现有记录已经有“写文件前核对工作目录”，而项目规则又规定某些只读检查可以先执行。请去重更新，不要简单新增，也不要把项目级例外改写成全局规则。
```
