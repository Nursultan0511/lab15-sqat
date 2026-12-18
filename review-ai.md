# AI review — PR #1 diff

Review basis: the multiply/divide changes in PR #1, including the test cases visible in the final local branch. The GitHub PR had already been merged before this review could be completed, so accepted fixes are being carried in a follow-up change.

## Findings and author decisions

1. **Accepted — multiplication sign coverage.** The tests cover positive × positive, positive × zero, and positive × negative, but not negative × negative. Since sign handling is part of the new behavior, add a test such as `multiply(-3, -4) == 12`. Added `multiplyTwoNegativeNumbers`.
2. **Accepted — division contract clarity.** `divide` returns an `int`, so Java truncates a fractional quotient toward zero. The test name shows this behavior, but the original method documentation did not. Clarify it in the method Javadoc. Updated the Javadoc.
3. **Rejected — integer overflow handling.** `multiply` can overflow for large `int` operands. The task asks for integer multiplication and specifies no overflow policy; the existing `add` and `subtract` methods also use normal Java `int` arithmetic. Keep the same behavior unless the calculator contract is expanded.

The accepted findings are in the follow-up commit because PR #1 was already merged.
