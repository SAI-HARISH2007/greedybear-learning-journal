# My first contributions

## Learning to enter an unfamiliar codebase

My first contributions to GreedyBear started with a familiar difficulty: understanding enough of the codebase to make a focused change without assuming that the surrounding system worked as it appeared.

The most useful habit was following the data. For command sequences, I traced event normalization into Hit objects and `_process_commands()`. For the scoring bug, I followed the dataframe through encoding and model alignment. For classifier training, I followed targets into splitting and probability prediction.

In each case, reading the code around the failing function mattered more than searching for a quick edit. The root cause was usually in an interaction between parts of the system rather than in a single line.

## Reproduction before a fix

Reproducing a bug gave me something concrete to reason about. It showed whether my assumptions matched actual behavior and gave the eventual regression test a clear purpose.

The reproductions also changed how I approached fixes:

1. For command sequences, I needed to test repeated sightings and out of order timestamps.
2. For multi value features, I needed to use more than one configured feature to expose the ordering problem.
3. For classifier training, I needed a real scikit learn classifier because mocks could hide its one column probability behavior.

A useful test is often not the simplest test. It is the test that exercises the distinction which the original implementation handled incorrectly.

## Reading issues and discussing semantics

Issue discussions helped separate a reported symptom from the intended behavior. The CommandSequence issue discussion, for example, clarified whether `last_seen` should represent sensor event time or Django processing time.

That kind of decision is important. Two implementations can make `last_seen` change while producing different meanings. The better fix was the one that matched the field's role and did not let later processing of an older event move it backward.

## Working with maintainers and review

At the time these entries were prepared, some available pull request histories did not show written review comments or change requests. I still treated CI, issue discussion, test coverage, and self review as part of the review process.

Before submitting, I tried to check:

1. Does the change address the reported behavior?
2. Does it preserve nearby behavior?
3. Are new tests focused and readable?
4. Is the pull request description accurate about scope and testing?
5. Did I avoid claiming a result that I did not verify?

## What I learned

I learned that a small diff can contain a significant semantic decision. Moving one function call, changing one update condition, or preserving an existing model can matter more than the number of changed lines suggests.

I also learned that tests should reflect the real boundary of the bug. Plain dictionaries may not represent Hit objects. A probability mock may not represent a fitted scikit learn classifier. A test for a current configuration may miss a bug that appears after configuration expands.

Most importantly, I became more comfortable saying that I do not yet know something, reproducing it, and narrowing the question. Familiarity with a codebase comes from reading, tracing, testing, and explaining behavior, not only from submitting a patch.
