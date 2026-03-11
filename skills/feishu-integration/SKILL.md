# Feishu Integration Skill

**用途**: 飞书企业协作自动化（文档/Bitable/Wiki/云盘）

## 功能

- ✅ 文档读写（feishu_doc）
- ✅ Bitable 数据管理（增删改查）
- ✅ Wiki 导航和搜索（feishu_wiki）
- ✅ 云盘操作（feishu_drive）
- ✅ 文件发送（message 工具）
- ✅ 权限管理（feishu_perm）

## 技术栈

- **API**: Feishu Open Platform
- **认证**: App Access Token（自动刷新）
- **工具**: OpenClaw 内置 feishu_* 工具集
- **通道**: message 工具（filePath 参数）

## 核心模块

### 1. 文档操作（feishu_doc）

**读取文档**:
```python
feishu_doc(
    action="read",
    doc_token="doxcnXXXXXXXXXXX"
)
```

**写入文档**（覆盖）:
```python
feishu_doc(
    action="write",
    doc_token="doxcnXXXXXXXXXXX",
    content="# 标题\n\n内容..."  # Markdown 格式
)
```

**追加内容**:
```python
feishu_doc(
    action="append",
    doc_token="doxcnXXXXXXXXXXX",
    content="\n\n## 新章节\n..."
)
```

**创建文档**:
```python
feishu_doc(
    action="create",
    title="新文档标题",
    folder_token="fldcnXXXXXXXXXXX"  # 可选
)
```

### 2. Bitable 操作（feishu_bitable_*）

**解析 URL**:
```python
feishu_bitable_get_meta(
    url="https://xxx.feishu.cn/base/XXX?table=YYY"
)
# 返回: app_token, table_id, 表列表
```

**列出字段**:
```python
feishu_bitable_list_fields(
    app_token="bascnXXXXXXXXXXX",
    table_id="tblXXXXXXXXXXXX"
)
```

**列出记录**:
```python
feishu_bitable_list_records(
    app_token="bascnXXXXXXXXXXX",
    table_id="tblXXXXXXXXXXXX",
    page_size=100
)
```

**创建记录**:
```python
feishu_bitable_create_record(
    app_token="bascnXXXXXXXXXXX",
    table_id="tblXXXXXXXXXXXX",
    fields={
        "标题": "测试任务",
        "状态": "进行中",
        "负责人": [{"id": "ou_XXXXXXXX"}]
    }
)
```

**更新记录**:
```python
feishu_bitable_update_record(
    app_token="bascnXXXXXXXXXXX",
    table_id="tblXXXXXXXXXXXX",
    record_id="recXXXXXXXXXXXX",
    fields={
        "状态": "已完成"
    }
)
```

### 3. Wiki 操作（feishu_wiki）

**列出知识空间**:
```python
feishu_wiki(
    action="spaces"
)
```

**列出节点**:
```python
feishu_wiki(
    action="nodes",
    space_id="6999999999999999"
)
```

**获取节点内容**:
```python
feishu_wiki(
    action="get",
    token="wikcnXXXXXXXXXXX"
)
```

**搜索**:
```python
feishu_wiki(
    action="search",
    query="关键词",
    space_id="6999999999999999"
)
```

### 4. 云盘操作（feishu_drive）

**列出文件**:
```python
feishu_drive(
    action="list",
    folder_token="fldcnXXXXXXXXXXX"  # 可选，默认根目录
)
```

**获取文件信息**:
```python
feishu_drive(
    action="info",
    file_token="doxcnXXXXXXXXXXX"
)
```

**创建文件夹**:
```python
feishu_drive(
    action="create_folder",
    name="新文件夹",
    folder_token="fldcnXXXXXXXXXXX"  # 父文件夹，可选
)
```

### 5. 文件发送（message 工具）

**⚠️ 关键方法**:
```python
message(
    action="send",
    channel="feishu",
    filePath="相对路径/文件名.md",  # workspace 相对路径
    target="ou_XXXXXXXX"  # 可选，默认回复当前对话
)
```

**要点**:
- ✅ 使用 `filePath` 参数
- ✅ 飞书会自动处理文件上传和发送
- ✅ 支持 MD、TXT、PDF 等常见格式
- ❌ 不需要先上传到 OSS 或其他服务
- ❌ 不要用 `buffer` 参数

## 字段类型映射（Bitable）

| 类型 ID | 类型名称 | 值格式 | 示例 |
|---------|----------|--------|------|
| 1 | Text | string | "文本内容" |
| 2 | Number | number | 123 |
| 3 | SingleSelect | string | "选项 A" |
| 4 | MultiSelect | array | ["选项 A", "选项 B"] |
| 5 | DateTime | number | 1703260800000 (ms) |
| 7 | Checkbox | boolean | true |
| 11 | User | array | [{"id": "ou_XXX"}] |
| 13 | Phone | string | "13812345678" |
| 15 | URL | object | {"text": "显示", "link": "https://..."} |
| 17 | Attachment | array | [{"file_token": "XXX"}] |

## 典型场景

### 场景 1: 数据采集 → Bitable

```python
# 1. 采集数据（如小红书帖子）
posts = collect_xiaohongshu_posts("斑马AI课")

# 2. 解析 Bitable URL
meta = feishu_bitable_get_meta(
    url="https://xxx.feishu.cn/base/XXX?table=YYY"
)

# 3. 批量插入记录
for post in posts:
    feishu_bitable_create_record(
        app_token=meta["app_token"],
        table_id=meta["table_id"],
        fields={
            "标题": post["title"],
            "点赞数": post["likes"],
            "评论数": post["comments"],
            "链接": {
                "text": "查看原文",
                "link": post["url"]
            }
        }
    )
```

### 场景 2: 文档生成 + 文件发送

```python
# 1. 生成报告（Markdown）
report = generate_report(data)

# 2. 写入本地文件
with open("report.md", "w") as f:
    f.write(report)

# 3. 发送给用户
message(
    action="send",
    channel="feishu",
    filePath="report.md"
)
```

### 场景 3: Wiki 搜索 + 文档摘要

```python
# 1. 搜索 Wiki
results = feishu_wiki(
    action="search",
    query="OpenClaw 部署",
    space_id="6999999999999999"
)

# 2. 读取文档
for node in results["nodes"]:
    content = feishu_wiki(
        action="get",
        token=node["token"]
    )
    
    # 3. 生成摘要
    summary = summarize(content)
    print(f"{node['title']}: {summary}")
```

## 配置要求

### Feishu App 配置

```json
{
  "feishu": {
    "appId": "cli_XXXXXXXXXXXXXXXX",
    "appSecret": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "verificationToken": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "encryptKey": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "callbackUrl": "https://your-domain.com:443/webhook/feishu"
  }
}
```

### 权限范围（Scopes）

必需权限:
- `docx:document` - 文档读写
- `bitable:app` - 多维表格
- `wiki:wiki` - 知识库
- `drive:drive` - 云盘
- `im:message` - 消息发送
- `contact:user.id:readonly` - 用户信息

### 安全配置

```json
{
  "feishu": {
    "groupPolicy": {
      "mode": "allowlist",
      "allowlist": ["chat_XXXXXXXXXXXXXXXX"]
    },
    "capabilities": {
      "inlineButtons": "allowlist"
    }
  }
}
```

## 注意事项

- **Token 刷新**: Access Token 有效期 2 小时，OpenClaw 自动刷新
- **权限检查**: 用 `feishu_app_scopes` 工具检查当前权限
- **文件上传**: 使用 `filePath` 参数，不要用 `buffer`
- **Bitable 字段**: 必须先用 `list_fields` 获取字段 ID
- **并发限制**: API 调用频率限制（建议 < 10 QPS）

## 错误处理

```python
try:
    result = feishu_doc(action="read", doc_token="xxx")
except Exception as e:
    if "permission" in str(e):
        print("权限不足，检查 Scopes")
    elif "not found" in str(e):
        print("文档不存在，检查 Token")
    else:
        print(f"未知错误: {e}")
```

## 文件位置

```
~/.openclaw/workspace/
├── feishu_integration/
│   ├── examples/
│   │   ├── doc_example.py
│   │   ├── bitable_example.py
│   │   └── wiki_example.py
│   └── utils/
│       ├── field_mapper.py
│       └── error_handler.py
└── TOOLS.md  # 本地配置（App ID/Secret）
```

## 扩展能力

- [ ] 自动化工作流（Bitable 触发器）
- [ ] 文档模板系统（批量生成）
- [ ] Wiki 知识图谱（关联分析）
- [ ] 云盘文件同步（本地 ↔ 云端）
- [ ] 消息卡片（富文本交互）

---

**版本**: 1.0.0  
**最后更新**: 2026-03-11  
**状态**: ✅ 生产就绪
