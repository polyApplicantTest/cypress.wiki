# Welcome!
In this assignment, we want to find out if a candidate is capable of the following aspects when it comes to cypress.
* Be able to set up a Cypress multi-site test framework from scratch
* Know how to use Cypress-APIs + some of the key features
* Follow best practices on structuring code and test design
* Generate HTML report with context info after test run

The deliverables of this assignment are
* A public project under your own account in GitHub
* Video recordings of test run of all test specs that you have completed from the project

You can choose which levels below you decide to implement. Some levels depend on completing another level.

***

# Game On!
Sites to automate are 
* https://www.linkedin.com/
* https://www.cypress.io/

***

## Level #0: Setup a Cypress multi-site test framework
In this task, you will setup a cypress test framework from scratch
Requirements:
* It should support testing multiple sites
* By passing site name as parameter, linkedin or cypress, test specs from either site can be opened up or run directly via command line.

***

## Level #1: Document your cypress project in README.md file
In this task, the main goal for anyone who can download your repo shall be able to use it by reading up the info from README.md file
Requirements:
* Specify pre-requisite if any
* Specify how to install dependencies 
* Specify recommended IDE if any
* Specify examples on how to open / run cypress tests via command lines

***

## Level #2: Manipulate cookies
In this task, you will produce a test spec for https://www.linkedin.com/

Requirements:
* Go to Linkedin landing page
* Find the language cookie which config the site
* In case it is Swedish by default, set to English. 
* Then the outcome after setting the cookie, with a page reload, the site is in English. 
* Do vice versa if the language is English by default. No worries if your condition is different than ours. We will figure it out by your test script.
* Assertion can be text context visible on any element on the landing page

**Hints: Use Chrome DevTool to find out the cookie**

***

## Level #3: Use REST API for to facilitate test steps
In this task, you will produce a test spec for to accept cookie consent for Linkedin landing page https://www.linkedin.com. The cookie consent banner is show on top of the page initially. The button "accept cookies" is to be clicked in order for the banner to disappear. Instead of doing the click, there is a way to execute a REST API request to do the same.
* Find the endpoint and execute the request in the test spec
* Assertions can be that the banner disappears
* Think about code reusability if this code block will be executed repetitively in the future. What would you do?

***

## Level #4: Automate login and logout tests on Linkedin site
In this task, you will produce a test spec for to login then logout https://www.linkedin.com/ via UI actions
* You can use an existing test accounts with username: **qa001.polystar@gmail.com** and password: **Test123!**
* Two tests shall be in one spec. One is for login. The other is for logout
* Think about what assertions you want to add in between test steps or at the end
* Think about what the best practice is to identify a DOM element. Is it implemented in LinkedIn pages?
* Security aspects? Should password be stored in repository?

***

## Level #5: Automate two features on LinkedIn site
In this task, you will produce a test spec with two tests. One for each feature.

Feature #1 - I as a linkedin user, after login, can search jobs on page https://www.linkedin.com/jobs/ so that I can find relevant job ads.
* Pick your own keywords which make sense
* You decide what assertions are good enough

Feature #2 - I as a linkedin user, after login, can send private messages to one of my connections on page https://www.linkedin.com/messaging/thread/new/
* The connection name is "Tobias Karlsson" on top of the search list
* Send two rounds of messages
* You decide what assertions are good enough 

Common requirements for both tests
* Create a reusable login command for test preparation
* Create a reusable logout command which is done via REST API request for test tear down

***

## Level #6: Automate two features on Cypress site
In this task, you will produce a test spec with several tests. One for feature #1 and multiple for feature #2.

Feature #1 - I as a visitor, can scroll section by section until reaching footer part on page https://www.cypress.io/features
* Scroll the page from the top to the bottom footer section by section
* Make assertions based on one key visible element of each section

**Hints: The sections are under tag "main" in HTML Doc. Footer section is on the same level as tag "main".**

Feature #2 - I as a visitor, can subscribe newsletters on page https://www.cypress.io/whats-new
* We need to design multiple tests cases. 
* One for a happy path test. 
* Several for negative ones with different cases of invalid email inputs

***

## Level #7: Generate a HTML report after test run of all specs
In this task, your goal is to produce a HTML report after all tests are executed.
* With only one command line, it shall take care of preparation prior to all test runs, execute test runs and generate final HTML report

**Hints: Figure out what other report packages(dependencies) are needed**

**Hints: Figure out what cypress configurations are to set**

**Hints: Figure out where you can chain command lines into a single one**

***

## Level #8: Add additional test context info into the HTML report

**Noted: This level will requires the completion of level#7 tasks**

In this task, you will add the following three categories of info in a final HTML report
* Text info: an example, use gherkin syntax to describe the feature associated to the test.
* Screenshots of failed test step
* Recorded videos

**Noted: all three categories of context info needs to be attached to each test result.**

***

## Level #9: Shine your way
Maybe it is not much challenge for you to accomplish above levels :-). You want to show us some more examples on how you mastered cypress. Feel free to do so. Just include them as extra in your repo.

***

# Questions or Feedbacks
Don't hesitate to email jan.gustafsson@polystar.com and I will get back as soon as I can!!!
