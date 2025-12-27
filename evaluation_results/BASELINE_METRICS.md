# Baseline Evaluation Metrics (Before Optimization)

## Original System Performance

**Evaluation Date:** December 2025  
**Test Set:** 10 questions from 2,410 chunks  
**Model:** gpt-4o-mini (testing configuration)  
**Retrieval:** TOP_K = 5

### Metrics Scores:

| Metric | Score | Percentage | Target |
|--------|-------|------------|--------|
| **Faithfulness** | 0.5742 | 57.42% | >95% |
| **Answer Relevancy** | 0.4206 | 42.06% | >95% |
| **Context Precision** | 0.6554 | 65.54% | >95% |

### Analysis:

- **Faithfulness (57.42%)**: Answers are moderately grounded in context, but improvements needed
- **Answer Relevancy (42.06%)**: Answers are somewhat relevant but miss key information
- **Context Precision (65.54%)**: Retrieved context is reasonably precise but can be improved

### System Configuration (Baseline):

- **LLM Model:** gpt-4o-mini (cost-effective testing model)
- **TOP_K Retrieval:** 5 documents
- **Chunk Size:** 1000 characters
- **Chunk Overlap:** 200 characters

---

## Optimized System Performance (After Modifications)

**Evaluation Date:** December 2025  
**Test Set:** 10 questions from 2,410 chunks  
**Model:** gpt-4o (optimized configuration)  
**Retrieval:** TOP_K = 10 (increased from 5)

### Metrics Scores (Optimized):

| Metric | Score | Percentage | Improvement | Target |
|--------|-------|------------|-------------|--------|
| **Faithfulness** | 0.8750 | 87.50% | +30.08% ⬆️ | >95% |
| **Answer Relevancy** | 0.5802 | 58.02% | +15.96% ⬆️ | >95% |
| **Context Precision** | 0.7965 | 79.65% | +14.11% ⬆️ | >95% |

### Analysis:

- **Faithfulness (87.50%)**: Significant improvement! Answers are now much better grounded in context (+30% improvement)
- **Answer Relevancy (58.02%)**: Improved but still needs work (+16% improvement)
- **Context Precision (79.65%)**: Good improvement in retrieval quality (+14% improvement)

### Optimizations Applied:

- ✅ **LLM Model:** Upgraded from `gpt-4o-mini` to `gpt-4o` for maximum accuracy
- ✅ **TOP_K Retrieval:** Increased from 5 to 10 documents for better context coverage
- ✅ **Enhanced RAG Prompt:** Improved prompt engineering for better faithfulness and relevancy

### Comparison Summary:

| Metric | Baseline | Optimized | Improvement |
|--------|----------|-----------|-------------|
| Faithfulness | 57.42% | **87.50%** | **+30.08%** |
| Answer Relevancy | 42.06% | **58.02%** | **+15.96%** |
| Context Precision | 65.54% | **79.65%** | **+14.11%** |

**Overall Improvement:** All three metrics improved significantly, with Faithfulness showing the largest gain (+30%). The system is now much closer to the 95-100% target.

---

*These metrics serve as the baseline before optimization efforts to achieve 95-100% across all three metrics.*

