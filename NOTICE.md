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

Not in the app: the model for **Find by meaning**. Your Mac loads it from Hugging Face when you turn that on. It is Granite Embedding by IBM (Apache-2.0), [converted by tooape](https://huggingface.co/tooape/granite-embedding-97m-multilingual-r2-GBQ4-ONNX).

The names of other products, such as Claude Code, Codex, Cursor, OpenCode and Obsidian, belong to their owners. They do not make or endorse Mana for Mac.
