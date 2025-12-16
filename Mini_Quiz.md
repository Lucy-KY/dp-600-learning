1. Dataflow Gen2 输出的默认格式是什么？ 
> Delta Tables

2. Dataflow Gen2 为什么比 Gen1 更适合企业级数据工程？ 
> 因为它具备 Delta 输出、Fabric 分布式计算、更高性能、更好治理和跨引擎共享能力。
> 
| 能力     | Gen1              | Gen2                     |
| ------ | ----------------- | ------------------------ |
| 输出格式   | 主要是 Power BI 内部模型 | ✔ Delta Lake（开放格式）       |
| 计算性能   | 受限于 PBIX 容量       | ✔ Fabric 分布式计算           |
| 数据可共享性 | 局限于 Power BI      | ✔ Spark / SQL / BI 全平台共享 |
| 数据工程能力 | 弱                 | ✔ 企业级 ETL 可用             |

3. 在什么情况下你会选择 Dataflow Gen2 而不是 Spark？ 
> 需要无代码、轻量、可视化的 ETL 或维度建模时
>
4. Entities 在 Dataflow Gen2 中意味着什么？ 
> Entities 表示 Dataflow Gen2 输出的多个表，每个实体代表一条独立的数据转换链
> 
5. Power Query（M 引擎）在 Dataflow Gen2 中的核心作用是什么？
> M 引擎负责表达与执行数据转换逻辑
> 说明：
> * 用户的所有点击操作 → 自动生成 M 语言脚本
> * M 脚本描述完整的转换过程（如 SQL 逻辑）
> * Dataflow Gen2 会在 Fabric Compute 上运行这些 M 转换
> * Power Query 提供了丰富的连接器与转换能力

6. Fabric 中数据访问控制分几层？

7. Workspace 权限、SQL 权限、RLS/OLS 之间如何配合？

8. 哪些安全机制是 “能不能访问”，哪些是 “能看到多少”？

9. 在什么场景下该用 RLS / OLS / Sensitivity Labels？

10. Fabric 为什么要把 平台治理 与 数据安全 分开

11. Your organization uses Microsoft Fabric for data analytics solutions, including sensitive financial information that must be protected to comply with regulatory standards.
You need to restrict user access based on their role and protect certain sensitive data within the data warehouse. 
Each correct answer presents part of the solution. Which three actions should you take?
* Apply sensitivity labels.
* Endorse the data warehouse.
>  Endorsing the warehouse will indicate that it's trustworthy, but doesn't protect the data. 
* Implement row-level security.
* Grant Viewer role to authorized users.
> Granting authorized users the Viewer role might seem like a safe option but does not ensure that only authorized users can access sensitive data.
* Use dynamic data masking.

12. You are developing a complex semantic model that contains more than 20 date columns.
You need to conform the date format for all the columns as quickly as possible.
What should you use?
* ALM Toolkit
* DAX Studio
* Tabular Editor
* VertiPaq Analyzer
> Tabular Editor supports semantic model modifications and saving back these changes to the semantic model, whereas DAX Studio and VertiPaq Analyzer support only read-only operations. ALM Toolkit is used for schema comparison for semantic models.