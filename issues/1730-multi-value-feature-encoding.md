# Issue #1730: Multi value feature encoding

**Status:** Completed and merged

**Related pull request:** #1730

**Original issue:** #1726

**Area:** Machine learning feature preprocessing

## 1. The problem

`MLModel.score()` processed multi value features in a loop. Inside that loop, it called `add_missing_features()` after encoding each feature.

`add_missing_features()` returned only the feature columns expected by the trained model. As soon as the first multi value feature was encoded, raw columns that were not model features could be removed. If there was another multi value feature later in the loop, that raw column might already be gone, causing `multi_label_encode()` to raise `KeyError`.

The repository currently had only one entry in `MULTI_VAL_FEATURES`, so the bug was latent. It would become visible as soon as a second multi value feature, such as ports, was added.

The expected behavior was that scoring should encode every multi value feature and then align the resulting dataframe with the columns learned by the model.

## 2. Understanding the existing system

Training and scoring took slightly different paths:

1. Training encoded multi value features and did not call `add_missing_features()` inside the encoding loop.
2. Scoring copied the model input columns from the dataframe, encoded multi value features, and aligned the result with model features.
3. `multi_label_encode()` expanded a raw feature containing collections into one or more binary encoded columns.
4. `add_missing_features()` ended by selecting the columns represented by `feature_names_in_` or the training feature list.

The asymmetry mattered. The training path encoded all configured features before returning a complete encoded matrix. The scoring path was inserting `add_missing_features()` between individual encoding operations, where it should only have been called after all of them.

## 3. My investigation

I inspected `MLModel.score()`, `RandomForestBase.train()`, `multi_label_encode()`, and `add_missing_features()`. The most important observation was that `add_missing_features()` was not just adding columns. It also selected a final feature set and dropped columns outside that set.

I reproduced the risk by treating two fields as multi value features. After the first field was encoded and missing features were added, the raw column for the next field was no longer in the dataframe. The next encoding call could not find it and raised `KeyError: 'ports'`.

The initial misunderstanding would be to view this as an encoding function bug. Encoding only failed because scoring removed an input column before encoding reached that input.

The root cause was ordering: missing feature alignment happened before the loop was complete.

## 4. Technical concepts I learned

### Multi value encoding

A raw value such as `["A", "B"]` is not automatically represented as a numeric model feature. The encoding process can create columns such as `has_A` and `has_B`, with binary values indicating whether that item appears.

The raw source column is still needed while each feature is being expanded. Removing it too early makes later encoding impossible.

### Feature alignment

After preprocessing, the dataframe passed to a fitted model should match the model's expected columns. `add_missing_features()` handles that alignment. It can add absent encoded columns and, in this implementation, select the final expected feature set.

Feature alignment is therefore a final preprocessing step, not necessarily a step that belongs between independent transformations.

## 5. My approach

The fix was to move `add_missing_features()` outside the multi value feature loop:

1. Encode every configured multi value feature.
2. Add or remove columns so the dataframe matches the model.
3. Pass the aligned dataframe to prediction.

I considered changing `add_missing_features()` so it could avoid dropping raw columns. That might have made the loop look safer, but it would still leave a scoring path with a less clear preprocessing order and could affect other callers. Moving one call was smaller and matched the training path: transform all source features, then align the final result.

The pull request also added `TestScoreMultipleMultiValueFeatures`, which configured two multi value features and checked both successful scoring and exact column alignment.

## 6. Testing and verification

The pull request reported 27 scoring tests passing locally and a clean Ruff run. The full suite was left for CI.

The dedicated test covered:

1. Setting `MULTI_VAL_FEATURES` to two features.
2. Scoring a dataframe containing both raw features.
3. Confirming the dataframe passed to prediction matched `feature_names_in_`.
4. Confirming the resulting scores were correct.

The test is valuable because it fails on the old loop and succeeds after alignment is moved outside the loop.

## 7. Review feedback and improvements

The available pull request history did not include written review comments or change requests. The resulting change is intentionally small:

1. Encoding remains inside the loop.
2. Missing feature alignment moves outside the loop.
3. The regression test uses two multi value features so the old ordering cannot pass unnoticed.

The test does more than assert that no exception occurs. It verifies the exact input columns and score values, covering both preprocessing and output behavior.

## 8. Key takeaways

1. Transform all source features before final model alignment.
2. A helper can both add and remove columns, even if its name emphasizes one role.
3. Latent bugs may be hidden by current configuration.
4. Regression tests should exercise data shapes that are currently unsupported or not yet configured.

## 9. References

1. Original issue #1726
2. Related pull request #1730
3. GreedyBear scoring and random forest code
4. Pandas dataframe and feature preprocessing documentation
