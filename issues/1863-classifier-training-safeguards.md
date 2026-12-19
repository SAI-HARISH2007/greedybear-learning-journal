# Issue #1863: Classifier training safeguards

**Status:** Completed and merged

**Related pull request:** #1863

**Original issue:** #1809

**Area:** Random forest training and target validation

## 1. The problem

Random forest classifier training could fail or interrupt the overall training job when the target did not contain enough examples in each class.

There were two main cases:

1. The target contained only one class. A real scikit learn classifier fitted on that target could return only one probability column. `Classifier.predict()` expected to read column 1, so it raised an index error.
2. The target had two classes but one class had only one member. The stratified train test split could raise a value error because the least populated class was too small.

In either case, an exception could leave `TrainModels.run()`, which also prevented later scorers such as the regressor from training. The fix needed to protect classifier training without discarding an existing usable model.

## 2. Understanding the existing system

The relevant flow included:

1. `RFModel.train()` prepared features and the training target.
2. `MLModel.split_train_test()` divided data into training and test sets.
3. Scikit learn fitted and evaluated the random forest.
4. `Classifier.predict()` read positive class probabilities from `predict_proba()`.
5. `TrainModels.run()` coordinated multiple model training jobs.

Earlier safeguards recognized one class and could fall back to a non stratified split. However, they did not cover targets with two classes and only one sample in a class. Existing tests also used a mock whose probability output always had two columns, so they did not expose the real scikit learn behavior for a single class.

## 3. My investigation

I reproduced both cases with a real `RandomForestClassifier`:

1. A target containing only False values produced one probability column. The expected positive probability column did not exist.
2. A target containing 9 negative samples and 1 positive sample reached scikit learn's stratified split and failed because the positive class had too few members.

The all negative and all positive cases also mattered for prediction. Once fitted on one class, a real classifier could return a probability matrix with one column, unlike the mock used in earlier tests.

I initially considered making prediction tolerant of a one column result and changing the split check to the minimum class count. However, the issue discussion leaned toward skipping training for insufficient classifier targets. Training on too little class data could replace an established model with a less useful one, while scoring could continue using the previously trained model.

## 4. Technical concepts I learned

### Class balance

A binary classifier generally needs enough examples from both classes to learn and evaluate its behavior. A target with only one class has no contrast to learn. A target with a two class split but one member in a class may be too small for reliable stratified separation.

### Stratified splitting

Stratification tries to preserve class proportions in training and test sets. It cannot work reliably when a class has too few samples or when the requested split would not provide enough representation.

### Preserving a previous model

When newly available training data is inadequate, a safer choice can be to keep the last usable saved model. Skipping retraining avoids replacing working behavior with a model fitted on insufficient evidence.

### Real versus mocked behavior

A mock should reproduce the important behavior of the dependency. A mock that always returns two probability columns can hide the fact that a real classifier fitted on one class may return only one.

## 5. My approach

The chosen approach was to validate classifier targets before retraining:

1. Count distinct target classes.
2. Count samples in each class.
3. If there are fewer than two classes or any class has fewer than two samples, log a warning and skip training.
4. Keep the existing model and saved state unchanged.

The split logic was also hardened for small targets. It now considers the number of classes and minimum class count rather than treating `nunique() < 2` as the only unsafe case.

I considered making `predict()` handle one probability column. That could prevent one type of crash, but it would not address unsafe stratified splitting and would not resolve whether retraining a model on insufficient data is desirable. Skipping inadequate retraining addresses the broader training failure and preserves the previously trained model.

## 6. Testing and verification

The pull request reported:

1. `uv run python manage.py test tests.test_rf_models`
2. All 13 targeted tests passed.
3. Ruff checks passed.
4. The full suite was not run locally, but CI passed on the branch on November 15.

The added tests used a real `RandomForestClassifier` for insufficient target scenarios:

1. All negative targets.
2. Targets with only one positive sample.
3. A target with at least two samples in each class to confirm successful stratified training.

The tests verified that inadequate training returned without replacing or saving the previous model and that a previously trained model could still produce predictions.

## 7. Review feedback and improvements

The available pull request history did not include written review comments or change requests. The implementation reflects the issue discussion and adds safeguards at two relevant levels:

1. `RFModel.train()` skips retraining classifiers with insufficient class support.
2. `split_train_test()` falls back when stratification is not possible for the target size.

The real classifier tests are an important improvement over mocks for this bug because they exercise scikit learn's actual probability output for single class targets.

## 8. Key takeaways

1. Quiet or small datasets can expose assumptions that normal datasets do not.
2. A target with two classes is not necessarily sufficient for stratified splitting.
3. Skipping unsafe retraining can be preferable to replacing a usable model.
4. Tests with real library behavior can reveal failures hidden by mocks.

## 9. References

1. Original issue #1809
2. Related pull request #1863
3. GreedyBear random forest training and scoring code
4. Scikit learn train_test_split and RandomForestClassifier documentation
