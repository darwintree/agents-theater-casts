# agents-theater-cast-sc

面向 `agents-theater-mcp` 的可选预置角色包插件，收录 283 事务所两个经典组合共 **7 位角色**：

- **noctchill**：`sc-toru`（浅仓透）、`sc-madoka`（樋口圆香）、`sc-koito`（福丸小糸）、`sc-hinana`（市川雏菜）
- **illumination STARS**：`sc-mano`（樱木真乃）、`sc-hiori`（风野灯织）、`sc-meguru`（八宫巡）

## 使用方式

本插件**依赖核心插件 `agents-theater`** 提供生命周期 Hook 与 `theater-director`（本插件刻意不包含 `hooks.json` 或根级 `mcp_config.json`，避免 Hook 重复触发或工具泄露）。

在 `theater-director` 会话中启动预置角色时：

1. 先调用 `theater_spawn({ actor: "madoka" })`（`persona` 可省略；若本场需要临时场景设定，可填入 `persona` 作为补充）；
2. 等待返回后，串行调用 `invoke_subagent({ TypeName: "sc-madoka", Role: "樋口圆香", Prompt: "开始你的行动。" })`。

## 来源与说明

角色背景与人设素材整理清洗自 [Sallyn0225/eidolon-sc](https://github.com/Sallyn0225/eidolon-sc)（原仓库采用 AGPL-3.0 协议；角色设定与相关作品版权归各自权利方所有）。本插件已去除原 1v1 对话机器人设定、语料统计与出戏元规则，重构为适合中文多角色共场剧场的隔离 subagent 定义。
