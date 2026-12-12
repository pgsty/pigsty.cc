# 项目代理说明

项目原有说明见 [CLAUDE.md](CLAUDE.md)。继续遵循其中的项目背景、工作流程和验收要求；用户当前明确指令优先。

## PIG manual

Maintain the English and Chinese PIG manuals in `pgsty/pig.pgsty.com`. Link directly to
[the PIG manual](https://pig.pgsty.com/zh/docs/) or its command pages when editing this site.
Hugo uses `content/docs/pig/` only to preserve old URLs and release bookmarks.

## OINK build baseline

`go.mod` owns the Go toolchain minimum and the published OINK `v1.9.1` pin.
Use the installed Hugo and review build warnings. Keep `--panicOnWarning` and
`HUGO_PANICONWARNING` disabled. Site styles are plain CSS: the homepage loads
the theme's `chrome` and `search` stylesheets via `partial "css/bundle.html"`
plus `assets/css/landing-appearance.css`, `assets/css/landing-search.css`,
`assets/css/project.css`, and `assets/css/project/navbar.css`; the
documentation shell loads `assets/css/project.css` and
`assets/css/project/navbar.css`.

## Git 内容与大文件规则

用户于 2026-10-10 明确的通用仓库规则：

- 仓库默认保存源代码、配置和必要的轻量文档、元数据。构建产物、可执行文件、软件包、容器/虚拟机镜像、下载压缩包、数据库导出和大体积原始数据默认不进入 Git；文本格式的数据大文件同样需要检查。
- 在工作树内下载或生成上述文件之前，先选择仓库外的制品/数据位置，或补上合理的 `.gitignore` 规则并验证实际路径已被忽略，防止暂存和代理恢复/差异快照将它们写入 Git 对象库。
- 暂存、提交前检查新增文件的大小、类型和 staged 文件列表，只加入本次需要的源文件；不得用强制添加绕过忽略规则。优先保留来源清单、校验值及可复现的下载/构建方法。
- 对二进制素材、数据集或生成文件是否应纳入版本控制拿不准时，先问用户，再暂存或提交；确需例外时也先取得用户明确指示。
- 本规则不授权删除已有文件、stash、恢复快照或改写 Git 历史。忽略规则不会清除已存在的 Git 对象，历史清理需要单独明确范围。
