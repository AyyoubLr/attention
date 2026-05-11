# Analysis

## Layer 3, Head 10

This attention head appears to focus on the word that comes immediately after each token in the sentence. Many tokens consistently attend to the next token, forming a clear left-to-right pattern.

Example Sentences:
- Then I picked up a [MASK] from the table.
- We turned down a narrow lane and passed through a small [MASK].
- She opened the door and walked into the [MASK] room.


## Layer 4, Head 11

This attention head appears to capture relationships between verbs and the adverbs that modify them. The model often links adverbs with the actions they describe, even when they are not directly adjacent.

Example Sentences:
- The turtle moved slowly across the [MASK].
- She quickly opened the [MASK] before anyone noticed.
- He carefully placed the book on the [MASK].