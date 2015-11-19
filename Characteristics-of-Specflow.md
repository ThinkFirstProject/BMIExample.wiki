In specflow, 2 type of files are used. A specs file where you write the specification in the used domain specific language(DSL) and a step file where the actual test code is written. A parser will perform the binding between the text written in the specification file and the actual test methods. Because of this, it is feasible to have the specifications written by non-technical personnel(e.g. the client). Not only is it possible to have non-technical personnel write the specifications, it is also possible to write the specifications in any kind of text processor, with no need of any development tools. The separation also allows for the tester to write his test procedures without interfering with the writing of the specifications and vice versa. 
Because of the separation it is also possible to publish a report without the test results. This might make it easier when reviewing the specification or when you want to generate documentation. This feature is not native to specflow. For this we rely on Pickles to generate the report, for which you can find an example in the image below.

_Image1: Report with no test results from Pickless_

![Image1: Report with no test results from Pickless](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image1.png)

Specflow also relies on using the GWT syntax and has support for the DSL in a variety of languages. 

Steps are also commonly known throughout the same test project. Meaning that the same step method can be called from different specification files. This makes it easier to access common steps, but makes it harder to separate specification that look the same, but have a different implementation.

This tools also allows the writer to auto generate the step definitions from the specifications file. This step generator will produce the attributes for linking, and the method header*.

It is also very easy to inject variables and data tables into your specifications. Which is certainly a big plus.

An example of the implementation of executable specs in specflow can be found in the images below.

_Image2: Specifications file_

![Image2: Specifications file](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image2.png)

_Image3: Step file_

![Image3: Step file](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image3.png)

Specflow allows you to connect to other test runners than the default one, but you need a interface layer between specflow and the test runner of your choice. And for most common test runners(nUnit, Resharper,...) this interface already exists. Meaning that specflow is usable with a variety of test runners out of the box. The choice in this analysis has fallen onto SpecRun, because it provides a nice html output file(example below).

_Image 4: Html test report by SpecRun_

![Image 4: Html test report by SpecRun](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image4.png)

_*Refactoring is not automatically when generating specifications, thus beware of this fact._