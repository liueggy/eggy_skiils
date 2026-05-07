# eggy_skiils

这是我的个人 AI Agent Skills 仓库，用来集中存放平时工作、学习、设备开发、自动化运维中沉淀下来的可复用技能。

> 仓库名 `eggy_skiils` 按创建时的指定拼写保留。

## 仓库结构

```text
eggy_skiils/
├── README.md
└── skills/
    ├── README.md
    └── firefly-board/
        └── SKILL.md
```

每个技能单独放在 `skills/<skill-name>/` 目录下。一个技能目录至少包含 `SKILL.md`，如有必要可以额外包含：

```text
scripts/       可执行脚本
references/    参考文档
assets/        模板、图片等资源
```

## 当前技能

| 技能 | 路径 | 用途 |
|---|---|---|
| `firefly-board` | `skills/firefly-board/SKILL.md` | Firefly 控制主板专属开发/运维/调试技能，覆盖 SSH/ADB 连接、ROS Noetic、mihomo 代理、GPIO/I2C/UART/串口调试、开发工具与恢复流程。 |

## 新增技能约定

1. 在 `skills/` 下创建新目录，例如：`skills/my-skill/`。
2. 在目录内创建 `SKILL.md`。
3. `SKILL.md` 必须包含 YAML frontmatter，至少包括：

```yaml
---
name: my-skill
description: 这个技能适用于什么场景、什么时候应该触发。
---
```

4. 如果技能需要脚本、参考资料或资源文件，按需添加：

```text
skills/my-skill/scripts/
skills/my-skill/references/
skills/my-skill/assets/
```

5. 提交前检查不要包含敏感信息。

## 安全约定

不要提交任何敏感信息，包括但不限于：

- API Key / Token
- SSH 私钥
- 明文密码
- 机场/代理订阅 URL
- 代理节点配置和凭据
- Cookie / Session / OAuth 凭据

`firefly-board` 技能只记录板子的连接方式、环境信息和开发流程；不会提交明文密码、订阅链接、代理凭据或私钥内容。
