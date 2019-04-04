# Access information
All interested folks are invited to join the work group.  Meetings are held every other Thursday:
 - Thursday 2018-08-23 at 10:30am CDT

The telephone access is:
United States Toll Free 1-844-531-0958 (Toll - +1-669-234-1178)
India Toll - 0(STD Code)-64800002 For eg. (Bengaluru - 080-64800002)

Meeting number (Passcode): 928 662 307

The online meeting access is:
 - https://ibm.webex.com/meet/sivas.srr

MoM folder: https://drive.google.com/drive/folders/1Cps88uPHB87RkQY3uDFKdVwrTmFQBtYa?usp=sharing

# Objective:

Objective of this work group is to get to know all the functions what is coming in a given
release (Need to align with release planning) and test those function thoroughly including 
stress test / loop test. And have shared test results / test cases / test planning.  

Agenda: Next Instance:

1)  Higher priority openbmc item design / test plan discussion - Do we need to invite
anyone and request them to present the design? - IP KVM design can be presented here

2) Rahul Maheswari Discussion item:

3) Joseph Reynold update from Release work group meeting:
    Update from Joseph: 
    Hello Sivas.  I asked about `IP KVM` at the Monday's Release Planning meeting.  Maury said the following:
    - This feature is intended to be part of OpenBMC release 2.7.
    - We need kernel 5.1 drivers to be released, which we intend to back-port to 5.0 by mid March 2019.
    - When the port is done, we anticipate quickly having the IP KVM support ready.

4) Maintainer / Reviewer number of people minimum needed - (2) from my perspective

5) Advance 1 hour earlier to start this meeting to match with DST on

6) Test case results to be updated in gerrit / using some repository  by hiding internal info. 
    - Openbmc code is open source, test automation code is open source, 
    - Leverage tool like https://github.com/openbmc/openbmc-test-automation/blob/master/tools/convert_ip_to_dummy
    - Help in better code review. 
7) New GUI Design walk thru from GUI team - Susan to check with Gunnar and come back to us. 

Discussed and opened Agenda:

 OpenBMC Feature Test Sign-on https://drive.google.com/file/d/1-BuVY802-WRqBlrRmIPOKowEqQ-oYPCI/view?usp=sharing

•	1)  Higher priority openbmc item design / test plan discussion - Do we need to invite
anyone and request them to present the design?

•	2) Redfish Automation Plan: 

•	3) Dreport instead of MYFFDC https://github.com/openbmc/openbmc-test-automation/issues/1118
https://github.com/openbmc/openbmc-test-automation/issues/1091

•	4) Quality at the first place: Unit test results needed at the time of gerrit code review

•	5) IPMI Inband code update -  Nancy to come back on test owner

•	6) IPMI User management -  Anup Pandya - Is any one from Intel going to sign on this. ?

•	7) Joseph Reynolds: Discuss ideas for end-user impact statement and change log.  RESPONSE: Sounds good.

•	8) Joseph Reynolds: How do we organize how Redfish schema are tested?  ANSWER: Under openbmc-test-automation/redfish/ directories.


OpenBMC Feature Test Sign-on https://drive.google.com/file/d/1-BuVY802-WRqBlrRmIPOKowEqQ-oYPCI/view?usp=sharing

OpenBMC test cases in XL sheet: [OpenBMC test cases in XL sheet](https://docs.google.com/spreadsheets/d/14UFFokv6kifk_2leUU_77yOFSNkv7sCE_KEAhaYXkyg/edit?usp=sharing)
Updated Version: https://docs.google.com/spreadsheets/d/1TW706qauln3EPQNd11lOzvnRVM8_-ll-WCvdxm5NR6Y/edit?usp=sharing

MoM of 10 Jan 2019 of OpenBMC test work group available at [MoM Jan 10 2019 test group meeting](https://docs.google.com/document/d/1y4C_6p21YbERzYQUnz4ofVGQWOGHXJl2cxMRAvAuvMk/edit?usp=sharing)

MoM of 13 Dec 2018 of OpenBMC test work group available at [MoM Dec 13 2018 test group meeting](https://docs.google.com/document/d/1iRN61K1zo-lXHRn-KUhqx8Tugxccx9RiVa1oXPYKyAc/edit?usp=sharing)

MoM of 29 Nov 2018 of OpenBMC test work group available at [MoM Nov 29 Test group meeting](https://docs.google.com/document/d/1I6GrpAYhjNvaNr5jz9kw0mJ86A4z0RnvR8R6TCJKvrY/edit?usp=sharing)

```
MoM of 1 Nov 2018 of Openbmc test work group call:

Attendees:

Joseph Reynolds, Andrew Geissler, Michael Walsh,  Patrick Venture, Benjamin


Design Template - Got it from Kurt Taylor 
 Reviewed and it is good and found it as little high level and 
suggested to have use case scenarios included will be good. 

Proposed Key date  review: Team fine with date. Need to align with Kurt Taylor and Brad.

HW Emulater team: (openbmc infrastructure)

-	Benjamin updated that it is getting ready and not sure on whether it is available to outside folks or not
-	Sivas highlighted Patrick had mentioned that API will be exposed to outside and using that external folks can test it. 

Highest priority design  / test work from OpenBMC Team:  (February Release)

-	Inband codeupdate feature  - Design link shared with Joseph and he also reviewed
-	LDAP User management   - LDAP test Plan to be shared with Joseph for review (AI - Done)
-	Virtual Media
-	User Management / Group Management
-	KVM ( Part of Feb release )
-	Security changes
- 	RedFish



Discussed on how to overcome REST vs Redfish:

-	Redfish / REST will be there together initially and then eventually Redfish will take over. 

-	Need to re-write openbmctool using Redfish

Problem to find the test case owner:

-	Requested team to  pass the message related to  test sign off to their organization team members
```


```
MoM of OpenBMC Test work group: 4 Oct 2018


Attendees: Patrick Venture, Benjamin, Joseph Reynolds, Rahul, Sivas

How to test on Multiple environments - Discussion topic
	⁃	Recollected from previous instance on what Patrick had highlighted about Google working on Hardware emulator . 
Basically it is a generic HW and if we pass certain hardware config (say example Power Chip / Intel) then 
the same hardware can be treated as that hardware. 
	⁃	Patrick updated that Google mostly may not expose that HW emulator to outside via jenkins
	⁃	Summary: Explicitly HW emulator wouldn’t be available to access but we can pass HW configuration as input and get the test result as output.
	⁃	Eg. Nuvoton Board can pretend to be Zaius  / Romolus system
	⁃	Test runs on a hardware which emulates another target hardware.
	⁃	Tentative Target Date for Availability: 
	⁃	Few Months from Oct . ( Can we say around Dec 2018 time frames ?)
	•	Common repository (Github / other repository) to share all company test results
	⁃	Discussed on Github repository to keep test results from all organisation
	⁃	May not be right use case to have test result repository in GitHub 
	⁃	Decided to have organisation in a common repository where everyone can access
	⁃	Mostly we can go for Google Drive and provide link for access
	⁃	
Document on test scenario
	⁃	Current - Test cases provided in GitHub stories/issues and communicate / request development to review
	⁃	Proposed One: 
	⁃	1) Use case scenarios to be defined first for any given function / feature
	⁃	2) Requirements
	⁃	3) Design - Basically design to be based on use case scenarios
	⁃	My be during this there are chances to get updated requirement
	⁃	4) Test Cases
	⁃	This topic need to be discussed in bigger forum (OpenBMC) and need development team buy-in
	⁃	As tester, We need to participate during the design phase and provide input / correct wherever needed. 
	⁃	Propose to have a single document to have use case scenarios, Requirement, TCs
	⁃	Propose to have a wiki for each feature/function , Once the design is complete then move it from their or create a design document base line ( Need to reconfirm in the next instance of the meeting)
	⁃	Sivas / Joseph Reynolds  to push it in bigger forum with the help of Brad  - (AI)

Nuvoton Topic: How to test openbmc when BMC is not connected to the network
	⁃ 	IPMI Inband command
	⁃	Serial Console 
	⁃	Dbus interface to test
	⁃	IPMI codeupdate  update: Patrick will resume to work on this and keep us posted. 
	⁃	Things which cannot be tested are BMC network configuration, GUI, 
	⁃	Need to explore with development :  Launch BMC GUI from host? 

FFDC improvement for all generic HW 
	⁃ 	Partially discussed - Rahul provided his points and will be taken next instance 
```



Agenda for 4 Oct 2018

* FFDC improvement for all generic HW
* How to test on Multiple environments  - Discussion topic
* Common repository (Github / other repository) to share all company test results
* Document on test scenario – Joseph Reynold
* Nuvoton Topic: How to test openbmc when BMC is not connected to the network


```
MoM:

Attendees: Michael Walsh, Andrew Geissler, George, Rahul Maheswari, Joseph Reynold, Maury Zipse, Patrick Venture, Benjamin, Sivas

Discussion Topic: (27 Sep 2018)

# Walk thru of worksheets which correspond to each test area/feature in  XL sheet
* Growing document
* Sivas to fix few comment from community on alignment / standard  - Action item
* Some of the test cases are in caps because they are automated and pulled from autogenerated document



# FFDC improvement for all generic HW
* Michael highlighted that some instances it takes more time especially during boot test

# Internal information to be removed from test results when we post to the community
* Sivas highlighted the tool which removes  https://github.com/openbmc/openbmc-test-automation/blob/master/tools/convert_ip_to_dummy
* Sample issue where we converted test result into pdf without IP address https://github.com/openbmc/openbmc/issues/1161
* IP, Password, hostname should be avoided in the report

# Common tool on where to share test result:
* Andrew highlighted that drop box didn’t work much and had to create journal only
* If Github works can we have a repository for test result alone
* Discussion topic for next instance
* Mike highlighted how IBM purge data/test output from the repository

# Improve the infrastructure for CI
* Andrew highlighted on currently no reference system to test openbmc
* Patrick highlighted there is a HW which emulates different hardware and it can create fake hardware failures 
* It also works fast
* It is under development 
*  If it is available we can use the same for Infrastructure for CI


# Nuvoton Topic: How to test openbmc when BMC is not connected to the network
* Will be considered for next week topic
* IPMI internal call – Thru host (Inband IPMI)
* Google uses inband IPMI mostly – and they use for flashing FW as well
* Patrick mentioned that he working on upstream of this soultion.  It can be available some time at the end of October
* George mentioned there are few bunch of test cases for inband IPMI as well
* Need to have use case and see where we can improve / address it
* Andrew mentioned that they are looking some thing for CI


# OpenBMC Feature Test Sign-on https://drive.google.com/file/d/1-BuVY802-WRqBlrRmIPOKowEqQ-oYPCI/view?usp=sharing
* Sivas request community to sign off the test area which individual would like to test
* Maury highlighted about release work group and planning to release features in Feb 2019 and asked for corresponding test features and who is signed up for testing.
* Sivas answered that test sign-off  
* Question is how to cover the test with various platform
* Will owner test on 
* One Answer – Common multiple  environment infrastructrue for CI


# Document on test scenarios – Joseph Reynold
* User Scenarios – Development / Analyst
* Requirement
* Test cases
* Joseph Reynold to share the template / format  and also sivas suggested to discuss the same in openbmc development community


```



Next call discussion (27 Sep 2018 ):  - Around the room on new topic to be discussed

* FFDC improvement for all generic HW
* Test Results Sharing without internal info. in a common place - Dropbox / other place - Discussion
* Nuvoton Topic: How to test openbmc when BMC is not connected to the network
* How can we improve the infrastructure for CI ? 
* Area interested to test and pickup. - This will be based on sufficient number of audience and representations
* https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/8018/ - A base for this workgroups documentation?

```
Attendees: Benjamin, Kun (Nuvoton),  Joseph Reynolds, Michael Walsh, George Keishing, Andrew Geissler,  
Rahul Maheswari , Sivas – IBM,  Anup Pandya - Intel 

Discussion Topic:
1. Jenkin setup – Openpower.xyz 
   Get the code from Openpower.xyz – CI runs then start internal jenkin, Once CI runs successfully then flash it on
   real HW with internal jenkin setup.

2. Question on Whether QEMU is getting used in Nuvoton environment
   Andrew explained that QEMU which runs in a container environment for all our CI jobs (AST2500), CI contains
   base services intialization, REST, Basic queries / sniff test

3. Test cases automation:
   There are scope to automate test cases like GUI / Bad path scenarios.  
   Also request identied test cases in XL sheet as well - 
   [OpenBMC Test cases in XL sheet](https://docs.google.com/spreadsheets/d/14UFFokv6kifk_2leUU_77yOFSNkv7sCE_KEAhaYXkyg/edit?usp=sharing)
   Explained the objective of the group / call is to use the existing automation and see how can the users can contribute
   back to the community. 

4. CI – How can we improve the infrastructure for CI - ? - This will be again discussed in next instance

5. Question on Test Cases / Test plan tagged with OpenBMC release number? - Answer: Release tagging

6. Question: Is test cases based on HW?  
### a.	Openbmc distribution takes care of that. – There is no specific things to CHIP/HW
### b.	User can select / skip test based on the skip list

7. Are we need to build / different CI for each HW models?
### a.	Openpower xyz creates image for specific system (5) 
### b.	https://openpower.xyz/view/OpenBMC/job/openbmc-build
### c.	CI – QEMU https://openpower.xyz/view/OpenBMC/job/openbmc-test-qemu-ci/

8.  Questions on Openpower.xyz system and can we leverage GUI automation using that.
    Andrew explained that it is x86 server, Yes, we can. 

9. Question on how we can share results on what we get executed internally?
### a. HW CI results into drop box and put into gerrit link
### b. Similarly we may need to run all test cases and remove internal information and shared it in one
common place where community agreed upon. Tool in automation repository which removes the internal data like IP
is available, we can leverage them.

10. Nuvoton - BMC don’t have network connected –  Next instance discussion topic on how we need to test 
openbmc when BMC is not connected to the network
```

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

***
