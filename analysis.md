# Analysis

## Layer 2, Head 5

This attention head appears to focus on the relationship between verbs and their direct objects. When a verb is present in the sentence, tokens tend to attend strongly to their corresponding direct objects, helping the model understand what action is being performed on what entity. For example, in sentences with transitive verbs like "chased" or "wrote", the verb tokens show high attention to the object tokens that follow them.

Example Sentences:
- "The cat chased the [MASK]"
- "She wrote a [MASK] to her friend"

## Layer 5, Head 8

This attention head seems to capture the relationship between pronouns and their referents. Pronouns like "he", "she", "it", and "they" show strong attention to the nouns they refer to earlier in the sentence, which helps the model maintain coreference resolution. This is particularly evident in sentences where a pronoun appears after its antecedent noun.

Example Sentences:
- "John went to the store because [MASK] needed milk"
- "The dog barked when [MASK] saw the mailman"

