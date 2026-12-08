# Steve's patch to llama-cpp-sys-2 0.1.161

Copied from crates.io `llama-cpp-sys-2` 0.1.161. Changes, all in `llama.cpp/tools/mtmd/`, marked `[steve patch]`:

- `mtmd-helper.h`: `mtmd_helper_gen_audio_inp` gains `instruct` and `speaker_codec_id`.
- `mtmd-helper-gen.cpp` (Qwen3-TTS pipeline):
  - `speaker_codec_id >= 0` and no `speaker_ref`: the speaker embedding is the codec embedding row
    `<|codec_{id}|>` (CustomVoice's built-in voices, `talker_config.spk_id`).
  - `instruct` non-empty: `<|im_start|>user\n{instruct}<|im_end|>\n` is tokenized and its text rows are
    prepended to the prompt, matching upstream `qwen_tts` (`talker.text_projection(text_embeddings(instruct_ids))`).
- `clip.cpp`, `models/models.h`, `models/qwen3tts-gen.cpp` (code2wav): the decoder graph is built for the frames of the
  call instead of always 72. Short chunks were padded with code 0, and the saved state (convolution context, attention
  cache, position) came from the padding: an audible click at every join, and the cost of 72 frames per chunk.
  Check: `cargo run --example stream_check -p qwen3-tts`.
- `build.rs`: changes in `tools/mtmd` rebuild (upstream watches only `src`, `ggml/src` and `common`).

Drop this patch once upstream llama.cpp supports Qwen3-TTS CustomVoice instructions.
