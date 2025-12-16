| **维度**    | **Star Schema**                   | **Snowflake Schema**                            |
| --------- | --------------------------------- | ----------------------------------------------- |
| **建模方式**  | Top-down model                    | Bottom-up model                                 |
| **查询性能**  | Less time for query execution（更快） | More time for query execution（更慢）               |
| **存储空间**  | Occupies more space               | Uses less space                                 |
| **规范化程度** | Denormalized（反规范化）                | Both normalization and denormalization（混合，偏规范化） |
| **查询复杂度** | Low query complexity              | Higher query complexity                         |
| **外键数量**  | Fewer foreign keys                | More foreign keys                               |
| **数据冗余**  | High data redundancy              | Low data redundancy                             |
| **设计复杂度** | Simple design                     | Complex design                                  |
| **易理解性**  | Easy to understand                | Hard to understand                              |

| 差异点   | 星型模型（Star Schema） | 雪花模型（Snowflake Schema） |
| ----- | ----------------- | ---------------------- |
| 维度表结构 | 扁平（不再拆分）          | 规范化（多级子维度）             |
| 查询性能  | ⭐ 更快              | 较慢                     |
| 模型可读性 | ⭐ 简单              | 更复杂                    |
| 存储占用  | 高一点               | 低一点                    |
| 适用场景  | BI/分析为主           | 极端重视存储成本/规范化的系统        |

![Microsoft Star Schema](Fabric_Star_Schema.png)
![Power BI Star Schema](PowerBI_Star_Schema.png)