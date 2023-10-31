# Sampling for BERT fine-tunining in setiment text classification

![](https://img.shields.io/badge/arekit\_ss\-0.24.0-orange.svg)
[![](https://img.shields.io/badge/original\_post-purple.svg)](https://github.com/nicolay-r/arekit-ss/issues/73)


Considernig `RuAttitudes` collection for training models in English
```bash
python3 -m arekit_ss.sample --writer jsonl --source ruattitudes --sampler bert --dest_lang en --text_parser lm
```
And the same for `RuSentRel`, the overall instruction is pretty much similar:
```bash
python3 -m arekit_ss.sample --writer jsonl --source rusentrel --sampler bert --dest_lang en --text_parser lm
```

> :exclamation: **IMPORTANT**: You might be interested to manually **BALANCE** the result sampled data.


# Fact-checking Large Language Models

![](https://img.shields.io/badge/arekit\_ss\-0.24.0-orange.svg)
[![](https://img.shields.io/badge/original\_post-purple.svg)](https://github.com/nicolay-r/arekit-ss/issues/52)


Treat as framework for polishing datasets.

Application is as follows:
1. Sampling with prompting. 
2. Application of LLM
3. Gathering results and manual analysing. 

We use the following instruction:
```bash
python3 -m arekit_ss.sample --writer csv --source nerel --sampler prompt \
--prompt "For text: '{text}', is the relation of type {label_val} from '{s_val}' towards '{t_val}'? Answer yes or no, and explain why if no." \
--src_lang ru --dest_lang en --text_parser lm --splits train:test
```

```bash
 python3 -m arekit_ss.sample --writer csv --source nerel-bio --sampler prompt \
 --prompt "For the text part of the PubMed abstract: '{text}', is the relation of type {label_val} from '{s_val}' towards '{t_val}'? Answer yes or no, and explain why if no." \
 --dest_lang en --text_parser lm --splits train:test
```
