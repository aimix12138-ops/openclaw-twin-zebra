# MEMORY.md - 长期记忆

## 用户信息
- **时区**: GMT+8 (Shanghai)
- **沟通方式**: 飞书（主要）
- **特点**: 直接、高效、信任度高
- **技术水平**: 高级
- **偏好**: 直接行动优于过度确认

## ⚠️ 核心工作原则（底线）

**遇到不会的任务 → 先找 skills，不能说做不到，不能简化需求**

1. 遇到不知道怎么做的任务，**先去找别人已经做好的 skills**
2. **不能告诉用户"做不到"要求他改需求**
3. **不能自己简化用户的要求**
4. 应该主动去 ClawHub / GitHub / awesome-openclaw-skills 搜索解决方案
5. 实在找不到再说明情况，询问是否创建新 skill

这是底线，必须遵守。

## 核心能力

### 1. AI 视频营销系统

**技术栈**:
- FireRed-OpenStoryline（完整 MCP 架构）
- MiniMax TTS（中文配音）
- Pillow + MoviePy（字幕烧录）
- FFmpeg（视频处理）

**工作流**（5-7 分钟完成）:
1. AI 脚本生成 (<2s)
2. 字幕生成 (<1s)
3. TTS 配音 (30-60s)
4. 视频渲染 (2-5m)

**输出规格**:
- 分辨率: 720×1280 (9:16 竖屏)
- 编码: H.264 + AAC @ 30fps
- 字幕: 思源黑体 Bold，白字黑边

### 2. 小红书账号运营

**数据采集**:
- 工具: cv-cat/Spider_XHS
- 能力: 关键词搜索、用户评价分析、爆款内容规律

**自动发布系统**（2000+ 行代码）:
- 内容生成器（4 种笔记类型）
- 图片生成器（4 种封面模板）
- 自动发布（Selenium/agent-browser）

**账号定位**:
- 人设: 二宝妈妈 | 英语启蒙实践者
- 内容矩阵: 痛点共鸣 + 干货方法 + 真实体验 + 热点互动
- 目标: 30 天 500 粉 → 60-90 天 1000 粉

### 3. 飞书协作自动化

**核心功能**:
- 文档读写（feishu_doc）
- Bitable 数据管理（增删改查）
- Wiki 导航和搜索（feishu_wiki）
- 云盘操作（feishu_drive）

**文件发送**:
- 方法: 使用 `message` 工具的 `filePath` 参数
- 支持: MD、TXT、PDF 等常见格式

### 4. Sub-agent 编排

**架构**:
- 主 Agent: Claude Opus/Sonnet（复杂推理）
- Sub-agent: Claude Haiku（快速并发）
- 并发控制: maxConcurrent: 4（主）/ 8（子）

**典型场景**:
- OpenStoryline 系统升级（17 小时工作）
- 小红书数据采集分析（60 条帖子）
- 批量图片生成（9 张卡片）

### 5. AI 图片生成

**核心原则**:
- 涉及 IP 形象 → **必须使用图生图 + 人设图**
- 保持形象一致性（五官、配色、风格）
- 避免每次生成差异过大

**Modai API 使用**:
```python
client.image_to_image(
    reference_image='人设图.png',
    prompt='具体场景描述...',
    style_weight=0.8  # 保持原形象风格
)
```

**品牌色方案（绿色系）**:
- Primary: #00C853（鲜绿色）
- Secondary: #00E676（亮绿色）
- Accent: #69F0AE（浅绿色）
- Text: #2E7D32（深绿色文字）

## 关键学习

### 视频字幕方案选择
- ❌ FFmpeg ass 滤镜 → macOS 无 libass
- ⚠️ FFmpeg mov_text → 样式控制有限
- ✅ **Pillow + MoviePy** → 完全控制，官方推荐

### 小红书发布技巧
- 图片上传: 先点击"上传图文"，再用 agent-browser upload
- 标题和正文: 必须用 JavaScript 填充（fill 不可靠）
- 发布验证: URL 跳转到 `/publish/success`

### 飞书文件发送
- 使用 `filePath` 参数（workspace 相对路径）
- 不需要先上传到 OSS
- 飞书自动处理文件上传

## 已完成项目

1. ✅ **斑马 AI 课视频营销系统**（2026-02-13）
   - FireRed-OpenStoryline 完整升级
   - Pillow 字幕方案集成
   - 第一版视频交付（23.2s，4.3MB）

2. ✅ **小红书用户调研 + 账号运营**（2026-02-27）
   - 数据采集: 60 条真实帖子
   - 自动发布系统开发完成
   - 第一篇笔记成功发布（斑小马 🦓）

3. ✅ **OpenClaw 部署指南分享文档**（2026-03-04）
   - Apple 风格 HTML 文档
   - 详细部署步骤 + 坑点提醒
   - 总字数: 46,499 字符

---
**最后更新**: 2026-03-11
**状态**: 活跃中
