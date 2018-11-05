## Access Information:
**1st and 3rd Wednesday of the month, 10:00am Central Time (1500 UTC currently)**

video: https://ibm.webex.com/join/susantj

US Toll Free 1-844-531-0958
US Toll +1-669-234-1178

Other toll free numbers: https://ibm.webex.com/cmp3200/webcomponents/widget/globalcallin/globalcallin.do?siteurl=ibm&serviceType=MC&ED=642980082&tollFree=1

passcode: 927 911 682

Visit https://ibm.webex.com/join/susantj to obtain an up to date meeting number.


## Agenda:

### 11/07/18
**Process for communicating pre-code GUI mockup and design and gathering feedback** 
Proposal A
- Use "design-docs" subdirectory in openbmc/phosphor-webui to document designs
- Use Gerrit or InVision to document feedback/comments

Proposal B
Use openbmc/openbmc/wiki for the purpose of curating work currently happening
- link to  existing repos, gerrit reviews, openbmc emails, etc.
- Quickly grasp what is happening, to understand where contribution is needed.

Proposal B
- Use GitHub issues in openbmc/phosphor-webui to document draft designs and gather feedback/comments
- include use case and description of feature components, and link to the images (for example, InVision)
- comments can be put into Gerrit OR directly in the InVision tool 
- The main topic for this workgroup is "Process for Communicating GUI Mockup and Design Feedback".

 but still linking to InVision to see visual mockups. If others have ideas, please put a line item in the agenda. openbmc/openbmc/wiki/GUI-Design-work-group

**Process for communicating style guide / design consistency elementsk** 
Proposal AA
- Use openbmc/openbmc/wiki or (openbmc/phosphor-webui) to document style guide elements, including colors, components, behaviors, terminology, acronyms, etc.  
Proposal BB
- USe GitHub pages
- include use case/description of the feature and link to the images (for example, InVision)


Minutes
```
Proposal A

Proposal B

Proposal C

```

### 10/24/18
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

Minutes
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


### 10/17/18
**Pre-code design review process**

Mockups of graphical interface panels could include low-fidelity wireframes, 
high-fidelity panels, interactive prototypes, panel flows, journey maps, 
and others. There will be no code available to review.
- how/where do we share visual GUI mockups
- how/where do we provide feedback
- how/where do we track revisions

Minutes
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
