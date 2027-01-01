# AssetForge Team Library

AssetForge 团队共享素材库的远端存储：**Git Releases 存分块 + Git 仓库存按实体 catalog**。

- 当前内容：225 个资产实体（192 个模型 + 33 个贴图套件）/ 15 个自定子分类（模型、贴图套件、材质资产等子分类）/ 0 个自定义顶层分类
- catalog：`catalog/library.json`、`catalog/assets/<uuid>.json`、`catalog/collections/<uuid>.json`
- 块索引：`chunks/<sha256>.json`（664；全部被当前 225 个资产引用；2027-01-02 GC 已回收 20 个历史未引用索引）
- 块数据：Release `team-library-chunks` 下的 `<sha256>.bin`（664 个资产；单文件 64 MiB 内容寻址块；GC 同时回收 20 个未引用资产，共 84,181,209 B）
- 分支：`main`（正式库；`team-e2e` 测试分支与 PoC snapshot 已清理）

## 团队使用

1. 仓库 owner 把成员加为 **Collaborator（Write）**。公开仓库任何人可读取，但只有 Collaborator 可用 Token 推送。
2. 每位成员使用自己的 GitHub Token：
   - `gh auth login`（或 `GITHUB_TOKEN` 环境变量）；或
   - 在 AssetForge「设置 → 团队库」输入 Token（默认不落盘；可选记住时使用 Windows DPAPI 加密）。
3. AssetForge → 设置 → 团队库：填写仓库 `TiSenT001/assetforge-team-library`、分支 `main`、成员名 → 保存配置 → 同步团队库。
4. 同步会拉取远端并发布本地修改；完成后自动刷新素材库。

## 同步语义

- 共享：模型与贴图套件资产、自定义顶层分类（当前 0 个）、自定子分类、标签、资产分类归属、子分类成员关系、删除墓碑。
- 仅本地：收藏、内置/预置分类、缩略图（本地重建）、外部库根、手交/回收/导出/预览包。
- 同资产双方都修改：远端保留原件；本地版本发布为冲突副本（新 UUID、`conflictOf`、名称 ` (冲突副本)`、模型包目录 `<原包>__conflict_<uuid8>`，两套文件都保留）。
- 远端墓碑 vs 本地修改：本地版本保存为冲突副本；本地删除 vs 远端修改：远端版本恢复并告警。
- 删除只写墓碑，不立即删除块/旧文件（无自动 GC）。

## 安全与边界

- 公开仓库中的 catalog 与块对所有人可见；不要放不可公开的内容。
- 未启用加密模式前，素材元数据与文件内容以明文（分块）存储。加密上传（可选）设计见团队知识库设计文档；启用后仓库仅存密文，口令由团队线下共享，丢失不可恢复。
- 当前已启用的资产形态：`model`（192）与 `material_set`（33）；材质资产/单张贴图/其他形态、几十 GB 级打包与加密模式尚未启用（本分支保持明文公开）。
- 单实体 JSON 受 GitHub Contents API ~1 MB 内联限制；匿名 60 请求/小时、认证 5000 请求/小时。
- 本仓库不存放任何 Token、口令或密钥；`catalog/`、`chunks/`、Release 块是全部远端数据。

## 工具

- 产品：AssetForge 设置 → 团队库（后台同步/进度/结果/冲突/警告）。
- CLI：`node out/main/team-library-cli.js sync --library <LibraryHome> --repo TiSenT001/assetforge-team-library --branch main --user <name>`；`status` 查看本地同步状态。
- 具体实现/设计与验证记录在团队内部知识库；本仓库只保留远端数据与使用说明。
