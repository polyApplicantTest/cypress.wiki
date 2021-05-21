# Welcome!
In this assignment, we want to find out if a candidate is capable of the following aspects when it comes to cypress.
* Be able to set up a Cypress multi-site test framework from scratch
* Know how to use Cypress-APIs + some of the key features
* Follow best practices on structuring code and test design
* Generate HTML report with context info after test run

The deliverable of this assignment is
* a public project under your own account in GitHub
* video recordings of your test run from the project

***

# Game On!
Sites to automate are 
* https://www.linkedin.com/
* https://www.cypress.io/

***

## Level#0: Setup a Cyperss multi-site test framework
In this task, you will setup a cypress test framework from scratch
Requirements:
* It should support testing multiple sites
* By passing site name as parameter, linkedin or cypress, test specs from either site can be opened up or run directly via command line.

***

## Level#1: Document your cypress project in README.md file
In this task, the main goal for anyone who can download your repo shall be able to use it by reading up info from README.md file
Requirements:
* Specify pre-requisite if any
* Specify how to install dependencies 
* Specify recommended IDE if any
* Specify examples on how to open / run cypress tests via CLI

***

## Level#2: Manipulate cookies
Requirements:
In this task, you will produce a test spec for https://www.linkedin.com/
* Go to Linkedin landing page
* Find the language cookie which config the site
* In case it is Swedish by default, set to English. 
* Then the outcome after setting the cookie, with a page reload, the site is in English. 
* Do vice versa if the language is English by default. No worries if your condition is different than ours. We will figure it out by your test script.
* Assertion can be text context visible on any element on the landing page

**Hints: Use Chrome DevTool to find out the cookie**

***

## Level#3: Use REST API for to facilitate test steps
Requirements:
In this task, you will produce a test spec for to accept cookie consent for Linkedin landing page https://www.linkedin.com. The cookie consent banner is show on top of the page initially. The button "accept cookies" is to be clicked in order for the banner to disappear. Instead of doing the click, there is a way to execute a REST API request to do the same.
* Find the endpoint and experiment the request
* Assertion can be that the banner disappears
* Think about code reusability if this code block will be executed repetitively in the future. What would you do?

***

## Level#4: Login and Logout tests 
Requirements:
In this task, you will produce a test spec for to login then logout https://www.linkedin.com/ via UI actions
* You can use an existing test accounts with username: **qa001.polystar@gmail.com** and password: **Test123!**
* Two tests shall be in one spec. One is for login. The other is for logout
* Think about what assertions you want to add in between test steps or at the end
* Think about what the best practice is to identify a DOM element. Is it implemented in Linkedin pages?

***

## Level#5: automate two features on Linkedin site
Requirements:
In this tasks, you will produce a test spec with two tests. One for each feature.

Feature #1 - I as a linkedin user, after login, can search jobs on page https://www.linkedin.com/jobs/ so that I can find relevant job ads.
* Pick your own keywords
* You decide what assertions are good enough

Feature #2 - I as a linkedin user, after login, can send private messages to one of my connections on page https://www.linkedin.com/messaging/thread/new/
* The connection name is "Tobias Karlsson" on top of the search list
* Send two round of messages
* You decide what assertions are good enough 

Common requirements for both tests
* Create a reusable login command for test preparation
* Create a reusable logout command which is done via REST API request for test tear down

***

## Level#6: automate two features on Cypress site
Requirements:
In this tasks, you will produce a test spec with several tests. One for feature #1 and multiple for feature #2.

Feature #1 - I as a vistor, can scroll section by section until I reach footer part on page https://www.cypress.io/features
* Make assertions based on one key visible element of each section

**Hints: The sections are under tag main. Footer section is outside of maiin.**

Feature #2 - I as a visitor, can subscribe newsletters on page https://www.cypress.io/whats-new
* We need to design multiple tests cases. One for a happy path test, several for negative ones with an invalid email input

***

## Level#7: generate a HTML report after run
Requirements:
In this tasks, your goal is to produce a HTML report after all tests are executed.
* With only one command line, it shall take care of preparation prior to all test runs, execute test runs and generate final HTML report

**Hints: find out what other report packages(dependencies)**
**Hints: find out what cypress configurations are to set**
**Hints: find out where you can chain command lines into one**

***

## Level#8: add additional test context into the HTML report

**Note: this level will be dependent on the completion of level#7 tasks**

Requirements:

Add the following three category of info in a final HTML report
* Text info: an example, Gherkin Syntax to describe the feature associated to the test.
* Screenshots of failed test step
* Recorded video 

***

## Level#9: shine your way
Maybe it is not much challenge for you to accomplish above levels. You want to show us some more examples on how you mastered cypress. Feel free to do so. Just include that as extra info in README.md file in your repo.

***

# Questions or Feedbacks
Don't hesitate to email yunlong.huang@polystar.com and jan.gustafsson@polystar.com so we can get back to you ASAP!!!
