
# Sampling for BERT fine-tunining in setiment text classification

Considernig `RuAttitudes` collection for training models in English
```bash
python3 -m arekit_ss.sample --writer jsonl --source ruattitudes --sampler bert --dest_lang en --text_parser lm
```
And the same for `RuSentRel`, the overall instruction is pretty much similar:
```bash
python3 -m arekit_ss.sample --writer jsonl --source rusentrel --sampler bert --dest_lang en --text_parser lm
```

> :exclamation: **IMPORTANT**: You might be interested to manually **BALANCE** the result sampled data.