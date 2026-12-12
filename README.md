<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/desug-dark-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/desug-light-still.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/desug-dark.png">
  <img src="assets/desug-light.png" width="100%" alt="Junyu Guo (@desug)">
</picture>

我做全栈开发，主要用 Python 和 Vue。  
给培训机构写过一套课时管理小程序，也做了个帮老师查课时、找补课规定的 AI 助手。

[个人网站 ↗](https://gjy.jinbi.xin) · [全部仓库 ↗](https://github.com/desug?tab=repositories) · [开发笔记](#开发笔记) · [技术栈](#技术栈)

## 项目

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ledger-dark.png">
  <img align="right" width="60" src="assets/ledger-light.png" alt="">
</picture>

### [Jinbi Lesson 课时管理系统](https://github.com/desug/jinbi-lesson-management)

老师记录课时，学生可以查到各科余额和每一笔明细。  
加课、扣课时，系统在同一个事务里更新余额、写入流水。

<sub>UniApp / Vue 2 / FastAPI / MySQL</sub>

[源码 ↗](https://github.com/desug/jinbi-lesson-management) · [系统架构](https://github.com/desug/jinbi-lesson-management/blob/main/docs/ARCHITECTURE.md) · [部署说明](https://github.com/desug/jinbi-lesson-management/blob/main/docs/DEPLOYMENT.md)

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/talk-dark.png">
  <img align="right" width="60" src="assets/talk-light.png" alt="">
</picture>

### [Jinbi Lesson AI Agent](https://github.com/desug/jinbi-lesson-ai-agent)

问完「数学还剩几节课」，可以接着问「上次什么时候扣的」。  
助手只能查课时，不能扣课。查补课规定时会附上出处。

<sub>Python / Tool Calling / RAG / BM25</sub>

[源码 ↗](https://github.com/desug/jinbi-lesson-ai-agent) · [检索流程](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/rag-workflow.md) · [离线演示](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/demo.md)

> 这两个项目源自已上线的小程序。公开演示用的是虚构数据，可以在本地运行。

## 开发笔记

<details>
<summary><strong>只剩一节课，两位老师同时点了扣课</strong></summary>

假设小林的数学课还剩 1 节。两位老师同时操作，如果都读到余额是 1，就可能各记一笔扣课流水。

我用 MySQL 行锁锁住小林的数学课余额记录，再校验余额。第一笔提交后，第二笔读到的余额已经是 0，扣课就会被拒绝。余额、流水和相关缴费记录都在同一个事务里写入，任何一步失败就一起回滚。

[系统架构 ↗](https://github.com/desug/jinbi-lesson-management/blob/main/docs/ARCHITECTURE.md)

</details>

<details>
<summary><strong>「查一下余额，顺便帮我扣一节」</strong></summary>

查余额可以，扣课得回到管理端操作。

我只给助手接了只读工具。服务端每次都会检查管理员身份、工具白名单和调用参数。即使模型把后半句也当成了指令，它也找不到能扣课的工具。

[离线演示 ↗](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/demo.md)

</details>

<details>
<summary><strong>补课规定改了，旧版还会被搜到吗？</strong></summary>

新旧两份规定里可能都有「请假」和「补课」，光看关键词很难分清哪一份还有效。

我先检查审批状态、生效日期和适用范围，再用 BM25 给符合条件的条文排序。回答会标明规则出处，依据不足时，助手会提醒老师人工复核。

[检索流程 ↗](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/rag-workflow.md)

</details>

## 技术栈

除了管理员端、学生端和业务 API，我还做了数据库迁移、回归测试和部署验证。

- **小程序**　UniApp、Vue 2、JavaScript
- **API 与数据库**　Python、FastAPI、SQLAlchemy、MySQL、Alembic
- **测试与持续集成**　pytest、GitHub Actions
- **AI 与检索**　Tool Calling、RAG、BM25
