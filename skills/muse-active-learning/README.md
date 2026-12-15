# Muse 主动学习 Skill

Muse 遇到卡点时先查记忆，没有适用方法就按需搜索。它会说明推荐理由和限制，经你确认后试用。你满意的方法会记进 `memory/方法.md`。同一方法用满 5 次、改进过 2 次后，Muse 会提议升级为独立 skill，等你批准再处理。

## 安装

1. 把 `skills/muse-active-learning/` 整个文件夹复制到 Muse 的 skills 目录。
2. 把 `skills/muse-active-learning/templates/AGENTS-snippet.md` 的内容加进全局的 `AGENTS.md`。
3. （可选）如果 `memory/方法.md` 尚不存在，把 `skills/muse-active-learning/templates/方法.md` 复制到 `memory/方法.md`，作为方法库的起点。

也可以直接把这个仓库链接发给 Muse，让它自己安装：

> 请安装这个 skill：https://github.com/shuo4476-ship-it/muse-active-learning ，并把 AGENTS-snippet.md 的规则写进全局 AGENTS.md

## 目录结构

```
skills/muse-active-learning/
├── SKILL.md                 # skill 本体
└── templates/
    ├── AGENTS-snippet.md    # 加进 AGENTS.md 的强制路由规则
    └── 方法.md               # 记忆方法库模板
```

## 致谢

思路来自 [@HoneyBiu](https://x.com/HoneyBiu) 的文章《[让Muse学会主动性学习](https://x.com/HoneyBiu/status/2129199357215793307)》，本仓库在此基础上整理成了可以直接安装的 skill。

## License

MIT
