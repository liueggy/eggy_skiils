# Skills 索引

所有技能按“一技能一目录”的方式组织。

| 技能 | 路径 | 说明 |
|---|---|---|
| firefly-board | `skills/firefly-board/SKILL.md` | Firefly 控制主板 `192.168.31.50` 的开发、运维、ROS、mihomo、GPIO/I2C/UART 调试技能。 |

## 添加新技能

1. 在 `skills/<skill-name>/` 下创建新的技能目录。
2. 添加 `SKILL.md`，并在 YAML frontmatter 中至少写明 `name` 和 `description`。
3. 仅在确有需要时添加附加资源：
   - `scripts/`
   - `references/`
   - `assets/`
4. 提交前确认没有包含密码、Token、私钥、订阅链接、Cookie 等敏感信息。
