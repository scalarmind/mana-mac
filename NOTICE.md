# Parts that others made

Mana for Mac holds these parts. The full text of each licence is in the app: in the Finder, right-click **Mana for Mac**, select **Show Package Contents**, then open `Contents/Resources`.

| Part | Licence | Where its text is |
|---|---|---|
| [Node.js](https://nodejs.org), with the parts that its own file names | MIT and others | `Node.js LICENSE.txt` |
| [Source Serif 4](https://github.com/adobe-fonts/source-serif), the face of the headings, cut down to the signs that the app shows | SIL Open Font License 1.1 | `Source Serif 4 LICENSE.txt` |
| Mana Memory, the open part of Mana | FSL-1.1-ALv2 | `mac/edition/LICENSE.md` |

These packages are in `mac/edition/node_modules`, each with its licence in its folder:

| Package | Licence |
|---|---|
| @electric-sql/pglite and @electric-sql/pglite-pgvector (PostgreSQL and pgvector, compiled) | Apache-2.0, with the notices in `ThirdPartyNotices.txt` |
| @huggingface/tokenizers | Apache-2.0 |
| @modelcontextprotocol/core and @modelcontextprotocol/server | Apache-2.0 |
| flatbuffers | Apache-2.0 |
| long | Apache-2.0 |
| @protobufjs/aspromise, base64, codegen, eventemitter, fetch, float, path, pool and utf8 | BSD-3-Clause |
| protobufjs | BSD-3-Clause |
| guid-typescript | ISC |
| onnxruntime-common and onnxruntime-web (compiled) | MIT, with the notices in `ThirdPartyNotices.txt` |
| platform | MIT |
| zod | MIT |
| @types/node and undici-types | MIT |

These parts make the meetings. The programs are in `Contents/Helpers`, and their texts in `mac/speech/licences` and beside the first ones:

| Part | Licence | Where its text is |
|---|---|---|
| [Yogurt](https://github.com/FrigadeHQ/yogurt) by Frigade: parts of its code for the speech, the speakers, the notes and the calendar, changed | MIT | `Yogurt LICENSE.txt` |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) 0.5.0 with ggml (`mana-notes`) | MIT | `llama.cpp LICENSE.txt` |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) 1.9.5 with ggml (`mana-whisper`, `mana-parakeet`), with a change by Yogurt | MIT | `whisper.cpp-MIT.txt` |
| Inside these two: [cpp-httplib](https://github.com/yhirose/cpp-httplib) and [JSON for Modern C++](https://github.com/nlohmann/json) | MIT | `cpp-httplib-MIT.txt`, `nlohmann-json-MIT.txt` |
| Inside llama.cpp: [xxHash](https://github.com/Cyan4973/xxHash), and [stb_image](https://github.com/nothings/stb), [miniaudio](https://miniaud.io), subprocess.h, SHA-1 and SHA-256 | BSD-2-Clause for xxHash, public domain for the others | `llama.cpp LICENSE.txt` |
| [Silero VAD](https://github.com/snakers4/silero-vad) 6.2.0, the model that hears if somebody speaks | MIT | `silero-vad-MIT.txt` |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 2.0.1 (`libsherpa-onnx-c-api.dylib`, `mana-voices`) | Apache-2.0 | `sherpa-onnx-Apache-2.0.txt` |
| Inside sherpa-onnx: kaldi-native-fbank, kaldi-decoder, kaldifst, OpenFst and simple-sentencepiece (Apache-2.0), KISS FFT (BSD-3-Clause), hclust-cpp with fastcluster (BSD-2-Clause), utf8proc (MIT), [Eigen](https://gitlab.com/libeigen/eigen) 5.0.1 (MPL-2.0, unchanged; its source is at that address) | as named | `sherpa-onnx-2.0.1-notices.txt` |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) 1.28.2 (`libonnxruntime.dylib`) | MIT, with the notices of its parts | `onnxruntime-MIT.txt`, `onnxruntime-1.28.2-notices.txt` |
| [webrtcaec3.js](https://github.com/ennuicastr/webrtcaec3.js) 0.3.0, the echo canceller of WebRTC, with Abseil | BSD-3-Clause and Apache-2.0 | `webrtcaec3.js-BSD-Apache.txt`, `webrtcaec3.js-license-of-the-package.txt` |
| [ml-matrix](https://github.com/mljs/matrix) 6.15.1, one part | MIT | `ml-matrix-MIT.txt` |

Not in the app: these models. Your Mac loads each one only when you ask for it in **Settings**.

| Model | By | Licence | From |
|---|---|---|---|
| Parakeet TDT 0.6B v3, changed: converted to GGML, 8 bits, by ggml-org | NVIDIA | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hugging Face](https://huggingface.co/ggml-org/parakeet-GGUF) |
| Whisper base, converted by whisper.cpp | OpenAI | MIT | [Hugging Face](https://huggingface.co/ggerganov/whisper.cpp) |
| TitaNet Large, changed: converted to ONNX by sherpa-onnx | NVIDIA | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [GitHub](https://github.com/k2-fsa/sherpa-onnx/releases) |
| Gemma 4 E4B | Google | [Apache-2.0](https://ai.google.dev/gemma/docs/gemma_4_license) | [Hugging Face](https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf) |

Not in the app either: the model for **Find by meaning**. Your Mac loads it from Hugging Face when you turn that on. It is Granite Embedding by IBM (Apache-2.0), [converted by tooape](https://huggingface.co/tooape/granite-embedding-97m-multilingual-r2-GBQ4-ONNX).

The names of other products, such as Claude Code, Codex, Cursor, OpenCode and Obsidian, belong to their owners. They do not make or endorse Mana for Mac.
