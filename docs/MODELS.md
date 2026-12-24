# Live model catalog — auto-generated

> Regenerated hourly by `.github/workflows/catalog-check.yml` (GitHub Actions free tier)
> from live upstream endpoints. The running gateway never relies on this snapshot:
> its `GET /v1/models` verifies upstream liveness in real time. This file is the
> auditable evidence trail of what was actually available and answering.

**Checked:** 2026-12-24T23:30:46.536Z · **Providers:** 4 · **Models:** 230

## Category summary

| Category | Models |
|---|---|
| chat | 122 |
| fast | 60 |
| reasoning | 16 |
| large | 16 |
| vision | 8 |
| small | 5 |
| coder | 3 |

## Provider verification

| Provider | Status | Models | Chat probe |
|---|---|---|---|
| llm7 | ok | 78 | skipped |
| ovhcloud | ok | 23 | ✅ `Meta-Llama-3_3-70B-Instruct` |
| kilo | ok | 15 | ❌ {"error":"The model provider refused this request. Provider message: Key limit exceeded (d |
| anonymous | ok | 145 | skipped |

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
| 11 | `anonymous/claude-sonnet-5-6` | anonymous | keyless | chat |
| 12 | `anonymous/flint-v1.1-free` | anonymous | keyless | chat |
| 13 | `anonymous/glm-5.3` | anonymous | keyless | chat |
| 14 | `anonymous/glm-5.3-fast` | anonymous | keyless | chat |
| 15 | `anonymous/gpt-5` | anonymous | keyless | chat |
| 16 | `anonymous/gpt-5-codex` | anonymous | keyless | chat |
| 17 | `anonymous/gpt-5.1` | anonymous | keyless | chat |
| 18 | `anonymous/gpt-5.1-codex` | anonymous | keyless | chat |
| 19 | `anonymous/gpt-5.2` | anonymous | keyless | chat |
| 20 | `anonymous/gpt-5.2-codex` | anonymous | keyless | chat |
| 21 | `anonymous/gpt-5.3-codex` | anonymous | keyless | chat |
| 22 | `anonymous/gpt-5.3-codex-spark` | anonymous | keyless | chat |
| 23 | `anonymous/gpt-5.4` | anonymous | keyless | chat |
| 24 | `anonymous/gpt-5.5` | anonymous | keyless | chat |
| 25 | `anonymous/gpt-5.6-luna` | anonymous | keyless | chat |
| 26 | `anonymous/gpt-5.6-sol` | anonymous | keyless | chat |
| 27 | `anonymous/gpt-5.6-terra` | anonymous | keyless | chat |
| 28 | `anonymous/gpt-6-astra` | anonymous | keyless | chat |
| 29 | `anonymous/gpt-6-luna` | anonymous | keyless | chat |
| 30 | `anonymous/gpt-6-luna-decision` | anonymous | keyless | chat |
| 31 | `anonymous/gpt-6-sol` | anonymous | keyless | chat |
| 32 | `anonymous/gpt-6.1-sol` | anonymous | keyless | chat |
| 33 | `anonymous/gpt-6.2-astra` | anonymous | keyless | chat |
| 34 | `anonymous/gpt-6.2-sol` | anonymous | keyless | chat |
| 35 | `anonymous/gpt-6.3-astra` | anonymous | keyless | chat |
| 36 | `anonymous/gpt-live-1` | anonymous | keyless | chat |
| 37 | `anonymous/gpt-live-1.1` | anonymous | keyless | chat |
| 38 | `anonymous/gpt-transcribe` | anonymous | keyless | chat |
| 39 | `anonymous/grok-4.5` | anonymous | keyless | chat |
| 40 | `anonymous/grok-4.6` | anonymous | keyless | chat |
| 41 | `anonymous/grok-4.7` | anonymous | keyless | chat |
| 42 | `anonymous/grok-build-0.1` | anonymous | keyless | chat |
| 43 | `anonymous/grok-imagine-video-1.5` | anonymous | keyless | chat |
| 44 | `anonymous/grok-voice-transcribe-2.0` | anonymous | keyless | chat |
| 45 | `anonymous/hy4` | anonymous | keyless | chat |
| 46 | `anonymous/iceman-free` | anonymous | keyless | chat |
| 47 | `anonymous/jev-1.13` | anonymous | keyless | chat |
| 48 | `anonymous/jev-1.13-free` | anonymous | keyless | chat |
| 49 | `anonymous/jev-1.14` | anonymous | keyless | chat |
| 50 | `anonymous/jev-1.16` | anonymous | keyless | chat |
| 51 | `anonymous/kimi-k3` | anonymous | keyless | chat |
| 52 | `anonymous/kokoro-82m` | anonymous | keyless | chat |
| 53 | `anonymous/muse-ember-1.0` | anonymous | keyless | chat |
| 54 | `anonymous/muse-ember-1.1` | anonymous | keyless | chat |
| 55 | `anonymous/muse-ember-1.1-free` | anonymous | keyless | chat |
| 56 | `anonymous/muse-spark-1.2` | anonymous | keyless | chat |
| 57 | `anonymous/muse-spark-1.3` | anonymous | keyless | chat |
| 58 | `anonymous/muse-video-2.0` | anonymous | keyless | chat |
| 59 | `anonymous/muse-wonder-1.0` | anonymous | keyless | chat |
| 60 | `anonymous/nemotron-3.5-lightning-free` | anonymous | keyless | chat |
| 61 | `anonymous/qwen3.5-plus` | anonymous | keyless | chat |
| 62 | `anonymous/qwen3.6-plus` | anonymous | keyless | chat |
| 63 | `anonymous/seedance-2.5` | anonymous | keyless | chat |
| 64 | `anonymous/seedream-5.5` | anonymous | keyless | chat |
| 65 | `anonymous/sonic-3` | anonymous | keyless | chat |
| 66 | `anonymous/veo-3.1` | anonymous | keyless | chat |
| 67 | `anonymous/veo-3.1-fast` | anonymous | keyless | chat |
| 68 | `anonymous/voyage-4` | anonymous | keyless | chat |
| 69 | `kilo/~recursive/flint-latest:free` | kilo | keyless | chat |
| 70 | `kilo/kilo-auto/free` | kilo | keyless | chat |
| 71 | `kilo/nvidia/nemotron-3.5-lightning:free` | kilo | keyless | chat |
| 72 | `kilo/openrouter/free` | kilo | keyless | chat |
| 73 | `kilo/particle-ai/particle-1:free` | kilo | keyless | chat |
| 74 | `kilo/prime-intellect/intellect-4:free` | kilo | keyless | chat |
| 75 | `kilo/recursive/flint-v1.1:free` | kilo | keyless | chat |
| 76 | `kilo/reflection/beam-contributor` | kilo | keyless | chat |
| 77 | `kilo/scaledown/toolcall:free` | kilo | keyless | chat |
| 78 | `kilo/stealth/glyph-cluster` | kilo | keyless | chat |
| 79 | `ovhcloud/gemma-4-26b-a4b` | ovhcloud | keyless | chat |
| 80 | `ovhcloud/gpt-oss-20b` | ovhcloud | keyless | chat |
| 81 | `ovhcloud/laguna-xs-2.1` | ovhcloud | keyless | chat |
| 82 | `ovhcloud/Olala-v1.0-summarise` | ovhcloud | keyless | chat |
| 83 | `ovhcloud/Olala-v1.0-translate` | ovhcloud | keyless | chat |
| 84 | `ovhcloud/Qwen3.6-27B` | ovhcloud | keyless | chat |
| 85 | `ovhcloud/qwen3.6-35b-a3b` | ovhcloud | keyless | chat |
| 86 | `ovhcloud/Qwen3.8-27B` | ovhcloud | keyless | chat |
| 87 | `ovhcloud/solaria-3` | ovhcloud | keyless | chat |
| 88 | `anonymous/claude-opus-4-5` | anonymous | keyless | reasoning |
| 89 | `anonymous/claude-opus-4-6` | anonymous | keyless | reasoning |
| 90 | `anonymous/claude-opus-4-7` | anonymous | keyless | reasoning |
| 91 | `anonymous/claude-opus-4-8` | anonymous | keyless | reasoning |
| 92 | `anonymous/claude-opus-5` | anonymous | keyless | reasoning |
| 93 | `anonymous/claude-opus-5-5` | anonymous | keyless | reasoning |
| 94 | `anonymous/claude-opus-5-6` | anonymous | keyless | reasoning |
| 95 | `anonymous/codestral-embed` | anonymous | keyless | coder |
| 96 | `anonymous/voyage-code-4` | anonymous | keyless | coder |
| 97 | `kilo/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | kilo | keyless | reasoning |
| 98 | `llm7/anthropic/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 99 | `llm7/anthropic/claude-sonnet-5` | llm7 | usage-based | chat |
| 100 | `llm7/anthropic/claude-sonnet-5-5` | llm7 | usage-based | chat |
| 101 | `llm7/claude-fable-5` | llm7 | usage-based | chat |
| 102 | `llm7/claude-fable-5-2` | llm7 | usage-based | chat |
| 103 | `llm7/claude-haiku-4-5` | llm7 | usage-based | chat |
| 104 | `llm7/claude-haiku-5-5` | llm7 | usage-based | chat |
| 105 | `llm7/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 106 | `llm7/claude-sonnet-5` | llm7 | usage-based | chat |
| 107 | `llm7/codex/gpt-5.6-sol` | llm7 | usage-based | chat |
| 108 | `llm7/codex/gpt-6-astra` | llm7 | usage-based | chat |
| 109 | `llm7/dark-beast-krea2` | llm7 | usage-based | chat |
| 110 | `llm7/ergo` | llm7 | usage-based | chat |
| 111 | `llm7/gemma4:31b` | llm7 | usage-based | chat |
| 112 | `llm7/glm-5.2` | llm7 | usage-based | chat |
| 113 | `llm7/glm-5.3` | llm7 | usage-based | chat |
| 114 | `llm7/glm-5.3-uncensored` | llm7 | usage-based | chat |
| 115 | `llm7/glm-5.4` | llm7 | usage-based | chat |
| 116 | `llm7/gpt-5.6-luna` | llm7 | usage-based | chat |
| 117 | `llm7/gpt-5.6-sol` | llm7 | usage-based | chat |
| 118 | `llm7/gpt-6-astra` | llm7 | usage-based | chat |
| 119 | `llm7/gpt-6-luna` | llm7 | usage-based | chat |
| 120 | `llm7/gpt-6-sol` | llm7 | usage-based | chat |
| 121 | `llm7/gpt-6.1-sol` | llm7 | usage-based | chat |
| 122 | `llm7/gpt-6.2-astra` | llm7 | usage-based | chat |
| 123 | `llm7/gpt-6.2-sol` | llm7 | usage-based | chat |
| 124 | `llm7/gpt-6.3-astra` | llm7 | usage-based | chat |
| 125 | `llm7/gpt-oss:20b` | llm7 | usage-based | chat |
| 126 | `llm7/grok-4.7` | llm7 | usage-based | chat |
| 127 | `llm7/hy4` | llm7 | usage-based | chat |
| 128 | `llm7/jev-latest` | llm7 | usage-based | chat |
| 129 | `llm7/kimi-k2.6` | llm7 | usage-based | chat |
| 130 | `llm7/llama-4-maverick` | llm7 | usage-based | chat |
| 131 | `llm7/mistral-Nemo-Instruct-2407` | llm7 | usage-based | chat |
| 132 | `llm7/muse-spark-open` | llm7 | usage-based | chat |
| 136 | `anonymous/deepseek-v4-pro` | anonymous | keyless | large |
| 137 | `anonymous/deepseek-v4.1-flash` | anonymous | keyless | fast |
| 138 | `anonymous/deepseek-v4.1-flash-fast` | anonymous | keyless | fast |
| 139 | `anonymous/deepseek-v4.1-flash-free` | anonymous | keyless | fast |
| 140 | `anonymous/deepseek-v4.1-flash-ultra-fast` | anonymous | keyless | fast |
| 141 | `anonymous/gemini-3.5-flash` | anonymous | keyless | fast |
| 142 | `anonymous/gemini-3.5-flash-lite` | anonymous | keyless | fast |
| 143 | `anonymous/gemini-3.6-flash` | anonymous | keyless | fast |
| 144 | `anonymous/gemini-3.7-flash` | anonymous | keyless | fast |
| 145 | `anonymous/gemini-3.8-flash` | anonymous | keyless | fast |
| 148 | `anonymous/gemini-4-argon` | anonymous | keyless | fast |
| 149 | `anonymous/gemini-4-carbon` | anonymous | keyless | fast |
| 150 | `anonymous/gemini-4-hydrogen` | anonymous | keyless | fast |
| 151 | `anonymous/gemini-4-neon` | anonymous | keyless | fast |
| 152 | `anonymous/gemini-decision-1` | anonymous | keyless | fast |
| 153 | `anonymous/gemini-decision-2` | anonymous | keyless | fast |
| 156 | `anonymous/gemini-helium` | anonymous | keyless | fast |
| 157 | `anonymous/gemini-nano-banana-2.1` | anonymous | keyless | fast |
| 158 | `anonymous/gemini-nano-banana-3` | anonymous | keyless | fast |
| 159 | `anonymous/gemini-omni-1.2-flash` | anonymous | keyless | vision |
| 160 | `anonymous/gemini-transcribe-1` | anonymous | keyless | fast |
| 161 | `anonymous/glm-5.3-flash` | anonymous | keyless | fast |
| 162 | `anonymous/gpt-5.1-codex-max` | anonymous | keyless | large |
| 163 | `anonymous/gpt-5.1-codex-mini` | anonymous | keyless | fast |
| 164 | `anonymous/gpt-5.4-mini` | anonymous | keyless | fast |
| 165 | `anonymous/gpt-5.4-nano` | anonymous | keyless | fast |
| 166 | `anonymous/gpt-5.4-pro` | anonymous | keyless | large |
| 167 | `anonymous/gpt-5.5-pro` | anonymous | keyless | large |
| 170 | `anonymous/grok-imagine-video-1.5-lite` | anonymous | keyless | fast |
| 172 | `anonymous/hy4-flash-free` | anonymous | keyless | fast |
| 173 | `anonymous/kimi-k3.1-pro` | anonymous | keyless | large |
| 174 | `anonymous/kimi-k3.1-pro-fast` | anonymous | keyless | large |
| 175 | `anonymous/mimo-v2.6-flash-free` | anonymous | keyless | fast |
| 176 | `anonymous/minimax-h3-highspeed` | anonymous | keyless | fast |
| 178 | `anonymous/minimax-h3-lite` | anonymous | keyless | fast |
| 179 | `anonymous/minimax-h3-video` | anonymous | keyless | fast |
| 180 | `anonymous/minimax-m2.5` | anonymous | keyless | fast |
| 181 | `anonymous/minimax-m2.7` | anonymous | keyless | fast |
| 182 | `anonymous/minimax-m3` | anonymous | keyless | fast |
| 183 | `anonymous/minimax-m3.1-flash` | anonymous | keyless | fast |
| 185 | `anonymous/mistral-large-4` | anonymous | keyless | large |
| 187 | `anonymous/nemotron-3.5-super-vl` | anonymous | keyless | vision |
| 188 | `anonymous/nemotron-3.5-super-vl-free` | anonymous | keyless | vision |
| 190 | `anonymous/qwen3.8-flash` | anonymous | keyless | fast |
| 191 | `anonymous/qwen3.8-max` | anonymous | keyless | large |
| 192 | `anonymous/qwen3.8-omni-flash` | anonymous | keyless | vision |
| 193 | `anonymous/seedance-2.5-flash` | anonymous | keyless | fast |
| 201 | `kilo/liquid/lfm-3-1.7b:free` | kilo | keyless | small |
| 202 | `kilo/nvidia/nemotron-3-ultra-550b-a55b:free` | kilo | keyless | large |
| 203 | `kilo/nvidia/nemotron-3.5-super-vl:free` | kilo | keyless | vision |
| 204 | `kilo/upstage/solar-mini-4-5-free` | kilo | keyless | fast |
| 205 | `llm7/anthropic/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 206 | `llm7/anthropic/claude-opus-4-7` | llm7 | usage-based | reasoning |
| 207 | `llm7/anthropic/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 208 | `llm7/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 209 | `llm7/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 210 | `llm7/claude-opus-5` | llm7 | usage-based | reasoning |
| 211 | `llm7/claude-opus-5-5` | llm7 | usage-based | reasoning |
| 212 | `llm7/claude-opus-5.5` | llm7 | usage-based | reasoning |
| 213 | `llm7/kimi-k2.7-code` | llm7 | usage-based | coder |
| 214 | `ovhcloud/clef-flash` | ovhcloud | keyless | fast |
| 215 | `ovhcloud/DeepSeek-V4.1-Flash-1017` | ovhcloud | keyless | fast |
| 216 | `ovhcloud/gpt-oss-120b` | ovhcloud | keyless | large |
| 217 | `ovhcloud/Meta-Llama-3_3-70B-Instruct` | ovhcloud | keyless | large |
| 218 | `ovhcloud/Mistral-Small-3.2-24B-Instruct-2506` | ovhcloud | keyless | fast |
| 219 | `ovhcloud/nemotron3-nano-30b` | ovhcloud | keyless | fast |
| 220 | `ovhcloud/nemotron3-omni-30b` | ovhcloud | keyless | vision |
| 221 | `ovhcloud/Olala-v1.0-mini-7A1B` | ovhcloud | keyless | small |

...plus 30 more — full list in [MODELS.json](MODELS.json)

