# API 分析报告

## 1. 项目概述

这是一个基于Django 5.0.2和Django Rest Framework 3.14.0构建的笔记应用后端API。主要功能包括用户认证、笔记的增删改查以及版本历史管理。

## 2. 技术栈

- Python: 3.10
- Django: 5.0.2
- Django Rest Framework: 3.14.0
- 数据库: SQLite3

## 3. 请求链路

```
用户请求 → Django路由 → API视图函数 → Service层 → 数据库模型 → 序列化器 → JSON响应
```

### 3.1 认证流程
1. 用户通过`/login`或`/signup`端点进行认证
2. 认证成功后，Django的session机制保持用户登录状态
3. API端点使用`@login_required`装饰器进行访问控制

## 4. 核心模型

### 4.1 Note模型
- 字段：
  - `title`: CharField(200) - 笔记标题
  - `content`: TextField - 笔记内容
  - `version`: IntegerField(default=0) - 版本号
  - `priority`: CharField(1) - 优先级(H=高, M=中, L=低)
- 说明：存储笔记的核心数据，没有关联到用户

### 4.2 VersionHistory模型
- 字段：
  - `note_id`: IntegerField - 关联笔记ID
  - `version`: IntegerField(default=0) - 版本号
  - `notes`: JSONField(default=list) - 存储历史版本数据
- 说明：存储笔记的版本历史记录

### 4.3 UserNoteModel模型
- 字段：
  - `name`: CharField(255) - 用户名
  - `notes`: JSONField(default=list) - 用户的笔记列表
- 说明：按用户维度存储笔记数据（JSON格式）

## 5. 接口行为

### 5.1 用户认证接口
| 端点 | 方法 | 说明 |
|------|------|------|
| `/login` | POST | 用户登录（表单提交） |
| `/signup` | POST | 用户注册（表单提交） |

### 5.2 笔记操作接口
| 端点 | 方法 | 说明 | 返回状态码 |
|------|------|------|------------|
| `/notes` | GET | 获取当前用户的所有笔记 | 200 |
| `/notes/create` | POST | 创建新笔记 | 200/400 |
| `/notes/{id}` | GET | 根据ID获取笔记 | 200/400 |
| `/notes/update/{id}` | PATCH | 更新指定ID的笔记 | 200/400 |
| `/notes/delete` | DELETE | 删除所有笔记 | 200 |
| `/notes/delete/{id}` | DELETE | 删除指定ID的笔记 | 200/400 |

### 5.3 版本历史接口
| 端点 | 方法 | 说明 | 返回状态码 |
|------|------|------|------------|
| `/versions` | GET | 获取所有笔记的版本历史 | 200 |
| `/versions/{id}` | GET | 获取指定笔记的版本历史 | 200/400 |

## 6. 版本历史逻辑

1. 创建笔记时：
   - 在`Note`表创建新记录
   - 在`VersionHistory`表创建对应版本记录
   - 在`UserNoteModel`表中为用户添加笔记引用

2. 更新笔记时：
   - 更新`Note`表中的记录（版本号+1）
   - 在`VersionHistory`表中追加新版本数据
   - 更新`UserNoteModel`表中对应用户的笔记列表

## 7. README与代码实现一致性分析

### 7.1 一致的部分
- 基本功能描述一致（用户登录/注册、笔记CRUD操作、版本历史）
- 大部分端点路径一致

### 7.2 不一致的部分

| README描述 | 实际代码 | 说明 |
|-----------|----------|------|
| `/notes/versions` | `/versions` | 版本历史端点路径不同 |
| `/notes/versions/{id}` | `/versions/{id}` | 单笔记版本历史端点路径不同 |
| "删除所有用户创建的笔记" | 删除**所有**笔记（包括其他用户） | 功能行为差异（高风险） |
| "按用户维度获取笔记" | 部分接口未按用户过滤 | 实现细节差异 |

### 7.3 缺失的说明
- README未说明三个数据表（Note、VersionHistory、UserNoteModel）之间的数据同步机制
- 未说明数据冗余存储策略
- 未提到session认证机制

## 8. 关键实现细节

### 8.1 数据存储策略
系统采用**三重数据冗余存储**：
1. `Note`表：存储所有笔记的最新状态
2. `UserNoteModel`表：按用户维度存储笔记（JSON格式）
3. `VersionHistory`表：存储所有笔记的历史版本

### 8.2 查不到数据时的返回逻辑
- 若笔记不存在，返回400状态码和"Unable to find note with the given ID"消息
- 若用户没有笔记，返回空数组
- **问题**：查询逻辑使用`notes is None`判断，但QuerySet永远不会是None（见审查报告）

## 9. 用户数据隔离机制

### 9.1 当前实现
- 创建笔记时关联当前用户
- 获取笔记列表时按用户过滤（`getAllNotesFromDB`）
- 更新笔记时更新对应用户的笔记列表

### 9.2 存在的问题
- 多个接口未实现用户数据隔离
- 数据同步机制存在缺陷
- 详见审查报告的高风险问题

## 10. 总结

这是一个功能基本完整但存在严重安全隐患的笔记API。实现了用户认证、笔记CRUD和版本历史功能，但在数据安全、用户隔离和代码一致性方面存在重大问题。