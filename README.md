<h1>
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/header-dark.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/header-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.gif">
    <img src="assets/header-light.gif" width="1120" height="252" alt="Junyu Guo (@desug)">
  </picture>
</h1>

**全栈开发 · 教培业务系统与 AI Agent**

我做面向培训机构的课时与教务软件。下方项目源自已上线小程序的业务场景，展示了从管理员端、学生端与业务 API，到数据库迁移、回归测试与部署验证的交付过程。

[个人网站 · gjy.jinbi.xin](https://gjy.jinbi.xin)

## 精选项目

| 项目 | 业务功能与实现 |
| --- | --- |
| [**Jinbi Lesson 课时管理系统**](https://github.com/desug/jinbi-lesson-management) | 管理员维护学员资料和课时，学生查看各科余额与流水。**同一事务更新余额和流水**，让每次加扣课都有记录可查。<br>[系统架构](https://github.com/desug/jinbi-lesson-management/blob/main/docs/ARCHITECTURE.md) · [部署说明](https://github.com/desug/jinbi-lesson-management/blob/main/docs/DEPLOYMENT.md) |
| [**Jinbi Lesson AI Agent**](https://github.com/desug/jinbi-lesson-ai-agent) | 管理员可以多轮查询课时和流水，也可以查找请假、补课规则。**课时数据只读，规则结果附来源**。<br>[规则检索流程](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/rag-workflow.md) · [离线演示](https://github.com/desug/jinbi-lesson-ai-agent/blob/main/docs/demo.md) |

公开演示使用虚构数据，可在本地运行。

## 工程细节

<details>
<summary><strong>并发加扣课时，怎样保持余额和流水一致？</strong></summary>

服务层用 MySQL 行锁锁定对应学员和科目，在一个事务里写入余额、流水和必要的缴费记录。扣课前校验余额，任一步失败就回滚整个事务。

</details>

<details>
<summary><strong>AI Agent 怎样限制工具调用并给出规则出处？</strong></summary>

服务端校验管理员身份、工具白名单和调用参数。规则检索先按审批状态、生效日期和适用范围筛选，再用 BM25 排序并返回来源。证据不足时提示人工复核。

</details>

## 技术栈

- **前端** · UniApp、Vue 2、JavaScript
- **后端与数据** · Python、FastAPI、SQLAlchemy、MySQL、Alembic
- **测试与持续集成** · pytest、GitHub Actions
