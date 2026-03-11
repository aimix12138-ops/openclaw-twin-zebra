# Video Marketing Skill

**用途**: 自动化生成 AI 视频营销素材（TikTok/抖音/小红书）

## 功能

- ✅ AI 脚本生成（基于产品特性和目标受众）
- ✅ 中文 TTS 配音（MiniMax API）
- ✅ 自动字幕生成（SRT 格式）
- ✅ 字幕烧录（Pillow + MoviePy 方案）
- ✅ 视频合成（FFmpeg，H.264 + AAC）
- ✅ 竖屏优化（9:16 比例，适配手机）

## 技术栈

- **框架**: FireRed-OpenStoryline（完整 MCP 架构）
- **TTS**: MiniMax Speech-02-HD
- **字幕**: Pillow 渲染 + MoviePy 叠加
- **视频**: FFmpeg
- **字体**: 思源黑体 Bold（中文优化）

## 工作流程

1. **脚本生成** (<2s)
   - 输入: 产品特性、目标受众、视频长度
   - 输出: 结构化脚本（开场 + 痛点 + 方案 + CTA）

2. **字幕生成** (<1s)
   - 根据音频时长自动分段
   - 生成 SRT 格式字幕

3. **TTS 配音** (30-60s)
   - 调用 MiniMax API
   - 自动处理 PCM → WAV 转换

4. **视频渲染** (2-5m)
   - 素材拼接
   - 字幕烧录（白字黑边）
   - 编码导出

**总耗时**: 5-7 分钟

## 输出规格

- **分辨率**: 720×1280 (9:16 竖屏)
- **帧率**: 30 fps
- **编码**: H.264 (视频) + AAC (音频)
- **字幕**: 思源黑体 Bold，白色文字 + 黑色描边
- **大小**: 约 4-5 MB（23 秒视频）

## 配置要求

### MiniMax TTS 配置

```toml
[tts.minimax]
api_key = "sk-api-YOUR_KEY"
model = "speech-02-hd"
voice_id = "default"  # 甜美女声，适合幼教
```

### FFmpeg 依赖

```bash
# macOS
brew install ffmpeg

# Linux
sudo apt install ffmpeg
```

### Python 依赖

```bash
pip install moviepy pillow requests
```

## 使用示例

```python
from video_marketing import generate_video

# 生成视频
result = generate_video(
    product="斑马AI课",
    audience="3-6岁家长",
    length=20,  # 秒
    script_style="痛点共鸣"
)

print(f"视频已生成: {result['output_path']}")
```

## 字幕方案对比

| 方案 | 工具 | 优点 | 缺点 |
|------|------|------|------|
| FFmpeg ass 滤镜 | libass | 功能完整 | ❌ macOS 无 libass |
| FFmpeg mov_text | 原生 | macOS 可用 | ⚠️ 样式有限 |
| **Pillow + MoviePy** | **PIL + Python** | ✅ 完全控制，软烧录 | Python 依赖 |

**推荐**: Pillow + MoviePy（官方方案，跨平台兼容）

## 注意事项

- **macOS**: FFmpeg 默认无 libass，必须使用 Pillow 方案
- **字体**: 确保系统有思源黑体，或指定其他中文字体
- **API Key**: MiniMax TTS 需要有效的 API Key
- **素材**: 视频素材需提前准备（或使用 Conan API 生成）

## 文件位置

```
FireRed-OpenStoryline/
├── outputs/
│   └── [project_name]/
│       ├── script.txt          # AI 生成脚本
│       ├── voiceover.wav       # TTS 配音
│       ├── subtitles.srt       # 字幕文件
│       └── final.mp4           # 最终视频
├── config.toml                 # 配置文件
└── src/open_storyline/         # 核心代码
```

## 性能指标

| 步骤 | 时间 | 状态 |
|------|------|------|
| 脚本生成 | <2s | ✅ |
| 字幕生成 | <1s | ✅ |
| TTS 配音 | 30-60s | ✅ |
| 视频渲染 | 2-5m | ✅ |
| **总计** | **5-7m** | **✅** |

## 扩展能力

- [ ] 批量生成（不同文案/配音）
- [ ] A/B 测试（字幕样式/位置）
- [ ] 多语言支持（英文 TTS）
- [ ] 自动配乐（背景音乐）
- [ ] 场景识别（自动选素材）

---

**版本**: 1.0.0  
**最后更新**: 2026-03-11  
**状态**: ✅ 生产就绪
