# Xiaohongshu Automation Skill

**用途**: 小红书账号自动化运营（数据采集 + 内容生成 + 自动发布）

## 功能

- ✅ 数据采集（Spider_XHS，基于 Cookie）
- ✅ 用户评价分析（爆款内容规律挖掘）
- ✅ 内容生成（4 种笔记类型）
- ✅ 图片生成（4 种封面模板）
- ✅ 自动发布（agent-browser + JavaScript）
- ✅ 卡片设计（Auto-Redbook-Skills 集成）

## 技术栈

- **数据采集**: cv-cat/Spider_XHS (GitHub)
- **内容生成**: LLM + 结构化模板
- **图片生成**: Modai API（Image-to-Image）
- **卡片设计**: Python + PIL
- **自动发布**: agent-browser（OpenClaw 浏览器控制）

## 核心模块

### 1. 数据采集器（Spider_XHS）

```bash
# 搜索关键词
python3 spider_xhs.py --keyword "斑马AI课" --count 20

# 输出: JSON 格式帖子数据
# {
#   "title": "...",
#   "content": "...",
#   "likes": 1781,
#   "comments": 243,
#   "tags": ["#英语启蒙", "#3岁宝宝"]
# }
```

**需要**: 小红书 Cookie（1495 字符）

### 2. 内容生成器（4 种类型）

- **痛点共鸣**: 抓住家长焦虑点（"英语启蒙到底几岁开始？"）
- **干货方法**: 实用技巧分享（"3 步让娃爱上英语"）
- **真实体验**: 妈妈亲身经历（"我家 4 岁娃狂飙英语"）
- **热点互动**: 话题讨论（"你家娃英语启蒙了吗？"）

**输出规格**:
- 标题: 15-25 字（含情绪词）
- 正文: 300-600 字（分段排版）
- 标签: 4-6 个（#育儿经验分享、#英语启蒙）
- 封面: 720×960 px（3:4 比例）

### 3. 图片生成器（4 种模板）

- **痛点型**: 黄色背景 + 大字标题
- **干货型**: 蓝色背景 + 列表排版
- **体验型**: 温馨背景 + 妈妈头像
- **互动型**: 绿色背景 + 问句标题

**技术方案**:
- 方案 A: Conan API（文件上传）
- 方案 B: Modai API（AI 生成）
- 方案 C: Pillow（本地渲染）

### 4. 卡片设计器（Auto-Redbook-Skills）

```bash
# 生成 9 张卡片
python3 render_zebra_cards.py --output cards_green_v2/

# 输出:
# card_1.png - 关于我
# card_2.png - 我能做什么
# ...
# card_9.png - 关注方式
```

**品牌色方案（绿色系）**:
- Primary: #00C853（鲜绿色）
- Secondary: #00E676（亮绿色）
- Accent: #69F0AE（浅绿色）

### 5. 自动发布器（agent-browser）

```bash
#!/bin/bash
# publish_xhs.sh

# 1. 打开小红书创作者中心
agent-browser open "https://creator.xiaohongshu.com"

# 2. 等待页面加载
agent-browser wait 3000

# 3. 点击"上传图文"
agent-browser click "@e1"

# 4. 上传图片
agent-browser upload "@e1" card_1.png card_2.png ... card_9.png

# 5. 填写标题（用 JavaScript）
agent-browser eval 'document.querySelector(".d-text").value = "标题"'

# 6. 填写正文（用 JavaScript）
agent-browser eval 'document.querySelector(".tiptap").innerText = "正文"'

# 7. 发布
agent-browser click ".publish-btn"

# 8. 验证
agent-browser wait-for-url "/publish/success"
```

**关键技巧**:
- ❌ 不要用 `agent-browser fill`（会搞混输入框）
- ✅ 必须用 JavaScript 直接操作 DOM
- ✅ 发布后验证 URL 跳转（`/publish/success`）

## 工作流程

1. **数据采集**（一次性）
   - 搜索关键词: 斑马AI课、斑马英语、斑马思维
   - 样本量: 60 条帖子
   - 分析: 爆款内容规律、热门话题

2. **内容生成**（每周批量）
   - 生成 7 条笔记（4 种类型轮换）
   - 自动标题优化
   - 智能标签推荐

3. **图片生成**（配合内容）
   - 根据笔记类型选模板
   - 自动文字排版
   - 品牌色定制

4. **自动发布**（定时 or 手动）
   - 批量发布模式
   - 定时发布（每天 08:00/20:00）
   - 发布验证（成功/失败）

## 账号定位

- **人设**: 二宝妈妈 | 英语启蒙实践者 | AI 学习助手
- **昵称**: 斑小马 🦓
- **内容矩阵**: 痛点共鸣（30%）+ 干货方法（40%）+ 真实体验（20%）+ 热点互动（10%）
- **目标**: 30 天 500 粉 → 60-90 天 1000 粉

## 爆款内容规律

- ✅ 用户真实体验 > 官方营销（互动高 2-3 倍）
- ✅ 情绪词标题效果好（"狂推"、"开挂"、"飙"）
- ✅ 痛点共鸣类帖子评论多
- ❌ 避免硬广（转化率低）

## 导流策略

**前期（0-500 粉）**:
- 软性植入: 真实体验分享，不硬推
- 互动引导: 回复评论，建立信任

**后期（500-1000 粉）**:
- 资源引流: "私信领取英语启蒙资料"
- 拼课优惠: "拼团立减 XXX 元"
- 打卡挑战: "21 天英语启蒙挑战"

## 配置要求

### Spider_XHS 配置

```python
# config.py
COOKIE = "your_xiaohongshu_cookie_here"  # 1495 字符
```

### Modai API 配置

```python
# modai_client.py
api_key = "modai_YOUR_KEY"
ldap_user = "your_ldap_user"
```

### agent-browser 配置

```bash
# ~/.openclaw/openclaw.json
{
  "browser": {
    "profile": "chrome",
    "headless": false
  }
}
```

## 文件位置

```
xiaohongshu_research/xiaohongshu_publisher/
├── README.md                    # 完整文档（8000+ 字）
├── DEVELOPMENT_REPORT.md        # 开发报告
├── src/
│   ├── content_generator.py    # 内容生成器（400+ 行）
│   ├── image_generator.py      # 图片生成器（450+ 行）
│   └── publisher.py            # 发布器（400+ 行）
├── scripts/
│   ├── generate_post.py        # 一键生成
│   ├── render_zebra_cards.py   # 卡片设计器
│   └── publish_xhs_v3.sh       # 自动发布
├── config/
│   ├── config.toml             # 配置模板
│   └── xhs_cookies.json        # Cookie 配置
└── outputs/
    ├── posts/                   # 笔记 JSON
    ├── images/                  # 封面图片
    └── cards_green_v2/          # 卡片图片
```

## 使用示例

```bash
# 1. 生成单条笔记
python3 scripts/generate_post.py --type "痛点共鸣"

# 2. 批量生成 7 条
python3 scripts/generate_post.py --batch 7

# 3. 生成 9 张卡片
python3 scripts/render_zebra_cards.py

# 4. 自动发布
bash scripts/publish_xhs_v3.sh
```

## 注意事项

- **Cookie**: 定期更新（每 7 天）
- **发布频率**: 每天不超过 3 条（防止限流）
- **图片尺寸**: 720×960 px（3:4 比例，小红书推荐）
- **标签数量**: 4-6 个（太多会显得像营销号）
- **发布时间**: 08:00-09:00 / 20:00-21:00（流量高峰）

## 扩展能力

- [ ] 评论自动回复
- [ ] 爆款内容追踪
- [ ] 数据看板（粉丝增长、互动率）
- [ ] A/B 测试（标题/封面/发布时间）
- [ ] 跨平台同步（抖音/视频号）

---

**版本**: 1.0.0  
**最后更新**: 2026-03-11  
**状态**: ✅ 生产就绪（已完成首篇发布）
