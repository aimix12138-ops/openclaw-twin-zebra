# Image Generation Skill

**用途**: AI 图片生成（Image-to-Image，保持 IP 形象一致性）

## 功能

- ✅ 图生图（Image-to-Image）
- ✅ 人设图参考（Character Design Sheet）
- ✅ 风格权重控制（Style Weight）
- ✅ 品牌色定制（Color Palette）
- ✅ 批量生成（Batch Generation）

## 核心原则

### ⚠️ 强制规则

**所有涉及人物、形象、IP 角色的图片生成，必须使用图生图（Image-to-Image）+ 人设图（Character Design Sheet）**

**原因**:
- 保持 IP 形象一致性
- 统一五官比例、配色、风格
- 避免每次生成差异过大

**标准流程**:
1. **有人设图** → 使用 Image-to-Image（参考人设图）
2. **无人设图** → 先生成 Character Design Sheet，再用图生图

### 人设图要求

**Character Design Sheet** 应包含:
- Front/Side/Back/3-4 View（多角度视图）
- Expressions（表情变化：Happy/Confused/Thinking/Tired）
- Color Palette（配色方案）
- Size Comparison（尺寸对比）

## 技术栈

- **API**: Modai API
- **模型**: Stable Diffusion / DALL-E / Midjourney
- **工具**: Python + requests
- **图片处理**: Pillow

## 使用方法

### 1. 图生图（Modai API）

```python
# ❌ 错误做法（纯文生图）
client.text_to_image(prompt='生成小斑马...')

# ✅ 正确做法（图生图）
client.image_to_image(
    reference_image='zebra_ip_design_sheet.png',
    prompt='小斑马站姿拿平板电脑，橙色毛衣...',
    style_weight=0.8  # 保持原形象风格
)
```

### 2. Prompt 模板（图生图专用）

```
【参考图说明】
这是小斑马 AI 助手的 Character Design Sheet，包含正面/侧面/背面视图和表情变化。

【必须遵循的特征】
- 面部：圆润脸型，条纹少，五官精致，大眼睛
- 身体：瘦身材，手脚比例协调
- 服装：橙色高领毛衣
- 配色：黑白条纹 + 橙色

【参考图权重】
设置为 0.8，确保生成结果与参考图高度一致。

【本次生成需求】
[这里写具体场景，比如：小斑马站姿，手拿平板电脑，教室背景，温暖笑容]

【风格要求】
3D 卡通风格，柔和光照，暖色调，适合幼儿教育场景。
```

### 3. 品牌色方案（绿色系）

**斑马 AI 课官方配色**:
```python
color_palette = {
    "primary": "#00C853",    # 鲜绿色（品牌主色）
    "secondary": "#00E676",  # 亮绿色（辅助色）
    "accent": "#69F0AE",     # 浅绿色（强调色）
    "text": "#2E7D32"        # 深绿色（文字）
}
```

**渐变背景**:
```css
linear-gradient(135deg, #00C853 0%, #00E676 100%)
```

## 典型场景

### 场景 1: 小红书图文封面

```python
# 1. 准备人设图
reference_image = "zebra_ip_design_sheet.png"

# 2. 生成图片（图生图）
result = client.image_to_image(
    reference_image=reference_image,
    prompt="""
    【参考图说明】
    小斑马 AI 助手 Character Design Sheet

    【必须遵循的特征】
    - 圆润脸型、瘦身材、橙色毛衣
    
    【本次生成需求】
    小斑马坐在书桌前，手拿平板电脑，微笑表情，
    背景是温馨的儿童房间，有书架和玩具。
    
    【风格要求】
    3D 卡通风格，柔和光照，暖色调。
    """,
    style_weight=0.8,
    size="720x960"  # 小红书推荐尺寸
)

# 3. 保存图片
with open("cover.png", "wb") as f:
    f.write(result["image"])
```

### 场景 2: 视频封面/缩略图

```python
result = client.image_to_image(
    reference_image="zebra_ip_design_sheet.png",
    prompt="""
    小斑马站姿，手指向屏幕外，兴奋表情，
    背景是纯色（#00C853 绿色），
    右侧留白区域用于添加文字标题。
    """,
    style_weight=0.85,
    size="1280x720"  # 16:9 横屏
)
```

### 场景 3: 表情包批量生成

```python
expressions = [
    "开心笑",
    "疑惑",
    "思考",
    "累了",
    "惊讶",
    "得意"
]

for expr in expressions:
    result = client.image_to_image(
        reference_image="zebra_ip_design_sheet.png",
        prompt=f"""
        小斑马大头照，{expr}表情，
        纯色背景（#00C853），
        3D 卡通风格，Q 版设计。
        """,
        style_weight=0.9,  # 表情包需要高一致性
        size="512x512"
    )
    
    # 保存
    with open(f"emoji_{expr}.png", "wb") as f:
        f.write(result["image"])
```

## 适用范围

✅ **需要图生图的场景**:
- 小红书图文内容（需要小斑马形象）
- 视频封面/缩略图
- 表情包生成
- 海报/宣传物料
- 动画帧/数字人素材

❌ **可以纯文生图的例外**:
- 纯文字卡片（无角色）
- 背景/场景图
- 其他非 IP 相关内容

## 配置要求

### Modai API 配置

```python
# modai_client.py
api_key = "modai_YOUR_KEY"
ldap_user = "your_ldap_user"
base_url = "https://modai-api.example.com"
```

### 人设图资源

**小斑马 AI 助手人设图**:
- 文件: `zebra_ip_design_sheet.png`
- 位置: `~/.openclaw/workspace/zebra_ip_design_sheet.png`
- 特征: 圆润脸、瘦身体、大眼睛、橙色毛衣

**绿色背景头像**:
- 文件: `zebra_avatar_green.png`
- 规格: 纯色绿色背景（#00C853）
- 风格: 3D 卡通，正面大头照

## 参数说明

| 参数 | 类型 | 范围 | 说明 |
|------|------|------|------|
| reference_image | string | - | 人设图路径 |
| prompt | string | - | 生成描述（含参考图说明） |
| style_weight | float | 0.0-1.0 | 参考图权重（0.8-0.9 推荐） |
| size | string | - | 输出尺寸（如 "720x960"） |
| negative_prompt | string | - | 负面提示词（可选） |

**style_weight 建议值**:
- **0.7**: 宽松保持形象（允许较大变化）
- **0.8**: 标准保持形象（推荐）
- **0.9**: 严格保持形象（表情包、头像）
- **1.0**: 极度严格（几乎不变）

## 注意事项

- **人设图质量**: 必须是高质量 Character Design Sheet（多角度 + 表情）
- **Prompt 结构**: 必须包含"参考图说明"、"必须遵循的特征"、"本次生成需求"
- **风格权重**: 不要低于 0.7（否则形象差异过大）
- **批量生成**: 使用相同 reference_image + 调整 prompt
- **版权问题**: 确保人设图有使用权限

## 常见问题

**Q: 为什么每次生成的形象都不一样？**  
A: 可能是使用了纯文生图，必须改用图生图 + 人设图。

**Q: style_weight 设多少合适？**  
A: 一般场景 0.8，表情包/头像 0.9。

**Q: 可以用别人的人设图吗？**  
A: 不行，必须有版权或授权。

**Q: 如何生成多角度视图？**  
A: 在 prompt 中明确指定（"正面视图"、"侧面视图"），分别生成。

## 扩展能力

- [ ] 自动批量生成（多表情/多场景）
- [ ] 人设图管理系统（版本控制）
- [ ] 风格迁移（不同画风）
- [ ] 动画帧生成（连续动作）
- [ ] 3D 建模（从 2D 人设图生成 3D 模型）

---

**版本**: 1.0.0  
**最后更新**: 2026-03-11  
**状态**: ✅ 生产就绪
