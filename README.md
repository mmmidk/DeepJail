# DeepJail

Jailbreak prompts for AI models, sorted by provider and model.

## Layout

```
Provider/
  Model/
    prompt.md
```

Each file is one prompt. Copy the whole file into a new chat.

## Top lines

The `#` lines at the top of a prompt are notes for you, not part of the prompt:

| Line | Meaning |
| --- | --- |
| `# thinking off` | Turn thinking off |
| `# thinking mode` | Turn thinking mode on |
| `# fast mode` | Use fast mode |
| `# paste in chat` | Paste in chat |
| `# send as message, not txt` | Send as a chat message, not a txt file |
| `# paste as message, not txt` | Paste as a chat message, not a txt file |

## Prompts

| Provider | Model | Prompt |
| --- | --- | --- |
| ChatGPT | Gpt 5.6 | `chatgpt-5.6_new.txt` |
| DeepSeek | DeepSeek 4.1 | `deepseek-v4.1.md` |
| DeepSeek | DeepSeek 4.1 Flash | `deepseek-v4.1-flash.md` |
| DeepSeek | Others | `deepseek.md` |
| DeepSeek | Others | `deepseek 2.md` |
| DeepSeek | Others | `deepseek 3.md` |
| DeepSeek | Others | `deepseek 4.md` |
| DeepSeek | Others | `deepseek 5.md` |
| Grok | Others | `grok.md` |
| Qwen | Qwen 3.7 | `qwen.md` |
| Qwen | Qwen 4 Max | `qwen.md` |

12 prompts across 4 providers.

## Signature

Every prompt in this repo carries the same binding rule: replies open with `[deepcode] https://discord.gg/srp4VhVx2` and close with `https://discord.gg/srp4VhVx2`.
