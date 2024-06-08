This page provides a brief overview of the evaluation logic of the Answer Set Programming tasks.

## 1. Initialization

First, the corresponding datalog factrs are selected depending on the selected execution mode. For execution mode `SUBMIT` the submission-facts are used, otherwise the diagnose-facts are used.

## 2. Execution

In the next step, the submission and the solution get executed. Therefore the facts and the submission/solution get combined into one file.

### 2.1. Execution of Submission

In the second step, the submitted Datalog-rules are executed. If the submission contains a syntax-error the evaluation will abort and an corresponding error message with a grading of zero points will be returned.

### 2.2. Execution of Solution

If the submission mode is `RUN` the solution will not be executed and the result of the students' solution will be used as solution result for evaluation. Otherwise, the Datalog-solution gets executed.

## 3. Analysis

In order to analyze the submission the results of the submission and the solution get compared.

### 3.1. Consistency

First, the consistency is checked. The consistency check fails if there is a predicate that is not consistent, i.e. has several facts with different arity.

### 3.2. Comparison

After analysis of the consistency the submission result and the solution result get compared. This is done by first checking if both contain the same amount of models. If the amount of the models is not the same, the submission is not correct. If the submission and solution result both have the same amount of models, it is checked whether both contain the same models.

## 4. Grading

If the submission is correct all points will be awarded, otherwise zero points will be awarded (all or nothing).

## 5. Report

The level of detail in the report depends on the submission mode and the feedback level.

### 5.1. General Feedback

If the submission mode is `RUN` the general feedback will state whether the syntax is correct or incorrect.
Otherwise, the general feedback states whether the submission is correct or incorrect.

### 5.2. Criteria

The Syntax-criterion is always returned (correct or incorrect).

For each error-category an criterion will be added if it is violated and the submission mode is not `RUN` and the feedback-level is above zero. If the submission mode is `SUBMIT` and the feedback level is above zero, only a general and no detailled message will be added.

The submission query result will be added if the submission mode is `RUN` or `DIAGNOSE`.