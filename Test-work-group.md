# Objective:

Objective of this work group is to get to know all the functions what is coming in a given
release (Need to align with release planning) and test those function thoroughly including 
stress test / loop test. And have shared test results / test cases / test planning.  

To be finalized:

All are invited to join the work group. Interested folks can join the group.
 https://ibm.webex.com/meet/sivas.srr 

Discussion points are as follows: 

***

**Feature test owner:**

* Option 1: Anyone can test any - Definitely this brings freedom and improve the quality 
* Option 2: Organization which drops a new feature should take the responsibility of testing?


***

**Test plan repository:**

* Where we should have test plan repository?
* robot way of generating test plan document is enough?
      * This is applicable only for automated test 
* How to deal with test cases which is not automated?
      * Shall we create only test case and keep it in the repository with expected result
* Test result: Where we should keep test result without exposing organization internal details
< Some organization may not like exposing their IP / other internal details to go out in public >
< We have a tool to suppress IP from the robot output and creates PDF>

**Preferred language/platform to automate test cases**

Objective: Easy to generate test case, less debug effort, Coding should be simple and understandable
* Robot framework
* Python for complicated libraries which is not available in robot framework / tools for testing. 
* Shell script
* Contribution guidelines - [https://github.com/openbmc/openbmc-test-automation/blob/master/CONTRIBUTING.md](https://github.com/openbmc/openbmc-test-automation/blob/master/CONTRIBUTING.md)

**Test pain areas:**

For eg. Jenkin support with power based web chrome / geicko driver

**Pain areas observe in openbmc feature**

Intermittent BMC hang - (Good news) Which is not observed during our loop test of recent kernel changes.


**Meeting Timing: TBD**

Frequency: Bi-weekly / Monthly 
Meeting time: TBD

**Repository Branch out**

* Shall we align with our base/parent openbmc repository
