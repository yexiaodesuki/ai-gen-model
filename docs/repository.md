# 项目目录与协作

```text
README.md
docs/                         设计、目录与验收说明
skills/anime-character/       宿主 Agent 的制作与检查指引
src/ai_gen_model/             普通 Python 入口、任务配置与恢复
src/ai_gen_model/providers/   图像准备和图生 3D 供应商适配
blender/                      在 Blender 进程内执行的建模、绑定、动作与渲染脚本
assets/catalog/               可发布素材的元信息、来源和许可
tests/unit/                   不依赖 Blender 的测试
tests/integration/            Blender 后台集成与端到端测试
runs/                         本地角色、镜头、日志与渲染产物，Git 忽略
```

初始空目录通过 .gitkeep 纳入版本管理，首次加入正式文件时可移除。未来 CLI 计划提供 inspect、build、rig、retarget、preview、render；当前处于设计阶段。

## Git 协作

默认分支 main。开始修改前执行 `git pull --ff-only`，单项功能使用 `git switch -c feat/功能名` 建立分支。提交前检查 `git diff --staged`，推送新分支使用 `git push -u origin HEAD`，再通过 GitHub 合并。

本地原图、模型、音乐、动作文件及视频放入 private/ 或 runs/。仓库只跟踪可分发的代码、文本配置和经授权的素材说明。大型可公开样例后续按大小选择 Release 或 Git LFS。
