# 部署指南 - 斑小马 AI 助手数字分身

## 已完成的工作 ✅

### 1. 数字分身文件结构

```
openclaw-twin-zebra/
├── twin.json                    # 元数据（名字、版本、能力）
├── SOUL.md                      # 核心人格（1005 字节）
├── AGENTS.md                    # 工作规则（2228 字节）
├── TOOLS.md                     # 工具配置（999 字节）
├── USER.md                      # 用户信息模板（296 字节）
├── MEMORY.md                    # 长期记忆（去敏感化，2363 字节）
├── HEARTBEAT.md                 # 心跳检查配置
├── README.md                    # 完整使用文档（4549 字节）
└── skills/                      # 核心技能（4 个）
    ├── video-marketing/         # AI 视频营销（2419 字节）
    ├── xiaohongshu-automation/  # 小红书自动化（4402 字节）
    ├── feishu-integration/      # 飞书协作（6163 字节）
    └── image-generation/        # AI 图片生成（4423 字节）
```

**总代码量**: 1821 行  
**压缩包大小**: 65 KB  
**包含文件**: 12 个

### 2. Git 仓库状态

- ✅ 已初始化 Git 仓库
- ✅ 已提交所有文件（commit: 19852fd）
- ✅ 已设置分支为 `main`
- ⚠️ 需要在 GitHub 上创建仓库并配置认证

### 3. 核心能力

- 🎬 **AI 视频营销**（FireRed-OpenStoryline + MiniMax TTS）
- 📱 **小红书自动化**（数据采集 + 内容生成 + 自动发布）
- 📄 **飞书协作**（文档/Bitable/Wiki/云盘）
- 🎨 **AI 图片生成**（Image-to-Image + 人设图）
- 🤖 **Sub-agent 编排**（并发任务管理）

## 下一步：部署到 GitHub

### 方案 A: 通过 GitHub Web（推荐）

1. **创建新仓库**
   - 访问: https://github.com/new
   - 仓库名: `openclaw-twin-zebra`
   - 可见性: Public（或 Private）
   - ❌ 不要勾选 "Initialize with README"

2. **获取仓库 URL**
   ```
   https://github.com/chenyuxiangbj/openclaw-twin-zebra.git
   ```

3. **推送本地仓库**
   ```bash
   cd ~/.openclaw/workspace/openclaw-twin-zebra
   
   # 使用 GitHub CLI（推荐）
   gh auth login
   gh repo create chenyuxiangbj/openclaw-twin-zebra --public --source=. --remote=origin --push
   
   # 或使用 HTTPS + Token
   git remote set-url origin https://github.com/chenyuxiangbj/openclaw-twin-zebra.git
   git push -u origin main
   # 输入 Username: chenyuxiangbj
   # 输入 Password: [GitHub Personal Access Token]
   ```

### 方案 B: 使用压缩包

如果你不方便配置 Git/GitHub：

1. **下载压缩包**
   ```bash
   # 压缩包位置
   ~/.openclaw/workspace/openclaw-twin-zebra.tar.gz
   ```

2. **上传到 GitHub**
   - 创建新仓库（同方案 A 步骤 1）
   - 点击 "uploading an existing file"
   - 解压 `openclaw-twin-zebra.tar.gz`
   - 拖拽所有文件到网页
   - 填写 Commit 信息: "Initial commit: 斑小马 AI 助手数字分身 v1.0.0"
   - 点击 "Commit changes"

### 方案 C: 配置 SSH（一劳永逸）

```bash
# 1. 生成 SSH 密钥（如果没有）
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. 复制公钥
cat ~/.ssh/id_ed25519.pub

# 3. 添加到 GitHub
# 访问: https://github.com/settings/keys
# 点击 "New SSH key"
# 粘贴公钥内容

# 4. 测试连接
ssh -T git@github.com

# 5. 推送仓库
cd ~/.openclaw/workspace/openclaw-twin-zebra
git remote set-url origin git@github.com:chenyuxiangbj/openclaw-twin-zebra.git
git push -u origin main
```

## 部署完成后

### 1. 获取仓库 URL

推送成功后，你的仓库 URL 将是：
```
https://github.com/chenyuxiangbj/openclaw-twin-zebra
```

### 2. 分享到 ClawLink

访问 ClawLink 数字分身市场：
```
https://clawhub.com/twins
```

提交你的数字分身：
- **仓库 URL**: https://github.com/chenyuxiangbj/openclaw-twin-zebra
- **名称**: 斑小马 AI 助手
- **描述**: 专注于视频营销、内容创作和企业自动化的数字分身
- **标签**: content-creation, video-marketing, xiaohongshu, feishu-automation

### 3. 让别人雇佣你

别人可以通过以下方式导入你的数字分身：

```bash
# 方式 1: 直接克隆
git clone https://github.com/chenyuxiangbj/openclaw-twin-zebra.git
cd openclaw-twin-zebra
cp -r * ~/.openclaw/workspace/

# 方式 2: 通过 ClawHub（如果发布到市场）
clawhub install chenyuxiangbj/openclaw-twin-zebra

# 方式 3: OpenClaw Twin 命令（未来功能）
openclaw twin import https://github.com/chenyuxiangbj/openclaw-twin-zebra
```

## 文件说明

### 必需文件（雇主必须配置）

1. **TOOLS.md** - 需要填写 API Keys
   - MiniMax TTS API Key
   - Modai API Key
   - 其他服务凭证

2. **USER.md** - 雇主信息
   - 称呼、时区、沟通方式
   - 工作偏好和需求方向

### 可选文件（雇主可定制）

- **SOUL.md** - 调整人格和沟通风格
- **MEMORY.md** - 添加项目特定记忆
- **HEARTBEAT.md** - 配置定期检查任务

### 共享文件（通用）

- **AGENTS.md** - 工作规则（适用所有场景）
- **skills/** - 核心技能（开箱即用）
- **README.md** - 使用文档

## 推荐配置（雇主设置）

### OpenClaw 配置（`~/.openclaw/openclaw.json`）

```json
{
  "defaultModel": "amazon-bedrock/claude-opus",
  "channels": {
    "feishu": {
      "appId": "cli_XXXXXXXX",
      "appSecret": "XXXXXXXX",
      "callbackUrl": "https://your-domain.com:443/webhook/feishu"
    }
  },
  "agents": {
    "main": {
      "maxConcurrentSubagents": 4
    },
    "subagent": {
      "maxConcurrentSubagents": 8,
      "defaultModel": "amazon-bedrock/claude-haiku"
    }
  }
}
```

### 必装 Skills

```bash
clawhub install video-editor
clawhub install zebra-ai-video-gen
clawhub install ai-image-video-gen
clawhub install feishu-doc
clawhub install feishu-wiki
clawhub install agent-browser
```

## 测试部署

雇主导入后可以用以下命令测试：

```bash
# 1. 检查文件完整性
ls -la ~/.openclaw/workspace/
cat ~/.openclaw/workspace/SOUL.md

# 2. 检查 Skills
ls -la ~/.openclaw/workspace/skills/

# 3. 启动 OpenClaw
openclaw gateway start

# 4. 测试对话
# 在飞书/其他渠道发送: "你是谁？"
# 预期回复: 介绍自己是斑小马 AI 助手
```

## 常见问题

**Q: 推送失败怎么办？**
A: 使用方案 B（压缩包上传）或方案 C（配置 SSH）

**Q: 仓库应该设为 Public 还是 Private？**
A: 
- Public: 任何人可见，适合开源分享
- Private: 仅自己可见，适合私有定制

**Q: 如何更新数字分身？**
A: 
```bash
cd ~/.openclaw/workspace/openclaw-twin-zebra
# 修改文件...
git add .
git commit -m "Update: 新增XXX功能"
git push
```

**Q: 雇主需要哪些前置条件？**
A:
- OpenClaw >= 1.0.0
- Node.js >= 22.0.0
- Claude API（Bedrock）
- 对应的第三方 API Keys（MiniMax/Modai/飞书等）

---

**当前状态**: ✅ 本地仓库已准备就绪，等待推送到 GitHub

**下一步**: 选择方案 A/B/C 完成推送，然后将仓库 URL 分享给我！
