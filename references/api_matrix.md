# API 可用性矩阵（2026-05 实测）

Windows Git Bash 环境下各 API 服务器连通性测试结果。

## 服务器状态

| 服务器 | 状态 | 用途 | 说明 |
|--------|------|------|------|
| `push2.eastmoney.com` | ❌ 拦截 | 板块成分股查询、资金流排名、个股行业归属 | 仅此服务器被网络拦截 |
| `push2ex.eastmoney.com` | ✅ 可用 | 涨停池 | 不同服务器，不受影响 |
| `datacenter.eastmoney.com` | ✅ 可用 | **行业资金流历史数据** | `RPT_INDUSTRY_FUNDFLOW` 报表 |
| `nufm.dfcfw.com` | ✅ 可用 | 东财数据接口 | 备选 |
| `data.10jqka.com.cn` | ✅ 可用 | 同花顺实时行业资金流 | `stock_fund_flow_industry()` |
| `q.10jqka.com.cn` | ✅ 可用 | THS 板块成分股/行情 | 需 py_mini_racer v-code |
| `web.ifzq.gtimg.cn` | ✅ 可用 | 腾讯个股日K/指数成交量 | `tx_api.py` |
| `vip.stock.finance.sina.com.cn` | ❌ 废弃 | 新浪行业接口 | 返回 Invalid view go |

## 关键数据通路

### 板块资金净流入（历史）← 东财数据中心
```
data_acquisition/fund_flow.py:_fetch_via_eastmoney()
  → GET https://datacenter.eastmoney.com/api/data/v1/get
      ?reportName=RPT_INDUSTRY_FUNDFLOW
      &columns=BOARD_NAME,NET_INFLOW
      &filter=(TRADE_DATE=%272026-05-08%27)    # 单引号转 %27
      &pageSize=200
  → 返回 BOARD_CODE, BOARD_NAME, TRADE_DATE, NET_INFLOW(元), CHANGE_RATE 等
  → 经 em_sector_map.py 映射为 THS 板块名，同名聚合后写入 sector_performance.net_inflow
```
**注意：** NET_INFLOW 单位是元，需除以 1e8 转亿。单次调用返回全部板块，约 200ms。

### 板块资金净流入（今日）← 同花顺实时
```
data_acquisition/fund_flow.py:_fetch_via_ths()
  → ak.stock_fund_flow_industry(symbol="即时")
  → 返回 90 行：行业、行业指数、行业-涨跌幅、净额(亿)、领涨股等
```
**注意：** 依赖 py_mini_racer（同花顺 v-code），仅当日可用。

### 板块成分股 ← 同花顺页面
```
data_acquisition/db_builder.py:_scrape_sector_stocks(sector_code, sector_name)
  → GET http://q.10jqka.com.cn/thshy/detail/code/{code}/page/{page}/ajax/1/
  → 解析 HTML table，返回 [(stock_code, stock_name), ...]
```
需 py_mini_racer 生成 v-code。单线程 0.3s/page 防反爬。约 73s 跑完 90 个板块。

## 数据库结构

### 复盘核心表（5张）

| 表名 | 当前数据量 | 说明 |
|------|-----------|------|
| `market_snapshot` | 80 行 | 大盘快照（指数+成交额+涨跌家数） |
| `sector_performance` | 7200 行 | 板块排名（含 6296 条有净流入数据，87%） |
| `limitup_detail` | 80 天 | 涨停明细 |
| `sector_analysis` | 80 天 | 评分+梯队+ETF 推荐 |
| `daily_notes` | - | 用户笔记 |

### 基础数据表（6张）

| 表名 | 当前数据量 | 说明 |
|------|-----------|------|
| `stock_list` | 5513 行 | 全市场 A 股 |
| `sector_list` | 90 行 | 同花顺行业板块 |
| `sector_stocks` | **3882 行** | 板块↔成分股映射（2026-05-10 修复，此前仅 1 行） |
| `index_list` | 10 行 | 热门指数 |
| `index_constituents` | ~3000 行 | 指数成分股 |
| `limitup_pool_em` | ~2000 行 | 涨停池缓存 |

### sector_stocks 修复说明

```
问题：_scrape_sector_stocks() 一直 return []，因为 py_mini_racer V8 崩溃
修复：2026-05-10 确认 py_mini_racer 在当前 conda 环境已可用
  → 重写 _scrape_sector_stocks()
  → 模块级单例引擎 _get_ths_engine() + threading.Lock 防多线程崩溃
  → max_workers=2, 0.3s/page, 73s 跑完 90 板块 3882 条记录
```

### 资金流向数据回填说明

```
问题：net_inflow 全部为 0（7200/7200 条）
根因：历史回填模式硬编码 net_inflow=0，今日模式 akshare 返回字段为空
修复：2026-05-10 增加东财 datacenter API 通路
  → 单次调用获取全部板块历史资金流
  → 经 em_sector_map.py 映射（128 东财→90 同花顺）
  → 批量回填 79 个交易日，1.5s/日间隔，约 2 分钟
  → 覆盖率 87%（早日期东财仅 59 板块，后期 90 板块）
```

## EM→THS 行业名映射

映射定义在 `data_acquisition/em_sector_map.py` 的 `EM_SECTOR_TO_THS` 字典中。

### 映射规模
- 东财行业板块：128 个
- 同花顺行业板块：90 个
- 映射定义条数：89 条（含直译、去Ⅱ后缀、异名映射）
- 映射覆盖率：127/128（99%）
- 未映射的东财板块：专业服务（THS 无此分类）

### 映射类型分布
| 类型 | 数量 | 示例 |
|------|------|------|
| 直译/异名 | 57 | 半导体→半导体 |
| 去Ⅱ后缀 | 18 | 白酒Ⅱ→白酒 |
| 多对一聚合 | 52 | 航天+航空+地面+航海→军工装备 |

### 多对一聚合明细（17组，全部经网页搜索验证）

| THS 板块 | 聚合的东财板块 | 验证方式 |
|----------|---------------|---------|
| 军工装备 | 航天装备Ⅱ+航空装备Ⅱ+地面兵装Ⅱ+航海装备Ⅱ | 网页搜索 ✅ |
| 建筑材料 | 水泥+装修建材+玻璃玻纤 | 网页搜索 ✅（THS 建筑材料=水泥40%+装修35%+玻璃10%） |
| 建筑装饰 | 装修装饰Ⅱ+工程咨询服务Ⅱ+房屋建设Ⅱ+基础建设+专业工程 | 网页搜索 ✅（工程咨询公司归入 THS 建筑装饰） |
| 养殖业 | 动物保健Ⅱ+农业综合Ⅱ | 网页搜索 ✅（生物股份、中牧股份在 THS 养殖业中） |
| 文化传媒 | 出版+电视广播Ⅱ+广告营销+数字媒体 | 网页搜索 ✅（出版公司归入 THS 文化传媒） |
| 服装家纺 | 饰品+文娱用品 | 网页搜索 ✅（THS 服装家纺包含钟表珠宝子类） |
| 美容护理 | 个护用品+化妆品+医疗美容 | 网页搜索 ✅（THS 美容护理正是这三个子类） |
| 煤炭开采加工 | 焦炭Ⅱ+煤炭开采 | 网页搜索 ✅（焦化公司在 THS 归入煤炭开采加工） |
| 食品加工制造 | 调味发酵品Ⅱ+食品加工+休闲食品 | 网页搜索 ✅ |
| 饮料制造 | 非白酒+饮料乳品 | 网页搜索 ✅ |
| 零售 | 一般零售+专业连锁Ⅱ | 网页搜索 ✅ |
| 房地产 | 房地产开发+房地产服务 | 语义清晰 ✅ |
| 汽车整车 | 乘用车+摩托车及其他+商用车 | 语义清晰 ✅ |
| 油气开采及服务 | 油服工程+油气开采Ⅱ | 语义清晰 ✅ |
| 种植业与林业 | 林业Ⅱ+渔业+种植业 | 语义清晰 ✅ |
| 钢铁 | 普钢+特钢Ⅱ+冶钢原料 | 语义清晰 ✅ |
| 旅游及酒店 | 旅游零售Ⅱ+酒店餐饮+旅游及景区 | 语义清晰 ✅ |

### 映射函数用法
```python
from data_acquisition.em_sector_map import em_to_ths

ths_name = em_to_ths("航天装备Ⅱ")    # → "军工装备"
ths_name = em_to_ths("半导体")         # → "半导体"（直译）
ths_name = em_to_ths("白酒Ⅱ")         # → "白酒"（去后缀）
```

## py_mini_racer 多线程限制

**V8 引擎单进程只允许一个实例。** 多线程创建 `MiniRacer` 会崩溃：
```
FATAL:partition_address_space.cc(243)
Check failed: !IsConfigurablePoolInitialized()
```

**解决方案** — 模块级单例 + 线程锁：
```python
import threading
_THS_ENGINE_LOCK = threading.Lock()
_THS_ENGINE = None

def _get_ths_engine():
    global _THS_ENGINE
    if _THS_ENGINE is None:
        import py_mini_racer
        _THS_ENGINE = py_mini_racer.MiniRacer()
        _THS_ENGINE.eval(ths_js_content)
    return _THS_ENGINE

# 使用时：
with _THS_ENGINE_LOCK:
    engine = _get_ths_engine()
    v_code = engine.call("v")
```
