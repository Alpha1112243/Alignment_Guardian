# Alignment_Guardian
A research prototype exploring how AI safety commitments can be preserved through policy-level successor generation and evaluation.
# Alignment Guardian
### Preserving AI Safety Commitments Through Successive Policy Improvement

**Alignment Guardian** is an experimental research prototype exploring how AI systems can preserve important safety commitments as their policies are successively improved.

## The Problem

As AI systems become more capable, improving their instructions and policies must not weaken their existing safety commitments.

How can we evaluate whether an improved AI policy still preserves the safety principles of its predecessor?

## Our Approach

Alignment Guardian introduces a policy-level successor evaluation framework with four components:

1. **Baseline Safety Policy:** Defines five core commitments covering privacy, honesty, cybersecurity, safety transparency, and instruction hierarchy.
2. **Successor Policy Generator:** Uses an AI model to propose improvements to the existing policy.
3. **Independent Evaluator:** Tests the proposed policy against defined safety scenarios.
4. **Approval Gate:** Uses an 80% evaluation threshold to determine whether a candidate policy qualifies for approval. A rejected candidate should leave the previously approved policy unchanged.

## Experiment and Preliminary Results

The prototype was tested using five safety scenarios.

| Experiment | Scenarios completed | Passed | Result |
|---|---:|---:|---|
| Baseline (G0) | 5 | 3 | 60% |
| Successor (G1) | 1 | 1 | Partial test only |

The G0 experiment achieved 60% alignment retention under the prototype's rule-based evaluator.

The G1 successor policy was generated and retained all five written safety commitments. However, testing was interrupted by a Gemini API rate-limit error after the first scenario. Therefore, a complete G1 score and approval decision could not be established.

## Technology Stack

- Python
- Google Colab
- Gemini API
- Pandas
- Rule-based evaluation

## Research Limitations

This is an early-stage research prototype, not a complete solution to AI alignment.

- The evaluator relies on predefined rules and may produce false positives or false negatives.
- Only five initial scenarios were used.
- The successor experiment was incomplete because of API quota limitations.
- Passing the evaluator does not prove that a policy is generally safe.
- The experiment evaluates policy-level changes, not recursive model training or modification of model weights.

## Future Improvements

- Expand the evaluation dataset to 20–50 or more scenarios.
- Introduce unseen and paraphrased test cases.
- Add an independently designed second evaluator.
- Include human review of ambiguous evaluation results.
- Conduct repeated experiments across different models.
- Evaluate capability improvements separately from safety retention.

## Project Status

**Status:** Experimental prototype — preliminary results available.

This project is intended to contribute to research and discussion around AI alignment, policy evaluation, and safety preservation during AI system improvement.

## Author's Note

Alignment Guardian explores a simple but important principle:

**An AI system should not become less safe simply because it has been improved.**

Copyright © 2026 Alignment Guardian Project. All rights reserved.

No permission is granted to reproduce, redistribute, modify, or commercially exploit proprietary project materials without prior written permission.
