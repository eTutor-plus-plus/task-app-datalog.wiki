## Task Group

Task groups consist of two sets of facts. One set for Diagnose (and Run)-Evaluation and one set for Submission-Evaluation.

## Task

A task always belongs to a task group.

### Datalog

The following information is required for a task:

* **Maximum Points**: The maximum reachable points.
* **Solution**: The rules that represent the solution. The solution must not contain any queries.
* **Query**: The queries should return the predicates that are checked. Other predicates are not compared with the sample solution. Several queries can be separated by a semicolon, e.g. `hasSon(X,Y)?;hasDaughter(X,Y)?`.
* **Terms**: To exclude certain terms that occur in the facts from manipulation, define them again here. E.g. 'hasChild(peter,_). to exclude the term 'peter' from the manipulation if it occurs in position 1 of the predicate 'hasChild'. Terms are manipulated during submission to prevent students from simply entering the facts and not the rules.
* **Penalty points**: Penalty points for various error categories. For details on error categories see the appropriate [Wiki-page](https://github.com/eTutor-plus-plus/task-app-datalog/wiki/Error-Categories).

### Answer Set Programming

The following information is required for a task:

* **Maximum Points**: The maximum reachable points.
* **Solution**: The rules that represent the solution. The solution must not contain any queries.
* **Maximum Integer**: The value that should be passed to the. `-N` parameter of DLV.