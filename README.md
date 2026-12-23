# kai

放 Claude Code 技能的仓库。

| 技能 | 用途 | 来源 |
| --- | --- | --- |
| [hypit](.claude/skills/hypit) | 让 AI 助手制作和复刻视频 | [hypit-ai/hypit](https://github.com/hypit-ai/hypit)，提交 11ddf34（2026-12-09），未修改 |
| [voicestudio](.claude/skills/voicestudio) | 用 VoiceStudio 做配音、转写和翻译配音 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)，提交 29723d6（2026-12-23），未修改 |

## 怎么用

1. 在 Claude Code 里打开这个仓库，输入 `/hypit`。
2. 第一次使用要另外安装 Hypit 程序（需要 Node.js 22.15 或更新）：`npm install --global @hypit/hypit`
3. 用到 AI 生成画面或声音时，要接自己的模型服务，费用另计。

voicestudio 要先在电脑上装好并打开 VoiceStudio 软件，输入 `/voicestudio` 使用。

## 授权

hypit 按它自己的授权条款提供，见 [LICENSE](.claude/skills/hypit/LICENSE)。不能拿它转卖，也不能做成对外提供的服务。

voicestudio 按 AGPL-3.0 提供，见 [LICENSE](.claude/skills/voicestudio/LICENSE)。软件默认的 OmniVoice 声音模型只限非商业用途，店里的广告配音不要用它。
