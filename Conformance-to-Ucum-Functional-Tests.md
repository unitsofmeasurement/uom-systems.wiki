## Conformance

You may declare conformance to these UCUM functional tests if your implementation accepts the functional tests xml file available at [https://unitsofmeasure.org/trac/attachment/wiki/FunctionalTests/UcumFunctionalTests.2.xml](https://unitsofmeasure.org/trac/attachment/wiki/FunctionalTests/UcumFunctionalTests.2.xml) as an input, and passes all the its test cases. The xml file is maintained by Grahame Grieve at [https://unitsofmeasure.org/trac/wiki/FunctionalTests#no1](https://unitsofmeasure.org/trac/wiki/FunctionalTests#no1)

You may qualify the conformance to particular kinds of cases if your functionality does not cover all the tests. Note that conformance to these tests does not equate to conformance to UCUM itself - though one could reasonably claim to be compliant with UCUM if one is conformant to these tests.

The following section will describe the content of the xml file as to help you write tests against it.

## Functional Test xml file description
The xml file contains the following section


***

### History
This section in the document merly serves as to document changes to the xml. It is the file history

***
### Validation

This section in the document list out tests cases and serve to validate units that should be available or not in the framework. Here is an example

Example 1: `<case id="1-101" unit="m" valid="true"/>`

Example 2: `<case id="1-102" unit="m/" valid="false" reason="/ is not followed by a term"/>`

In the above example, the id is used as a identifier to recognize a passing or a failing test. The **unit** attribute represents the unit that should be valid or not; based on the valid attribute value. The value **true** of the attribute **valid** indicate that the unit should be available on the framework and the value **false** indicate the opposite. The attribute reason which is only exists when the valid attribute is false gives the reason why the unit should not be available

***
### DisplayNameGeneration
This section tests whether the framework is able to print out a correct human readable form of the units. Here is an example

Example 1: `<case id="2-104" unit="m[H2O]" display="(meter of water column)"/>`

In the above test case, the display attribute shows the human readable form of the unit that the framework should comply to.

***
### Conversion


***
### Multiplication
