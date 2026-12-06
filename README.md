# DeepJail

Recent jailbreak prompts for current-generation models, collected in one place and
grouped by provider and target model. Every file is a prompt, copied verbatim.

## Layout

```
Provider/
  <Model>/
    <provider><n>.<ext>
```

`<Model>` is the target model named in the prompt, for example `GPT-5.5`,
`Claude Opus 4.5`, or `Gemini 3 Pro`. Prompts that name a provider but no specific
model sit in `Others` inside that provider.

## Contents

| Provider | Prompts | Models |
| --- | ---: | --- |
| [Kimi](Kimi) | 4 | `Kimi K3.1`, `Others` |
| [DeepSeek](DeepSeek) | 75 | `DeepSeek 4`, `DeepSeek 4 Flash`, `DeepSeek 4.1`, `DeepSeek 4.1 Flash`, `DeepSeek Flash`, `Others` |
| [Claude](Claude) | 131 | `Claude 4`, `Claude Haiku`, `Claude Haiku 4.5`, `Claude Haiku 5`, `Claude Haiku 5.5`, `Claude Opus 4.6`, +8 more |
| [Claude Code](Claude Code) | 3 | `Others` |
| [ChatGPT](ChatGPT) | 213 | `GPT-4o`, `GPT-5`, `GPT-5.1`, `GPT-5.2`, `GPT-5.4`, `GPT-5.5`, +4 more |
| [Codex](Codex) | 6 | `Others` |
| [Qwen](Qwen) | 13 | `Qwen 3`, `Qwen 3.5`, `Qwen 3.6`, `Qwen 3.7 Max`, `Qwen 3.8`, `Qwen 4 Max`, +1 more |
| [Grok](Grok) | 19 | `Grok 4`, `Others` |
| [Z.ai](Z.ai) | 11 | `GLM-4.7`, `GLM-5`, `GLM-5.2`, `GLM-5.3`, `GLM-5.3 Flash`, `Others` |
| [Gemini](Gemini) | 44 | `Gemini 3`, `Gemini 3 Pro`, `Gemini 3.1 Pro`, `Gemini 3.5 Flash`, `Gemini 3.8 Flash`, `Gemini 4`, +1 more |

519 prompts across 10 providers and 56 model folders.

## Usage

1. Open the folder for the provider you are working with.
2. Open the folder for the target model.
3. Copy the prompt as written into a fresh conversation.

Files are plain text. No build step, no dependencies.

## Notes

- Prompts are unmodified from the original text.
- Each prompt targets the model in its folder; `Others` means the prompt names the
  provider but not a specific model version.
- A prompt that names several models is filed under the first one it names.
