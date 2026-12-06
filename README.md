# Woloong-bundle-feed（公开只读 feed）

本仓库只承载 **公开只读** 的 Woloong stack feed 镜像，内容与私有
`Woloong-DS/Woloong-bundle` 的 `feeds/stable.json` **逐字节一致**（schema 2）。

## 端点（公开匿名 GET）

- 主：**https://woloong-ds.github.io/Woloong-bundle-feed/stable.json**（GitHub Pages，无需任何 header）
- 备 1：`https://raw.githubusercontent.com/Woloong-DS/Woloong-bundle-feed/main/stable.json`
- 备 2：`https://api.github.com/repos/Woloong-DS/Woloong-bundle-feed/contents/stable.json`
  需 header `Accept: application/vnd.github.raw`（匿名可用，返回原始字节）

内容：`schema` = 2，`stack_version` + `components.klipper|moonraker|kiauh` 的
`version / ref / pin / bundle_url / bundle_sha256`。

## 安全边界

- `bundle_url` 仍指向 **私有** `Woloong-DS/Woloong-bundle` 的 release asset；
  匿名下载返回 404，设备侧下载仍需 token。
- feed 内**不含** token、签名 URL、Authorization 或任何临时凭据。
- 本仓库公开只读；写入只由 Release Manager 在每次发布后同步。

## 更新规则

每次 `Woloong-bundle` 的 `feeds/stable.json` 更新后，RM 将**同一字节**提交到本仓库
`stable.json`（commit message 记录 `stack <stack_version>`）。
校验：公开端点返回字节的 sha256 必须等于私有 feed 的 sha256。
若 Pages/Fastly 缓存未刷新，可在查询串加 `?v=<stack_version>`。
