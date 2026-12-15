# Nia Selene

Nia is the money assistant in the Xenia wallet. Selene is her phone model: a 4B model (Qwen3.5-4B, fine-tuned) that runs fully offline on the phone through llama.cpp.

## Files (release `selene-r3`)

| File | Size |
|---|---|
| `nia-selene-00001-of-00002.gguf` | 1.90 GB |
| `nia-selene-00002-of-00002.gguf` | 0.84 GB |

Together they are one GGUF in Q4_K_M, split because GitHub allows 2 GB per file. Put both in the same folder and load the first; llama.cpp finds the second. Checksums are in `SHA256SUMS`.

## Scores (training run 3)

- Wallet tool calls: 500 of 500 exact, including all scam, refusal and "never do this" checks
- School maths (GSM8K sample): 73 of 100
- Science (ARC sample): 89 of 99
- Common sense (CommonsenseQA sample): 81 of 100

She never gives buy or sell investment advice, and nothing she reads leaves the phone.

## Licence

The base model is Qwen3.5-4B (Apache 2.0). The fine-tune is released under the same licence.
