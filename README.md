# puty-dist — 软件分发仓库

只放**已签名的安装包**和**每个产品的更新清单**，不放源码。

## 结构

```
main 分支
  putyidea/latest.json      PutyIDEA 的更新清单（IDE 的更新器读这个地址）
                            https://raw.githubusercontent.com/Layne2016/puty-dist/main/putyidea/latest.json
Releases
  putyidea-v0.1.61          PutyIDEA 的安装包 / 更新包 / 签名
```

## 约定

- 每个产品一个目录、一个 tag 前缀 `<product>-v<version>`，互不干扰。
  GitHub 的 `releases/latest` 是全仓库唯一的，多产品共用会把别人的包当成自己的最新版，所以清单走 raw 文件、不复用 `latest`。
- 清单里的 `platforms.*.url` 指向该版本的 Release 附件，旧链接永久有效。
- 安装包用 minisign 签名，公钥在各自应用里；这里只有公钥和签名，没有私钥。
- 上传由各产品的构建流水线完成（`puty/publish-dist.ps1`）。

## 新增一个产品

1. 在 `main` 上建 `<product>/latest.json`（首次发布时由流水线自动写入）。
2. 产品的 `tauri.conf.json` 里 `plugins.updater.endpoints` 指向
   `https://raw.githubusercontent.com/Layne2016/puty-dist/main/<product>/latest.json`。
3. 用同一个脚本发布：`./publish-dist.ps1 -Version 1.0.0 -Product <product>`。