# Access information
All interested folks are invited to join the work group.  Meetings are held every other Thursday:
 - Thursday 2018-08-23 at 10:30am CDT

The telephone access is:
United States Toll Free 1-844-531-0958 (Toll - +1-669-234-1178)
India Toll - 0(STD Code)-64800002 For eg. (Bengaluru - 080-64800002)

Meeting number (Passcode): 928 662 307

The online meeting access is:
 - https://ibm.webex.com/meet/sivas.srr

# Objective:

Objective of this work group is to get to know all the functions what is coming in a given
release (Need to align with release planning) and test those function thoroughly including 
stress test / loop test. And have shared test results / test cases / test planning.  

Agenda:

Next call discussion (6 Sep 2018):  - Around the room on new topic to be discussed

* Previous instance action item discussion
* IBM test jenkin setup walk thru:
* Area interested to test and pickup. - This will be based on sufficient number of audience and representations
* https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/8018/ - A base for this workgroups documentation?


```
MoM of 28 Aug 2018 instance of meeting

Attendees:

IBM: Andrew, Joseph Reynolds, Michael Walsh, Sivas 
Google: Patrick Venture,  Nancy

Topic Discussed:

Self Introduction of new joinees:

Test Plan generation and place holder:

Decided to generate test plan generation using the robot framework in both html / CSV format and 
placed it in a common place like google folder -   AI Sivas

Security Vulnerability Scan:

Discussion on code scan capability during our CI  - Reynolds
Currently test team don’t do code scan , But need to explore whether this can be done part of CI and
also identify one tool which does both code scan and security vulnerability scan. (Easy for automation). 

Discussion on what are all tools we are using for security vulnerability scan:
Nessus, OpenVAS, Qualys

Dynamic CI:

Discussed  on dynamic CI and question raised on how to identify area based on the track details, 
Andrew highlighted there is a script available already and it is used internally. 

And also suggested this is too earlier to do dynamic CI. 

Test Code automation from other organization:

Patrick Venture highlighted that he will explore and see what other test cases can be uploaded
from Google. -AI 


OpenBMC Testing (for Google) Design:

Andrew suggested to use the below link for test design documentations
https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/8018/ 
Need to work towards baseline and start following it. 

IBM test jenkin setup walk thru:

This topic to be discussed / demo to the audience in the next instance of the meeting. 
Will request George to provide the same. 

```


```
MoM of 7 Aug 2018 instance of Meeting.
Attendees: 
 IBM: Andrew, Joseph Reynolds, George, Intel:  Anup Pandya 

Self Introduction:


Meeting Schedule Day / Time discussion:
It is decided to have this meeting every other Thursday at 10AM CST. 
( Right shifting 1.5 hours).  
This help other members to join (especially west coast team). 

Eductation on how to run test using openbmc-test-automation:

Checked on any education need to run / use openbmc-test-automation repository:

Anup had mentioned they are aware of repository openbmc-test-automation
And they would like to be part of  test code review associate with Robotframework.  
Intel will be involving in testing 

Various expections of this work group: 

* •	Security testing
* •	Bring out best practices from all other organisations and have it
* •	CI  Infrastructure – What is the proper setup (internal / external ) jenkin

IRC Discussion Group:

Decided to continue to use openbmc mailing list for some weeks. Then if needed we can
go for a separate IRC discussion group. 

Test group involvement during design phase:

Some of the internal group where design discussion happens, test team participate, may 
be need to do active participation during global openbmc community design call. 

```






Discussion points are as follows: 

***

**Feature test owner:**

* Option 1: Anyone can test any - Definitely this brings freedom and improve the quality 
* Option 2: Organization which drops a new feature should take the responsibility of testing?


***

**Test plan repository:**

* Where we should have test plan repository?  - https://drive.google.com/open?id=1Fl2faFZfbPR456sJ_3liSPEmTwcyFJcn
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


**Repository Branch out**

* Shall we align with our base/parent openbmc repository

# Reference

- Test Work group Wiki: https://github.com/openbmc/openbmc/wiki/Test-work-group
- Test Repository: https://github.com/openbmc/openbmc-test-automation
- Robot test framework: http://robotframework.org/
- README: https://github.com/openbmc/openbmc-test-automation/blob/master/README.md
- Contributing Guidelines: https://github.com/openbmc/openbmc-test-automation/blob/master/CONTRIBUTING.md
- Channel IRC: #openbmc
