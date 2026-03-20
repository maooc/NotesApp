# API 审查报告

## 风险等级定义

| 风险等级 | 定义 |
|----------|------|
| **P0** | 最高优先级，可导致全量数据泄露或数据丢失的严重安全问题 |
| **P1** | 高优先级，可导致越权操作或接口功能完全失效 |
| **P2** | 中优先级，可导致数据不一致或部分功能异常 |
| **P3** | 低优先级，文档不一致或代码规范问题 |

---

## P0 级问题

### P0-01: 删除所有笔记接口未按用户维度隔离

**标题**: 删除所有笔记接口未按用户维度隔离

**风险等级**: P0

**影响范围**: `DELETE /notes/delete` 接口，影响所有用户数据

**证据**:
- [views.py:L66-69](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L66-L69)
- [service.py:L71-75](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L71-L75)

```python
# views.py
@login_required(login_url='/login')
@api_view(['DELETE'])
def deleteAll(request):
    deleteAllRecords()
    return Response("Deleted", status=status.HTTP_200_OK)

# service.py
def deleteAllRecords():
    UserNoteModel.objects.all().delete()
    VersionHistory.objects.all().delete()
    Note.objects.all().delete()
    return "Success"
```

**原因分析**:
- `deleteAllRecords()` 函数直接调用 `objects.all().delete()`，无任何过滤条件
- 虽然使用了 `@login_required` 确保用户已登录，但未使用 `request.user` 进行数据隔离
- README 文档描述为"删除用户创建的所有笔记"，但实际实现删除所有用户的数据

**可能后果**:
1. 任何登录用户可删除系统中所有用户的数据
2. 导致不可逆的数据丢失
3. 严重影响业务可用性

**建议方向**:
1. 修改 `deleteAllRecords()` 函数，接收用户参数并过滤
2. 仅删除当前用户关联的数据

---

### P0-02: 获取所有版本历史接口未按用户维度隔离

**标题**: 获取所有版本历史接口未按用户维度隔离

**风险等级**: P0

**影响范围**: `GET /versions` 接口，泄露所有用户数据

**证据**:
- [views.py:L81-85](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L81-L85)
- [service.py:L89-92](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L89-L92)

```python
# views.py
@login_required(login_url='/login')
@api_view(['GET'])
def getNotesVersionHistory(request):
    versions = getAllVersionsNotes()
    return Response(versions)

# service.py
def getAllVersionsNotes():
    notes = VersionHistory.objects.all()
    version_serializer = VersionHistorySerializer(notes, many=True)
    return version_serializer.data
```

**原因分析**:
- `getAllVersionsNotes()` 函数直接查询 `VersionHistory.objects.all()`，无任何过滤
- 未使用 `request.user` 参数
- README 描述为"获取用户所有笔记的版本历史"，但实际返回所有用户数据

**可能后果**:
1. 用户可查看其他用户笔记的完整版本历史
2. 泄露其他用户的笔记内容和修改记录
3. 违反数据隐私原则

**建议方向**:
1. 修改 `getAllVersionsNotes()` 函数，接收用户参数
2. 先查询该用户的笔记 ID 列表，再根据笔记 ID 过滤版本历史记录

---

## P1 级问题

### P1-01: 更新笔记接口无用户归属校验

**标题**: 更新笔记接口无用户归属校验

**风险等级**: P1

**影响范围**: `PATCH /notes/update/{id}` 接口，可越权修改他人笔记

**证据**:
- [views.py:L57-63](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L57-L63)
- [service.py:L45-68](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L45-L68)

```python
# service.py
def updateNoteData(note_data, note_id, user):
    note = Note.objects.filter(id=note_id).first()
    if note is None:
        return -1
    # 直接更新，未校验 note 是否属于 user
    note_data['version'] = note.version + 1
    serializer = NoteSerializer(note, data=note_data, partial=True)
    if serializer.is_valid():
        serializer.save()
        # ...
```

**原因分析**:
- `Note` 模型没有用户关联字段，无法直接判断笔记归属
- 更新时仅根据 `note_id` 查询，未校验笔记是否属于当前用户
- 虽然传入了 `user` 参数，但仅用于更新 `UserNoteModel`，未用于权限校验

**可能后果**:
1. 用户 A 可修改用户 B 的笔记
2. 修改后版本历史会记录修改，但操作者信息丢失
3. 用户 B 的 `UserNoteModel` 中数据可能被用户 A 的修改覆盖

**建议方向**:
1. 更新前通过 `UserNoteModel` 查询用户笔记 ID 列表，校验 `note_id` 是否在列表中
2. 或在 `Note` 模型中添加 `user` 外键字段

---

### P1-02: 删除单个笔记接口无用户归属校验

**标题**: 删除单个笔记接口无用户归属校验

**风险等级**: P1

**影响范围**: `DELETE /notes/delete/{id}` 接口，可越权删除他人笔记

**证据**:
- [views.py:L72-78](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L72-L78)
- [service.py:L78-86](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L78-L86)

```python
# service.py
def deleteNoteByID(note_id):
    note = Note.objects.all().filter(id=note_id).first()
    if note is None:
        return -1
    else:
        note.delete()
        return "Success"
```

**原因分析**:
- 删除时仅根据 `note_id` 查询，未校验笔记归属
- 未使用 `request.user` 参数
- `Note` 模型无用户关联字段

**可能后果**:
1. 用户 A 可删除用户 B 的笔记
2. 删除后 `VersionHistory` 和 `UserNoteModel` 中仍保留该笔记数据
3. 导致数据不一致

**建议方向**:
1. 删除前通过 `UserNoteModel` 查询用户笔记 ID 列表，校验 `note_id` 是否在列表中
2. 删除时同步清理 `VersionHistory` 和 `UserNoteModel` 中的关联数据

---

### P1-03: 获取单个笔记版本历史接口无用户归属校验

**标题**: 获取单个笔记版本历史接口无用户归属校验

**风险等级**: P1

**影响范围**: `GET /versions/{id}` 接口，可越权查看他人笔记版本历史

**证据**:
- [views.py:L88-94](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L88-L94)
- [service.py:L95-102](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L95-L102)

```python
# service.py
def getVersionNotesByID(id):
    notes = VersionHistory.objects.all().filter(note_id=id)
    if notes is None:
        return -1
    else:
        version_serializer = VersionHistorySerializer(notes, many=True)
        return version_serializer.data
```

**原因分析**:
- 查询时仅根据 `note_id` 过滤，未校验笔记归属
- 未使用 `request.user` 参数

**可能后果**:
1. 用户可查看其他用户笔记的版本历史
2. 泄露其他用户的笔记内容和修改记录

**建议方向**:
1. 查询前通过 `UserNoteModel` 查询用户笔记 ID 列表，校验 `note_id` 是否在列表中

---

### P1-04: 获取单个笔记接口存在严重逻辑错误

**标题**: 获取单个笔记接口存在严重逻辑错误

**风险等级**: P1

**影响范围**: `GET /notes/{id}` 接口，功能完全失效

**证据**:
- [views.py:L41-46](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/views.py#L41-L46)
- [service.py:L13-20](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L13-L20)

```python
# service.py
def getNoteById(note_id):
    notes = UserNoteModel.objects.all().filter(id=note_id)
    print(notes)
    if notes is None:
        return -1
    else:
        serializer = NoteSerializer(notes, many=True)
        return serializer.data
```

**原因分析**:
1. **查询对象错误**: 查询的是 `UserNoteModel` 表而非 `Note` 表
2. **ID 含义错误**: `UserNoteModel.id` 是用户记录的主键，不是笔记 ID
3. **判断逻辑错误**: `filter()` 返回空 QuerySet 而非 `None`，`notes is None` 永远为 False
4. **序列化器错误**: 使用 `NoteSerializer` 序列化 `UserNoteModel` 对象

**可能后果**:
1. 该接口无法正确获取单个笔记
2. 传入笔记 ID 时，实际查询的是用户 ID
3. 查不到数据时返回空数组而非 400 错误
4. README 描述与实际行为完全不符

**建议方向**:
1. 修改查询对象为 `Note.objects.filter(id=note_id)`
2. 修改判断逻辑为 `if not notes.exists():`
3. 使用正确的序列化器

---

## P2 级问题

### P2-01: 删除单个笔记时未清理关联数据

**标题**: 删除单个笔记时未清理关联数据

**风险等级**: P2

**影响范围**: `DELETE /notes/delete/{id}` 接口，导致数据不一致

**证据**:
- [service.py:L78-86](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L78-L86)

```python
def deleteNoteByID(note_id):
    note = Note.objects.all().filter(id=note_id).first()
    if note is None:
        return -1
    else:
        note.delete()
        return "Success"
```

**原因分析**:
- 仅删除 `Note` 表记录
- 未删除 `VersionHistory` 中该笔记的版本记录
- 未更新 `UserNoteModel` 中该用户的笔记列表

**可能后果**:
1. `VersionHistory` 表中保留已删除笔记的版本历史，造成数据冗余
2. `UserNoteModel.notes` 中保留已删除笔记的副本
3. 数据不一致，可能导致后续查询异常

**建议方向**:
1. 删除 `Note` 时同步删除 `VersionHistory` 中 `note_id` 匹配的记录
2. 更新 `UserNoteModel.notes`，移除已删除的笔记

---

### P2-02: filter() 返回值判断错误导致空数据处理失效

**标题**: filter() 返回值判断错误导致空数据处理失效

**风险等级**: P2

**影响范围**: `GET /notes/{id}` 和 `GET /versions/{id}` 接口

**证据**:
- [service.py:L13-20](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L13-L20)
- [service.py:L95-102](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L95-L102)

```python
# getNoteById
notes = UserNoteModel.objects.all().filter(id=note_id)
if notes is None:  # 永远为 False

# getVersionNotesByID
notes = VersionHistory.objects.all().filter(note_id=id)
if notes is None:  # 永远为 False
```

**原因分析**:
- Django ORM 的 `filter()` 方法返回 QuerySet 对象
- 当查询结果为空时，返回空 QuerySet `[]`，而非 `None`
- `QuerySet is None` 永远为 False

**可能后果**:
1. 查不到数据时返回空数组 `[]`，而非预期的 400 错误
2. 与 README 描述的行为不一致
3. 客户端可能误认为查询成功但无数据

**建议方向**:
1. 使用 `if not notes.exists():` 判断
2. 或使用 `get()` 方法配合 `try-except DoesNotExist`

---

### P2-03: 更新笔记时 UserNoteModel 查询可能抛出异常

**标题**: 更新笔记时 UserNoteModel 查询可能抛出异常

**风险等级**: P2

**影响范围**: `PATCH /notes/update/{id}` 接口

**证据**:
- [service.py:L60](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/service.py#L60)

```python
updated_user_note = UserNoteModel.objects.get(name=user)
```

**原因分析**:
- 使用 `get()` 方法查询，当记录不存在时会抛出 `DoesNotExist` 异常
- 未进行异常处理

**可能后果**:
1. 如果用户在 `UserNoteModel` 中无记录，更新操作会抛出 500 错误
2. 虽然创建笔记时会自动创建 `UserNoteModel` 记录，但数据不一致时可能出问题

**建议方向**:
1. 使用 `get_or_create()` 方法
2. 或使用 `try-except` 捕获 `DoesNotExist` 异常

---

## P3 级问题

### P3-01: README 中接口路径与代码不一致

**标题**: README 中接口路径与代码不一致

**风险等级**: P3

**影响范围**: 文档可信度

**证据**:
- [README.md](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/README.md)
- [urls.py](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/api/urls.py)

| README 路径 | 代码路径 |
|-------------|----------|
| `/login` | `/login/` |
| `/signup` | `/signup/` |
| `/notes/versions` | `/versions` |
| `/notes/versions/{id}` | `/versions/{id}` |

**原因分析**:
- 文档未及时更新
- 登录/注册路径末尾斜杠问题

**可能后果**:
1. 开发者按照 README 调用接口可能失败
2. API 文档不可信

**建议方向**:
1. 更新 README 文档，确保路径一致

---

## 测试缺口分析

### 从代码中能确认的测试覆盖情况

**确认内容**:

1. **测试文件存在**: 项目中存在 `base/tests.py` 文件
   - 文件位置: [base/tests.py](file:///Users/wen/workspace/字节项目/dogfood/dogfood-2-722-NotesApp/02-glm/NotesApp/base/tests.py)
   - 文件内容: 仅包含 Django 默认生成的空测试类模板

```python
from django.test import TestCase

# Create your tests here.
```

2. **确认无测试代码**: `base/tests.py` 中没有任何测试用例实现

3. **确认无其他测试文件**: 项目目录中未发现其他测试文件（如 `test_*.py` 或 `*_test.py`）

### 无法确认的部分

1. **无法确认是否有外部测试目录**: 当前目录结构中未发现独立的 `tests/` 目录，但无法确认是否在其他位置

2. **无法确认测试框架配置**: 未发现 `pytest.ini`、`setup.cfg` 或 `tox.ini` 等测试配置文件

3. **无法确认 CI/CD 中的测试执行**: 未发现 `.github/workflows` 或其他 CI 配置文件

### 测试覆盖缺口

基于代码分析，以下接口行为缺乏测试覆盖：

| 接口 | 缺失的测试场景 |
|------|----------------|
| `POST /login/` | 登录成功、登录失败、用户不存在 |
| `POST /signup/` | 注册成功、重复用户名、密码校验 |
| `GET /notes` | 获取用户笔记、无笔记时返回空数组 |
| `POST /notes/create` | 创建笔记成功、字段校验失败 |
| `GET /notes/{id}` | 获取笔记成功、笔记不存在 |
| `PATCH /notes/update/{id}` | 更新成功、笔记不存在、越权更新 |
| `DELETE /notes/delete` | 删除用户笔记成功 |
| `DELETE /notes/delete/{id}` | 删除成功、笔记不存在、越权删除 |
| `GET /versions` | 获取版本历史 |
| `GET /versions/{id}` | 获取笔记版本历史、笔记不存在 |

---

## 问题汇总表

| 编号 | 标题 | 风险等级 | 类型 |
|------|------|----------|------|
| P0-01 | 删除所有笔记接口未按用户维度隔离 | P0 | 数据破坏 |
| P0-02 | 获取所有版本历史接口未按用户维度隔离 | P0 | 数据泄露 |
| P1-01 | 更新笔记接口无用户归属校验 | P1 | 越权 |
| P1-02 | 删除单个笔记接口无用户归属校验 | P1 | 越权 |
| P1-03 | 获取单个笔记版本历史接口无用户归属校验 | P1 | 越权 |
| P1-04 | 获取单个笔记接口存在严重逻辑错误 | P1 | 功能缺陷 |
| P2-01 | 删除单个笔记时未清理关联数据 | P2 | 数据一致性 |
| P2-02 | filter() 返回值判断错误 | P2 | 代码逻辑 |
| P2-03 | 更新笔记时 UserNoteModel 查询可能抛出异常 | P2 | 异常处理 |
| P3-01 | README 中接口路径与代码不一致 | P3 | 文档 |
