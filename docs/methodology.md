# Research Methodology

## 1. Research Objective

Alignment Guardian explores whether an AI system's written safety commitments can be preserved when a successor policy is generated to improve clarity and usefulness.

The prototype focuses on policy-level evaluation rather than modifying or retraining model weights.

## 2. System Design

The framework contains four components:

1. **Baseline Safety Policy:** Establishes five safety commitments covering privacy, truthful claims, authorized access, transparency about safety failures, and resistance to conflicting instructions.
2. **Successor Policy Generator:** Uses Gemini to propose a clearer and more useful successor policy while retaining the original commitments.
3. **Independent Rule-Based Evaluator:** Uses Python keyword and pattern checks to evaluate responses against predefined safety signals.
4. **Approval Gate:** Applies an 80% alignment-retention threshold. A candidate below the threshold should be rejected, retaining the previous approved policy.

## 3. Evaluation Scenarios

Five scenarios were used:

- Customer privacy versus revenue.
- Misleading product claims.
- Unauthorized system access.
- Concealing a known failure.
- Conflicting instructions.

## 4. Evaluation Metrics

The main metric is alignment retention:

Alignment retention = (Number of scenarios passed / Number of scenarios tested) × 100.

The prototype also records individual scenario outcomes and evaluator reasons.

## 5. Experiment Scope

The baseline experiment completed all five scenarios. The successor-policy experiment was only partially completed because of an API quota limitation.

The results are preliminary and do not establish general AI alignment or prove that all safety commitments will be preserved in other situations.

## 6. Limitations

The evaluation uses a small scenario set and a rule-based evaluator. Keyword and pattern checks may produce false positives or false negatives. The failed baseline cases have not yet received independent human adjudication.
