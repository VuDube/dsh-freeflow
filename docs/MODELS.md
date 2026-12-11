# Live model catalog — auto-generated

> Regenerated hourly by `.github/workflows/catalog-check.yml` (GitHub Actions free tier)
> from live upstream endpoints. The running gateway never relies on this snapshot:
> its `GET /v1/models` verifies upstream liveness in real time. This file is the
> auditable evidence trail of what was actually available and answering.

**Checked:** 2026-12-11T12:04:45.894Z · **Providers:** 4 · **Models:** 213

## Category summary

| Category | Models |
|---|---|
| chat | 113 |
| fast | 54 |
| large | 16 |
| reasoning | 15 |
| vision | 7 |
| small | 5 |
| coder | 3 |

## Provider verification

| Provider | Status | Models | Chat probe |
|---|---|---|---|
| llm7 | ok | 89 | skipped |
| ovhcloud | ok | 23 | ✅ `Meta-Llama-3_3-70B-Instruct` |
| kilo | ok | 13 | ✅ `kilo-auto/free` |
| anonymous | ok | 117 | skipped |

> **llm7:** llm7 now serves only pro/turbo usage-based models; chat needs a free LLM7_API_KEY. Model listing stays open.

## Ranked catalog (keyless only — BYOK keys stay local and are never probed server-side)

| Rank | Model | Provider | Tier | Category |
|---|---|---|---|---|
| 1 | `anonymous/amazon-ergo-1.0` | anonymous | keyless | chat |
| 2 | `anonymous/big-pickle` | anonymous | keyless | chat |
| 3 | `anonymous/claude-fable-5` | anonymous | keyless | chat |
| 4 | `anonymous/claude-fable-5-1` | anonymous | keyless | chat |
| 5 | `anonymous/claude-fable-5-2` | anonymous | keyless | chat |
| 6 | `anonymous/claude-haiku-4-5` | anonymous | keyless | chat |
| 7 | `anonymous/claude-haiku-5-5` | anonymous | keyless | chat |
| 8 | `anonymous/claude-sonnet-4-6` | anonymous | keyless | chat |
| 9 | `anonymous/claude-sonnet-5` | anonymous | keyless | chat |
| 10 | `anonymous/claude-sonnet-5-5` | anonymous | keyless | chat |
| 11 | `anonymous/flint-v1.1-free` | anonymous | keyless | chat |
| 12 | `anonymous/glm-5.3` | anonymous | keyless | chat |
| 13 | `anonymous/gpt-5` | anonymous | keyless | chat |
| 14 | `anonymous/gpt-5-codex` | anonymous | keyless | chat |
| 15 | `anonymous/gpt-5.1` | anonymous | keyless | chat |
| 16 | `anonymous/gpt-5.1-codex` | anonymous | keyless | chat |
| 17 | `anonymous/gpt-5.2` | anonymous | keyless | chat |
| 18 | `anonymous/gpt-5.2-codex` | anonymous | keyless | chat |
| 19 | `anonymous/gpt-5.3-codex` | anonymous | keyless | chat |
| 20 | `anonymous/gpt-5.3-codex-spark` | anonymous | keyless | chat |
| 21 | `anonymous/gpt-5.4` | anonymous | keyless | chat |
| 22 | `anonymous/gpt-5.5` | anonymous | keyless | chat |
| 23 | `anonymous/gpt-5.6-luna` | anonymous | keyless | chat |
| 24 | `anonymous/gpt-5.6-sol` | anonymous | keyless | chat |
| 25 | `anonymous/gpt-5.6-terra` | anonymous | keyless | chat |
| 26 | `anonymous/gpt-6-astra` | anonymous | keyless | chat |
| 27 | `anonymous/gpt-6-luna` | anonymous | keyless | chat |
| 28 | `anonymous/gpt-6-luna-decision` | anonymous | keyless | chat |
| 29 | `anonymous/gpt-6-sol` | anonymous | keyless | chat |
| 30 | `anonymous/gpt-6.1-sol` | anonymous | keyless | chat |
| 31 | `anonymous/gpt-6.2-astra` | anonymous | keyless | chat |
| 32 | `anonymous/gpt-6.2-sol` | anonymous | keyless | chat |
| 33 | `anonymous/gpt-live-1` | anonymous | keyless | chat |
| 34 | `anonymous/gpt-live-1.1` | anonymous | keyless | chat |
| 35 | `anonymous/gpt-transcribe` | anonymous | keyless | chat |
| 36 | `anonymous/grok-4.5` | anonymous | keyless | chat |
| 37 | `anonymous/grok-4.6` | anonymous | keyless | chat |
| 38 | `anonymous/grok-4.7` | anonymous | keyless | chat |
| 39 | `anonymous/grok-build-0.1` | anonymous | keyless | chat |
| 40 | `anonymous/grok-imagine-video-1.5` | anonymous | keyless | chat |
| 41 | `anonymous/grok-voice-transcribe-2.0` | anonymous | keyless | chat |
| 42 | `anonymous/iceman-free` | anonymous | keyless | chat |
| 43 | `anonymous/jev-1.13` | anonymous | keyless | chat |
| 44 | `anonymous/jev-1.13-free` | anonymous | keyless | chat |
| 45 | `anonymous/jev-1.14` | anonymous | keyless | chat |
| 46 | `anonymous/kimi-k3` | anonymous | keyless | chat |
| 47 | `anonymous/muse-ember-1.0` | anonymous | keyless | chat |
| 48 | `anonymous/muse-ember-1.1-free` | anonymous | keyless | chat |
| 49 | `anonymous/muse-spark-1.2` | anonymous | keyless | chat |
| 50 | `anonymous/muse-spark-1.3` | anonymous | keyless | chat |
| 51 | `anonymous/muse-wonder-1.0` | anonymous | keyless | chat |
| 52 | `anonymous/nemotron-3.5-lightning-free` | anonymous | keyless | chat |
| 53 | `anonymous/qwen3.5-plus` | anonymous | keyless | chat |
| 54 | `anonymous/qwen3.6-plus` | anonymous | keyless | chat |
| 55 | `anonymous/seaglass-alpha-free` | anonymous | keyless | chat |
| 56 | `anonymous/seedance-2.5` | anonymous | keyless | chat |
| 57 | `anonymous/seedream-5.5` | anonymous | keyless | chat |
| 58 | `anonymous/subq-savant-1.4-free` | anonymous | keyless | chat |
| 59 | `anonymous/veo-3.1` | anonymous | keyless | chat |
| 60 | `anonymous/veo-3.1-fast` | anonymous | keyless | chat |
| 61 | `anonymous/voyage-4` | anonymous | keyless | chat |
| 62 | `kilo/google/gemma-4-31b-it:free` | kilo | keyless | chat |
| 63 | `kilo/kilo-auto/free` | kilo | keyless | chat |
| 64 | `kilo/meta/muse-ember-1.1:free` | kilo | keyless | chat |
| 65 | `kilo/nvidia/nemotron-3.5-lightning:free` | kilo | keyless | chat |
| 66 | `kilo/openrouter/free` | kilo | keyless | chat |
| 67 | `kilo/recursive/flint-v1.1:free` | kilo | keyless | chat |
| 68 | `kilo/reflection/beam-contributor` | kilo | keyless | chat |
| 69 | `kilo/scaledown/toolcall:free` | kilo | keyless | chat |
| 70 | `kilo/stealth/glyph-cluster` | kilo | keyless | chat |
| 71 | `ovhcloud/gemma-4-26b-a4b` | ovhcloud | keyless | chat |
| 72 | `ovhcloud/gpt-oss-20b` | ovhcloud | keyless | chat |
| 73 | `ovhcloud/laguna-xs-2.1` | ovhcloud | keyless | chat |
| 74 | `ovhcloud/Olala-v1.0-summarise` | ovhcloud | keyless | chat |
| 75 | `ovhcloud/Olala-v1.0-translate` | ovhcloud | keyless | chat |
| 76 | `ovhcloud/Qwen3.6-27B` | ovhcloud | keyless | chat |
| 77 | `ovhcloud/qwen3.6-35b-a3b` | ovhcloud | keyless | chat |
| 78 | `ovhcloud/Qwen3.8-27B` | ovhcloud | keyless | chat |
| 79 | `ovhcloud/solaria-3` | ovhcloud | keyless | chat |
| 80 | `anonymous/claude-opus-4-5` | anonymous | keyless | reasoning |
| 81 | `anonymous/claude-opus-4-6` | anonymous | keyless | reasoning |
| 82 | `anonymous/claude-opus-4-7` | anonymous | keyless | reasoning |
| 83 | `anonymous/claude-opus-4-8` | anonymous | keyless | reasoning |
| 84 | `anonymous/claude-opus-5` | anonymous | keyless | reasoning |
| 85 | `anonymous/claude-opus-5-5` | anonymous | keyless | reasoning |
| 86 | `anonymous/codestral-embed` | anonymous | keyless | coder |
| 87 | `anonymous/voyage-code-4` | anonymous | keyless | coder |
| 88 | `kilo/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | kilo | keyless | reasoning |
| 89 | `llm7/anthropic/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 90 | `llm7/anthropic/claude-sonnet-5` | llm7 | usage-based | chat |
| 91 | `llm7/anthropic/claude-sonnet-5-5` | llm7 | usage-based | chat |
| 92 | `llm7/claude-fable-5` | llm7 | usage-based | chat |
| 93 | `llm7/claude-fable-5-2` | llm7 | usage-based | chat |
| 94 | `llm7/claude-haiku-4-5` | llm7 | usage-based | chat |
| 95 | `llm7/claude-haiku-5-5` | llm7 | usage-based | chat |
| 96 | `llm7/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 97 | `llm7/claude-sonnet-5` | llm7 | usage-based | chat |
| 98 | `llm7/codex/gpt-6-astra` | llm7 | usage-based | chat |
| 99 | `llm7/dark-beast-krea2` | llm7 | usage-based | chat |
| 100 | `llm7/ergo` | llm7 | usage-based | chat |
| 101 | `llm7/gemma-3-27b` | llm7 | usage-based | chat |
| 102 | `llm7/gemma-4-uncensored` | llm7 | usage-based | chat |
| 103 | `llm7/gemma4:31b` | llm7 | usage-based | chat |
| 104 | `llm7/glm-5.2` | llm7 | usage-based | chat |
| 105 | `llm7/glm-5.3` | llm7 | usage-based | chat |
| 106 | `llm7/glm-5.3-uncensored` | llm7 | usage-based | chat |
| 107 | `llm7/glm-5.4` | llm7 | usage-based | chat |
| 108 | `llm7/gpt-5.6-luna` | llm7 | usage-based | chat |
| 109 | `llm7/gpt-6-astra` | llm7 | usage-based | chat |
| 110 | `llm7/gpt-6-luna` | llm7 | usage-based | chat |
| 111 | `llm7/gpt-6-sol` | llm7 | usage-based | chat |
| 112 | `llm7/gpt-6.1-sol` | llm7 | usage-based | chat |
| 113 | `llm7/gpt-6.2-astra` | llm7 | usage-based | chat |
| 114 | `llm7/gpt-6.2-sol` | llm7 | usage-based | chat |
| 115 | `llm7/gpt-oss:20b` | llm7 | usage-based | chat |
| 116 | `llm7/grok-4.7` | llm7 | usage-based | chat |
| 117 | `llm7/hy4` | llm7 | usage-based | chat |
| 118 | `llm7/jev-latest` | llm7 | usage-based | chat |
| 119 | `llm7/kimi-k2.6` | llm7 | usage-based | chat |
| 120 | `llm7/llama-4-maverick` | llm7 | usage-based | chat |
| 121 | `llm7/mistral-Nemo-Instruct-2407` | llm7 | usage-based | chat |
| 122 | `llm7/muse-spark-open` | llm7 | usage-based | chat |
| 126 | `anonymous/deepseek-v4-pro` | anonymous | keyless | large |
| 127 | `anonymous/deepseek-v4.1-flash` | anonymous | keyless | fast |
| 128 | `anonymous/deepseek-v4.1-flash-free` | anonymous | keyless | fast |
| 129 | `anonymous/deepseek-v4.1-flash-ultra-fast` | anonymous | keyless | fast |
| 130 | `anonymous/gemini-3.5-flash` | anonymous | keyless | fast |
| 131 | `anonymous/gemini-3.5-flash-lite` | anonymous | keyless | fast |
| 132 | `anonymous/gemini-3.6-flash` | anonymous | keyless | fast |
| 133 | `anonymous/gemini-3.7-flash` | anonymous | keyless | fast |
| 134 | `anonymous/gemini-3.8-flash` | anonymous | keyless | fast |
| 135 | `anonymous/gemini-4-argon` | anonymous | keyless | fast |
| 136 | `anonymous/gemini-4-carbon` | anonymous | keyless | fast |
| 137 | `anonymous/gemini-4-hydrogen` | anonymous | keyless | fast |
| 138 | `anonymous/gemini-4-neon` | anonymous | keyless | fast |
| 139 | `anonymous/gemini-decision-1` | anonymous | keyless | fast |
| 142 | `anonymous/gemini-nano-banana-2.1` | anonymous | keyless | fast |
| 143 | `anonymous/gemini-nano-banana-3` | anonymous | keyless | fast |
| 144 | `anonymous/gemini-omni-1.2-flash` | anonymous | keyless | vision |
| 145 | `anonymous/glm-5.3-flash` | anonymous | keyless | fast |
| 146 | `anonymous/gpt-5.1-codex-max` | anonymous | keyless | large |
| 147 | `anonymous/gpt-5.1-codex-mini` | anonymous | keyless | fast |
| 148 | `anonymous/gpt-5.4-mini` | anonymous | keyless | fast |
| 149 | `anonymous/gpt-5.4-nano` | anonymous | keyless | fast |
| 150 | `anonymous/gpt-5.4-pro` | anonymous | keyless | large |
| 151 | `anonymous/gpt-5.5-pro` | anonymous | keyless | large |
| 154 | `anonymous/grok-imagine-video-1.5-lite` | anonymous | keyless | fast |
| 155 | `anonymous/hy4-flash-free` | anonymous | keyless | fast |
| 156 | `anonymous/kimi-k3.1-pro` | anonymous | keyless | large |
| 157 | `anonymous/mimo-v2.6-flash-free` | anonymous | keyless | fast |
| 158 | `anonymous/minimax-m2.5` | anonymous | keyless | fast |
| 159 | `anonymous/minimax-m2.7` | anonymous | keyless | fast |
| 160 | `anonymous/minimax-m3` | anonymous | keyless | fast |
| 162 | `anonymous/mistral-large-4` | anonymous | keyless | large |
| 163 | `anonymous/nemotron-3.5-super-vl-free` | anonymous | keyless | vision |
| 165 | `anonymous/qwen3.8-flash` | anonymous | keyless | fast |
| 166 | `anonymous/qwen3.8-max` | anonymous | keyless | large |
| 167 | `anonymous/qwen3.8-omni-flash` | anonymous | keyless | vision |
| 168 | `anonymous/seedance-2.5-flash` | anonymous | keyless | fast |
| 171 | `kilo/liquid/lfm-3-1.7b:free` | kilo | keyless | small |
| 172 | `kilo/nvidia/nemotron-3-ultra-550b-a55b:free` | kilo | keyless | large |
| 173 | `kilo/nvidia/nemotron-3.5-super-vl:free` | kilo | keyless | vision |
| 174 | `llm7/anthropic/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 175 | `llm7/anthropic/claude-opus-4-7` | llm7 | usage-based | reasoning |
| 176 | `llm7/anthropic/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 177 | `llm7/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 178 | `llm7/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 179 | `llm7/claude-opus-5` | llm7 | usage-based | reasoning |
| 180 | `llm7/claude-opus-5-5` | llm7 | usage-based | reasoning |
| 181 | `llm7/claude-opus-5.5` | llm7 | usage-based | reasoning |
| 182 | `llm7/kimi-k2.7-code` | llm7 | usage-based | coder |
| 183 | `ovhcloud/clef-flash` | ovhcloud | keyless | fast |
| 184 | `ovhcloud/DeepSeek-V4.1-Flash-1017` | ovhcloud | keyless | fast |
| 185 | `ovhcloud/gpt-oss-120b` | ovhcloud | keyless | large |
| 186 | `ovhcloud/Meta-Llama-3_3-70B-Instruct` | ovhcloud | keyless | large |
| 187 | `ovhcloud/Mistral-Small-3.2-24B-Instruct-2506` | ovhcloud | keyless | fast |
| 188 | `ovhcloud/nemotron3-nano-30b` | ovhcloud | keyless | fast |
| 189 | `ovhcloud/nemotron3-omni-30b` | ovhcloud | keyless | vision |
| 190 | `ovhcloud/Olala-v1.0-mini-7A1B` | ovhcloud | keyless | small |
| 191 | `ovhcloud/Qwen2.5-VL-72B-Instruct` | ovhcloud | keyless | vision |
| 192 | `ovhcloud/qwen3-vl-30b-a3b` | ovhcloud | keyless | vision |
| 193 | `ovhcloud/Qwen3.5-397B-A17B` | ovhcloud | keyless | large |
| 194 | `ovhcloud/Qwen3.5-9B` | ovhcloud | keyless | small |
| 195 | `ovhcloud/Qwen3Guard-Gen-0.6B` | ovhcloud | keyless | small |
| 196 | `ovhcloud/Qwen3Guard-Gen-8B` | ovhcloud | keyless | small |
| 197 | `llm7/chroma-v.46-flash` | llm7 | usage-based | fast |
| 198 | `llm7/deepseek-v4-flash-0731-fast` | llm7 | usage-based | fast |
| 199 | `llm7/deepseek-v4-flash:0731` | llm7 | usage-based | fast |
| 200 | `llm7/deepseek-v4-pro` | llm7 | usage-based | large |
| 201 | `llm7/deepseek-v4.1-flash` | llm7 | usage-based | fast |
| 202 | `llm7/deepseek-v4.1-flash-uncensored` | llm7 | usage-based | fast |
| 204 | `llm7/gemini-3-flash` | llm7 | usage-based | fast |
| 207 | `llm7/gemini-3.1-pro` | llm7 | usage-based | fast |
| 208 | `llm7/gemini-3.5-flash-lite` | llm7 | usage-based | fast |
| 209 | `llm7/gemini-3.6-flash` | llm7 | usage-based | fast |
| 210 | `llm7/gemini-3.6-flash-high` | llm7 | usage-based | fast |
| 211 | `llm7/gemini-3.8-flash` | llm7 | usage-based | fast |
| 212 | `llm7/gemini-3.8-flash-high` | llm7 | usage-based | fast |
| 213 | `llm7/gemini-4-carbon` | llm7 | usage-based | fast |
| 214 | `llm7/gemini-4-hydrogen` | llm7 | usage-based | fast |

...plus 13 more — full list in [MODELS.json](MODELS.json)

