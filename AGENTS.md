# 仓库协作约定

- Windows 和 macOS 共用根目录的 `contour.yml`。Shell 通过 `PATH` 查找，字体使用两端相同的字体族。
- 文档、协作说明和新增注释使用简体中文。配置键、动作名和命令保留原文。
- 修改 `contour.yml` 时沿用所在段落的缩进和现有注释，保留与任务无关的设置。更换默认 Shell 或字体时，同步更新 README 中的环境说明。
- 提交前用 `git status --short` 和 `git diff --cached` 核对文件与内容。窗口位置、命令面板历史和运行缓存由 `.gitignore` 排除。
- 提交信息遵循 Conventional Commits，类型和作用域（scope）使用小写英文，摘要使用简体中文。例如 `chore(config): 调整默认字体`。
