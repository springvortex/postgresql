# PostgreSQL 零基础实战指南

这是部署在 `uhaiin.com/postgresql/` 的 PostgreSQL 阅读站。内容从 SQL、数据类型和约束开始，覆盖执行计划、索引族、统计信息、MVCC、WAL、VACUUM、锁、复制高可用、扩展生态、JSONB/GIS 实战和性能调优。

## 站点信息

| 项 | 值 |
|---|---|
| 线上地址 | `https://uhaiin.com/postgresql/` |
| `baseurl` | `/postgresql` |
| 文章数 | 34 篇 |
| 发布日期 | 2026-01-01 至 2026-02-03 |
| License | Apache-2.0 |

## 内容路径

- `_posts/`：33 章正文和 1 篇速查手册，每章一篇博客。
- `_config.yml`：站点标题、路径、导航、访问计数和推荐阅读配置。
- `static/`：站点样式、脚本、图片和生成的静态资源。
- `.github/workflows/`：GitHub Pages 的 Jekyll 构建、热门文章生成、压缩和检查流程。

内容覆盖高级 SQL、B-Tree、HASH、GIN、GiST、BRIN、SP-GiST、分区表、事务隔离、统计信息、查询优化、Buffer Manager、后台进程、物理与逻辑复制、高可用架构、备份恢复、安全治理、监控故障排查和与 MySQL 对比。

## 本地预览

```bash
bundle install
npm ci
./blog.sh run
```

默认访问 `http://localhost:8080/postgresql/`。`blog.sh` 是 Bash 脚本，Windows 下建议在 Git Bash 或 WSL 中执行。

## 维护约定

- 新增或修订章节时只改 `_posts/`，保持文件名日期和章节顺序一致。
- 不要改 `_config.yml` 中的 `baseurl: '/postgresql'`；RSS、canonical、sitemap 和静态资源地址都依赖它。
- 推送 `main` 后，GitHub Actions 会自动构建并发布站点。
