# 协同评审交接 v1.0

仅用于内部质检。主流程或独立 Writer 控制改稿、最多三轮评审和最终交付。本次只评一轮。只读核查，不调用写表脚本或把材料发给外部服务。

## 先核对本轮任务

1. 从实际委托取得任务号、分析修订、文稿标识、版本、范围、当前轮次和实际稿件。对照 writing 回执及正文原始字节的 SHA-256。核对设计版本、章节位置与事实引用。预览稿不可用线上旧稿代替。错页、错版、缺稿时停止受影响部分，向调用方列明缺口，不能用旧结果凑齐。标识不全时只回报缺口，不猜值。
2. 按需读取 handoff.json 中与本篇有关的目标、适用条件、已确认事实及原始依据，design.json 中的目标读者、大纲和验收点，writing.json 中的位置、范围及未决项。L1 可无设计，同一会话接受等价信息。上游有疑点时回查证据。未证实的权限、功能、费用和版本不能当确定事实。用户看不到的资料不能填补对客正文的缺口。
3. 按[评审流程](review-workflow.md)独立找问题，再核对上轮逐项结果。保留问题 ID，跨篇分别定位。已修复必须有当前稿可复核的证据。未验证的旧问题保持 open。事实冲突交分析方，结构问题交设计方，有唯一依据的正文问题交写作方。只报修法，不执行修改。

## 返回本轮逐篇回执

每篇输出一个 JSON 对象或同字段的内部表格。只有调用方保留轮次历史。不得把协同记录嵌入客户正文。下例为虚构的首轮评审，待审稿仅含“每个项目最多保留 5 份导出记录。”和一个 LF 换行，故意漏写了套餐条件。回执完整，仍有一项必须修复。

```json
{"schema":"1.0","task_id":"demo-export","revision":1,"stage":"review","artifact":"guide-export","version":"draft-1","result":"complete","evidence":"第 1 轮，限制段落","mode":"reviewer","rules_version":"2026-12-27.1","round":1,"sha256":"13965e9552a9043795e8b0b28367170ddbb653907333bcd8f1b8dc6ff18c0d8c","checked":["导出任务 / 限制"],"unchecked":[],"issues":[{"id":"R1","kind":"defect","state":"open","level":"P1","rule":"W-CONT-01","location":"限制 / 第一句","evidence":"现稿写每个项目保留 5 份。研发确认单 S3 的 F2、F3 仅对企业版提高上限。","impact":"其他套餐用户会高估保留份数。","fix":"说明 2.1 起企业版 5 份，其他版本仍为 3 份。","auto_fix":true}]}
```

- 前八项沿用 v1.0，schema 为字符串，revision 为正整数，stage 固定 review，artifact 与 version 指被评稿。result 为 complete、partial、blocked 或 skipped。已交齐结果可用 complete，即使仍有缺陷。部分检查用 partial。完全受阻或确实无需评审时只回八项和原因，不计一次成功检查。
- mode 为 reviewer。rules_version 用实际规则版本，round 沿用调用方指定轮次。sha256 只算正文原始字节，不拼备忘。缺少文件工具时用 null 并说明，交回实际文本给调用方逐段核对。checked、unchecked 分别列已查范围和必查但未查项目，缺证据须解释。
- issues 为数组，无问题用空数组。每条包含示例全部字段。id 在同一问题复检时不变，rule 为适用规则 ID，location 定位原文，evidence 给脱敏依据或缺口，impact 描述影响，fix 指明修法或需补的依据。
- kind 区分 defect 已确认缺陷、pending 必要待核验和 suggestion 纯建议。level 取 P0、P1、P2，待核验可用 null。P2 实际错误也必须修，纯建议不阻塞。state 取 open 或 closed。每轮仍列出历史问题，关闭时写明复检证据，不可直接删除。auto_fix 仅对尚未解决且依据唯一的确定缺陷可为 true，最终由调用方复核修订边界。
- 不另填通过标记或重复维护 open、pending 清单。调用方根据当前稿、实际覆盖和未关闭问题计算结论。无论评审结果如何，本回执不授权发布或对外写入。
