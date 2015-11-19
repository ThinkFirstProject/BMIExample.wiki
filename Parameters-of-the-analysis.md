It is very difficult to objectively quantify the quality of a BDD tool, because every reader has its own preferences, legacy, ... So a tool which would be excellent for company x because it utilizes the GWT syntax, wouldn’t be advisable for company y because they don’t want to use the GWT syntax. Keep in mind that BDD is about generating high quality software and communication, so the manner in which this is performed is irrelevant. For this reason every tool will be reviewed for what that can, and can’t do, and It is up to the reader to decide which tools suits their needs. 

So in which way are the tools “compared” to one and other? The roots of BDD lie in TDD(Test Driven Development) . And as the name states, the development is fuelled by tests. In BDD the development is fuelled by specifications, which we want to make executable as tests, but in a more readable manner. This means that the rules for TDD and agile still apply. A common used practice in TDD is working by the V-model, where we have several development stages that have their own kind of software tests.

_Figure 2: V-model_

![Figure 2: V-model](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/fig2.png)

And by using this model we generate a set of tests which can be stacked as follows:

_Figure 3: Pyramid of automated tests_

![Figure 3: Pyramid of automated tests](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/fig3.png)

*To preform said analysis, a small web application which can calculate the BMI of a person has been developed, for which we have written various type of tests that are implemented in each tool:
This list of automated tests is comprised out of the following:

* Acceptance tests
* Service tests
* Unit tests
* Database test
* GUI tests

_* The tests and the application are available in the repository_