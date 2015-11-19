Nspec has a completely different manner, in which to write executable specifications. Where with specflow and BDDfy you use the GWT syntax for defining your specifications. NSpec doesn’t use the GWT syntax(but can be emulated). NSpec lies more in the same style as RSpec, where with lamda expressions and contexts the flow/specifications is/are defined.

There is also no separation between specification and test method(step) resulting in the same kind of characteristics as BDDfy.

Because of the total lack of GWT and an even greater resemblance to unit testing. The transition to this tool for developers and testers is even smaller.

The tool uses its own test runner, which doesn’t make it possible to attach a custom test runner without writing your own interface layer. It is also possible to attach NSpec to MS-Test. But at the time of writing this rapport, it doesn’t work that very well.

At time of writing this, I have found no other way of printing the test output to any format besides the console window.

It is possible to easily inject variables into your specifications, but data tables are a hassle to implement. You actually have to generate a data table from scratch and use a loop to step through each row.

Even dough I have stated that there won’t be differentiated between good and bad. It should be noted that using this tool to collaborate with others is very hard. Making this tool not so practical, and making it less BDD’ish because collaboration/communication is a key element of BDD. So the use for this tool lies in the area where the other 2 are not wanted, or when communication/collaboration doesn’t apply that much(e.g. very small development/test teams).

In the image below, you can see an example of the implementation of executable specs in NSpec, where the GWT syntax is emulated(GWT in the output rapport).

_Image: Executable specifications in NSpec_

![Image: Executable specifications in NSpec](https://github.com/ThinkFirstProject/BMIExample/blob/master/_images/image.png)