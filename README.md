# Gemini 英语口语助手

这是一个基于 Google Gemini AI 的英语口语练习助手，它能实时识别你的英语发音，提供即时反馈和纠正建议。

Make by [Box](https://x.com/boxmrchen)

## 功能特点

- 🎤 实时语音识别
- 🤖 AI 驱动的发音评估
- 📝 语法纠正
- 🔄 情景对话练习
- 🎯 针对性发音指导
- 💡 智能场景切换

## 系统要求

- Python 3.11+ (必须)
- 麦克风设备
- 网络连接

## 前置依赖

需要一个 Gemini的API Key，这个API Key每天免费四百万次，足够使用了。

到这个页面 [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) 生成即可。

## 安装

1. 克隆仓库：
```bash
git clone https://github.com/nishuzumi/gemini-teacher.git
cd gemini-teacher
```

2. 创建并激活虚拟环境（推荐）：
```bash
python -m venv .venv
source .venv/bin/activate  # Unix/macOS
# 或
.venv\Scripts\activate  # Windows
```

3. 安装依赖：

在安装 Python 依赖前，请先安装以下系统依赖：

- Windows: 无需额外安装
- macOS: `brew install portaudio`
- Ubuntu/Debian: `sudo apt-get install portaudio19-dev python3-pyaudio`

```bash
pip install -r requirements.txt
```

## 使用方法

1. 设定环境
新建一份 `.env` 文件，将`.env.example` 内容复制过去，然后修改。

如果你需要设定代理，请填写 `HTTP_PROXY`，例如 `HTTP_PROXY=http://127.0.0.1:7890`

`GOOGLE_API_KEY` 填写谷歌Gemini的API Key
### 开启语音功能
这个功能按需开启，`ELEVENLABS_API_KEY` 是语音功能的API KEY。

获取方式：
- 打开网站 [https://elevenlabs.io/](https://try.elevenlabs.io/2oulemau2lxk)
- 点击右上角的Try for free，进行注册，有免费的1000个额度
- 到个人设置中，生成API Key填入即可

```bash
python starter.py
```

2. 按照提示说出英语句子
3. 等待 AI 助手的反馈
4. 根据反馈改进发音

## 交互说明

- 🎤 : 正在录音
- ♻️ : 正在处理
- 🤖 : AI 反馈

## 许可证

MIT

本仓库是 [nishuzumi/gemini-teacher](https://github.com/nishuzumi/gemini-teacher) 的 fork。上游仓库和本 fork 原本都没有 LICENSE 文件，README 中只写了“MIT”，没有许可证原文，也没有版权声明。上游内容保持不变，其权利仍归原作者所有。本 fork 中由 yknothing 拥有的修改和新增内容采用 MIT + NO CLAUDE License (MITNC-1.0)，详见 [LICENSE](LICENSE)。

## 贡献

欢迎提交 Issue 和 Pull Request！

**重要提示：** 本项目是独立维护的版本，请将PR提交到 `yknothing/speakup` 仓库，而不是上游的原始仓库。

详细的贡献指南请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 快速开始贡献

1. Fork 本仓库（`yknothing/speakup`）
2. 创建您的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建Pull Request（**确保目标仓库是 `yknothing/speakup`**）
