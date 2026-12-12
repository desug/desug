<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/lake-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/lake-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/lake-dark.gif">
  <img src="assets/lake-light.gif" width="100%" alt="Junyu Guo (@desug) · 全栈开发 · 教培业务系统与 AI Agent">
</picture>

我为培训机构开发小程序，让学生能查每一笔课时变动，也让教务人员能用自然语言查余额、找规则。我的工作涵盖管理员端和学生端开发、业务 API、数据库迁移、回归测试与部署验证。

[个人网站 ↗](https://gjy.jinbi.xin)　·　[精选项目](#精选项目)　·　[工程细节](#工程细节)　·　[技术栈](#技术栈)

## 精选项目

<img align="right" src="assets/books.png" width="84" alt="">

### [Jinbi Lesson 课时管理系统](https://github.com/desug/jinbi-lesson-management)

管理员加扣课时，学生查看分科余额。用 **MySQL 行锁和事务**保证余额与流水同步更新。

`Vue 2` `UniApp` `FastAPI` `MySQL`

[查看源码](https://github.com/desug/jinbi-lesson-management)　·　[系统架构](https://github.com/desug/jinbi-lesson-management/blob/main/docs/ARCHITECTURE.md)　·　[部署说明](https://github.com/desug/jinbi-lesson-management/blob/main/docs/DEPLOYMENT.md)

---

<img align="right" src="assets/agent.png" width="84" alt="">

### [Jinbi Lesson AI Agent](https://github.com/desug/jinbi-lesson-ai-agent)

支持多轮查询课时、流水和请假补课规则。**课时数据只读，规则回答附来源**，证据不足时提示人工复核。

`Python` `RAG` `BM25` `Tool Calling`

[查看源码](https://github.com/desug/jinbi-lesson-ai-agent)　·　[规则检索流程](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/rag-workflow.md)　·　[离线演示](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/demo.md)

> 两个项目都取材于已上线的小程序。公开演示使用虚构数据，可在本地运行。

## 工程细节

<details>
<summary><strong>两名管理员同时扣课，如何避免余额和流水对不上？</strong></summary>

服务层先用 MySQL 行锁锁定该学员对应科目的记录，再校验余额。余额变更、课时流水和必要的缴费记录在同一事务内写入。任何一步失败，整个事务都会回滚。 [查看系统架构 ↗](https://github.com/desug/jinbi-lesson-management/blob/main/docs/ARCHITECTURE.md)

</details>

<details>
<summary><strong>如何让 Agent 能查课时，却不能改课时？</strong></summary>

课时查询只提供只读工具。每次调用前，服务端都会校验管理员身份、工具白名单和调用参数。即使模型提出了修改课时的请求，也没有可用的写入工具。 [查看离线演示 ↗](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/demo.md)

</details>

<details>
<summary><strong>请假和补课规则更新后，怎样让回答有据可查？</strong></summary>

检索时先按审批状态、生效日期和适用范围筛选规则，再用 BM25 对候选条文排序。回答会附上规则来源，找不到足够证据时则提示管理员人工复核。 [查看检索流程 ↗](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/rag-workflow.md)

</details>

## 技术栈

| 方向 | 技术 |
| --- | --- |
| 前端与小程序 | UniApp、Vue 2、JavaScript |
| 后端与数据 | Python、FastAPI、SQLAlchemy、MySQL、Alembic |
| AI 与检索 | Tool Calling、RAG、BM25 |
| 测试与持续集成 | pytest、GitHub Actions |
