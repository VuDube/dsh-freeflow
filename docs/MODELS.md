# Live model catalog — auto-generated

> Regenerated hourly by `.github/workflows/catalog-check.yml` (GitHub Actions free tier)
> from live upstream endpoints. The running gateway never relies on this snapshot:
> its `GET /v1/models` verifies upstream liveness in real time. This file is the
> auditable evidence trail of what was actually available and answering.

**Checked:** 2026-12-09T14:58:16.776Z · **Providers:** 4 · **Models:** 195

## Category summary

| Category | Models |
|---|---|
| chat | 108 |
| fast | 51 |
| reasoning | 15 |
| large | 13 |
| vision | 4 |
| coder | 3 |
| small | 1 |

## Provider verification

| Provider | Status | Models | Chat probe |
|---|---|---|---|
| llm7 | ok | 92 | skipped |
| ovhcloud | empty | 0 | skipped |
| kilo | ok | 14 | ✅ `kilo-auto/free` |
| anonymous | ok | 116 | skipped |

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
| 11 | `anonymous/flint-40b-free` | anonymous | keyless | chat |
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
| 57 | `anonymous/subq-savant-1.4-free` | anonymous | keyless | chat |
| 58 | `anonymous/veo-3.1` | anonymous | keyless | chat |
| 59 | `anonymous/veo-3.1-fast` | anonymous | keyless | chat |
| 60 | `anonymous/voyage-4` | anonymous | keyless | chat |
| 61 | `kilo/google/gemma-4-31b-it:free` | kilo | keyless | chat |
| 62 | `kilo/kilo-auto/free` | kilo | keyless | chat |
| 63 | `kilo/meta/muse-ember-1.1:free` | kilo | keyless | chat |
| 64 | `kilo/nvidia/nemotron-3.5-lightning:free` | kilo | keyless | chat |
| 65 | `kilo/openrouter/free` | kilo | keyless | chat |
| 66 | `kilo/particle-ai/particle-1:free` | kilo | keyless | chat |
| 67 | `kilo/recursive/flint-v1.1:free` | kilo | keyless | chat |
| 68 | `kilo/reflection/beam-contributor` | kilo | keyless | chat |
| 69 | `kilo/scaledown/toolcall:free` | kilo | keyless | chat |
| 70 | `kilo/stealth/glyph-cluster` | kilo | keyless | chat |
| 71 | `anonymous/claude-opus-4-5` | anonymous | keyless | reasoning |
| 72 | `anonymous/claude-opus-4-6` | anonymous | keyless | reasoning |
| 73 | `anonymous/claude-opus-4-7` | anonymous | keyless | reasoning |
| 74 | `anonymous/claude-opus-4-8` | anonymous | keyless | reasoning |
| 75 | `anonymous/claude-opus-5` | anonymous | keyless | reasoning |
| 76 | `anonymous/claude-opus-5-5` | anonymous | keyless | reasoning |
| 77 | `anonymous/codestral-embed` | anonymous | keyless | coder |
| 78 | `anonymous/voyage-code-4` | anonymous | keyless | coder |
| 79 | `kilo/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | kilo | keyless | reasoning |
| 80 | `llm7/anthropic/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 81 | `llm7/anthropic/claude-sonnet-5` | llm7 | usage-based | chat |
| 82 | `llm7/anthropic/claude-sonnet-5-5` | llm7 | usage-based | chat |
| 83 | `llm7/claude-fable-5` | llm7 | usage-based | chat |
| 84 | `llm7/claude-fable-5-2` | llm7 | usage-based | chat |
| 85 | `llm7/claude-haiku-4-5` | llm7 | usage-based | chat |
| 86 | `llm7/claude-haiku-5-5` | llm7 | usage-based | chat |
| 87 | `llm7/claude-sonnet-4-6` | llm7 | usage-based | chat |
| 88 | `llm7/claude-sonnet-5` | llm7 | usage-based | chat |
| 89 | `llm7/codex/gpt-6-astra` | llm7 | usage-based | chat |
| 90 | `llm7/codex/gpt-6.1-terra` | llm7 | usage-based | chat |
| 91 | `llm7/dark-beast-krea2` | llm7 | usage-based | chat |
| 92 | `llm7/ergo` | llm7 | usage-based | chat |
| 93 | `llm7/gemma-3-27b` | llm7 | usage-based | chat |
| 94 | `llm7/gemma-4-uncensored` | llm7 | usage-based | chat |
| 95 | `llm7/gemma4:31b` | llm7 | usage-based | chat |
| 96 | `llm7/glm-5.2` | llm7 | usage-based | chat |
| 97 | `llm7/glm-5.3` | llm7 | usage-based | chat |
| 98 | `llm7/glm-5.3-uncensored` | llm7 | usage-based | chat |
| 99 | `llm7/glm-5.4` | llm7 | usage-based | chat |
| 100 | `llm7/gpt-5.6-luna` | llm7 | usage-based | chat |
| 101 | `llm7/gpt-5.6-sol` | llm7 | usage-based | chat |
| 102 | `llm7/gpt-5.6-terra` | llm7 | usage-based | chat |
| 103 | `llm7/gpt-6-astra` | llm7 | usage-based | chat |
| 104 | `llm7/gpt-6-luna` | llm7 | usage-based | chat |
| 105 | `llm7/gpt-6-sol` | llm7 | usage-based | chat |
| 106 | `llm7/gpt-6.1-sol` | llm7 | usage-based | chat |
| 107 | `llm7/gpt-6.2-astra` | llm7 | usage-based | chat |
| 108 | `llm7/gpt-6.2-sol` | llm7 | usage-based | chat |
| 109 | `llm7/gpt-oss:20b` | llm7 | usage-based | chat |
| 110 | `llm7/grok-4.7` | llm7 | usage-based | chat |
| 111 | `llm7/hy4` | llm7 | usage-based | chat |
| 112 | `llm7/jev-latest` | llm7 | usage-based | chat |
| 113 | `llm7/kimi-k2.6` | llm7 | usage-based | chat |
| 114 | `llm7/kimi-k3` | llm7 | usage-based | chat |
| 115 | `llm7/llama-4-maverick` | llm7 | usage-based | chat |
| 116 | `llm7/mistral-Nemo-Instruct-2407` | llm7 | usage-based | chat |
| 117 | `llm7/muse-spark-open` | llm7 | usage-based | chat |
| 121 | `anonymous/deepseek-v4-pro` | anonymous | keyless | large |
| 122 | `anonymous/deepseek-v4.1-flash` | anonymous | keyless | fast |
| 123 | `anonymous/deepseek-v4.1-flash-free` | anonymous | keyless | fast |
| 124 | `anonymous/deepseek-v4.1-flash-ultra-fast` | anonymous | keyless | fast |
| 125 | `anonymous/gemini-3.5-flash` | anonymous | keyless | fast |
| 126 | `anonymous/gemini-3.5-flash-lite` | anonymous | keyless | fast |
| 127 | `anonymous/gemini-3.6-flash` | anonymous | keyless | fast |
| 128 | `anonymous/gemini-3.7-flash` | anonymous | keyless | fast |
| 129 | `anonymous/gemini-3.8-flash` | anonymous | keyless | fast |
| 130 | `anonymous/gemini-4-argon` | anonymous | keyless | fast |
| 131 | `anonymous/gemini-4-carbon` | anonymous | keyless | fast |
| 132 | `anonymous/gemini-4-hydrogen` | anonymous | keyless | fast |
| 133 | `anonymous/gemini-4-neon` | anonymous | keyless | fast |
| 134 | `anonymous/gemini-decision-1` | anonymous | keyless | fast |
| 137 | `anonymous/gemini-nano-banana-2.1` | anonymous | keyless | fast |
| 138 | `anonymous/gemini-omni-1.2-flash` | anonymous | keyless | vision |
| 139 | `anonymous/glm-5.3-flash` | anonymous | keyless | fast |
| 140 | `anonymous/gpt-5-nano` | anonymous | keyless | fast |
| 141 | `anonymous/gpt-5.1-codex-max` | anonymous | keyless | large |
| 142 | `anonymous/gpt-5.1-codex-mini` | anonymous | keyless | fast |
| 143 | `anonymous/gpt-5.4-mini` | anonymous | keyless | fast |
| 144 | `anonymous/gpt-5.4-nano` | anonymous | keyless | fast |
| 145 | `anonymous/gpt-5.4-pro` | anonymous | keyless | large |
| 146 | `anonymous/gpt-5.5-pro` | anonymous | keyless | large |
| 149 | `anonymous/grok-imagine-video-1.5-lite` | anonymous | keyless | fast |
| 150 | `anonymous/hy4-flash-free` | anonymous | keyless | fast |
| 151 | `anonymous/kimi-k3.1-pro` | anonymous | keyless | large |
| 152 | `anonymous/mimo-v2.6-flash-free` | anonymous | keyless | fast |
| 153 | `anonymous/minimax-m2.5` | anonymous | keyless | fast |
| 154 | `anonymous/minimax-m2.7` | anonymous | keyless | fast |
| 155 | `anonymous/minimax-m3` | anonymous | keyless | fast |
| 157 | `anonymous/mistral-large-4` | anonymous | keyless | large |
| 158 | `anonymous/nemotron-3.5-super-vl-free` | anonymous | keyless | vision |
| 160 | `anonymous/qwen3.8-flash` | anonymous | keyless | fast |
| 161 | `anonymous/qwen3.8-max` | anonymous | keyless | large |
| 162 | `anonymous/qwen3.8-omni-flash` | anonymous | keyless | vision |
| 163 | `anonymous/seedance-2.5-flash` | anonymous | keyless | fast |
| 166 | `kilo/liquid/lfm-3-1.7b:free` | kilo | keyless | small |
| 167 | `kilo/nvidia/nemotron-3-ultra-550b-a55b:free` | kilo | keyless | large |
| 168 | `kilo/nvidia/nemotron-3.5-super-vl:free` | kilo | keyless | vision |
| 169 | `llm7/anthropic/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 170 | `llm7/anthropic/claude-opus-4-7` | llm7 | usage-based | reasoning |
| 171 | `llm7/anthropic/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 172 | `llm7/claude-opus-4-6` | llm7 | usage-based | reasoning |
| 173 | `llm7/claude-opus-4-8` | llm7 | usage-based | reasoning |
| 174 | `llm7/claude-opus-5` | llm7 | usage-based | reasoning |
| 175 | `llm7/claude-opus-5-5` | llm7 | usage-based | reasoning |
| 176 | `llm7/claude-opus-5.5` | llm7 | usage-based | reasoning |
| 177 | `llm7/kimi-k2.7-code` | llm7 | usage-based | coder |
| 178 | `llm7/chroma-v.46-flash` | llm7 | usage-based | fast |
| 179 | `llm7/deepseek-v4-flash-0731-fast` | llm7 | usage-based | fast |
| 180 | `llm7/deepseek-v4-flash:0731` | llm7 | usage-based | fast |
| 181 | `llm7/deepseek-v4-pro` | llm7 | usage-based | large |
| 182 | `llm7/deepseek-v4.1-flash` | llm7 | usage-based | fast |
| 183 | `llm7/deepseek-v4.1-flash-uncensored` | llm7 | usage-based | fast |
| 185 | `llm7/gemini-3-flash` | llm7 | usage-based | fast |
| 188 | `llm7/gemini-3.1-pro` | llm7 | usage-based | fast |
| 189 | `llm7/gemini-3.5-flash-lite` | llm7 | usage-based | fast |
| 190 | `llm7/gemini-3.6-flash` | llm7 | usage-based | fast |
| 191 | `llm7/gemini-3.6-flash-high` | llm7 | usage-based | fast |
| 192 | `llm7/gemini-3.8-flash` | llm7 | usage-based | fast |
| 193 | `llm7/gemini-3.8-flash-high` | llm7 | usage-based | fast |
| 194 | `llm7/gemini-4-carbon` | llm7 | usage-based | fast |
| 195 | `llm7/gemini-4-hydrogen` | llm7 | usage-based | fast |
| 196 | `llm7/gemini-4-neon` | llm7 | usage-based | fast |
| 197 | `llm7/gemini-nano-banana-2.1` | llm7 | usage-based | fast |
| 198 | `llm7/glm-5-3-flash-uncensored` | llm7 | usage-based | fast |
| 199 | `llm7/glm-5.3-flash` | llm7 | usage-based | fast |
| 204 | `llm7/gpt-oss:120b` | llm7 | usage-based | large |
| 206 | `llm7/Inkling-Small` | llm7 | usage-based | fast |
| 207 | `llm7/kimi-k3.1-pro` | llm7 | usage-based | large |
| 208 | `llm7/mimo-v2.6-flash` | llm7 | usage-based | fast |
| 209 | `llm7/mimo-v2.6-pro` | llm7 | usage-based | large |
| 211 | `llm7/minimax-m3` | llm7 | usage-based | fast |
| 212 | `llm7/minimax-m3.1-flash` | llm7 | usage-based | fast |
| 215 | `llm7/Qwen3.8-Flash` | llm7 | usage-based | fast |
| 220 | `llm7/XiaomiMiMo/MiMo-V2.6-Flash` | llm7 | usage-based | fast |
| 221 | `llm7/XiaomiMiMo/MiMo-V2.6-Pro` | llm7 | usage-based | large |

