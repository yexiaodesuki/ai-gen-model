# ai-gen-model

从一张二次元角色立绘制作可编辑、可绑定动作的 Blender 角色。定稿后可以选择动作库里的舞蹈或导入自己的 VMD，独立生成动画工程和视频。

## 当前状态

项目初始化阶段。仓库提供开发设计和代码目录，尚未实现模型生成、CLI 或渲染功能。

## 目标体验

1. 上传一张单人全身立绘。系统整理姿势、推定不可见视角、生成网格，在 Blender 中处理头发、服装、材质和骨架。
2. 查看真实三视图并按需局部修改，保存角色母版 `character.blend`。
3. 随时选用该角色，选择动作或上传人物 VMD，可选相机 VMD 和音乐。预览后导出 `shot.blend` 和 MP4。

技术路线为现有 Agent Skill + 独立 Python CLI + Blender 后台脚本。Windows 优先。初期目标运行依赖为 Python、Blender、与其匹配的 MMD Tools、FFmpeg。具体版本通过第一阶段兼容性测试后锁定。

[详细开发方案与验收](docs/development-plan.md) · [目录与协作约定](docs/repository.md)
