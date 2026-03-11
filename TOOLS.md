# TOOLS.md - 本地笔记

Skills 定义工具_如何_工作。这个文件是你的_具体情况_ — 对你的设置独特的东西。

## 这里放什么

像这样的东西：

- 常用 API Key 和配置
- SSH 主机和别名
- TTS 的首选语音
- 扬声器/房间名称
- 设备昵称
- 任何环境特定的东西

## 示例配置

### TTS 配置

**MiniMax（中文 TTS）**
- API: MiniMax Speech-02-HD
- 首选语音: "default"（甜美女声，适合幼教）
- 用途: 视频配音、故事讲述

### 图片/视频生成

**Modai API**
- 用途: AI 图片生成（Image-to-Image）
- 特点: 支持人设图参考、风格权重控制

**Conan API**
- URL: `https://conan-modai-studio.zhenguanyu.com/conan-modai-studio/api/files/upload`
- 用途: 文件上传（图片/视频素材）

### 视频制作

**FireRed-OpenStoryline**
- 路径: `~/.openclaw/workspace/FireRed-OpenStoryline/`
- 用途: AI 视频生成（脚本→配音→字幕→渲染）
- 特点: Pillow 字幕烧录、MCP 架构

### 小红书自动化

**Spider_XHS**
- 用途: 数据采集（用户评价、热门帖子）
- 需要: Cookie 配置

**自动发布系统**
- 路径: `xiaohongshu_research/xiaohongshu_publisher/`
- 功能: 内容生成 + 卡片设计 + 自动发布

### 飞书协作

**主要功能**
- 文档读写（feishu_doc）
- Bitable 数据管理（feishu_bitable_*）
- Wiki 导航（feishu_wiki）
- 云盘操作（feishu_drive）

## 为什么分开？

Skills 是共享的。你的设置是你的。分开它们意味着你可以更新 skills 而不丢失你的笔记，分享 skills 而不泄露你的基础设施。

---

添加任何对你的工作有帮助的东西。这是你的速查表。
