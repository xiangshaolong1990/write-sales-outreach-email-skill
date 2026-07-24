# Write Sales Outreach Email

一个面向 B2B 销售开发信、外贸开发信和 cold email 的 Codex skill。

它不会直接套用通用模板。只要客户可以识别，skill 会先确认官网、研究产品与业务、建立需求地图，再生成有事实依据的个性化邮件。

## 核心能力

- 确认客户官网并区分事实、推断与未知信息
- 从产品、系列、渠道和公开业务信号中提取专属切入点
- 优先使用客户内部熟悉的产品名或系列名作为主题锚点
- 用朴素观察开场，避免顾问腔、空泛称赞和 AI 套话
- 把卖方能力压缩为与客户需求直接相关的交付链
- 用明确的微交付物设计低阻力 CTA
- 生成标准邮件、精简版以及 WhatsApp / LinkedIn 版本
- 按事实安全、相关性、自然度和发送风险进行质量检查

## 安装

下载并解压仓库后，将整个文件夹复制到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
ditto write-sales-outreach-email ~/.codex/skills/write-sales-outreach-email
```

重新打开一个 Codex 任务后，即可通过 `$write-sales-outreach-email` 使用。

## 使用示例

```text
使用 $write-sales-outreach-email，研究 https://example.com，
然后为采购负责人写一封英文开发信。
发件人是 Abby，公司是 CRAMILO，国家是 China。
```

## 工作原则

- 客户可识别时，必须先研究再写信
- 不虚构联系人、采购计划、认证、案例、产能或结果数据
- 没有足够证据时明确使用 fallback，而不是伪装成深度个性化
- 首封默认不附大文件，先获得同意，再发送承诺的微交付物
- 未经授权不发送邮件、不上传联系人、不操作 CRM

## 文件结构

```text
SKILL.md
agents/openai.yaml
assets/
references/
```

核心执行规则位于 `SKILL.md`，详细研究、写作和质检规范位于 `references/`。
