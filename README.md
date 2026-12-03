### DJEVA

- 数据来源：[https://danjuanfunds.com/djmodule/value-center](https://danjuanfunds.com/djmodule/value-center)

`jdeva`是一个整体指数估值的备份工具，可以查看过去某些时刻整体指数的估值数据，目前更新策略是每周一至周五北京时间 `18:00-23:00` 每小时尝试一次（次日 `12:00` 另有一次补救），从蛋卷基金获取当日估值，以做备份。

### 目录

- `source`: 原始数据，未加处理
- `json`: 从原始数据中提取的估值`list`
- `csv`: 从原始数据中提取的估值`list`，但是作为csv保存
- `latest.json`: 最新一天的数据，结构 `{"date": "YYYY-MM-DD", "items": [...]}`