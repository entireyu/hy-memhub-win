# MemHub Windows 社区版发布说明 / MemHub Windows Community Build Release Notes

<!--
使用说明（发布前删除本注释块）：
1. 复制本文件内容作为 GitHub Release 正文，替换所有反引号包裹的占位符（如 `v1.0.8-win.N`、`YYYY-MM-DD`、`<sha256>` 等）。
2. 「简体中文」与「English」两段必须同时保留，两段数据保持一致。
3. 版本号、安装包名、大小、SHA256、适配分支提交须与以下位置一致：
   - README.md（English）与 README.zh.md（中文）的「Download / 下载」「Build Information / 构建信息」
   - SHA256SUMS.txt（可用 `certutil -hashfile MemHub-<version>-win-x64-unofficial.exe SHA256` 复核）
4. 发布标签（tag）命名为 `v<version>`；安装包与 SHA256SUMS.txt 仅作为 Release 附件上传，不要提交到 git 历史。
5. 发布前自检：
   - [ ] README.md 与 README.zh.md 中的版本 / 大小 / SHA256 / commit 一致
   - [ ] SHA256SUMS.txt 已更新为本次安装包的校验值
   - [ ] CHANGELOG.md 已新增本次条目（含 SHA256）
   - [ ] 非官方声明在两份 README 与两段发布说明中均保留
   - [ ] 截图引用路径可用（如本次更新了截图）
-->

> **非官方构建 / Unofficial build**：本发布为第三方（社区）基于 Tencent-Hunyuan/Hy-Memory 适配的 Windows 安装包，与腾讯、混元团队及官方项目无隶属、合作或背书关系，**不是官方发布**。官方版本请前往 https://github.com/Tencent-Hunyuan/Hy-Memory 。
>
> This is an unofficial Windows installer adapted by a third party (the community) from Tencent-Hunyuan/Hy-Memory. It is not affiliated with, partnered with, or endorsed by Tencent, the Hunyuan team, or the official project, and it is **not an official release**. For the official version, go to https://github.com/Tencent-Hunyuan/Hy-Memory .

---

## 简体中文

**`v1.0.8-win.N` · `YYYY-MM-DD` · 非官方构建**

| 项目 | 值 |
| --- | --- |
| 发布标签 | `v1.0.8-win.N` |
| 安装包 | `MemHub-1.0.8-win-x64-unofficial.exe` |
| 安装包大小 | `<bytes>` 字节（约 `<MB>` MB） |
| SHA256 | `<sha256>` |
| 适配分支提交 | `<commit>` |

### 本次变更

- `<变更 1>`
- `<变更 2>`

### 升级说明

- 本构建**无自动更新**，请手动下载新安装包覆盖安装；升级或卸载前请自行备份本机数据。
- 安装包**未做代码签名**，SmartScreen 可能提示「未知发布者」；请先核对 SHA256 再运行。
- 仅提供 Windows x64；已知限制与隐私说明见 [README.zh.md](README.zh.md)。

---

## English

**`v1.0.8-win.N` · `YYYY-MM-DD` · Unofficial build**

| Item | Value |
| --- | --- |
| Release tag | `v1.0.8-win.N` |
| Installer | `MemHub-1.0.8-win-x64-unofficial.exe` |
| Installer size | `<bytes>` bytes (approx. `<MB>` MB) |
| SHA256 | `<sha256>` |
| Adaptation branch commit | `<commit>` |

### What's Changed

- `<Change 1>`
- `<Change 2>`

### Upgrade Notes

- This build has **no auto-update**; download the new installer manually and install it over the existing version. Back up your local data before upgrading or uninstalling.
- The installer is **not Authenticode code-signed**, so SmartScreen may warn about an unknown publisher; verify the SHA256 before running it.
- Windows x64 only; see [README.md](README.md) for known limitations and privacy notes.
