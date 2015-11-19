Unit tests are inherently used by developers/testers. Meaning that because of the technical knowhow of the audience, the clear separation of specs and implementation isn’t necessary. Nor is it even necessary to adhere to the concept of executable specifications. Creating executable specifications takes up time to write and implement, so the advantage of having clean readable specifications has to be weight out against the use of well-known basic unit tests which take less time to write. But although the tests are written faster in the traditional unit test frameworks, in the long run, having specifications which function as tests and living documentation might be considered favourable. An added value is that more information can be put in the tests in a readable fashion when using executable specifications.

Putting aside the discussion between whether or not executable specifications should be used on a unit level. When we do use this technique, the core requirement is ease of use for the developer/tester when developing unit tests.

In the sample project there are 2 types of unit tests implemented. One which utilises mocking for dependency separation and one without mocking. The used framework is called Moq.

**Specflow**

The clean separation between specifications and test implementation could even more so than with service tests be a disadvantage. . With this I mean is harder to derive the behaviour of a certain step because the specification(s) to which it belongs are written in a separate file. So when implementing the step, it might be necessary to switch between different files. Which could be looked at as a disadvantage, especially when the advantage of not having to communicate with non-technical personnel disappears.

On the other hand, there lies a great advantage in having an auto-generator for the step-definitions and having an easy way to inject data tables to make your tests data driven.

There is one feature which could be both be interpreted as advantage or disadvantage. Steps are commonly known throughout the same test project. Meaning that the same step method can be called from different specification files. This makes it easier to access common steps, but makes it harder to separate specification that look the same, but have a different implementation. So with the amount of tests being the greatest at the unit level, it is not inconceivable that there are many steps that are described the same, but have a different implementation(e.g. “When I try to save the changes”). In this case you have to add tags to the steps, and you cannot forget a single one. Otherwise tests could have a false positive or false negative.

**NSpec**

Because of its low level approach, the unit level might be the place when NSpec might come to its right. But due to the lack of decent rapport generation, collaboration is still very hard. It is also harder to inject data tables than with the other tools. So when collaboration is of a lesser issue or when GWT is not wanted. NSpec might be a valuable tool to use.

**BDDfy**

Being the tool which lies in between NSpec and Specflow, it makes sense that this tool is at its best at the level of unit testing. Communicating with non-technical personnel isn’t a requirement and it is easier to reuse the same step definitions(as with specflow), but create a different behaviour for each one. It is also a big advantage that the step between traditional unit testing and writing a test with BDDfy is small, caused by a great resemblance between the two. You even have the choice of not haven’t to write specifications at all, but the topic whether or not to use executable specs isn’t relevant to this research project.

The greatest drawback is the greater programming labour than with Specflow(no auto-generator). It’s also harder to inject data tables(a property for each variable in the tables).