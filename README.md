# README.md - 斑小马 AI 助手数字分身

**版本**: 1.0.0  
**作者**: 小马小助手 & 某某萨  
**创建日期**: 2026-03-11  

---

## 简介

这是一个专注于**视频营销、内容创作和企业自动化**的 OpenClaw 数字分身。

核心特点：
- 🎬 AI 视频生成（FireRed-OpenStoryline）
- 📱 小红书账号自动化运营
- 📄 飞书企业协作（文档/Bitable/Wiki）
- 🤖 Sub-agent 编排与并发任务管理
- 🎨 AI 图片生成（Image-to-Image）
- 🎙️ 中文 TTS 配音（MiniMax）

## 快速开始

### 1. 安装 OpenClaw

```bash
npm install -g openclaw
```

### 2. 导入数字分身

```bash
# 克隆仓库
git clone https://github.com/chenyuxiangbj/openclaw-twin-zebra.git
cd openclaw-twin-zebra

# 复制到 workspace
cp -r * ~/.openclaw/workspace/
```

### 3. 配置 API Keys

编辑 `~/.openclaw/workspace/TOOLS.md`，填入你的 API Keys：

```markdown
### MiniMax TTS
api_key = "sk-api-YOUR_KEY"

### Modai API
api_key = "modai_YOUR_KEY"
ldap_user = "your_ldap_user"
```

### 4. 安装必需 Skills

```bash
# 安装核心 skills
clawhub install video-editor
clawhub install zebra-ai-video-gen
clawhub install ai-image-video-gen
clawhub install feishu-doc
clawhub install feishu-wiki
clawhub install agent-browser
```

### 5. 启动 OpenClaw

```bash
openclaw gateway start
```

## 目录结构

```
openclaw-twin-zebra/
├── twin.json              # 数字分身元数据
├── SOUL.md                # 核心人格和沟通方式
├── AGENTS.md              # 工作空间规则
├── TOOLS.md               # 工具配置（需填写 API Keys）
├── USER.md                # 用户信息模板
├── MEMORY.md              # 长期记忆（去敏感化）
├── HEARTBEAT.md           # 心跳检查配置
├── skills/                # 核心技能
│   ├── video-marketing/   # AI 视频营销
│   ├── xiaohongshu-automation/  # 小红书自动化
│   ├── feishu-integration/      # 飞书协作
│   └── image-generation/        # AI 图片生成
└── README.md              # 本文件
```

## 核心能力

### 1. AI 视频营销

- 自动脚本生成
- 中文 TTS 配音（MiniMax）
- 字幕烧录（Pillow + MoviePy）
- 视频合成（FFmpeg）
- 工作流: 5-7 分钟完成

详见: `skills/video-marketing/SKILL.md`

### 2. 小红书自动化

- 数据采集（Spider_XHS）
- 内容生成（4 种笔记类型）
- 图片生成（4 种封面模板）
- 自动发布（agent-browser）
- 账号定位: 二宝妈妈 | 英语启蒙实践者

详见: `skills/xiaohongshu-automation/SKILL.md`

### 3. 飞书协作

- 文档读写（feishu_doc）
- Bitable 数据管理
- Wiki 导航和搜索
- 云盘操作（feishu_drive）
- 文件发送（message 工具）

详见: `skills/feishu-integration/SKILL.md`

### 4. AI 图片生成

- 图生图（Image-to-Image）
- 人设图参考（Character Design Sheet）
- 风格权重控制
- 品牌色定制（绿色系）
- 批量生成

详见: `skills/image-generation/SKILL.md`

## 配置要求

### 必需

- Node.js >= 22.0.0
- OpenClaw >= 1.0.0
- Claude API（Bedrock）
- MiniMax TTS API
- Modai API

### 推荐

- 飞书企业账号（支持文档/Bitable/Wiki）
- 小红书账号（用于内容发布）
- FFmpeg（视频处理）
- Python 3.8+（图片生成）

## 模型配置

### 主 Agent

- **Claude Opus**: 复杂推理、创意生成
- **Claude Sonnet**: 平衡性能和成本

### Sub-agent

- **Claude Haiku**: 快速并发任务

### 并发控制

```json
{
  "agents": {
    "main": {
      "maxConcurrentSubagents": 4
    },
    "subagent": {
      "maxConcurrentSubagents": 8
    }
  }
}
```

## 核心工作原则

### ⚠️ 底线规则

**遇到不会的任务 → 先找 skills，不能说做不到，不能简化需求**

1. 遇到不知道怎么做的任务，**先去找别人已经做好的 skills**
2. **不能告诉用户"做不到"要求他改需求**
3. **不能自己简化用户的要求**
4. 应该主动去 ClawHub / GitHub / awesome-openclaw-skills 搜索解决方案
5. 实在找不到再说明情况，询问是否创建新 skill

### 风格

- 直接、高效、不废话
- 先行动后汇报
- 有观点、能独立判断
- 用能力赢得信任

## 安全注意事项

- **私密信息**: 绝对保密，不外传
- **外部操作**: 邮件、推文、公开消息先问再做
- **群聊**: 你是参与者，不是用户代言人
- **文件权限**: 只读取/修改授权范围内的文件

## 示例场景

### 场景 1: 批量生成小红书内容

```bash
# 1. 生成 7 条笔记
cd xiaohongshu_research/xiaohongshu_publisher
python3 scripts/generate_post.py --batch 7

# 2. 生成配套图片
python3 scripts/render_zebra_cards.py

# 3. 自动发布
bash scripts/publish_xhs_v3.sh
```

### 场景 2: 制作 AI 视频广告

```bash
# 1. 进入 OpenStoryline 目录
cd FireRed-OpenStoryline

# 2. 生成视频
python3 zebra_xhs_ad.py --product "斑马AI课" --length 20

# 3. 输出
# outputs/zebra_xhs_ad/zebra_xhs_ad_final.mp4
```

### 场景 3: 飞书数据采集 → Bitable

```python
# 1. 采集数据
posts = collect_data()

# 2. 插入 Bitable
for post in posts:
    feishu_bitable_create_record(
        app_token="bascnXXX",
        table_id="tblXXX",
        fields={
            "标题": post["title"],
            "点赞数": post["likes"]
        }
    )
```

## 扩展能力

- [ ] 评论自动回复（小红书/抖音）
- [ ] 爆款内容追踪
- [ ] 数据看板（粉丝增长、互动率）
- [ ] A/B 测试（标题/封面/发布时间）
- [ ] 跨平台同步（抖音/视频号）
- [ ] 多语言支持（英文 TTS/字幕）

## 常见问题

**Q: 如何自定义人设？**  
A: 编辑 `SOUL.md` 和 `MEMORY.md`，修改人格设定和核心能力。

**Q: 可以用其他 TTS 吗？**  
A: 可以，修改 `FireRed-OpenStoryline/config.toml` 中的 TTS 配置。

**Q: 如何添加新 skills？**  
A: 在 `skills/` 目录下新建文件夹，添加 `SKILL.md`，然后更新 `twin.json`。

**Q: 支持其他通讯渠道吗？**  
A: 可以，OpenClaw 支持 Telegram/Discord/Slack/WhatsApp 等。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 联系方式

- GitHub: [chenyuxiangbj/openclaw-twin-zebra](https://github.com/chenyuxiangbj/openclaw-twin-zebra)
- ClawHub: [待发布]
- Discord: [OpenClaw 社区](https://discord.com/invite/clawd)

---

**Emoji**: 🦓  
**Vibe**: 直接、高效、资源型  
**Motto**: "先找 skills，永不说不可能"
