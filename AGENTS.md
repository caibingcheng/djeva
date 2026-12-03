# DJEVA — Agent Context

## 项目介绍
DJEVA 是蛋卷基金（Danjuan）指数估值数据的自动备份工具。

- **数据来源**: https://danjuanfunds.com/djmodule/value-center
- **更新频率**: 每周一至周五，北京时间 18:00–23:00 每小时尝试一次（次日 12:00 另有补救档）
- **数据内容**: 多个指数的估值指标（PE、PB、ROE、股息率、预测 PEG 等）

## 数据来源
- API 地址: `https://danjuanfunds.com/djapi/index_eva/dj`（旧域名 `danjuanapp.com` 的同名路径会 301 跳转到这里，不再使用）
- 数据生成时间: 工作日北京时间 18:00 左右
- 不可回溯: 接口只返回「最新交易日」快照，`?date=` / `?day=` 参数被忽略，`detail/{code}` 也只返回当日数据。**过期未抓即永久丢失**
- 用户代理: `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/101.0.4951.64 Safari/537.36 Edg/101.0.1210.53`

## 项目结构

```
djeva/
├── main.py              # 数据抓取脚本（入口）
├── requirements.txt     # Python 依赖（pandas, requests）
├── index.html           # 前端数据浏览页面
├── latest.json          # 最新一天的数据 {date, items}（由 main.py 生成）
├── djeva.js             # 自动生成的日期索引（由 main.py 生成）
├── lib/                 # GridManager 前端表格库
│   ├── gridmanager.css
│   └── gridmanager.js
├── source/              # 原始 API 响应数据（JSON）
├── json/                # 提取的 items 列表（JSON）
└── csv/                 # 提取的 items 列表（CSV）
```

## 关键文件说明

- **`main.py`**: 主抓取脚本，执行后：
  1. 从蛋卷 API 获取当日估值数据
  2. 在 `source/` 保存原始响应（`YYYY-MM-DD.json`）
  3. 在 `json/` 保存提取的 items 列表（`YYYY-MM-DD.json`）
  4. 在 `csv/` 保存提取的 items 列表（`YYYY-MM-DD.csv`）
  5. 更新 `djeva.js` 日期索引文件

- **`index.html`**: 前端页面，功能：
  - 年/月/日选择器浏览历史数据
  - GridManager 表格展示估值数据
  - 支持按 PE/PB/ROE 等列排序
  - 指数代码链接到蛋卷详情页

- **`djeva.js`**: 自动生成的 JS 文件，包含所有可用日期的索引，用于前端选择器

- **`latest.json`**: 最新一天数据的快照，结构 `{"date": "YYYY-MM-DD", "items": [...]}`，每次运行都会重写（即使当日数据已存在、其它写入被跳过）。静态托管下访问路径为 `/latest.json`

## 运行方式

```bash
# 安装依赖
pip install -r requirements.txt

# 手动执行数据抓取
python main.py
```

## CI/CD

- 文件: `.github/workflows/fetch.yml`
- 触发: cron `0 4,10-15 * * 1-5`（UTC）= 北京时间每周一至周五 12:00 与 18:00–23:00
  - 主窗口 `10-15`（北京 18:00–23:00，每小时一次）：蛋卷约 18:00 生成当日数据，多档重试可自愈单次失败
  - 补救档 `4`（北京 12:00）：接口返回「最新交易日」快照，此时抓到的仍是前一交易日数据，可补上当晚失败的缺口
- 行为:
  1. 安装依赖
  2. 运行 `python main.py`
  3. 如有新数据，自动 commit 并 push
- 失败策略: 无告警任务，失败只体现在 Actions 红叉；靠多档 cron 自愈
- 幂等: 内容无变化时 `_is_existing_same` 直接返回，不产生空 commit

## 开发注意事项

1. **不要手动修改 `djeva.js`**: 该文件由 `main.py` 自动生成
2. **数据文件命名**: 所有数据文件使用 `YYYY-MM-DD` 格式，日期取自 `items[0].created_at` 的 `Asia/Shanghai` 日期（不用 runner 本地时区）
3. **前端无构建工具**: 纯 HTML/CSS/JS，无需 npm/webpack
4. **依赖简单**: 仅需 pandas + requests（`zoneinfo` 是标准库）
5. **数据完整性**: source/ 目录保存了完整的 API 响应，json/ 和 csv/ 仅保存 items 列表
6. **字段容错**: `_required_keys` 只放代码硬依赖的 `created_at`；`index_code` / `name` 由格式校验覆盖，`pe` / `pb` 等其余字段缺失一律不拦。`_dump_csv` 用 `reindex` 补空列。上游增删字段不会导致失败，新增字段时也无需改校验
7. **已知上游脏数据**: `2024-01-24.json` 中 GDAXI 那条被上游写坏（`index_code` = `0.109577719`、`name` = `0`），已决定不修正，不要误判为本地 bug 去修

## 技术栈

- **后端**: Python 3, pandas, requests
- **前端**: 原生 HTML/CSS/JavaScript, GridManager.js
- **部署**: GitHub Pages（静态页面）
