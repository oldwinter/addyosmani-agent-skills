# Addy Agent Skills 中文化档案

同步上游后先读本档案，再处理新增或变更内容。

## 项目定位

- 上游项目：`addyosmani/agent-skills`
- 中文 fork：`oldwinter/addyosmani-agent-skills`
- 当前同步上游 commit：`57d90c8b288b6d87787e6451f24af6e095ef4488`
- 上游版本：plugin `0.6.19`
- 主要安装面：skills CLI、Claude Code plugin marketplace、Codex plugin
- 用户安装后实际读取的入口：`skills/*/SKILL.md`
- 中文 runtime 入口：26 个 skill 文末的「中文执行导读」
- 不应宣传为中文版安装的入口：README 里仍保留 `addyosmani/agent-skills` 的宿主示例、根级 `plugin.json` 的上游 repository，以及 `.codex-plugin/plugin.json` 中仍写 “25” 的上游英文简介

## 中文化目标

本 fork 保留上游英文正文作为精确技术契约，并在每个 `SKILL.md` 文末提供中文执行导读。导读说明中文请求的适用范围、输出语言和边界；命令、参数、路径、URL、代码、schema、测试精确字符串和 skill slug 保持原样。

## 安装与交付

```bash
npx skills add oldwinter/addyosmani-agent-skills --full-depth
codex plugin marketplace add oldwinter/addyosmani-agent-skills
codex plugin add agent-skills@addy-agent-skills
```

Claude Code：

```text
/plugin marketplace add oldwinter/addyosmani-agent-skills
/plugin install agent-skills@addy-agent-skills
```

Claude Code 与 Codex 的 plugin metadata 指向 `oldwinter/addyosmani-agent-skills`，`skills` 字段加载 `./skills/`。安装后实际读取各 `SKILL.md` 的中文导读和上游正文。

## 翻译边界

- 翻译 README 中文安装块、Getting Started 的中文说明，以及每个 skill 的文末导读。
- 不翻译 skill 正文、frontmatter `description`、slash command、persona、eval prompt、grader、checklist 和 `references/shared/`。这些字符串参与路由、生成同步或测试。
- `references/shared/` 必须与根级 `references/` 逐字节一致，不能做翻译副本。
- 代码、shell、JSON/YAML/TOML 键、CLI 输出契约和测试断言保持上游英文。

## 已知例外

- `hooks/simplify-ignore-test.sh` 在 macOS 上有 3 个既有失败，原因是 `/var` 与 `/private/var` 别名，不是本轮回归。
- 根级 `plugin.json` 的 `repository` 仍是上游地址；中文安装不使用这个文件作为 marketplace 源。
- `.codex-plugin/plugin.json` 的 `interface.longDescription` 仍是上游的 “25” 文案，实际 catalog 已是 26 个 skill。

## 同步后检查

- `git diff --check`
- `rg -n '^(<<<<<<<|=======|>>>>>>>)$' .`
- JSON manifest 解析和 Claude/Codex plugin 入口校验
- 26 个 `skills/*/SKILL.md` 均包含中文导读，且 frontmatter `name` 与目录一致
- `python3 test/test_quickstart_install.py`
