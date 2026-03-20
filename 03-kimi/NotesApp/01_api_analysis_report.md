# API 分析报告

## 1. 项目概述

### 1.1 技术栈
- **框架**: Django 5.0.2 + Django REST Framework 3.14.0
- **Python 版本**: 3.10
- **数据库**: SQLite3 (默认配置)
- **认证方式**: Django 内置 Session 认证 + `@login_required` 装饰器

### 1.2 项目结构
```
notes_app/          # Django 项目配置
├── settings.py     # 包含 SECRET_KEY 硬编码等配置
├── urls.py         # 根路由配置
base/               # 数据模型应用
├── models.py       # Note, VersionHistory, UserNoteModel
api/                # API 接口实现
├── urls.py         # API 路由配置
├── views.py        # API 视图函数
├── service.py      # 业务逻辑层
├── serializers.py  # DRF 序列化器
└── forms.py        # 用户登录/注册表单
```

---

## 2. 数据模型分析

### 2.1 Note 模型
```python
class Note(models.Model):
    PRIORITY_MODEL = {"H": "High", "M": "Medium", "L": "Low"}
    title = models.CharField(max_length=200)
    content = models.TextField()
    version = models.IntegerField(default=0)
    priority = models.CharField(max_length=1, choices=PRIORITY_MODEL)
```
- **关键问题**: Note 模型**没有 user 外键字段**，无法直接关联到创建者
- 数据通过 UserNoteModel 间接关联用户

### 2.2 VersionHistory 模型
```python
class VersionHistory(models.Model):
    note_id = models.IntegerField()  # 存储 Note 的 id，非外键
    version = models.IntegerField(default=0)
    notes = models.JSONField(default=list)  # 存储版本历史数组
```
- `note_id` 是 IntegerField，**不是外键约束**
- `notes` 字段存储 JSON 数组，包含该笔记的所有历史版本

### 2.3 UserNoteModel 模型
```python
class UserNoteModel(models.Model):
    name = models.CharField(max_length=255)  # 存储用户名
    notes = models.JSONField(default=list)   # 存储该用户的所有笔记数据
```
- 通过 `name` 字段（用户名）关联到 Django User
- `notes` 字段存储 JSON 数组，包含该用户的所有笔记副本
- **推断**: 这是一个"聚合表"设计，用于快速查询用户的所有笔记

---

## 3. 请求链路分析

### 3.1 认证链路
1. 用户通过 `/login` 或 `/signup` 进行认证
2. Django Session 认证成功后，用户信息存储在 `request.user`
3. API 视图使用 `@login_required(login_url='/login')` 保护
4. **注意**: API 使用 Session 认证，而非 Token/JWT 认证

### 3.2 数据流链路 (以创建笔记为例)
```
POST /notes/create
  ↓
views.addNote(request)
  ↓
service.addNewNote(user, data)
  ├── 1. Note.objects.create()  # 创建 Note 记录
  ├── 2. VersionHistory.objects.create()  # 创建版本历史
  └── 3. UserNoteModel.notes.append()  # 更新用户笔记聚合
```

### 3.3 URL 路由映射
| URL 路径 | 方法 | 视图函数 | 说明 |
|---------|------|---------|------|
| `/notes` | GET | getAllNotes | 获取当前用户所有笔记 |
| `/notes/create` | POST | addNote | 创建新笔记 |
| `/notes/<id>` | GET | getNoteByID | 获取指定 ID 笔记 |
| `/notes/update/<id>` | PATCH | updateNote | 更新指定 ID 笔记 |
| `/notes/delete` | DELETE | deleteAll | 删除所有笔记 |
| `/notes/delete/<id>` | DELETE | deleteByID | 删除指定 ID 笔记 |
| `/versions` | GET | getNotesVersionHistory | 获取所有版本历史 |
| `/versions/<id>` | GET | getNotesVersionHistoryByID | 获取指定笔记版本历史 |
| `/login/` | POST | user_login | 用户登录 |
| `/signup/` | POST | user_signup | 用户注册 |

---

## 4. 接口行为详细分析

### 4.1 GET /notes - 获取所有笔记
**实现逻辑**:
```python
def getAllNotesFromDB(user):
    notes = UserNoteModel.objects.all().filter(name=user)
    serializer = UserNoteSerializer(notes, many=True)
    return serializer.data
```
- 通过 `UserNoteModel.name` 过滤当前用户的笔记
- 返回的是 UserNoteModel 序列化数据，包含 `name` 和 `notes` 数组

### 4.2 GET /notes/<id> - 获取指定笔记
**实现逻辑**:
```python
def getNoteById(note_id):
    notes = UserNoteModel.objects.all().filter(id=note_id)
    if notes is None:  # 【推断】此处判断逻辑有缺陷，见审查报告
        return -1
    serializer = NoteSerializer(notes, many=True)
    return serializer.data
```
- **注意**: 通过 `UserNoteModel.id` 查询，而非 `Note.id`
- **无法确认**: 是否校验该笔记属于当前用户（代码中未见用户过滤）

### 4.3 POST /notes/create - 创建笔记
**实现逻辑**:
```python
def addNewNote(user, data):
    serializer = NoteSerializer(data=data)
    if serializer.is_valid():
        serializer.save()  # 创建 Note 记录
        # 创建版本历史
        new_version = VersionHistory.objects.create(
            note_id=serializer.data['id'], 
            version=serializer.data['version']
        )
        new_version.notes.append(serializer.data)
        new_version.save()
        # 更新或创建 UserNoteModel
        if UserNoteModel.objects.all().filter(name=user).first() is None:
            new_user_note_model = UserNoteModel.objects.create(name=user)
            new_user_note_model.notes.append(serializer.data)
            new_user_note_model.save()
        else:
            old_user = UserNoteModel.objects.get(name=user)
            old_user.notes.append(serializer.data)
            old_user.save()
    return 1
```
- 创建 Note 记录
- 创建对应的 VersionHistory 记录
- 将笔记数据副本追加到 UserNoteModel.notes JSON 数组

### 4.4 PATCH /notes/update/<id> - 更新笔记
**实现逻辑**:
```python
def updateNoteData(note_data, note_id, user):
    note = Note.objects.filter(id=note_id).first()
    if note is None:
        return -1
    note_data['version'] = note.version + 1  # 自动递增版本
    serializer = NoteSerializer(note, data=note_data, partial=True)
    if serializer.is_valid():
        serializer.save()
        # 更新版本历史
        versions = VersionHistory.objects.get(note_id=serializer.data['id'])
        versions.notes.append(serializer.data)
        versions.save()
        # 更新 UserNoteModel 中的副本
        updated_user_note = UserNoteModel.objects.get(name=user)
        for i in range(len(updated_user_note.notes)):
            var = updated_user_note.notes[i]
            if var['id'] == serializer.data['id']:
                var = serializer.data
                updated_user_note.notes[i] = var
                updated_user_note.save()
                break
    return 1
```
- 自动递增版本号
- 更新 Note 表
- 追加新版本到 VersionHistory.notes 数组
- 更新 UserNoteModel 中对应的笔记副本

### 4.5 DELETE /notes/delete - 删除所有笔记
**实现逻辑**:
```python
def deleteAll(request):
    deleteAllRecords()
    return Response("Deleted", status=status.HTTP_200_OK)

def deleteAllRecords():
    UserNoteModel.objects.all().delete()
    VersionHistory.objects.all().delete()
    Note.objects.all().delete()
    return "Success"
```
- **严重问题**: 删除所有记录，**不按用户维度**，会删除其他用户的数据

### 4.6 DELETE /notes/delete/<id> - 删除指定笔记
**实现逻辑**:
```python
def deleteNoteByID(note_id):
    note = Note.objects.all().filter(id=note_id).first()
    if note is None:
        return -1
    else:
        note.delete()
        return "Success"
```
- 仅删除 Note 表记录
- **无法确认**: 是否同时删除/更新 UserNoteModel 和 VersionHistory 中的关联数据
- **无法确认**: 是否校验该笔记属于当前用户

### 4.7 GET /versions 和 GET /versions/<id> - 版本历史查询
**实现逻辑**:
```python
def getAllVersionsNotes():
    notes = VersionHistory.objects.all()
    version_serializer = VersionHistorySerializer(notes, many=True)
    return version_serializer.data

def getVersionNotesByID(id):
    notes = VersionHistory.objects.all().filter(note_id=id)
    if notes is None:  # 【推断】判断逻辑有缺陷
        return -1
    version_serializer = VersionHistorySerializer(notes, many=True)
    return version_serializer.data
```
- `getAllVersionsNotes`: 返回**所有**版本历史，**不按用户过滤**
- `getVersionNotesByID`: 按 note_id 过滤

---

## 5. 版本历史逻辑分析

### 5.1 版本号管理
- Note 模型有 `version` 字段，默认值为 0
- 更新时自动递增: `note_data['version'] = note.version + 1`
- VersionHistory 模型也有 `version` 字段，但**代码中未使用**

### 5.2 版本历史存储结构
```python
# VersionHistory.notes 是 JSON 数组，每个元素是笔记的一个版本
[
  {"id": 1, "title": "v1", "content": "...", "version": 0, ...},
  {"id": 1, "title": "v2", "content": "...", "version": 1, ...},
  ...
]
```

### 5.3 版本历史一致性问题
- **推断**: 创建笔记时，VersionHistory 存储初始版本
- **推断**: 更新笔记时，新版本追加到 VersionHistory.notes 数组
- **无法确认**: 删除笔记时，对应的 VersionHistory 记录是否被清理

---

## 6. README 与代码实现对比

### 6.1 URL 路径不一致
| README 描述 | 实际代码 | 状态 |
|------------|---------|------|
| `/notes/versions` | `/versions` | ❌ 不一致 |
| `/notes/versions/{id}` | `/versions/{id}` | ❌ 不一致 |

### 6.2 删除接口描述偏差
- README: `/notes/delete` "Deletes all the notes that an authenticated user has created"
- 实际: 删除**所有用户的所有笔记**（全局删除）

### 6.3 状态码描述
- README: 获取/更新笔记时 ID 不存在返回 `400 BAD REQUEST`
- 实际代码: 确实返回 400 状态码

### 6.4 版本历史接口
- README 中描述为 `/notes/versions` 和 `/notes/versions/{id}`
- 实际代码中为 `/versions` 和 `/versions/{id}`

---

## 7. 关键发现总结

### 7.1 数据模型设计特点
1. **双表存储**: Note 表存储原始数据，UserNoteModel 存储用户维度的聚合数据
2. **JSON 字段滥用**: UserNoteModel.notes 和 VersionHistory.notes 都使用 JSONField 存储数组
3. **无外键关联**: VersionHistory.note_id 是 IntegerField，非外键约束

### 7.2 认证鉴权特点
1. 使用 Django Session 认证
2. `@login_required` 保护 API 端点
3. **推断**: 部分接口未校验用户数据归属（如 getNoteByID、deleteByID）

### 7.3 数据隔离问题
1. **deleteAll**: 全局删除，不按用户维度
2. **getAllVersionsNotes**: 返回所有用户的版本历史
3. **getNoteByID/getVersionNotesByID**: 未校验用户归属

### 7.4 版本历史问题
1. VersionHistory.version 字段未使用
2. 删除笔记时未清理关联的版本历史（推断）
3. 版本历史查询不按用户过滤

### 7.5 空数据处理
1. `getNoteById`: `if notes is None` 判断无效，QuerySet 为空时返回 `[]` 而非 `None`
2. `getVersionNotesByID`: 同样存在 `if notes is None` 判断无效问题
