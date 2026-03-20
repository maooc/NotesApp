# API 审查报告

## 问题清单

### 问题 1：deleteAll 接口全局删除所有用户数据

**风险等级**: P0

**影响范围**: 全站数据安全

**证据**:
```python
# api/service.py
def deleteAllRecords():
    UserNoteModel.objects.all().delete()
    VersionHistory.objects.all().delete()
    Note.objects.all().delete()
    return "Success"
```

**原因分析**:
- `deleteAllRecords()` 函数使用 `.all().delete()` 删除三张表的所有记录，未按用户过滤
- 虽然视图有 `@login_required` 保护，但删除操作影响的是全局数据

**可能后果**:
- 任何已登录用户调用 `DELETE /notes/delete` 将删除所有用户的所有笔记
- 数据完全丢失，无法恢复

**建议方向**:
- 修改 `deleteAllRecords()` 接收 `user` 参数，只删除该用户关联的数据
- 或者移除此接口，仅支持单条删除

---

### 问题 2：getAllVersionsNotes 接口泄露所有用户版本历史

**风险等级**: P0

**影响范围**: 数据隐私

**证据**:
```python
# api/service.py
def getAllVersionsNotes():
    notes = VersionHistory.objects.all()
    version_serializer = VersionHistorySerializer(notes, many=True)
    return version_serializer.data
```

**原因分析**:
- 返回 `VersionHistory.objects.all()`，未按当前用户过滤
- 版本历史中包含所有用户的笔记内容

**可能后果**:
- 任何已登录用户可以查看所有用户的所有笔记版本历史
- 可能导致敏感信息泄露

**建议方向**:
- 通过 UserNoteModel 获取当前用户的笔记 ID 列表，再过滤 VersionHistory

---

### 问题 3：getNoteByID 接口查询逻辑错误且未验证用户归属

**风险等级**: P0

**影响范围**: 数据隔离、接口行为

**证据**:
```python
# api/service.py
def getNoteById(note_id):
    notes = UserNoteModel.objects.all().filter(id=note_id)
    print(notes)
    if notes is None:  # 永远不会成立
        return -1
    else:
        serializer = NoteSerializer(notes, many=True)
        return serializer.data
```

**原因分析**:
1. 查询的是 `UserNoteModel.id`（聚合记录的 ID），而非 `Note.id`
2. `if notes is None` 判断无效，QuerySet 为空时返回空列表而非 None
3. 未校验该笔记是否属于当前用户

**可能后果**:
- 查询不存在的 ID 时返回空数组 `[]`，而非 -1，与视图层判断逻辑不匹配
- 如果知道其他用户的 UserNoteModel 记录 ID，可能访问其笔记列表

**建议方向**:
- 修正查询逻辑为 `Note.objects.filter(id=note_id)`
- 添加用户归属验证
- 使用 `if not notes.exists()` 判断空结果

---

### 问题 4：deleteByID 接口未验证用户归属且未清理关联数据

**风险等级**: P0

**影响范围**: 数据隔离、数据一致性

**证据**:
```python
# api/service.py
def deleteNoteByID(note_id):
    note = Note.objects.all().filter(id=note_id).first()
    print(note)
    if note is None:
        return -1
    else:
        note.delete()
        return "Success"
```

**原因分析**:
- 仅通过 `note_id` 删除 Note 记录，未校验该笔记是否属于当前用户
- 未同步删除 UserNoteModel.notes 数组中的副本
- 未清理 VersionHistory 中的关联版本历史

**可能后果**:
- 用户可能删除其他用户的笔记
- UserNoteModel 和 VersionHistory 中残留脏数据，导致数据不一致

**建议方向**:
- 删除前验证笔记归属
- 同步清理 UserNoteModel 和 VersionHistory 中的关联数据

---

### 问题 5：updateNote 接口未验证笔记归属

**风险等级**: P0

**影响范围**: 数据隔离

**证据**:
```python
# api/service.py
def updateNoteData(note_data, note_id, user):
    note = Note.objects.filter(id=note_id).first()
    if note is None:
        return -1
    # ... 直接更新，未验证归属
```

**原因分析**:
- 查询 Note 后未验证是否属于当前用户
- 虽然更新 UserNoteModel 时使用了 `name=user`，但 Note 表的更新无此限制

**可能后果**:
- 用户可能修改其他用户的笔记内容

**建议方向**:
- 更新前验证笔记是否属于当前用户

---

### 问题 6：getVersionNotesByID 空数据判断逻辑错误

**风险等级**: P1

**影响范围**: 接口行为

**证据**:
```python
# api/service.py
def getVersionNotesByID(id):
    notes = VersionHistory.objects.all().filter(note_id=id)
    print(notes)
    if notes is None:  # 永远不会成立
        return -1
    else:
        version_serializer = VersionHistorySerializer(notes, many=True)
        return version_serializer.data
```

**原因分析**:
- Django QuerySet 的 `filter()` 方法返回 QuerySet 对象，即使无结果也是空 QuerySet，不是 `None`
- `if notes is None` 永远为 `False`

**可能后果**:
- 查询不存在的 note_id 时，返回空数组而非 -1
- 与视图层预期的错误处理逻辑不匹配

**建议方向**:
- 使用 `if not notes.exists()` 或 `if not notes` 判断

---

### 问题 7：多表存储数据一致性风险

**风险等级**: P1

**影响范围**: 数据一致性

**证据**:
- Note 表存储原始笔记数据
- UserNoteModel.notes JSON 字段存储用户笔记副本
- VersionHistory.notes JSON 字段存储版本历史
- 删除 Note 时未同步更新其他表

**原因分析**:
- 同一数据存储在多个地方，更新逻辑复杂且容易遗漏
- `updateNoteData` 中更新 UserNoteModel 时使用循环查找替换，逻辑脆弱

**可能后果**:
- 数据可能出现不一致
- UserNoteModel 和 VersionHistory 中可能残留已删除笔记的数据

**建议方向**:
- 考虑简化数据模型，移除 JSON 字段冗余存储
- 或者确保所有操作同步更新三张表

---

### 问题 8：VersionHistory.version 字段未使用

**风险等级**: P2

**影响范围**: 代码冗余

**证据**:
```python
# base/models.py
class VersionHistory(models.Model):
    note_id = models.IntegerField()
    version = models.IntegerField(default=0)  # 从未使用
    notes = models.JSONField(default=list)
```

**原因分析**:
- 版本号存储在 `Note.version` 和 JSON 数组中的每个版本对象里
- VersionHistory 模型的 `version` 字段从未被读取或更新

**可能后果**:
- 数据冗余，可能造成混淆

**建议方向**:
- 移除此字段，或将其用于存储最新版本号

---

### 问题 9：README 接口路径与实际不一致

**风险等级**: P2

**影响范围**: 文档准确性

**证据**:
| README 描述 | 实际代码 |
|------------|---------|
| `/notes/versions` | `/versions` |
| `/notes/versions/{id}` | `/versions/{id}` |

**原因分析**:
- 文档未及时更新

**可能后果**:
- 开发者按 README 调用会返回 404

**建议方向**:
- 更新 README 或修改 urls.py 保持一致

---

### 问题 10：README 删除接口行为描述不符

**风险等级**: P2

**影响范围**: 文档准确性

**证据**:
- README: "Deletes all the notes that an authenticated user has created"
- 实际: 删除所有用户的所有笔记

**原因分析**:
- 文档描述与实际实现不符

**可能后果**:
- 开发者对接口行为产生误解

**建议方向**:
- 更新 README 描述，或修复接口实现

---

### 问题 11：SECRET_KEY 硬编码

**风险等级**: P2

**影响范围**: 安全配置

**证据**:
```python
# notes_app/settings.py
SECRET_KEY = 'django-insecure-75zy3t&tp)um9yd_!t8mlx@px66a4emq_mfc)w+kgw2$o!m&n1'
```

**原因分析**:
- Django 生成的默认 SECRET_KEY 直接写在代码中

**可能后果**:
- 生产环境部署时有安全风险

**建议方向**:
- 使用环境变量读取 SECRET_KEY

---

### 问题 12：全局变量 logged_user 未使用

**风险等级**: P3

**影响范围**: 代码质量

**证据**:
```python
# api/views.py
logged_user = "name"  # 定义但未使用
```

**原因分析**:
- 遗留代码

**建议方向**:
- 移除未使用的全局变量

---

### 问题 13：导入重复

**风险等级**: P3

**影响范围**: 代码质量

**证据**:
```python
# api/views.py
from django.contrib.auth.forms import UserCreationForm  # 第1次
from .forms import UserCreationForm, LoginForm  # 第2次，覆盖
```

**原因分析**:
- 从 django 和本地 forms 模块都导入了 UserCreationForm

**建议方向**:
- 移除重复的导入

---

## 测试缺口

### 已发现的测试覆盖缺口

1. **数据隔离测试**
   - 未验证用户 A 是否能访问/修改/删除用户 B 的笔记
   - 未验证 `getAllVersionsNotes` 是否返回其他用户数据

2. **删除操作测试**
   - 未验证 `deleteAll` 是否只删除当前用户数据
   - 未验证 `deleteByID` 后 UserNoteModel 和 VersionHistory 是否同步清理

3. **空数据测试**
   - 未验证查询不存在 ID 时的返回行为
   - 未验证 `getNoteById` 和 `getVersionNotesByID` 的空判断逻辑

4. **版本历史一致性测试**
   - 未验证更新后版本历史是否正确追加
   - 未验证删除笔记后版本历史是否清理

5. **并发测试**
   - 未验证多用户同时操作时的数据一致性

---

## 最小整改优先级建议

### P0（立即修复）
1. **deleteAll 接口** - 添加用户维度过滤，防止全局数据删除
2. **deleteByID 接口** - 添加用户归属验证，防止删除他人数据
3. **updateNote 接口** - 添加用户归属验证，防止修改他人数据
4. **getNoteByID 接口** - 修正查询逻辑，添加用户归属验证
5. **getAllVersionsNotes 接口** - 添加用户维度过滤

### P1（尽快修复）
6. **getVersionNotesByID 接口** - 修复空数据判断逻辑
7. **deleteByID 接口** - 同步清理 UserNoteModel 和 VersionHistory 关联数据
8. **数据一致性** - 确保多表操作的原子性

### P2（建议修复）
9. **README 文档** - 修正接口路径和行为描述
10. **VersionHistory.version 字段** - 移除未使用字段或赋予用途
11. **SECRET_KEY** - 改为环境变量配置

### P3（可选修复）
12. **代码清理** - 移除未使用变量和重复导入
13. **数据模型优化** - 考虑简化 JSON 冗余存储设计
