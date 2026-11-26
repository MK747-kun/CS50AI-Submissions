# Analysis

## Layer 2, Head 1

This attention head appears to pay strong attention to the token immediately preceding each word in the sequence (acting as a previous-token tracker, the mirror opposite of Layer 3, Head 10). Specifically, in row $i$, the brightest cell consistently falls on column $i - 1$ across content and function words alike.

Example sentences:
- `The quick brown fox jumped over the lazy [MASK].` (e.g., "quick" attends strongly to "the", "brown" to "quick", "fox" to "brown", and "jumped" to "fox".)
- `She placed the heavy wooden box onto the [MASK].` (e.g., "placed" attends strongly to "she", "wooden" to "heavy", and "box" to "wooden".)

## Layer 8, Head 10

This attention head appears to associate pronouns and possessive determiners with their syntactic antecedents (coreference resolution across clauses). When a pronoun appears later in the sentence, its row exhibits bright attention weights directed back toward the noun phrase it refers to.

Example sentences:
- `The scientist examined the sample because [MASK] needed more data.` (The pronoun/mask position attends strongly back to "scientist".)
- `Alice thanked the engineer after she fixed the [MASK].` (The pronoun "she" attends strongly to its antecedent "alice" / "engineer" rather than adjacent function words.)
