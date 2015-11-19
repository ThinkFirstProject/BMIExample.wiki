BDDfy resembles specflow in the way that here also, the GWT syntax is used. But differs from it, that the test methods and the specifications are intertwined with each other in one file. This means that there is no separation between specification and test method, what enables a tighter coupling between a test method and its specification step, making it easier to find your way around. This intertwining also makes it easier to define steps that look alike, but have a different implementation.

Because of the above mentioned intertwining, it is not possible to write specifications outside of the development environment, and it also isn’t very accommodating to non-technical personnel for writing specifications on their own.  Furthermore, it is not possible like with specflow to generate the report without the test results(without writing you own tool), even with a tool like Pickles.

The way you implement executable specifications in BDDfy has a great resemblance to writing regular unit tests in e.g. nUnit, making it easier for developers and testers to make the switch. 

BDDfy also enables for writing GWT specification in the common tongue of the writer, via the output rapport(you can define the text to the output). But not in the specification itself.

It is also possible to inject variables, just as easy as in specflow. But injecting data tables requires more work, being the definition of properties for each variable used in the data tables. 

In the image below you view an example of implementing an executable specification in BDDfy.

_Image 5: Writing specification in BDDfy_

![Image 5: Writing specification in BDDfy](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image5.png)

BDDfy uses its own test runner and allows you to create a html output report of your tests. It is also possible to connect any test runner to BDDfy in a simple way. Just write the specifications in any test environment(nUnit, MS-test, ...) and run that test runner to get the result. Which makes it very flexible. Below you can find an image of the output result:

_Image 6: Html report by BDDfy_

![Image 6: Html report by BDDfy](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image6.png)

It also isn’t required to write user stories. But considering we are aiming at executable specifications. This feature won’t be looked into any further. Consider it as a bonus feature.