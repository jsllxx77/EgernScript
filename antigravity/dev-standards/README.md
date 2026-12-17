# dev-standards（Antigravity 全局开发规范插件）

适用于 Google Antigravity（反重力）桌面客户端的全局规则插件。

## 结构

- `plugin.json`：插件清单
- `rules/core.md`：`trigger: always_on`，全局常驻总纲（工作方式、项目选型与规划、选型和版本、修改边界与交付）
- `rules/{go,rust,frontend,mygo,ui-design,security,performance,testing}.md`：`trigger: model_decision`，按任务阶段与技术栈自动匹配加载
- `references/awesome-design-md/`（可选，本机独立克隆）：设计参考库，供 `rules/ui-design.md` 通过 `../references/awesome-design-md/design-md/` 按需读取，不随本仓库提交

## 安装 / 同步方式

将本目录复制到本机反重力全局插件目录即可自动生效（无需重启）：

- Windows：`%USERPROFILE%\.gemini\config\plugins\dev-standards\`
- macOS / Linux：`~/.gemini/config/plugins/dev-standards/`

如需启用 `ui-design.md` 的设计参考库，可在上述插件目录下独立安装（位于 `rules/` 之外，不会被规则加载器扫描）：

```sh
git clone --depth 1 https://github.com/VoltAgent/awesome-design-md.git references/awesome-design-md
```

如本机之前配置过 `~/.gemini/GEMINI.md` 且内容与此规范重复，请移除 `~/.gemini/GEMINI.md` 避免重复注入。
