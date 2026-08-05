# CLI 命令速查

## 复盘命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `python run.py run [DATE]` | 运行复盘（今日全量/历史仅板块指数） | `python run.py run 2026-05-08` |
| `python run.py web` | 启动 Web 仪表板 | `python run.py web` |
| `python run.py all [DATE]` | 复盘 + 启动 Web | `python run.py all 2026-05-08` |
| `python run.py note DATE "文本"` | 保存交易笔记 | `python run.py note 2026-05-08 "..."` |
| `python run.py analyze [开始] [结束]` | 月度回顾分析 | `python run.py analyze 2026-05-01 2026-05-08` |
| `python analysis/momentum.py [DATE]` | 板块趋势与轮动分析（上榜频次、排名轨迹、轮动信号） | `python analysis/momentum.py 2026-05-08` |

## 基础数据库命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `python run.py build-db` | 构建全市场基础数据库 | `python run.py build-db` |
| `python run.py build-db --no-sectors` | 跳过板块成分股（快） | `python run.py build-db --no-sectors` |
| `python run.py build-db --no-indices` | 跳过指数成分股 | `python run.py build-db --no-indices` |
| `python run.py build-db stats` | 查看数据库统计 | `python run.py build-db stats` |
| `python run.py search <关键词>` | 搜索个股（代码或名称模糊搜索） | `python run.py search 300059` |
| `python run.py stock-sectors <代码>` | 查询个股所属板块和指数 | `python run.py stock-sectors 600519` |
| `python run.py sector-stocks <板块名>` | 查询板块的所有成分股 | `python run.py sector-stocks 半导体` |

## 历史数据回填

| 命令 | 说明 | 示例 |
|------|------|------|
| `python automation/batch_historical.py` | 东方财富涨停池回填（近30天） | `python automation/batch_historical.py` |
| `python automation/batch_historical.py summary` | 查看涨停池覆盖 | `python automation/batch_historical.py summary` |
| `python automation/deep_backfill.py` | 深度回填（腾讯个股日K） | `python automation/deep_backfill.py` |
| `python automation/deep_backfill.py summary` | 查看深度回填覆盖 | `python automation/deep_backfill.py summary` |
| `python automation/backfill_market.py` | 补全大盘涨跌家数+成交额 | `python automation/backfill_market.py` |
| `python automation/backfill_market.py summary` | 查看大盘数据覆盖 | `python automation/backfill_market.py summary` |
| `python automation/backfill_ups_downs.py` | 回填板块涨跌家数+重跑全部评分 | `python automation/backfill_ups_downs.py` |

## 数据缓存

| 文件 | 说明 |
|------|------|
| `.cache/stock_daily_all.json` | 全市场个股历史日K涨跌幅缓存（5076只×80天） |

## 配置说明（config.py）

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `BOARD_RULES` | list | 4 种板型的涨跌停阈值 + 代码前缀规则 |
| `DEFAULT_BOARD` | str | 默认板型 "main" |
| `get_board_type(code)` | 函数 | 根据股票代码前缀返回板型 |
| `get_limit_threshold(code)` | 函数 | 返回个股对应的涨跌停阈值 |
| `MOOD_THRESHOLDS` | dict | 市场情绪：上涨>=60% 为"强"，<=40% 为"弱" |
| `ECHELON_SCORES` | dict | 梯队子评分：首板+20, 二板+25, 中位板+25, 龙二Plus+30, A杀-30 |
| `SCORE_THRESHOLDS` | dict | 评分阈值：推荐>=75, 观察>=60 |
| `SCORING_WEIGHTS` | dict | 评分权重：涨跌幅40%, 涨停密度10%, 梯队20%, 净流入15%, 上涨比15% |
| `MOMENTUM_LOOKBACK` | int | 动量分析回顾天数（默认5天） |
| `MOMENTUM_TOP_N` | int | 动量分析 TopN 统计阈值（默认10） |

## 数据库查询

### 连接数据库
```bash
sqlite3 cc_review.db
```

### 常用查询

```sql
-- 查看某日大盘快照
SELECT * FROM market_snapshot WHERE trade_date = '2026-05-08';

-- 查看某日板块评分排行
SELECT sector_name, total_score, suggestion, etf_name
FROM sector_analysis
WHERE trade_date = '2026-05-08'
ORDER BY total_score DESC;

-- 查看某日涨停明细
SELECT stock_name, consecutive, board_type, is_dragon
FROM limitup_detail
WHERE trade_date = '2026-05-08'
ORDER BY consecutive DESC;

-- 查看某日板块排名
SELECT rank, sector_name, change_pct, limit_up_count, net_inflow
FROM sector_performance
WHERE trade_date = '2026-05-08'
ORDER BY rank;

-- 查询个股所属板块
SELECT sector_name FROM sector_stocks WHERE stock_code = '300059';

-- 查询个股所属指数
SELECT index_name FROM index_constituents WHERE stock_code = '600519';

-- 查看可用交易日
SELECT DISTINCT trade_date FROM market_snapshot ORDER BY trade_date DESC;

-- 查看数据库覆盖统计
SELECT 'market_snapshot' as tbl, COUNT(*) as cnt FROM market_snapshot
UNION ALL
SELECT 'sector_performance', COUNT(*) FROM sector_performance
UNION ALL
SELECT 'limitup_detail', COUNT(*) FROM limitup_detail
UNION ALL
SELECT 'sector_analysis', COUNT(*) FROM sector_analysis
UNION ALL
SELECT 'stock_list', COUNT(*) FROM stock_list
UNION ALL
SELECT 'sector_stocks', COUNT(*) FROM sector_stocks;
```

## 缓存
- **目录**: `.cache/`（自动创建，已加入 `.gitignore`）
- **用途**: 板块成分股 JSON、个股日K全量缓存
- **清理**: 手动删除 `.cache/` 目录即可强制重新抓取
