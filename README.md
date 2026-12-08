# agents-theater-casts

面向 `agents-theater-mcp` 的独立预置角色卡插件集合，按作品/世界观拆分为独立的可插拔角色包（`packs/<pack-name>/`），与核心引擎仓库解耦，各自独立管理来源归属与许可边界。

## 目录结构

```text
packs/
└── agents-theater-cast-sc/    # 283 事务所（noctchill 4 人 + illumination STARS 3 人）
    ├── plugin.json
    ├── README.md
    └── agents/
        └── sc-*.md
```

新增其他作品或原创角色包时，在 `packs/` 下新建独立插件目录（例如 `packs/agents-theater-cast-<slug>/`）即可。每个角色包均需遵守以下隔离约定：

1. **不含 `hooks.json` 与根级 `mcp_config.json`**（统一复用核心插件 `agents-theater` 的 Hook，避免重复触发与工具泄露）。
2. 每个角色 `.md` 的 frontmatter 保持：`mainAgent: false`、`subagent: true`、`tools: [send_message]`，以及内联 `mcpServers: [theater-char]`（`think`/`speak`/`act`/`perceive` 均为 `eager: true`）。

## 安装与使用

前提：工作区已启用核心插件 `agents-theater` 并运行 `agents-theater-mcp serve`（默认监听 `http://127.0.0.1:38471`）。

两种挂载方式二选一：

1. **通过 `agy` CLI 安装（推荐，可全局按需启停）**
   ```bash
   agy plugin install ./packs/agents-theater-cast-sc
   # 不需要时随时关闭：
   agy plugin disable agents-theater-cast-sc
   ```

2. **复制到 `agents-theater-mcp` 工作区（已被主仓 `.gitignore` 忽略；注意 Antigravity 插件扫描不追踪 `.agents/plugins/` 下的软链）**
   ```bash
   cp -R ./packs/agents-theater-cast-sc ../agents-theater-mcp/.agents/plugins/agents-theater-cast-sc
   ```

挂载后，在 `theater-director` 会话中串行调用 `theater_spawn({ actor: "<id>" })`（`persona` 可省略，或仅填本场临时补充设定）→ `invoke_subagent({ TypeName: "<角色 agent 名>", ... })` 即可开演。

## 版权与许可说明

本仓库不同角色包可能来自不同开源项目或二创设定，具体来源与许可证以各 `packs/<pack-name>/README.md` 为准，不统一适用单一协议。
