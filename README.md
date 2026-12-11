# inote-ms

INOTE / AstroDX 主站的 **Bahasa Melayu** 站点发布仓库。语言代码为 `ms`，页面的 HTML 语言标签为 `ms`。

## 仓库用途

- 站点源码、翻译、曲库处理和页面逻辑统一维护在 [AdingApkgg/adx-dl](https://github.com/AdingApkgg/adx-dl)，此仓库不是另一个源码分叉。
- 单语静态站点通过 GitHub Actions artifact 发布到本仓库的 GitHub Pages。Git 历史只保留说明和发布配置，不提交生成的静态文件。
- 问题反馈或翻译改进请到 [主仓库 Issues](https://github.com/AdingApkgg/adx-dl/issues)。

本站入口：[adxdls-ms.saop.cc](https://adxdls-ms.saop.cc/)。

## 发布

- 域名决定页面语言。本站直接使用 `/`、`/guide` 和 `/charts/...`，不加语言路径前缀。
- 源仓从同一份目录快照生成九个独立产物。本仓的 **Verify or deploy inote Pages** 只读取本站产物，默认只验包；目标域名和 Pages 就绪后才显式部署。
- 仅使用上述自定义域名访问；`github.io` 的仓库子路径不作为本站地址。配置与回滚见[发布手册](https://github.com/AdingApkgg/adx-dl/blob/main/scripts/ci/inote-pages/README.md)。
