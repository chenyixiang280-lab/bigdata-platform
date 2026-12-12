# 目录、结构与溯源

## 已支持的知识包

读取 `snapshot/snapshot.json` 和 `provenance/index.json`，不依赖目录绝对路径。完整归档包和精简skill知识包均可读取；不自动兼容未知格式。

`summary` 的 `coverage` 按当前快照和逐表索引统计普通字段数、分区字段数、结构状态、查询清单、血缘和 SQL 证据。全库输出另保留 `provenance` 原始摘要，其中部分历史分项只覆盖当时采过的表。按库查询时只返回该库的统计。

`summary` 和 `search` 支持 `--database dm_newretail` 精确限定库名。库名未命中会报错，不自动扩大到全库。`search --fields` 在表名、说明之外检索普通字段和分区的名称、注释。用 `matched_fields` 和 `matched_partitions` 判断命中位置，两者皆空表示仅表名或说明命中。检索默认返回 30 张表，`--limit` 可取 1–200。比较 `matches_total` 与 `returned`，结果不全时先缩小检索范围，不能把返回页当成全集。用 `table` 复核类型、详情、热度及各组件时点。分区字段数不表示实际分区数量。

`table` 的 `query_inventory_observation` 记录查询清单的来源与观察时点。`LISTED` 表示当次清单列出，`NOT_LISTED` 表示当次未列出，`null` 表示包内没有这项证据。执行 SELECT 须单独核验。`schema_observation` 记录专项结构读取结果；失败时仍按原时点解释已存结构。

`lineage`返回该表已观察的一层上下游和采集状态。需要多层时对已存在的上游表重复调用；包外节点标为引用，不能假设已取得结构或扩大平台采集。

`sources` 列出归档路径、版本和状态。先按类型选证据，再读正文。SQL 索引从 0 开始，索引顺序不能证明版本新旧。

| 命令参数 | 来源与适用范围 |
|---|---|
| `text <库.表> --kind sql --index 0` | 仅查本表 `sources`。无记录时保留采集状态与关联线索数量。 |
| `text <库.表> --kind related --index 0` | 查 `related_task_sources`。同一生产任务可能写多表，先检查 `evidence.observed_asset_table`、任务版本及 SQL 实际输出目标。`RELATED_TASK_ONLY` 仅作线索。 |
| `text <库.表> --kind task` | 查看任务原始记录，保留更名、权限和版本状态。 |
| `text <库.表> --kind description` | 读取说明或复用证据，核对时点。 |

关联索引和 SQL 正文要分开判断。例如，同一任务可能依次写入两张表，只在其中一张表的资产页归档。排除注释、字符串和仅在 FROM/JOIN 出现的引用，逐段核对写入目标和对应 SELECT。若正文明确写入所查的完整库表，可引用为该版本的写入证据，仍保留 `RELATED_TASK_ONLY`，不把它计入直接归档数量，也不推断当前生产版本。动态库名或变量无法解析时标为待核实。

## 证据强度

| 数据 | 可以支持 | 不可以直接支持 |
|---|---|---|
| 字段/分区元数据 | 字段存在、类型、注释、分区声明 | 业务记录数、唯一键、完整分区 |
| 热度 | 对应来源及时点的指标值 | 查询权限、跨窗口增长、质量 |
| 表级一层血缘 | 源表到目标表关系 | 每个字段公式、Join基数、当前版本 |
| 资产AI说明 | 理解与定位SQL的辅助线索 | 已验证业务口径 |
| 历史SQL | 该归档版本的逻辑 | 当前生产任务逻辑 |
| 开发/查看页源码 | 可见的任务定义代码 | 已发布版本、执行成功、业务完整性 |

任务详情和脚本先后读取，不是原子版本锁定。`production_version_verified=false`必须保留。资产接口的latest只代表接口标记；与结构快照版本相等也不能直接证明当前生产版本。

## 常见缺口

- `NOT_CAPTURED_IN_SCHEMA_REFRESH` 表示该次只采结构。不能判定血缘为空、源码缺失或无权限。
- `OBSERVED_EMPTY` / `ASSET_LIST_EMPTY_AT_ENDPOINT`：该次接口空返回，不能单独推断无血缘或无权限。
- `PERMISSION_DENIED`：该次任务读取明确拒绝；可申请任务源码只读权限。
- `SOURCE_HIDDEN_FOR_READABLE_OFFLINE`：READABLE但任务下线，正常查看页不展示源码；不能用直连接口绕过。
- `TASK_TYPE_NOT_VERIFIED_SQL`：例如MESSAGE、EXTRACTION_TASK、PYTHON_TASK；不把连接配置当作SQL补采。
- `TASK_NAME_CHANGED_REVIEW_REQUIRED`：同任务ID的名称改变；代码可能产出不同表，先核真实目标语句。
- `TASK_PERMISSION_UNCONFIRMED`：检查任务详情中的diagnostic；可能是任务接口not-found，不自动归类为拒绝或物理删除。

## 取值追溯方法

从目标指标的SELECT表达式反查中间别名，再沿INSERT目标、FROM/JOIN、CTE及子查询追到基础字段。逐层记录：输入字段、过滤、金额/数量单位、空值、去重、聚合粒度、连接键、分区和业务日期。金额作为分类条件与金额被直接累计是两回事。分清退货负数、基金支付额、商品销售额等字段的角色。

同一字段的CSV注释、DDL、资产说明或不同版本SQL冲突时，并列来源、时点和适用范围；不要用固定“DDL优先”消除冲突。结论须说明已验证到哪一层。
