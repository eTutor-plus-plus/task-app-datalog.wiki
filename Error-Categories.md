Error categories represent possible categories of errors in queries. These errors are analyzed by the app as soon as it is ensured that both the sample solution and the solution to be analyzed are syntactically correct and executable.

## Datalog

The following error categories exist for datalog tasks:

* **Missing Predicate**: Predicates that are contained in the solution result, but not in the submission result.
* **Missing Fact**: Facts that are contained in the solution result, but not in the submission result.
* **Superfluous Fact**: Facts that are contained in the submission result, but not in the solution result.

When creating a task, for each category a point penalty has to be specified. Furthermore, a grading strategy has to be defined for each error category. The following grading strategies exist:

* **KO**: If an error of a certain category was detected, this is a K.O. criterion for the whole query. The consequence are zero achieved points.
* **GROUP**: An error has to be considered only once for the whole error category when grading.
* **EACH**: Each error has to be considered when grading.

## Answer Set Programming

Answer Set Programming does not have any error categories, which means submissions can be either fully correct or false.