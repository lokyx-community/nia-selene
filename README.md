# Nia Selene

Nia is the money assistant in the Xenia wallet. Selene is her phone model: a 4B model (Qwen3.5-4B, fine-tuned) that runs fully offline on the phone through llama.cpp.

## Files

One GGUF in Q4_K_M (2.74 GB), stored as 29 pieces in `parts/` because GitHub keeps each file under 100 MB. `model.json` lists the pieces with their sizes and SHA-256, and the checksum of the joined file. The Xenia wallet downloads the pieces one by one, checks them and joins them on the phone.

To join them on a computer: `cat parts/nia-selene-Q4_K_M.gguf.part* > nia-selene-Q4_K_M.gguf`

## Scores (training run 3)

- Wallet tool calls: 500 of 500 exact, including all scam, refusal and "never do this" checks
- School maths (GSM8K sample): 73 of 100
- Science (ARC sample): 89 of 99
- Common sense (CommonsenseQA sample): 81 of 100

She never gives buy or sell investment advice, and nothing she reads leaves the phone.

## Licence

The base model is Qwen3.5-4B (Apache 2.0). The fine-tune is released under the same licence.
