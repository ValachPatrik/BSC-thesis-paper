# Learned Verification of SPARQL Translations

B.Sc. thesis, Technical University of Munich, Professorship of Data Engineering (Prof. Maribel Acosta), 2025.

[Read the thesis (PDF)](B_Thesis___Learned_Verification_of_SPARQL_Translations___Patrik_Valach_Final.pdf) · builds on [Q-NL Verifier](https://arxiv.org/abs/2503.01385) ([code](https://github.com/ValachPatrik/Structured-Query-Verbalization-with-Large-Language-Models))

**Question.** Can a trained model tell whether a natural-language question means the same as a SPARQL query? Such a model can filter LLM-generated training data for knowledge-graph question answering (KGQA).

## Results

| Verifier | Standard test set | Hard cases (misclassified categories) |
|---|---|---|
| Cross-encoder (ModernBERT-base), fine-tuned | **0.850** | 0.754 with targeted synthetic data (0.561 without) |
| Bi-encoder (all-mpnet-base-v2), fine-tuned | 0.834 | at most 0.546 |
| GPT-4.1 Mini | 0.783 | **0.850** |
| Gemini 2.0 Flash | 0.760 | higher than on the standard set |

- A small fine-tuned encoder beats frontier LLMs on the standard set. The LLMs win on the hard edge cases.
- Targeted synthetic data for the hard categories lifts them from 0.561 to 0.754, at a cost: standard accuracy drops from 0.843 to 0.791.
- Cross-encoders beat bi-encoders, because joint encoding catches token-level mismatches.
- Verifier confidence agrees with human correctness judgements, so it can select high-quality pairs automatically.
- Accuracy stops at about 0.85 in all configurations. Section 5.3 analyses why.

Data: LC-QuAD 2.0, QALD-9-plus, and synthetic variants generated with Gemini 2.0 Flash, Gemini 2.5 Flash and GPT-4.1 Mini.
