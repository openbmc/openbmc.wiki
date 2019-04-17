Please post all GUI related work in the phosphor-webui repo: https://github.com/openbmc/phosphor-webui

## Access Information:
**Every other Wednesday @ 7:30am Central Time**<br>
**Next Meeting**: Wednesday, May 1st, 2019

**Meeting number**: 925 130 142<br>
**Password**: obmc_design <br>
**Meeting Link**: https://ibm.webex.com/ibm/j.php?MTID=m49792ce33d5af28f2823638d351732f3<br>
Hosted by Derick Montague (derick.montague@ibm.com)

### Join by video system
Dial 925130142@ibm.webex.com<br>
You can also dial 173.243.2.68 and enter your meeting number.

### Join by phone
**United States Toll Free**: +1-844-531-0958<br>
**United States Toll**: +1-669-234-1178 <br>
**Access code**: 925 130 142<br>
[Global call-in numbers](https://ibm.webex.com/ibm/globalcallin.php?serviceType=MC&eventID=773501917&tollFree=1)

## 5/1/19 _(Upcoming)_
### Agenda
1. Discuss Intel issues and task list
2. Discuss icon implementation process and discussion of downstream icon customization

## 4/17/19
Attendees: Jandra Aranguren, Ryan Arnell, Kuiying Wang, Appu Puli, Dixsie Wolmers, Derick Montague

### Agenda:
1. Discuss transparency of work
  * How to determine if someone is actively working on an issue
  * How to indicate that a design is ready for UI development to begin
2. Review Generate Certificate UI

### Notes
- Intel work flow
  - Work from an internal private list of work
    - Briefly discussed how our work is open and attached to phosphor-webui issues 
  - Q2 plan to finish all customer requirements
  - Will share the list of bugs and work to be completed upstream
  - Will use the design prototypes linked in the phosphor-webui design tickets

#### Process for Transparency of Work being completed
* If picking up design for implementation:
  1. Email community of the intent
  2. Comment on the issue and mention the person assigned to the issue
  3. Open new ticket in phospor-webui for GUI Work
  4. Add description and the work to be completed
  5. Request in IRC/Maillist/Comment in ticket to have Ed or other maintainers assign the issue and update the status

### Icons
- Using Carbon icons - https://github.com/IBM/carbon-icons
- Intel asking how they can add new icons
- If customization of icons in downstream repos is required we need to implement the SVG sprite solution to make the customization a simple and easily maintainable process
  - ❓Should we be customizing icons
- Any work being completed should have an associated issue in phosphor-webui describing the work

- Reviewed Generate Certificates
  - InVision Prototype: https://ibm.invisionapp.com/share/K8NYRVZVEC5#/319081092_1A-- 
  - Basic_Generate_Certificates
    - Kwin had a question about empty states. Jandra showed the mockup
    - Questions about where to find the icons (and other assets) came up 
      - Reviewed the Style Guide and briefly discussed the agreement to use Carbon Icons

- Reviewed Style Guide
  https://ibm.invisionapp.com/d/main#/console/15339466/318902250/preview

- ❗️Appu will no longer be attending calls

## Action Items
- [ ] Jandra: Send out link to Carbon icons to the mail list
- [ ] Kwin: Send out list of upstream issues Intel needs to focus on in Q2
- [ ] Discuss moving SVG sprite stories to phosphor-webui to be picked up by community
- [ ] Determine how to indicate when a design story in the `Design Review` column is ready for implementation
- [ ] Determine how to indicate that a community member is actively working on a story that is tracked outside of phosphor-webui

## 04/03/19
### Agenda:
- Continue to discuss the process of sharing and communicating with the community. 
  -- How might we establish a process of collaboration so that any company can make the 
     community aware of any GUI design work they are doing as well as be up to date on 
     what others are working on? 
  -- How might we be in constant communication (as needed) aside from these biweekly 
     meetings? Is email the best?
- What GUI features are other companies currently working on and planning to work on next?
- Review Firmware design proposals & discuss next steps (IBM)
- Review new Backup and Restore design (IBM)
- Review new Remote Logging server configuration design (IBM)
 
### Notes
```
– Kwin shared the GUI features he is currently working on for the Intel team: 
a.    Show system information includes Model/Manufacturer/SerialNumber/BiosId
b.    Implement disable/enable feature for SOL
c.    Implement SOL log download in SOL page
d.    Force boot to bios
e.    SSL certificate upload
This probably merits further discussion given that SSL certificate upload is already
being worked on: https://gerrit.openbmc-project.xyz/c/openbmc/phosphor-webui/+/15513
 
- Presented Firmware panel prototype; discussed comments provided by Kwin/Intel 
  (via InVision), the panel will be updated to reflect these comments and posted to 
  the community email. Comments: 
  -  How Release Data data is gathered?
  -  Missing date info on when the update occurred
  -  Only one "Update image" button is needed (this was a mistake in the prototype)
  -  Suggest Active/Backup to replace Primary/Secondary terminology
  -  Delete 'RUNNING/BACK-UP' from the image version label
- Presented Remote Logging panel prototype; no comments
- Briefly discussed how/when to provide reminders for this call. 
- Please everyone edit our agenda with features you're working on and want to review, 
or topics you want to discuss
```
```
Attendees: Susan Jasinski, Nicole Conser, Jandra Aranguren, Ryan Arnell, Kuiying Wang
```

## 03/20/19
### Agenda
**NEW BUSINESS**
- what GUI panels are other teams working on?
- new Firmware panel layout based on user feedback
- Local User Management panel suggestions to follow LDAP panel patterns 

**OLD BUSINESS**
- Network + IPV6 panel updates since our last meeting

### Notes
```
- Sharing designs for Network Settings
- Discussed the time of the meeting. Concluded that changing it back to 7:30 AM 
  CST would be best to accommodate for India and China geos.
- Discussed how companies share what they are working on in relation to the GUI. 
  Concluded that everything must be documented in an issue in the phosphor repo 
  (https://github.com/openbmc/phosphor-webui) so that everyone is aware of what 
  is being worked on at any given moment. Designs should not be merged without 
  having had been shared in the workgroup. 
- Demonstrated how to use Invision to provide comments on wireframes (no license needed to view/comment)
- Decided to share current firmware design proposals next meeting so that people 
  in China can also give their feedback.
```

```
Attendees: Becca Shaw, Nicole Conser, Jandra Aranguren, Ryan Arnell, Appu Puli, 
Rahul Maheshwari
```

## 03/06/19
```
no attendees
```

## 02/20/19
```
no attendees
```

## 02/06/19
### Agenda
**NEW BUSINESS**
- Network panel updates and new IPV6 feature

### Notes
```
multiple panel changes, updated design prototype will be communicated via email
```


## 1/16/19
### Agenda
**NEW BUSINESS**
- Decide on icon format: IBM recommends SVGs over PNG or icon font  (Iffy, IBM)
- Decide on a service for globalization to support/translations downstream; IBM recommending angular translate or G11N Pipeline (Iff, IBM)
- Date and Time (Susan, IBM)
  https://ibm.invisionapp.com/share/RQNYHJ0VBDY#/318935065_Manual_Default_Same
     - Q  Do we need to include "Different for BMC and Server" in the GUI?

### Notes
```
- Icons
  Decided on SVG file format for icons.  
  When compared to PNG and icon fonts, SVGs perform better, have more flexible 
  styling options, the image is sharper when scaling, positioning is easier, and 
  they are more accessible for screen readers without having to do a workaround. 

- Translation infrastructure
  Decided on Angular Translate for OpenBMC GUI globalization service  
  Angular translate is going to integrate the best with the templating and defines 
  the best examples that we can just follow. We don't need anything special.

- Date and Time
  It was decided setting the date and time of the BMC and Server separately is an 
  advanced feature and not widely used, and therefore it should not be included in
  the GUI, rather it will be offered from the command line only.
```


## 12/19/18, 1/2/19
**ON BREAK FOR END OF YEAR HOLIDAY** 

## 12/06/18 Open Community decision
### Notes
```
- During the Comm Call today, it was decided that we will NOT create an open-style-
  guide-website for now. For now, The IBM Design team will continue to maintain our 
  InVision style guide, and review GUI panels for consistency. Ed (Intel) and Gunnar 
  (IBM) will remain maintainers of the code.

```

## 12/06/18 Open Community decision
### Notes
```
- Maintainers
  Any front-end-developer/designer can make changes to the Style Guide Website;   
  all changes should be agreed to by the community before code changes are made

- New style or pattern 
  New styles or patterns are added to the Style Guide Website code using the 
  normal Gerit process; no issue needs to be created 

- Change to an existing style or pattern 
  When changing an existing style or pattern, an 'issue' is created in the 
  phsophor-webui repo which includes the change to the Style Guide Website
```


## 12/06/18
### Agenda
**OLD BUSINESS** 
- Style Guide 
     - Currently published style guide https://ibm.invisionapp.com/share/EBNYECMH3Y2
     - The future published version will be a website with navigation to each topic; 
       to be hosted from either docs or phosfor-webui repos 
     - Who maintains the website?
     - If someone changes an existing style or behavior, how does that change get 
       implemented throughout the GUI?

### Notes
```
- Derick (IBM) showed us a mockup of the proposed style guide website in a sample Github repo
- Maintainers
     - Any front-end-developer can make changes to the style guide website. However, 
       all changes should be agreed to by the community before code changes are made.
- Style Guide Addition Process
     1. communicate new style guide pattern or behavior with the community via IRC
        and workgroup, and get agreement
     2. then create style guide issues in phosphor-webui (the web UI issue/s will   
        likely be part of the panel design that instigated the pattern)
     3. then code, review and accept changes using the normal process
- Style Guide Change Process
     1. communicate style guide changes with the community via IRC and workgroup, 
        and get agreement
     2. then create style guide issue (in phosphor-webui) and web UI issue/s (which repo?)
     3. then code, review and accept changes using the normal process
- Style Guide Repo location: NEED TO MAKE A DECISION
     - Docs repo would keep all documentation in one place, however ...
     - phosphor-webui repo would cause issues style guide website and web 
       UI issues to be closely coupled, so that changes would have to be made to 
       both right away
     - new style-guide repo would decouple the style guide website and web 
       UI issues so that future patterns/behaviors can be documented without having 
       to update the web UI right away
```


## 11/22/18
**ON BREAK FOR US HOLIDAY** 


## 11/07/18
**Process for gathering community feedback on GUI panel designs** 

- Proposal A
     - Use GitHub issues in openbmc/phosphor-webui to document draft GUI panel designs
     - Include link to view visual mockups / prototypes
     - Use GitHub issues to gather and track feedback/comments
     - Use GitHub issues to document final design and screen captures after code is 
       complete, to be kept for 2 or more years for reference
- Proposal B
     - Use "design-docs" subdirectory in openbmc/phosphor-webui to document designs 
       ready for review
     - Include link to view visual mockups / prototypes
     - Use Gerrit to gather and track feedback/comments
     - Use Docs repository to document final design and screen captures after code is 
       complete, to be kept for 2 or more years for reference
- Proposal C
     - Use wiki in openbmc/phosphor-webui to document draft GUI panel designs
     - Include link to view visual mockups / prototypes
     - Use wiki to gather and track feedback/comments
     - Use wiki to document final design and screen captures after code is complete, to 
       be kept for 2 or more years for reference


**Process for documenting style guide / design consistency elements, including colors, 
components, behaviors, terminology, voice, etc.** 
- Currently provided in InVision
- Proposal AA = Use wiki in openbmc/phosphor-webui
- Proposal BB = Use GitHub pages
  

### Notes
```
- GUI Panel Design Revie
     - Attendees agreed on Solution A for sharing GUI panel designs and gathering 
       feedback; and each contributor should be able to use their own tools for sharing 
       visual mockups (it doesn't have to be InVision)
     - The tag "design_discovery" will be used to denote pre-code GUI panel designs in 
       process (not for bugs or design change requests during code review)
     - There isn't a need to denote which contributing company designed the panel
- Open Style Guide (upstream)
     - Susan (IBM) will post current static style guide in docs and GitHub issue so all 
       contributors can access it
     - In the future, the style guide will be created as Github pages in a new repo called 
       openbmc/style_guide; and issues can be opened using ZenHub for changes
- Other things to consider
     - Internationalization / Language Translation
     - Responsive design (not latency or performance)
     - Accessibility (keyboard, TTY)
- Status of transition to Redfish API
```

## 10/24/18
**How to design GUI across different UX design/FED teams** 
- intro members from each design team (Susan and Richard)
- list features each team plans to work on through 1Q2019 (IBM Susan and Intel Richard)
     - how do we coordinate this list going forward?
     - how do we coordinate the information architecture of the full feature set?
- share GUI style library (IBM Alissa)
     - share changes that the IBM team has planned for current build (heuristic changes)
     - how do we coordinate additions/changes going forward?
     - code will be shared during code reviews, so no need to share that up front?
- list tools used to share wireframes, mockups and prototypes (IBM Alissa and Intel ?))
     - IBM uses Sketch to draw and InVision to share, prototype, and provide 
       comments; both are licensed apps, but InVision does not need a license by the 
       viewer to  view and comment
- IBM is currently looking for customers to test designs and gather feedback (IBM Susan)
     - does Intel do user research?

### Notes
```
- Attendees: Intel (Ed and Apuli) and IBM (Susan, Iffy, Alissa, Jandra, Gunnar 
  and Derick)

- IBM team is using Sketch to draw mockups and InVision to share and review
     - InVision license is needed to upload/share images, no license is needed 
      to view and provide comments
     - Intel team will look into getting InVision licenses (Intel Ed)
     - Need to research how to share projects between companies (IBM Susan)

- Process of sharing 
     - How do we stop people from creating design issues that go against the 
       established Style Library if they did not know about or consider it? 
       (Susan and Ed)
     - AMI and other companies around the world cannot join this meeting -- 
       how do they contribute to these discussions -- email is better than 
       IRC to reach teams? (IBM Susan and Intel Ed)
     - How do we  a license agreement for sharing images (IBM Iffy)

- GUI Features for 1Q2019
     - Intel team: User Management, System Logs, CPU, DIM, Session Management
     - IBM team: SNMP server management, LDAP server management, Certificate  
       generation, SSL certificate uploads, Virtual Media and Firmware, IP KVM, 
       Remote Logging server management, GUI Style Guide/Library
     - https://docs.google.com/spreadsheets/d/1lts-YX8J_AnS2dKfhW649OQHijz-JRiJWHTDpKY62Hk/edit#gid=0

- Shared our current Style Guide
     - Discussed placing these images in a design document in Git and in InVision 
       for now so everyone has access (WORK IN PROGRESS) (IBM Alissa)
     - Eventually will need a web library
```


## 10/17/18
**Pre-code design review process**

Mockups of graphical interface panels could include low-fidelity wireframes, 
high-fidelity panels, interactive prototypes, panel flows, journey maps, 
and others. There will be no code available to review.
- how/where do we share visual GUI mockups
- how/where do we provide feedback
- how/where do we track revisions

### Notes
```
- Consider creating a new "design-docs" subdirectory
- Be sure to include use case / description of the feature
- Include links to the images or prototype (for example, IBM can use InVision)
- Comments can be put into Gerrit directly OR in the tool used to view the 
  images (for example, InVision)
- The images or prototypes need to remain accessible to the community for 
  several years

Intel has a GUI design team that is starting to work on User Management, the 
IBM design team was not aware of this. Susan will host a meeting next week (10/24) 
to intro the design team members and define how the two teams will work together, 
including deciding on which team works on which features, sharing style library, 
interaction and behavior patterns, user research practices, design tools.
```
