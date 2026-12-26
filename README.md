# HS2PMX Exporter

HS2PMX Exporter 是一款适用于 **Honey Select 2** 和 **StudioNEOV2** 的 BepInEx 5 插件。它可以将游戏中的角色直接导出为 MikuMikuDance（MMD）使用的 PMX 2.0 模型和贴图。

## 主要功能

- **角色导出**　保留角色当前的体型与姿势，导出服装、头发、饰品和贴图。
- **骨骼与表情**　生成 MMD 标准骨骼和表情，整理骨骼层级与显示分组。
- **物理设置**　将角色的动态骨骼转换为 PMX 刚体和关节。

## 参考项目与致谢

开发 HS2PMX Exporter 时，我们参考了以下两个项目。

- [HS22Blender（VGCLUB）](https://github.com/VGCLUB/hs2-to-blender) 为游戏内角色数据采集、网格读取和运行时贴图导出提供了参考。
- [KKPMX（CazzoPMX）](https://github.com/CazzoPMX/KKPMX) 为 PMX 骨骼处理、刚体与关节设置、碰撞分组提供了参考。

感谢两个项目的作者和贡献者公开分享实现与经验。HS2PMX Exporter 可独立运行，无需安装上述两个项目或 Blender。

## 发布状态

本仓库目前仅提供项目介绍，暂未发布插件安装包或源码。
