# scraper — 每日抓取管线

抓取公开来源 → 原样快照（gzip）→ 写 manifest。刻意不做任何分析/摘要/抽取，也绝不调用 LLM——把快照变成 `data/*.json` 的结构化分析由人在本地完成。

| 脚本/文件 | 用途 | 输入 → 输出 |
|---|---|---|
| `fetch_sources.py`（canonical，唯一抓取入口） | 按配置抓全部源，gzip 压缩 + sha256 内容哈希去重（内容没变不落新文件） | `sources.yaml` → `raw/<UTC日期>/*.gz` + `manifest.json`，并更新 `raw/state.json` |
| `sources.yaml` | 14 个抓取源配置：案例库 JSON / HN Algolia API / 博主个人站 / 工具定价页 | — |

运行：

```bash
pip install pyyaml                                        # 唯一第三方依赖
python3 scraper/fetch_sources.py                          # 抓全部源，写 raw/<今天 UTC>/
python3 scraper/fetch_sources.py --sources datafast,hn_mrr # 调试：只抓指定源
python3 scraper/fetch_sources.py --date 2026-11-15        # 指定快照目录日期
python3 scraper/fetch_sources.py --out-dir /tmp/x         # 调试：改输出根目录
```

CI 中由 `scrape.yml` 每日 UTC 20:30（≈ 北京时间次日 04:30）运行，并把 `raw/` 新快照提交回仓库。

已知限制：少数 JS 壳页面（lovable/bolt/v0 定价页）HTML 内嵌时间戳/nonce，每次抓取 sha256 都变，去重对它们失效，约 90 KB/天重复快照；个人站这类高价值源去重正常。不含 X/推特（反爬）、Product Hunt（需 auth）、小红书（需登录）。