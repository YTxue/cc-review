# 项目架构

## 目录树

```
cc复盘/
├── config.py                          # 中心配置（板型规则、评分权重、阈值）
├── run.py                             # 主入口脚本
├── requirements.txt                   # 依赖：akshare, flask, pandas, py-mini-racer, bs4, lxml, requests
├── cc_review.db                       # SQLite 数据库（11 张表）
│
├── data_acquisition/                  # 数据采集层
│   ├── market.py                      #   大盘快照采集（akshare 全市场行情）
│   ├── sector.py                      #   板块排名采集（同花顺行业板块）
│   ├── constituents.py                #   板块成分股详情（同花顺 HTTP API + JS v-code 反爬）
│   ├── limitup.py                     #   涨跌停判定与连板追踪
│   ├── fund_flow.py                   #   板块资金净流入采集（双源：同花顺实时+东财历史）
│   ├── em_sector_map.py               #   东财→同花顺行业名映射表（128→90 映射，99%覆盖率）
│   └── db_builder.py                  #   全市场基础数据库构建（个股→板块映射、指数成分股）
│
├── analysis/                          # 分析层
│   ├── structure.py                   #   涨停梯队结构分析（首板/二板/中位/高位/A 杀）
│   ├── scoring.py                     #   综合评分引擎（5 因子归一化加权）
│   ├── momentum.py                    #   板块短期动量与轮动分析（多日持续追踪）
│   └── etf_map.py                     #   板块 → ETF 映射字典
│
├── database/                          # 数据持久层
│   ├── db.py                          #   SQLite 连接管理与通用 CRUD
│   └── schema.py                      #   11 张表 DDL 定义
│
├── output/                            # 输出层
│   ├── md_report.py                   #   Markdown 复盘报告生成
│   └── templates/dashboard.html       #   Web 仪表板（暗色金融终端风格）
│
├── web/                               # Web 展示层
│   ├── app.py                         #   Flask 应用工厂
│   └── api.py                         #   7 个 REST JSON API 端点（含 /api/sentiment）
│
├── automation/                        # 自动化层
│   ├── pipeline.py                    #   8 步数据管道编排
│   ├── cli.py                         #   命令行参数解析
│   ├── monthly_analysis.py            #   月度回顾分析
│   ├── batch_historical.py            #   东方财富涨停池历史回填
│   ├── deep_backfill.py               #   腾讯日K深度历史回填
│   ├── backfill_market.py             #   大盘涨跌家数+成交额补全
│   └── backfill_ups_downs.py          #   板块涨跌家数回填（个股日K缓存反算）
│
├── reports/                           # 生成的复盘报告（Markdown）
├── .claude/skills/cc-review/          # 本技能
└── CLAUDE.md                          # 项目级 Claude 配置
```

## 双模式数据管道

根据 `trade_date` 自动选择模式：

**今日模式**（完整 8 步）：
```
run_pipeline(trade_date == today)
  │
  ├─ [1] db.setup()                             初始化数据库表
  ├─ [2] fetch_market_snapshot()    → market_snapshot     大盘指数/成交额/涨跌比（spot API 实时）
  ├─ [3] fetch_sector_ranking()     → sector_performance  板块排名 Top 10（同花顺实时）
  ├─ [4] fetch_sector_constituents()                 获取成分股详情（同花顺分页）
  ├─ [5] process_limitups()         → limitup_detail     涨跌停判定/连板计算
  ├─ [6] analyze_structure()        → sector_analysis    梯队统计/A 杀/龙头
  ├─ [7] compute_scores()           → sector_analysis    多因子评分/建议/ETF
  └─ [8] generate_md_report()       → reports/*.md       Markdown 复盘报告
```

**历史回填模式**（增强版，不再跳过个股分析）：
```
run_pipeline(trade_date < today)
  │
  ├─ [1-2] 同今日模式
  ├─ [3]   fetch_limitup_pool_em()  → limitup_pool_em    东方财富涨停池（近30天有数据）
  │        + 行业名映射 → limitup_detail
  ├─ [4]   analyze_structure()      → sector_analysis    梯队统计/A 杀/龙头
  ├─ [5]   compute_scores()         → sector_analysis    多因子评分
  └─ [6]   generate_md_report()     → reports/*.md       Markdown 报告
```

## 大盘数据补全

对于历史模式下缺失的涨跌家数和成交额：

```
backfill_market.py
  │
  ├─ [1] 上证成交额       stock_zh_index_hist_csindex（中证指数官方数据）
  ├─ [2] 沪深成交量比     腾讯指数API（sh000001 + sz399001 日成交量）
  ├─ [3] 估算全市场成交额  SH成交额 × (1 + SZ量/SH量)
  └─ [4] 涨跌家数         从 stock_daily_all.json 缓存汇总
```

数据源：中证指数官网（成交额） + 腾讯行情API（量比） + 腾讯个股日K缓存（涨跌家数）

## 深度回填模式

对于东方财富涨停池无法覆盖的远期历史数据：

```
deep_backfill.py
  │
  ├─ [1] 个股→板块缓存   从已有数据构建 stock→sector 映射
  ├─ [2] 腾讯日K获取     并行获取全市场 5000+ 只个股历史日K
  ├─ [3] 涨停检测        逐日检查涨跌幅≥阈值 → 写入 limitup_detail
  └─ [4] 梯队分析+评分   复用现有 analyze_structure + compute_scores
```

## 模块依赖关系

```
config.py  ────────────────────────────────────────────── 被所有模块依赖
     │
     ├── database/          (db.py, schema.py)           ─── 被所有数据/分析/输出/Web 模块依赖
     ├── data_acquisition/  (market, sector, constituents, limitup, db_builder)
     │       └── 依赖: akshare, requests, bs4, py_mini_racer
     ├── analysis/          (structure, scoring, etf_map)
     │       └── scoring 依赖 etf_map；其余依赖 database
     ├── output/            (md_report)                  ─── 依赖 database
     ├── web/               (app, api)                   ─── 依赖 database
     └── automation/        (pipeline, cli, monthly, batch_historical, deep_backfill)
             └── pipeline 编排所有 data_acquisition + analysis + output
```

## 数据库 Schema（11 张表）

### 复盘核心表（5 张）

| 表名 | 主键 | 关键字段 |
|------|------|---------|
| `market_snapshot` | trade_date | 三大指数值、成交额(亿)、涨跌家数、涨跌停总数 |
| `sector_performance` | trade_date + sector_name | 排名、涨跌幅、成交量、净流入、上涨/下跌/总数 |
| `limitup_detail` | trade_date + stock_code | 股票名称、连板数、板型、龙标记、涨跌幅 |
| `sector_analysis` | trade_date + sector_name | 梯队计数、最高连板、龙头、A 杀数、总分、建议、ETF |
| `daily_notes` | trade_date | 用户笔记文本 |

### 基础数据库表（6 张，2026年新增）

| 表名 | 用途 | 关键字段 |
|------|------|---------|
| `stock_list` | 全市场 A 股列表（5513 只） | stock_code, stock_name |
| `sector_list` | 同花顺行业板块列表（90 个） | sector_code, sector_name |
| `sector_stocks` | 板块↔股票多对多关系 | sector_code, stock_code（含索引） |
| `index_list` | 热门指数定义 | index_code, index_name |
| `index_constituents` | 指数成分股 | index_code, stock_code, inclusion_date |
| `limitup_pool_em` | 东方财富涨停池缓存 | trade_date, stock_code, consecutive, sector_em |

## 关键架构决策

### 1. 板型感知涨跌停
4 种板型通过股票代码前缀自动判定，定义在 `config.py` 的 `BOARD_RULES` + `DEFAULT_BOARD`。北交所(bj, 8/4/92 开头, >=28%)、创业板(chipo, 30开头, >=18%)、科创板(star, 68开头, >=18%)、主板(main, 其他, >=9.5%)。

### 2. 双数据源历史回填
两套互补方案覆盖历史数据：
- **东方财富涨停池** (`stock_zt_pool_em`)：近 30 个交易日，含完整连板/封板数据
- **腾讯日K API** (`web.ifzq.gtimg.cn`)：任意历史日期，直接 HTTP 调用，无反爬

### 3. 多因子归一化评分
涨跌幅/净流入/上涨比例在板块间 min-max 归一化到 0-100，涨停密度 min(density×200, 100) 封顶，梯队子评分累加。5 因子加权总分为最终板块评分。

### 4. 个股→板块映射
通过 `stock_individual_info_em`（东方财富行业分类）+ `em_to_ths` 映射表，将个股映射到同花顺行业板块。映射表覆盖 24 个不匹配的行业名差异。
