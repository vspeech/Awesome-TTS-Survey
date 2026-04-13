# Awesome-TTS-Survey

In this Github repository, we summarize popular open-sourced TTS models from the past three years, which primarily fall into two categories: autoregressive (AR) and non-autoregressive (NAR) architectures. Note that we do not cover TTS in end-to-end speech LLMs.

## Introduction
Text-to-Speech (TTS) is a transformative technology that converts written text into natural-sounding, human-like speech. The core objective of a TTS system is to produce synthetic speech that is not only intelligible but also fluent, expressive, and indistinguishable from a real human voice.


## AR TTS Models
Based on the type of decoder, AR TTS models can be divided into two categories: flow/diffusion decoder and codec decoder.

### Flow/Diffusion Decoder
| Model | Title | Tokenizer | Paper | Github |
|-------|-------|-----|-----|-----|
|  CosyVoice series   | CosyVoice 3: Towards In-the-wild Speech Generation via Scaling-up and Post-training | single-codebook discrete token 25Hz | [Link1](https://arxiv.org/abs/2407.05407) [Link2](https://arxiv.org/abs/2412.10117) [Link3](https://arxiv.org/abs/2505.17589) | [Link](https://github.com/FunAudioLLM/CosyVoice) |
|  GLM-TTS   | GLM-TTS Technical Report | single-codebook discrete token 25Hz | [Link](https://arxiv.org/abs/2512.14291) | [Link](https://github.com/zai-org/GLM-TTS) |
|  IndexTTS2   | IndexTTS2: A Breakthrough in Emotionally Expressive and Duration-Controlled Auto-Regressive Zero-Shot Text-to-Speech | single-codebook discrete token 25Hz | [Link](https://arxiv.org/abs/2506.21619) | [Link](https://github.com/index-tts/index-tts) |
|  VoxCPM   | VoxCPM: Tokenizer-Free TTS for Context-Aware Speech Generation and True-to-Life Voice Cloning | continuous features 12.5/6.25Hz | [Link](https://arxiv.org/abs/2509.24650) | [Link](https://github.com/OpenBMB/VoxCPM) |
|  VibeVoice   | VibeVoice Technical Report | continuous features 7.5Hz | [Link](https://arxiv.org/abs/2508.19205) | [Link](https://github.com/microsoft/VibeVoice) |
|  Ming-omni-tts   | Ming-Omni: A Unified Multimodal Model for Perception and Generation | continuous features 12.5Hz (Patch 3.1Hz) | [Link](https://arxiv.org/abs/2506.09344) | [Link](https://github.com/inclusionAI/Ming-omni-tts) |

### Codec Decoder
| Model | Title | Tokenizer | Paper | Github |
|-------|-------|-----|-----|-----|
|  Qwen3-TTS  | Qwen3-TTS Technical Report | multi-codebook discrete token 25Hz | [Link](https://arxiv.org/abs/2601.15621) | [Link](https://github.com/QwenLM/Qwen3-TTS) |
|  FireRedTTS2  | FireRedTTS-2: Towards Long Conversational Speech Generation for Podcast and Chatbot | multi-codebook discrete token 12.5Hz | [Link](https://arxiv.org/abs/2509.02020) | [Link](https://github.com/FireRedTeam/FireRedTTS2) |
|  Fish Audio S2  | Fish Audio S2 Technical Report | multi-codebook discrete token 21Hz | [Link](https://arxiv.org/abs/2603.08823) | [Link](https://github.com/fishaudio/fish-speech) |
|  HiggsAudio   | Higgs Audio: Redefining Expressiveness in Audio Generation | multi-codebook discrete token 25Hz | [Link](https://www.boson.ai/blog/higgs-audio-v2) | [Link](https://github.com/boson-ai/higgs-audio) |
| MOSS-TTS      | MOSS-TTS Technical Report | multi-codebook discrete token 12.5Hz | [Link](https://arxiv.org/abs/2603.18090) | [Link](https://github.com/OpenMOSS/MOSS-TTS) |
|  Spark-TTS    | Spark-TTS: An Efficient LLM-Based Text-to-Speech Model with Single-Stream Decoupled Speech Tokens | single-codebook discrete token 50Hz | [Link](https://arxiv.org/pdf/2503.01710) | [Link](https://github.com/sparkaudio/spark-tts) | 


## NAR TTS Models
Based on the type of decoder, NAR TTS models can be also divided into three categories: traditional decoder (vocoder), codec decoder and VAE decoder.

### Vocoder
| Model | Title | Paper | Github |
|-------|------|-----|-----|
|  F5-TTS  | F5-TTS: A Fairytaler that Fakes Fluent and Faithful Speech with Flow Matching | [Link](https://arxiv.org/abs/2410.06885) | [Link](https://github.com/swivid/f5-tts) |
|  ZipVoice  | ZipVoice: Fast and High-Quality Zero-Shot Text-to-Speech with Flow Matching | [Link](https://arxiv.org/abs/2506.13053) | [Link](https://github.com/k2-fsa/ZipVoice) |


### Codec Decoder
| Model | Title | Tokenizer | Paper | Github |
|-------|-------|-----|-----|-----|
|  MaskGCT  | MaskGCT: Zero-Shot Text-to-Speech with Masked Generative Codec Transformer | multi-codebook discrete token 50Hz | [Link](https://arxiv.org/abs/2409.00750) | [Link](https://github.com/open-mmlab/Amphion/tree/main/models/tts/maskgct) |
| OmniVoice | OmniVoice: Towards Omnilingual Zero-Shot Text-to-Speech with Diffusion Language Models | multi-codebook discrete token 25Hz | [Link](https://arxiv.org/abs/2604.00688) | [Link](https://github.com/k2-fsa/OmniVoice) |

### VAE Decoder
| Model | Title | Tokenizer | Paper | Github | 
|-------|-------|-----|-----|-----|  
|  MegaTTS3  | MegaTTS 3: Sparse Alignment Enhanced Latent Diffusion Transformer for Zero-Shot Speech Synthesis | continuous features 25Hz | [Link](https://arxiv.org/abs/2502.18924) | [Link](https://github.com/bytedance/MegaTTS3) |
| LongCat-AudioDiT | LongCat-AudioDiT: High-Fidelity Diffusion Text-to-Speech in the Waveform Latent Space | continuous features 11.72Hz | [Link](https://arxiv.org/abs/2603.29339) | [Link](https://github.com/meituan-longcat/LongCat-AudioDiT) |
