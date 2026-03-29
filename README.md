# decide-flow-skill

全自动 销售赢单客户 决策五步法 Skill for Claude Code

## 功能

全程零复制粘贴，自动完成：
- **Step 1** — 自动调用 Tavily + Firecrawl 搜索行业情报
- **Step 2** — 结构化分析，建立思维骨架
- **Step 3** — 三路径博弈推演 + 可逆性对比
- **Step 4** — 加权评分 + 飞书文档推送
- **Step 5** — PPT 汇报大纲（可选）

## 触发关键词

- "帮我决策"、"做决策"、"决策分析"
- "全自动决策"、"一键分析"
- 销售谈客户，重大决策问题

## API 依赖

| API | 用途 | 免费额度 |
|-----|------|---------|
| [Tavily](https://tavily.com) | 搜索发现 | 1000次/月 |
| [Firecrawl](https://firecrawl.dev) | 内容抓取 | 100积分/天 |
| 飞书 | 结果推送 | 免费 |

## 文件结构

```
decide-flow-skill/
├── SKILL.md              # 主技能文件
├── config.env            # API 配置（如需要）
└── references/
    └── demo-case.md      # 示范案例
```

## 安装

将 `SKILL.md` 放入 Claude Code 的 `.claude/skills/decide-flow/` 目录即可使用。

## 作者

**Miracle** | 2026-03-29

## License

MIT
