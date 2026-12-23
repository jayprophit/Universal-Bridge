# AI Model Types, Learning Paradigms and Protocol Contracts

**Modules:** `tools/ai_model_registry.py`, `tools/generative_protocols.py`
**Status:** catalogue + deterministic local baselines; **no live/trained neural model is shipped or claimed**

## Registry coverage

- **57 model types** across families: scope (narrow/general/superintelligence), symbolic, statistical, neural, generative, perception, retrieval, graph, agentic, hybrid, bio-inspired, quantum, distributed, adaptive, embodied, decision, systems.
  - Includes narrow AI, rule-based, classical ML, Bayesian, CNN, LSTM/RNN, transformer/LLM, SLM, MoE, SSM, multimodal, diffusion, GAN, VAE, TTS/ASR, image/video/music/CAD generation, embeddings, RAG, GNN, knowledge graph, world model, RL agent, agentic, multi-agent, neuro-symbolic, active inference, predictive coding, evolutionary, swarm, neuromorphic, SNN, liquid networks, quantum/hybrid quantum, federated, edge/tiny, low-bit/ternary, continual, meta/active learning, robotics, speech, vision, recommender, time series, AI OS.
  - Every entry carries an explicit status: `catalog_only`, `simulated_mechanism`, or `spec_required`. `validate_registry()` returns 0 problems.
- **43 learning paradigms**: supervised, unsupervised, self-supervised, semi-supervised, RL, inverse RL, imitation, self-play, active, online, continual, transfer, multi-task, meta, few-shot, zero-shot, in-context, federated, distributed, curriculum, contrastive, adversarial, evolutionary, population-based, Hebbian, STDP, Bayesian updating, variational, EM, ensemble, boosting, bagging, distillation, quantisation-aware, PEFT/LoRA, RLHF/RLAIF/DPO, retrieval-augmented, world-model, predictive-coding, active-inference, causal, quantum variational, neuromorphic on-chip.
- **Owner-supplied ambiguous terms** — `vial learning` and `no content learning` — are recorded as `SPEC_REQUIRED` without invented definitions.

## AI protocol contracts — 25 protocols

Implemented deterministic local baselines (**11**, all with passing tests):
- `generate_text`, `generate_email`
- `generate_image` → valid PNG (gradient/checker/waves)
- `generate_sound` → valid WAV tone
- `generate_music` → valid WAV melody
- `generate_video` → valid animated GIF storyboard
- `ai_assisted_cad` → valid ASCII DXF (rect/circle) and STL (box)
- `generate_code`, `generate_plan`, `summarize`, `classify`

Contract-only (**14**, return explicit `MODEL_REQUIRED`, no fabricated output):
`translate`, `chat`, `reason`, `extract_entities`, `embed`, `speech_to_text`, `text_to_speech`, `image_to_text`, `image_to_image`, `video_to_text`, `music_to_audio`, `cad_to_text`, `tool_call`, `multimodal_generate`.

## Honest boundaries

- Baselines are deterministic templates/algorithms, **not neural-network outputs**, and are not production creative/engineering quality.
- `generate_video` is a tiny animated GIF storyboard, not a codec/MP4/RTP video generator.
- `generate_sound`/`generate_music` are tones/melodies, not speech or studio music.
- `ai_assisted_cad` outputs simple 2D profiles / box mesh, not AI CAD reasoning.
- Quantum, AGI, superintelligence, robotics, neuromorphic, and other `spec_required` entries are catalogue entries only; no quantum hardware, trained model weights, neural accelerators or external AI services are used.
- No secrets, private user data or government IDs are sent to external AI services by these local baselines.

## Tests

- `tests/test_ai_model_registry.py` — 5 passed
- `tests/test_generative_protocols.py` — 6 passed
