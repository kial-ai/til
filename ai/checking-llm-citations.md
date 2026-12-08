# Checking LLM citations against the source

An LLM that answers from documents should quote its source. But a quote can be
invented too. Before trusting an answer, check two things:

1. **The quote exists** in the source document.
2. **The quote supports the claim**, especially its numbers.

Check 1 is cheap and fully automatic. Check 2 needs rules for numbers and an
LLM judge (plus human spot checks) for meaning.

## 1. Does the quote exist?

Normalise first, then try an exact match, then a fuzzy match.

```python
import re
import unicodedata
from difflib import SequenceMatcher


def normalize(text: str) -> str:
    # NFKC folds full-width digits and letters (１２３ -> 123), common in Japanese filings
    text = unicodedata.normalize("NFKC", text)
    text = text.replace("“", '"').replace("”", '"').replace("’", "'")
    return re.sub(r"\s+", " ", text).strip().lower()


def quote_found(quote: str, source: str, threshold: float = 0.92) -> tuple[bool, float]:
    q, s = normalize(quote), normalize(source)
    if q in s:
        return True, 1.0
    # Fuzzy fallback: best match over windows the size of the quote
    best, step = 0.0, max(1, len(q) // 4)
    for i in range(0, max(1, len(s) - len(q) + 1), step):
        window = s[i : i + len(q)]
        best = max(best, SequenceMatcher(None, q, window).ratio())
    return best >= threshold, round(best, 3)
```

```python
source = "売上高は２兆４，３１５億円となりました。Net sales were 2,431.5 billion yen."

quote_found("売上高は2兆4,315億円となりました", source)    # (True, 1.0)  full-width digits folded
quote_found("Net sales were 2,431.5 billion  yen", source)  # (True, 1.0)  extra space ignored
quote_found("Net sales were 2,500.0 billion yen", source)   # (False, 0.765)
```

## 2. Do the numbers match?

Fuzzy matching forgives small edits, and a one-digit change is a small edit.
So numbers get their own strict rule: every number in the claim must appear
in the quote.

```python
def numbers_supported(claim: str, quote: str) -> bool:
    nums = lambda t: set(re.findall(r"\d[\d,]*\.?\d*", normalize(t).replace(",", "")))
    return nums(claim) <= nums(quote)


numbers_supported("Sales were 2,431.5 billion yen", "Net sales were 2,431.5 billion yen.")  # True
numbers_supported("Sales were 2,500 billion yen", "Net sales were 2,431.5 billion yen.")    # False
```

## Lessons

- **Normalise before matching.** Japanese filings mix full-width and half-width
  characters; without NFKC, true quotes fail.
- **Exact first, fuzzy second.** Fuzzy only covers PDF line breaks and spacing.
- **Numbers are strict.** Never let a fuzzy score approve a figure.
- **Existence is not support.** A real quote can still be about another year or
  segment. That part needs a judge model and human spot checks.
- **Log the score.** The share of failed quotes is a direct measure of made-up
  citations.
