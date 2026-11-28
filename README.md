# hl for TerraMaster TOS

在终端运行 hl，按字段和级别筛选 JSON 或 logfmt 日志。上游开发者为 Pavel Ivanov，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。在 Release 中下载设备架构对应的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-hl/releases)

```sh
hl -l e ./service.jsonl
```

## 来源

Deb 使用已校验的上游 Linux 可执行文件，随包分发上游许可证。 [官方 Release](https://github.com/pamburus/hl/releases/tag/v0.36.5) · [对应版本源码](https://github.com/pamburus/hl/tree/v0.36.5)
