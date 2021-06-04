# INTRODUCTION 
This page will contain guidelines and frameworks to use when testing, throughout the entire developing stage of the application.

***

> 

### TEXT BASED COMPONENTS
Components of this this type will be tested for grammatical errors as well as overall contents and relevance. The steps for this test are as stated below:

1. Fill out “Test case” card, mark with “uncompleted” symbol, and stick it to “arbetstavla”.
2. Submit text to proof reader “Grammarly”.
3. Check availability with two group members for separate “peer review”.
4. Assess and correct component based on feedback received from both tests.
5. Mark “Test card” with “Completed” symbol upon completion and passing of both tests.


***


### DATABASE
Testing of the database will be done according to ping and connectivity via the provided H2 DB interface. 
SELECT, INSERT and other SQL statements will be used to verify that specific data can be extracted, altered, inserted and updated correctly. The procedure of this test is presented below: 

![](https://cdn.discordapp.com/attachments/782656062460526653/850477004604440636/H2..PNG)


**To do: Press the “Test Connection” button, marked with an arrow.**






![](https://cdn.discordapp.com/attachments/782656062460526653/850476886273556520/H2...PNG)



**If a notice stating “Test successful” appears then the test has passed! And pressing “Connect” will then redirect to the Database.**

***


###  UNIT TESTING
In terms of unit testing the framework that will be utilized is [Junit 5](https://junit.org/junit5/).
Each application generated via Jhipster is configured with the support needed to generate unit tests with [Junit 5](https://junit.org/junit5/). Tests constructed in other frameworks are to be checked for compatibility with the current configuration of the the application from the Jhipster documentation.


***


###  INTEGRATION TESTING
Integration testing is to be done with the Jhipster configured “Spring Test Context Framework”, these tests are located in the “java” folder of the generated application which can be found by accessing the path “src/main/java”. All added integration tests are to be placed in that folder.