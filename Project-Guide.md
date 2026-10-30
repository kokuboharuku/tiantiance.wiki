# 项目与贡献指南

本项目是天天测的静态阅读网站，使用VuePress、GitHub Actions和GitHub Pages。源码及公开内容在[仓库](https://github.com/kokuboharuku/tiantiance)维护。

## 本地开发

```sh
npm ci
npm run docs:dev
```

## 发布检查

```sh
npm run docs:build
npm run verify
```

PR只验证，main通过构建与独立恢复点校验后发布Pages，部署成功后通知IndexNow。IndexNow接受通知不等于搜索引擎已收录。

## 贡献与使用

保留文章编号、日期、稳定链接与评分。测评必须有真实测试来源，不自动生成测试结论。请先阅读[参与维护](https://github.com/kokuboharuku/tiantiance/blob/main/CONTRIBUTING.md)和[内容使用说明](https://github.com/kokuboharuku/tiantiance/blob/main/CONTENT-LICENSE.md)。

[内容纠错](https://github.com/kokuboharuku/tiantiance/issues/new?template=correction.yml) · [公开讨论](https://github.com/kokuboharuku/tiantiance/discussions) · [首页](Home)
