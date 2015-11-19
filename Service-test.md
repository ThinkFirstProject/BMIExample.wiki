Service tests can embody specifications from both the customer/business analyst and the developers/testers. This means that there is a different type of audience who write out the specifications for the tests. So it’s up to the user to determine which approach is most valuable. The core parameters lie in communication(possible with non-technical personnel) and ease of implementation the actual test.

**Specflow**

The main advantage for writing specifications in this tool are the same as with the acceptance test, being the separation between specification and test implementation. But as this level of test will certainly contain specs/tests written by developers/testers, this separation could actually be a (small)disadvantage. It is somewhat harder when you want to hook up the actual tests to the specifications. With this I mean is harder to derive the behaviour of a certain step because the specification(s) to which it belongs are written in a separate file.

The possible disadvantage of it being harder to implement the actual test methods are partially/completely compensated by the fact that the step definitions can be auto generated and, that is very easy to inject variables and data tables in your specifications , which is a big plus for the testers who actually have to implement the steps.

**NSpec**

As stated before, NSpec is not recommended to be used for communication with non-technical personnel. And considering the deep intertwining of specification and test method and the lack of decent test output, it is very hard to read the specifications and makes it also very hard to communicate/collaborate. Furthermore, this tool has a very low level approach. Meaning that using this tool for this level of tests might not be recommended.

**BDDfy**

Where with specflow you have a clean separation between specification and test implementation, which can be a small hindrance when implementing the actual tests. You have BDDfy, where the specifications and test implementation are intertwined, but still separated in the same file. Meaning that there is a specification part, where there is a direct pointer to the implantation part, which resides in the same file.

A disadvantage with this tool is the fact that data tables require more work to implement, and there is no auto generation of the step methods, which results in more programming labour. But an equal advantage is the fact that the used format when writing specs and steps has great resemblance to traditional unit testing frameworks, which provides an easier transition for the developer/tester.
