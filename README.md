# 📖 单词本 - 离线版

一个纯前端实现的离线背单词工具，无需服务器，双击 HTML 文件即可使用。支持语音朗读、错题复习、学习进度统计等功能。

## ✨ 功能特性

- **完全离线** - 无需网络，打开即用
- **语音朗读** - 集成 .NET 语音合成模块，支持英/中文朗读
- **智能记忆** - 基于艾宾浩斯遗忘曲线的复习算法
- **错题本** - 自动记录易错单词，针对性强化
- **学习统计** - 实时展示学习进度和掌握情况
- **跨平台** - 任何支持现代浏览器的设备均可运行

## 📁 项目结构

```
├── word_memorizer.html      # 主程序（核心页面）
├── words_data.js            # 单词数据
├── sql/
│   └── ecdict.csv           # 简明英汉词典数据（需自行下载）
└── VoiceExtractor/          # C# 语音合成模块
    ├── SpeechService.cs     # 语音服务核心类
    ├── VoiceExtractor.csproj
    ├── python_example.py    # Python 调用示例
    └── README.md            # 语音模块使用说明
```

## 🚀 快速开始

### 1. 直接使用（无需语音）

直接在浏览器中打开 `word_memorizer.html` 即可开始背单词。

### 2. 使用语音朗读功能（Windows）

语音功能需要额外配置 .NET 语音合成模块：

1. 确保系统已安装 Microsoft Speech API 和对应语音包
2. 进入 `VoiceExtractor/` 目录，按其中的 [README](./VoiceExtractor/README.md) 配置
3. 通过 `pythonnet` 在 Python 中调用，或直接在 C# 环境中使用

## 📊 词典数据

本项目使用 ECDICT 简明英汉词典数据。由于数据文件较大（约 64MB），未包含在仓库中。

**获取方式：**
- 从 [Releases](../../releases) 页面下载 `ecdict.csv`
- 或自行从 [skywind3000/ECDICT](https://github.com/skywind3000/ECDICT) 获取

将下载的 `ecdict.csv` 放入 `sql/` 目录即可。

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | HTML5, CSS3, JavaScript (Vanilla) |
| 语音合成 | C# / .NET Framework + Microsoft SAPI |
| 数据存储 | 浏览器 LocalStorage |
| 词典数据 | ECDICT 简明英汉词典 |

## 📝 注意事项

- 推荐使用 Chrome / Edge 浏览器获得最佳体验
- 语音合成功能目前仅支持 Windows 系统
- 学习进度保存在浏览器本地，清除浏览器数据会丢失

## 📄 许可证

MIT License
