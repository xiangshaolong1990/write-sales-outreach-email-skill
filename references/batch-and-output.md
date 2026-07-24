# 批量与输出规范

## 输入字段

最少需要：公司名、公司官网或来源、目标职位/联系人、用户产品。优先使用：国家、公司类型、产品范围、近期信号、联系人 URL、邮箱状态、用户优势与证明。

字段不足时不要停止整批任务；标记 `needs_research` 或使用明确的回退角度。

## 批量流程

1. 去重公司域名和联系人。
2. 为每家公司建立证据账本。
3. 按匹配度和信号强度分级。
4. 为每个联系人选一个主角度和一个备选角度。
5. 先生成 10 行样本并检查事实、重复度、自然度和长度。
6. 修正规则后再扩展余下名单。
7. 导出用户要求的 CSV/XLSX/Markdown。

## 推荐 CSV 字段

```csv
company,website,country,contact_name,contact_title,contact_source,email,email_status,fit_score,signal,signal_source,verified_date,angle,angle_status,confidence,subject_a,subject_b,first_line,email_body,cta,risk_flags,draft_status,next_step
```

其中：

- `angle_status`：fact / inference / fallback；
- `confidence`：high / medium / low；
- `email_status`：verified / risky / invalid / unknown；
- `draft_status`：ready / review / hold；
- `risk_flags`：stale_source、missing_proof、generic_angle、unverified_email、compliance_review 等。

## 批量质量规则

- 不允许所有邮件只替换姓名和公司名。
- 同一个首句句型连续使用不得超过 3 条。
- 低置信度事实不得写进正文。
- `invalid` 邮箱不得进入发送名单；`risky/unknown` 需人工复核。
- 每条邮件都能追溯到来源或明确的回退逻辑。
- 用户未授权发送时，只生成草稿或导出文件。

## 单客户默认输出

```markdown
## 客户切入点
- 事实依据：
- 信息状态：fact / user_provided / unknown
- 推断切入：
- 角度类型：inference / fallback
- 风险：

## Subject Lines
1.
2.
3.

## Standard Email

## Short Version

## WhatsApp / LinkedIn

## 发送前需确认
-
```
