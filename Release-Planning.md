## Access Information:

We meet every other Monday (see agenda below), 3:00pm Central Time (currently 2000 UTC)

**IRC Meeting:** Freenode #openbmc-meeting 

#### [Meeting minutes](https://docs.google.com/document/d/1yo9lZp56jkwDM1eXJRE8p__FqlAjq7qcdIi1W7hAD5Y/edit?usp=sharing)

#### [2.7 Release content issues](https://github.com/openbmc/openbmc/labels/Release2.7)

#### [Old release content spreadsheet (deprecated)](https://docs.google.com/spreadsheets/d/1lts-YX8J_AnS2dKfhW649OQHijz-JRiJWHTDpKY62Hk/edit?usp=sharing)

## Agenda:
### 9/23/19
* 2.8 Release content
* Deprecate 2.7?

### 9/9/19
* Sync with Yocto releases?
  * 2-3 week test cycle
  * When? Short first cycle (Nov) or skip till next
  * Sync with release numbers? (Zeus 3.0)

### 8/26/19
* No meeting

### 8/12/19
* Release 2.7 lessons learned
* Release notes feedback - https://gerrit.openbmc-project.xyz/c/openbmc/docs/+/24058

### 7/29/19
* No meeting

### 7/15/19
* 2.7 Release content cleanup [Deliverables](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=label%3ARelease2.7+)
  * Testing progress?
  * Milestones
    * [Release](https://github.com/openbmc/docs/blob/master/release/release-process.md#release) - 8/5/19

### 7/1/19
* 2.7 Release content review [Deliverables](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=label%3ARelease2.7+)
  * Milestones
    * [Freeze](https://github.com/openbmc/docs/blob/master/release/release-process.md#freeze) - 7/8/19
    * [Release](https://github.com/openbmc/docs/blob/master/release/release-process.md#release) - 8/5/19
* Yocto refresh status - email summary?

### 6/17/19
* 2.7 Release [Deliverables](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=label%3ARelease2.7+)
  * Milestones
    * [Freeze](https://github.com/openbmc/docs/blob/master/release/release-process.md#freeze) - 7/8/19
    * [Release](https://github.com/openbmc/docs/blob/master/release/release-process.md#release) - 8/5/19
  * [Branch vs Tag discussion](https://github.com/openbmc/openbmc/issues/3555)
    * Branch/test and continue development on master
    * Tag/test, freeze master, branch on release
  * Yocto refresh - branch and rollback to 2.7.0?

### 6/3/19
* 2.7 Release [Deliverables](https://github.com/openbmc/openbmc/issues?utf8=%E2%9C%93&q=label%3ARelease2.7+)
  * Milestones
    * [Freeze](https://github.com/openbmc/docs/blob/master/release/release-process.md#freeze) - 7/8/19
    * [Release](https://github.com/openbmc/docs/blob/master/release/release-process.md#release) - 8/5/19

### 5/20/19
* 2.7 Release Deliverables
  * https://github.com/openbmc/openbmc/labels/Release2.7
  * Design updates?
* Branch/test or test/branch discussions again, with new requirements from security testing? (Joseph?)

### 5/6/19
* 2.7 Requirements
  * Github issues
    * https://github.com/openbmc/openbmc/labels/Release2.7
    * Designs need to be complete and linked into release 2.7 issues
  * Branch/test or test/branch discussions again, with new requirements from security testing? (Joseph?)
  * Meeting time, moving no longer a requirement, still want to change time?

### 4/22/19
* 2.7 Requirements
  * Github issues
    * https://github.com/openbmc/openbmc/labels/Release2.7
    * Still needing input
* (Joseph Reynolds): Proposal to enhance the [release process](https://github.com/openbmc/docs/blob/master/release/release-process.md) so that when a release is frozen (being readied for release) [Release Planning] will ask for advice from community members if that release is ready for release.
Expected activity might be:
  - The [Security Working Group] validate https and ssh security ciphers, and HTTP headers, etc. are as intended, for example compared with ever-changing industry standards.
  - The [Test Work Group] running tests against updated security items as well as overall function regression testing.

### 4/8/19
* 2.7 Requirements
  * Github issues
    * https://github.com/openbmc/openbmc/labels/Release2.7
    * Still needing input
  * Design milestone - March 25th
    *https://gerrit.openbmc-project.xyz/#/q/(topic:design+OR+topic:designs)+(status:open+OR+status:merged)
    * No design, no merge - at maintainers discretion
    * New milestone? Another informal release?
  * Change meeting time
    * Monday or Wednesday 11:00 Central (9am Pacific)?
  * Metrics
    * Contributions (merges), reviews, monthly, by project
    * Make public - where?

### 3/25/19
* 2.7 Requirements
  * Github issues
    * https://github.com/openbmc/openbmc/labels/Release2.7
    * Still needing input from Google, Intel, Facebook, Microsoft and any other companies
  * Design milestone - March 25th
    *https://gerrit.openbmc-project.xyz/#/q/(topic:design+OR+topic:designs)+(status:open+OR+status:merged)
    * No design, no merge - at maintainers discretion

### 3/11/19
* 2.7 Requirements
  * Github issues
    * https://github.com/openbmc/openbmc/labels/Release2.7
  * Design milestone - March 25th
    *https://gerrit.openbmc-project.xyz/#/q/(topic:design+OR+topic:designs)+(status:open+OR+status:merged)
* Release retrospective

### 2/25/19
* 2.7 Requirements
  * Tooling: Github/Zenhub proposal
  * Epics/Issues per repo? openbmc/openbmc?
  * CLA/CCLA gerrit groups -> auto-magically populate openbmc github organization (issue assignment)
  * Release milestones - Design, code1 code2, freeze, etc
  * Start enforcing "no design, no merge" policy?
* Release retrospective
  * Branch/Tag vs Tag/Branch
  * Tagging format
  * Release notes
 
### 2/11/19
* 2.6 Release status - 2.6.0 tagged!
* Release notes merged
* Stable branch - statement of support
  * Backporting yocto Thud fixes? Quarterly? Point releases (https://wiki.yoctoproject.org/wiki/Stable_branch_maintenance), Only if someone requests? By severity/impact?
* 2.7 tooling
  * Github/Zenhub vs Trello vs Bugzilla
  * epics/issues per repo
* 2.7 requirements
  * interview?


### 1/28/19
* 2.6 Release status
* Release notes
* Documentation
* 2.7 Requirements
* Stable branch - statement of support

### 1/14/19
* 2.6 Release Tag/Branch
* 2.6 Content that didn't make it - Company reps status update
* Release notes need a volunteer
* Documentation, testing are priority until Feb 4th week, tagged as stable branch
* 2.7 Release requirements
* How long do we maintain a release (back port critical defects)

### 12/31/18
* No meeting (Happy New Year!)

### 12/17/18
* Release freeze - Jan 7th - not a meeting week, do we want to resume weekly meetings in January?
* Release validation prior to branch, 3 days to test for major problems, organize? Test team or company representatives check-off? Or "no-news-is-good-news" plan?
* Release status - company representatives, please update status for contributed features, vital to test effort after freeze/branch
* 2.7 Features, initial load before end of 2.6 release

### 12/3/18
* Release freeze - tabled conversation on what to do post freeze: branch/test or test/branch
* Release tooling - infrastructure for branches, fixes, CI
* Release plan status update:(Joseph for Sivas): The testing workgroup is using the release content spreadsheet to help ensure new features have function tests.  We would like to use it to find completed designs and dates when code is available.  However, some features have no WG lead listed, and we don't know what the designs are or what the test plans are.  Are these features still in the release, or can we get the required information?  What is the community practice here?
* Dec 31st meeting?

### 11/19/18
* No meeting - Happy Thanksgiving!

### 11/5/18
* Release process documentation, please review:
  * https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/13840/
* Release tag before freeze
* Joseph: Interest in identifying incompatible changes made throughout the release and summarizing them per release?
* Joseph: Interest in security review of network interfaces (per Security Working Group)
* Design documentation spreadsheet update
* AndrewG: LTS release plan - how do we enable downstream to follow upstream?
* AndrewG: Release tooling - Creating branches, managing fixes, CI requirements

### 10/22/18
* Release process documentation, please review:
  * https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/13840/
* Review release content and backlog tabs on spreadsheet
* Feature/function management tools

### 10/8/18
* _Might be short due to travel to the Hackathon_
* Release process documentation, please review:
  * https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/13840/
* Review release content and backlog tabs on spreadsheet
* Design and content status
* Milestone - code status
* Yocto code names? Stay on release # but not code name?

### 10/1/18
* No meeting

### 9/24/18
* Review release content and backlog tabs on spreadsheet
* Design and content status
* Fix-it sprint items for design? LDAP?

### 9/17/18
* No meeting

### 9/10/18
* Review release content and backlog tabs on spreadsheet
* Design status - where are we on designs we want? "*"s own communicating need for designs to their teams?
  * Design template concerns? 
  * Links to existing designs good enough for this release?
* Developers/company - CLA based? Gerrit groups?
* Proposal for:
  * Bi-weekly meetings
  * Open meetings

### 9/3/18
* No Meeting - due to US Holiday

### 8/27/18
* First meeting on Monday
* Meeting next week canceled due to US holiday
* Designs
  * Template, review/approval
    * https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/11906/
  Do we have all designs that we need in the works?
* Spreadsheet clarification - questions

### 8/23/18
* No meeting

### 8/16/18
* Last meeting on Thursday, next meeting is August 27th at 3:00pm Central Time (2000 UTC)
* Release Content (Design Milestone - Aug 31)
  * Requirements for these items
  * Design template - still needs work, review 
    * https://gerrit.openbmc-project.xyz/#/c/openbmc/docs/+/11906/
  * Workgroups needed for design?

### 8/9/18
* Release Content (Design Milestone - Aug 31)
  * Items we are completing (companies)?
    * https://docs.google.com/spreadsheets/d/1lts-YX8J_AnS2dKfhW649OQHijz-JRiJWHTDpKY62Hk/edit#gid=0
  * Requirements for these items (design template)?
  * Workgroups needed for design?
* Need to move the meeting time, pick one:
  * Monday at 3:00PM Central (2000 UTC)
  * Wednesday at 3:00PM Central (2000 UTC)

### 8/2/18
* Work items spreadsheet discussion - duplicate topics, scrub starting again with SSIF (30)
* Release Content
  * What items are we planning on completing?
  * What are the requirements for these items?
  * Where do we need workgroups forming for design?
* Need to move the meeting time - Monday or Wednesday? Same time?

### 7/26/18
* Milestones:
  * Design: End of August
  * Code1: End of September
  * Code2: Mid November
  * Feature freeze: January 7, 2019
  * Release: February 4-7, 2019
* Work items spreadsheet discussion - duplicate topics? WG leads?
* Need to move the meeting time - Monday? Wednesday? Same time?

### 7/19/18
* Work items spreadsheet update
* Milestones:
  * Design: Mid August
  * Code1: Mid September
  * Code2: End of October
  * Feature freeze: December 3, 2018
  * Release: January 21-25, 2019
* Release process (master and stable branch)
  * Freeze and branch immediately so that development can continue
  * Freeze/test and then branch at release date to allow for all developers to test and document

### 7/12/18
* Work items spreadsheet status
* Milestones (Design, Code1, Code2, Feature freeze, Release)
* Release process (master and stable branch)

### 6/28/18
* Brief intros (Name, Company, Role)
* Release planning representatives (primary contact)
* Agreement on the release date, target week in November (Nov 12-16)
* Agreement on release version numbering (OpenBMC 3.0)
* Milestones, how many and when (WG formation, design, code 1, code2, code freeze, release)
* Top 5 "Must deliver" work items from each company
  * https://docs.google.com/spreadsheets/d/1lts-YX8J_AnS2dKfhW649OQHijz-JRiJWHTDpKY62Hk/edit#gid=0
* Next meeting (skip next week due to US holiday?)