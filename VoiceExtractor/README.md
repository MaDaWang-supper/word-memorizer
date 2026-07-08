# VoiceExtractor - 语音合成提取模块

从 DesktopVoc 桌面背单词软件中提取的语音合成技术模块。

## 目录结构

```
VoiceExtractor/
├── SpeechService.cs      # 语音服务核心类
├── VoiceExtractor.csproj # .NET项目配置文件
├── DotNetSpeech.dll      # 语音引擎依赖（需手动复制）
└── README.md             # 使用说明
```

## 前置准备

### 1. 获取 DotNetSpeech.dll

请从 DesktopVoc 安装目录复制 `DotNetSpeech.dll` 到本目录：

源路径：`D:\DesktopVoc\DotNetSpeech.dll`
目标路径：`D:\桌面\背单词本地py\WordMemorizer\VoiceExtractor\DotNetSpeech.dll`

### 2. 系统要求

- Windows 系统（需安装 Microsoft Speech API）
- .NET Framework 4.8 或更高版本
- 系统需安装语音包：
  - Microsoft Zira Desktop - English (United States)
  - Microsoft Huihui Desktop - Chinese (Simplified)

## 使用方法

### C# 调用示例

```csharp
using VoiceExtractor;

// 创建语音服务实例
var speech = new SpeechService();

// 获取可用语音列表
var voices = speech.GetAvailableVoices();
foreach (var voice in voices)
{
    Console.WriteLine($"{voice.Name} - {voice.Language}");
}

// 设置英语语音并朗读
speech.SetVoiceByLanguage("EN-US");
speech.Volume = 100;
speech.Rate = 0;
speech.Speak("Hello, this is a text to speech test.");

// 设置中文语音并朗读
speech.SetVoiceByLanguage("ZH-CN");
speech.Speak("你好，这是一个语音合成测试。");

// 异步朗读
speech.SpeakAsync("异步朗读中...");

// 暂停/恢复/停止
speech.Pause();
speech.Resume();
speech.Stop();

// 释放资源
speech.Dispose();
```

### 接口说明

#### SpeechService 类

| 方法/属性 | 说明 |
|-----------|------|
| `GetAvailableVoices()` | 获取系统中所有可用的语音包 |
| `SetVoice(VoiceInfo)` | 设置当前使用的语音 |
| `SetVoiceByLanguage(string)` | 通过语言代码设置语音（如 "EN-US", "ZH-CN"） |
| `Speak(string)` | 同步朗读文本 |
| `SpeakAsync(string)` | 异步朗读文本 |
| `Pause()` | 暂停朗读 |
| `Resume()` | 恢复朗读 |
| `Stop()` | 停止朗读 |
| `Volume` | 音量属性（0-100） |
| `Rate` | 语速属性（-10 到 10） |
| `Dispose()` | 释放资源 |

#### VoiceInfo 类

| 属性 | 类型 | 说明 |
|------|------|------|
| `Id` | string | 语音包唯一标识 |
| `Name` | string | 语音包名称 |
| `Language` | string | 语言描述 |
| `Token` | ISpObjectToken | 语音包令牌 |

## 编译运行

```bash
# 进入目录
cd D:\桌面\背单词本地py\WordMemorizer\VoiceExtractor

# 编译项目
dotnet build

# 输出路径
# bin/Debug/net48/VoiceExtractor.dll
```

## 在 Python 中调用

由于本模块是 .NET 类库，可以使用 Python 的 `pythonnet` 库进行调用：

```python
import clr
import sys

# 添加程序集路径
sys.path.append(r"D:\桌面\背单词本地py\WordMemorizer\VoiceExtractor")

# 加载程序集
clr.AddReference("VoiceExtractor")
clr.AddReference("DotNetSpeech")

from VoiceExtractor import SpeechService

# 使用语音服务
speech = SpeechService()
speech.SetVoiceByLanguage("EN-US")
speech.Speak("Hello from Python!")
speech.Dispose()
```

## 技术原理

本模块基于 **Microsoft Speech API (SAPI)** 实现：

```
文本输入 → DotNetSpeech.SpVoiceClass → Windows SAPI → 系统语音包 → 音频输出
```

支持的语音包：
- Microsoft Zira Desktop - 英语（美国）
- Microsoft Huihui Desktop - 中文（简体）
- Microsoft David Desktop - 英语（美国）
- Microsoft Luna - 西班牙语
