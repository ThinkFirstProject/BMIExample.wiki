When writing acceptance test, readability and communication/collaboration with non-technical personnel is important. Because these tests encompass the behaviour determined by the customer/business analyst. It is in light of this core feature, we are going to analyse the tools.

**Specflow**

Because of the separation between specification and test implementation, specflow is very much up to this task to actually have the business analyst writing the specifications. And because this separation also allows to utilise a tool like Pickles to decouple the specifications from the test-results, It is easy to clearly communicate the specifications among the stakeholders. Also it very easy to read the specifications without generating an output report.

**NSpec**

Because communication/collaboration with non-technical personnel is key in this stage, the use of NSpec is not advisable due to the lack of a decent reporting system and the integration of specifications and test code. 

**BDDfy**

Because of the integration of specifications and test methods in the same file, it is harder to utilise this tool in this stage. It is possible however to generate a nice report to use it for communicating with non-technical personnel. But without technical knowhow of the business analyst/customer, the specifications have to be written by programmers/testers, containing the specifications written in the DSL linked to empty test headers.
