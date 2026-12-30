# AWSkills

个人精选的 **Agent Skills** 规范仓库，采用双兼容标准结构，同时支持 `npx skills`（Agent Skills 生态）与 Claude Code Plugin Marketplace，适用于 Antigravity、Claude Code、Cursor、Codex 等主流 AI 编程助手。

## 快速安装

### 方式一：Agent Skills CLI（推荐，跨工具通用）

```bash
# 安装本仓库全部技能
npx skills add imagicw/AWSkills

# 仅安装指定技能
npx skills add imagicw/AWSkills --skill unslop-dashboard-ui
```

### 方式二：Claude Code Plugin Marketplace

```bash
# 添加本仓库为插件源
/plugin marketplace add imagicw/AWSkills

# 按需安装单个技能
/plugin install unslop-dashboard-ui@awskills
```

## 技能目录

| Skill | 适用场景 | 入口 |
| :--- | :--- | :--- |
| `unslop-dashboard-ui` | SaaS 仪表盘、管理后台与工作台界面的去 AI 味设计与精修，内置浏览器截图自检与重构前后对比验收闭环 | [SKILL.md](./skills/unslop-dashboard-ui/SKILL.md) |
| `unslop-ui-details` | 现代原生 CSS 驱动的 UI 微工艺设计与审查规范（四层明度表面、同心/连续圆角、44px 热区、多叠层阴影、锚点滑移/防裁切与渐进增强） | [SKILL.md](./skills/unslop-ui-details/SKILL.md) |

## 仓库结构

```text
AWSkills/
├── .claude-plugin/
│   └── marketplace.json          # Claude Code 插件源索引（按技能 1:1 独立拆分）
├── skills/
│   └── <skill-name>/
│       └── SKILL.md              # 标准 Agent Skill 定义
├── README.md
└── LICENSE
```

## 致谢

- `unslop-dashboard-ui` 的核心视觉改造思路受设计师 Yasir（[@yasirahmadnoori](https://x.com/yasirahmadnoori)）的仪表盘精修演示视频 [*Unslopping a vibecoded dashboard*](https://x.com/yasirahmadnoori/status/2137165745285153208) 启发，并在此基础上抽象整理为通用的界面设计规范与视觉验收工作流。
- `unslop-ui-details` 的 14 项核心 UI 工艺细节提炼自 Master CSS / Master UI 团队成员 Aron（[@aron1tw](https://www.threads.com/@aron1tw)）的 Master UI 2.6 演示视频 [*14 個 UI 細節，全靠 CSS*](https://www.threads.com/@aron1tw/post/DhjxU6DBRPi)，并在此基础上归纳为四大工艺原则、生产级渐进增强兜底与双模式审查规范。

## License

[MIT](./LICENSE)
