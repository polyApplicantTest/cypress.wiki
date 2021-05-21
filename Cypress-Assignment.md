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
Requirements:
* By passing site name as a parameter, linkedin or cypress, test specs from either site can be opened up or run directly via command line.

***

## Level#1: Document your cypress project in git README.md file
Requirements:
* Specify pre-requisite in order to run cypress tests in your project
* Specify how to install dependencies 
* Specify recommended IDE if any
* Specify examples on how to run cypress test via CLI

***

## Level#2: Manipulate cookies
Requirements:
In this tasks, you will produce a test spec for https://www.linkedin.com/
* Go to Linkedin landing page
* Find the language cookie which config the site
* In case it is Swedish by default, set to English. 
* Then the outcome after setting the cookie, with a page reload, the site is in English. 
* Do vice versa if the language is English by default. No worries if your condition is different than ours. We will figure it out by your test script.

**Hints: Use Chrome DevTool to find out the cookie**

