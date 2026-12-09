## OpenBMC Web UI related work

- webui-vue repo: https://github.com/openbmc/webui-vue
- [Discord OpenBMC](https://discord.gg/69Km47zH98)

## When
**As needed, last Wednesday of the month @ 10:00 AM CT**  <br>
**Next Meeting**: December 9th 2026 (For both Nov and Dec, Last Wednesday of Dec - No call)

## Meeting Info
**Meeting Link**: https://discord.gg/69Km47zH98 in the WebUI Voice Channel <be>

## Date 12/09/26

## Attendees
* Aravinth S
* Jason Westover
* Kiran Kumar Ballapalli
* Milton
* Nikhil Ashoka
* Nishant Tiwari
* Vedangi Mittal

## Meetings Mins
* Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - New PR: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/93394 - Needs review - Design doc: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/96315 - Needs Review
* Update the existing docs
    * https://gerrit.openbmc.org/c/openbmc/webui-vue/+/95595 - Needs review
* Nishant to look into how to add AI review automatic comments to Gerrit - Waiting for 93394 and 96315 to be merged
* Webui unit tests - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Jason to address
* Follow-up MRs for Power - Nikhil - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/96400 - Needs review
* Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
* Jason to address comments - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91267, Vedangi's Sessions PR is depending on it (https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91253) - Needs review
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/95078 - Jason to rebase
* Nvidia’s Redfish API logger - People can have a look at this feature.

## Date 10/28/26

### Attendees
* Jason Westover
* Kiran Kumar Ballapalli
* Milton
* Nikhil Ashoka
* Nishant Tiwari


### Meetings Mins
* Should we logout in bmcweb? - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87572 - Aravinth to Revert the change or stick to confirmation only.
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92370 - Aravinth to address comments
* Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - New PR: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/93394 - Needs review - Design doc: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/96315 - Needs Review
* Update the existing docs
    * https://gerrit.openbmc.org/c/openbmc/webui-vue/+/95595 - Needs review
* Nishant to look into how to add AI review automatic comments to Gerrit - Waiting for 93394 and 96315 to be merged
* Webui unit tests - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Jason to address
* Follow-up MRs for Power - Nikhil - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/96400 - Needs review
* Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
* Jason to address comments - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91267, Vedangi's Sessions PR is depending on it (https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91253) - Needs review
* Network adapter assumes to be have at least 1 entry, Do we want to consider that assumption (NetworkStore.js - L98) - Nishant

## Date 09/30/26
### Attendees
* Aravinth S
* GunnarM
* Jason Westover
* Kiran Kumar Ballapalli
* Nikhil Ashoka
* Nishant Tiwari
* Vedangi Mittal

### Meetings Mins
- Should we logout in bmcweb? - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87572 - Aravinth/Kiran to check with their bmcweb team to check if they agree?
- https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92370 - Aravinth to address comments
- Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - New PR: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/93394 - Needs review - Aravinth working on design doc
- Update the existing docs
- Nishant to look into how to add AI review automatic comments to Gerrit.
- Webui unit tests - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Needs review
- Follow-up MRs for Power - Nikhil
- Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
- Linting not working properly in master - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/94886 - Needs review
- Jason to raise a SBOM PR - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91790
- Jason to address comments - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91267, Vedangi's Sessions PR is depending on it (https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91253)

## Date 08/26/26
### Attendees
* Jason Westover
* Kiran Kumar Ballapalli
* Nikhil Ashoka

### Meetings Mins
* Should we logout in bmcweb? - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87572 - Aravinth to check with their bmcweb team to check if they agree?
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92831 - Needs review - We need to have our own tokens for vulnerability. (Nishant to discuss in webui channel)
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92370 - Needs review (Aravinth)
* Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - New PR: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/93394 - Needs review
* Webui unit tests - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Needs review
* Follow-up MRs for Power - Nikhil
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91863 - Needs review
* Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
* Linting not working properly in master - Aravinth to look
* Jason to raise a SBOM PR - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91790 

## Date 07/29/26
### Attendees
* Aravinth S
* Kiran Kumar Ballapalli
* Nikhil Ashoka
* Nishant Tiwari
* Vedangi Mittal

### Meetings Mins
* Should we logout in bmcweb? - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87572 - Aravinth to check with their bmcweb team to check if they agree?
* Review the MRs in the webui-vue - To all
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92831 - Needs review - We need to have our own tokens for vulnerability. (Nishant to discuss in webui channel)
* https://gerrit.openbmc.org/c/openbmc/webui-vue/+/92370 - Needs review (Aravinth)
* Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - Aravinth to add an example in webui channel
* Webui unit tests - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Needs review
* Follow-up MRs for Power - Nikhil
* Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
* Linting not working properly in master - Aravinth to look

## Date 06/24/26
### Attendees
 - Aravinth S
 - GunnarM
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Nikhil Ashoka

### Meetings Mins
 - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/90453 - To review
 - Should we logout in bmcweb? - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87572 - Aravinth to check with their bmcweb team to check if they agree?
 - Review the MRs in the webui-vue - To all
 - Open-api implementation: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/91407 - Needs review
 - Nishant to update about Vulnerability scanning in webui channel - (Socket)
 - Code Rabbit in NVIDIA - AI agent to do code review, Same referenced by Kiran for Co-pilot (Limited for free version) - Kiran to discuss with TOF, First to discuss in webui channel with example.
 - Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - Hariharan to add an example in webui channel
 - Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review
 - Follow-up MRs for Power and Basic Auth - Nikhil

## Date 05/27/26
### Attendees
 - Aravinth S
 - Hariharan Rangasamy
 - Jason Westover
 - Milton
 - Kiran Kumar Ballapalli
 - Nikhil Ashoka
 - Nishant Tiwari

### Meetings Mins
 - Aravinth to Update the PRs based on comments
 - Xterm revert - People to review
 - Power and Basic Auth PRs comments to be addressed - Nikhil
 - Nishant to update about Vulnerability scanning in webui channel - (Socket)
 - Code Rabbit in NVIDIA - AI agent to do code review, Same referenced by Kiran for Co-pilot (Limited for free version) - Kiran to discuss with TOF, First to discuss in webui channel with example.
 - Explore adding co-pilot Skill or a custom MCP server instruction for any AI agent - Hariharan to add an example in webui channel
 - SOL console getting 404 - Page not found, Handle better - Aravinth
 - Jason exploring OpenAPI
 - Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: People to review

## Date 04/29/26
### Attendees
 - Jason Westover
 - Milton
 - Nikhil Ashoka
 - Nishant Tiwari
 - Vedangi Mittal
 - Kiran Kumar Ballapalli
 - Aravindh S 

### Meetings Mins
 - Need to revert Xterm: Jason to update
 - Basic Auth: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/89544 : Needs review
 - Jason exploring OpenAPI to implement Inventory and LEDs
 - Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not: Needs review
 - Open MRs for review from Aravinth: Needs review
 - Vulnerability scanning in webui-vue - (Socket) Nishant to look
 - Discussed about PR, PR review and Feature enhancement like introducing language dropdown in Overview page header bar.
 - Discussed about WEBUI_VUE_ONLY_COPILOT_ANALYSIS where Copilot PR reviews and their use cases. 

## Date 03/25/26
### Attendees
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Milton
 - Nikhil Ashoka
 - Nishant Tiwari
 - Vedangi Mittal

### Meetings Mins
 - Power: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87281 - Needs review
 - Sessions is WIP: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87382
 - Jason exploring OpenAPI to implement Inventory and LEDs
 - Discussed: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/87436 - Needs review
 - Discussed: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/88406 - Merged
 - Jason to add a MR to add as a maintainer
 - Xterm works on version 4 only - To explore
 - Next action: Old MRs to be reviewed: Action needs to be taken. Maybe review the existing MRs and comment if needed or not.

## Date 02/25/26
### Attendees
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Nikhil Ashoka
 - Vedangi Mittal

### Meetings Mins
 - (Jason) exploring Redfish API generation - orval.dev -> heyapi.dev (openapi-ts) vs orval
 - Sessions page with Vue query - (Vedangi)
 - Inventory page - (Jason) to implement
 - To review the MRs, Using AI agents to integrate with gerrit- Ref: https://thamizhelango.medium.com/setting-up-gerrit-and-automating-code-review-with-ai-agents-in-kubernetes-985d13e81b55 - To explore 
 - SSE vs Websocket for Post codes - To explore
 - Auto-logout after the Session expires - SSE implementation
 - Do we need logout/re-direct to login on Hard reload? - To explore
 - Reference links:
    * https://github.com/hey-api/openapi-ts/issues?q=is%3Aissue%20author%3Aj-westover
    * https://github.com/DMTF/Redfish-Tools/issues?q=is%3Aissue%20state%3Aopen%20author%3Aj-westover
    * https://github.com/hey-api/openapi-ts/tree/main/examples/openapi-ts-tanstack-vue-query

## Date 01/28/26
### Attendees
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Milton
 - Nikhil Ashoka
 - Nishant Tiwari
 - rsnair 
 - Vedangi Mittal

### Meetings Mins
- [Migrate build system from Vue-CLI to Vite](https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86508) - Jason is waiting on the required bmcweb changes to be merged before proceeding.
- [Migrate unit tests from Jest to Vitest](https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86511?usp=search) - Follow-up change to the Vite migration. Code is currently under review.
- [Redfish API generation + Vue Query](https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86518) - Code is under review.
- Privileges check implementation - Jason is working on adding privilege checks to prevent calls to unauthorized endpoints, improving overall user experience.
- Sensors page: 2 options - Using Vue Query along with Pinia store and Composition API. Nishant has updated with the changes - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86842 - Code is under review.
  - [Implemented Pinia Store and Composition API](https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86842)
  - [Sensors: Vue Query approach replaces Vuex store](https://gerrit.openbmc.org/c/openbmc/webui-vue/+/86959)
- Docs: VuePress -> VitePress - Document updation after merging Vite and Vitest for the changes till date. Going forward, while implementing the Features in the UI, Parallely updating the Docs is expected.
- Fix styling issues - Vedangi working on fixes.

## Date 12/03/25
### Attendees
 - Hariharan Rangasamy
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Milton
 - Nikhil Ashoka
 - Nishant Tiwari
 - Vedangi Mittal

### Meetings Mins
- Moved out of Compat mode. Need to follow next steps:
  - IBM to contribute
    - Nikhil to work on Vite configuration. (Vue CLI -> Vite)
    - Vedangi to work on fixing the styling issues in current Master
  - AMI to contribute by providing the fixes
    - Hariharan to look at Web sockets issues in Remote KVM and virtual media.
    - Hariharan to look at Enhancements in Remote KVM and virtual media.
- Milton expressed concern about npm worm: https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/ - Security check for packages is needed in Master - Nikhil/Kiran to look.
- We need a design folder in the doc for Webui. - https://github.com/openbmc/docs/tree/master/designs/webui - Jason to update.
- To review: Cypress - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/85727 - Reviewers

## Date 10/29/25
### Attendees
 - Hariharan Rangasamy
 - Jason Westover
 - Kiran Kumar Ballapalli
 - Milton
 - NikhilAshoka
 - Nishant Tiwari
 - Shane Lin
 - Vedangi Mittal

### Meetings Mins
  - Moving out of compat mode: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82993 - Jason working.
  - IBM will look after https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82993 is merged:
    - Implement Pinia and composition API
    - Implement Vite
  - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/83738 - 
    - Discussed the comments.
    - Maybe we need a design folder in the doc for Webui. - https://github.com/openbmc/docs/tree/master/designs/webui - Jason to discuss in development discord and update.
    - How to identify the privilege for each end-point? - We need to set the privilege for a page. Eg: Firmware page: Look into all the URL endpoint and set privilege for each URL temporarily. - Jason to create a PR.
  - AMI to push some defect fixes to Upstream (Eg: Virtual media, etc)

### Topics to explore
  - TanStack: Shane and Jason(NVIDIA) are exploring TanStack downstream: https://tanstack.com/store/latest
  - Usage of AI for WebUI: NVIDIA is using Cursor AI for Development especially for WebUI. Helps in Unit test the code. Others can look into using AI - Maybe a topic to discuss in Future
  - Cypress: An all-in-one test automation tool for modern web applications, used for end-to-end and component testing in realistic user scenarios. 

## Date 8/28/25 (moved due to festival in India)
### Attendees
 - GunnarM
 - Jason Westover
 - Kiran Kumar Ballapalli
 - NikhilAshoka
 - Nishant Tiwari
 - Shane Lin
 - Vedangi Mittal

### Meetings Mins
  - Gunnar pushed package-lock based on Yocto version. Continue to use Node version: 22.16.0
  - Gunnar to add steps to build package-lock.json using Yocto (Updates Approximately, every 6 months)
  - Agenda discussion:
    - Package-lock.json - Guidelines for updating 
        - Match the Node version with Yocto version(Reference link 1)
    - Bootstrap 5 migration (including bootstrap-vue-next)
        - Next steps for https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82993
            - package.json & lock file - Gunnar has PRs: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/83176 and https://gerrit.openbmc.org/c/openbmc/webui-vue/+/83175 
            - Bootstrap migration - Jason to update
            - Docs - Jason to update
            - Various enhancements (dialogs, connection loss timeout, session cookie opt-in, Login wait for connection & logout message, dev server websocket proxies, etc) - Easy to use the JS dialog - Jason’s opinion
    - Vite - Downside of Vite is in development mode, size was 40MB. But will migrate out of Vue CLI as it is not maintained anymore.
    - Pinia store (alternate being investigated: Tanstack Query, Tanstack DB (+Tanstack Store)) - Jason exploring Tanstack Query. Finds it better than legacy stores(Vuex). But we will move to Pinia for now as Vuex is not maintained anymore.
  - Vue3 Migration: further steps after https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82993 is merged:
    - Implement Pinia and composition API - Nikhil(IBM)
    - Implement Vite - Nikhil(IBM)
  - Nishant(IBM) to take a look at Tam’s message in webui channel and reply in the thread regarding the Dumps creation issue
  - Kiran(AMI) to continue to look into https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82965 

### Reference links
  1. To look at Node version: https://github.com/openbmc/openbmc/tree/master/meta-openembedded/meta-oe/recipes-devtools/nodejs
  2. Privilege registries: https://redfish.dmtf.org/registries/Redfish_1.7.0_PrivilegeRegistry.json

### Agenda 
  - Package-lock.json - Guidelines for updating
  - Bootstrap 5 migration (including bootstrap-vue-next)
    - Next steps for https://gerrit.openbmc.org/c/openbmc/webui-vue/+/82993
       - package.json & lock file
       - Bootstrap migration
       - Docs
       - Various enhancements (dialogs, connection loss timeout, session cookie opt-in, Login wait for connection & logout message, dev server websocket proxies, etc)
  - Vite
  - Pinia store (alternate being investigated: Tanstack Query, Tanstack DB (+Tanstack Store))

## Date 7/30/25
### Attendees
 - edtanous
 - GunnarM
 - Jason Westover
 - Kiran Kumar Ballapalli
 - NikhilAshoka
 - Nishant Tiwari

 ### Meetings Mins
 Key Notes
   * Upstream continuing with BootstrapVue in compat mode. No progress on migration in last several months
   * AMI team indicated busy with downstream priorities till next month
   * AMI team mentioned inability to contribute for the Vue3 migration
   * NVIDIA indicated going ahead with the recommended packages for Vue3 migration downstream (IBM direction)

IBM’s Position on Vue3 Migration
   * As discussed in previous Discord calls (June last year), IBM advocated to upgrade directly to the recommended packages (BootstrapVueNext, Vite, Pinia) instead of the migration build. This was proposed and discussed upstream. Community opted for a faster migration path via migration build which prompted IBM to go downstream
   * IBM continued supporting upstream migration code reviews
   * IBM's downstream VUE3 migration is 95% complete and should wrap up in another 2/2.5 months. No issues seen despite the IBM downstream scope being significantly larger
   * IBM plans to contribute back to upstream using the recommended implementations soon

Action Items
   * Maintainers to review Joseph’s email
   * Code reviews requested: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/71290
   * Nikhil(IBM) to discuss internally and revert on IBM plans for upstreaming given the activity is near completion
   * Nikhil(IBM) to notify the webui channel at least 2 days before upcoming community calls

## Date 6/25/25
### Attendees
 - Jason Westover 
 - NikhilAshoka
 - Vedangi Mittal

 ### Meetings Mins
 - Discussed about https://gerrit.openbmc.org/c/openbmc/webui-vue/+/80968 
 - We will leave a message maybe a day prior to the community call in the webui channel so that it can be a reminder. 

## Date 3/26/25
### Attendees
 - GunnarM
 - Jason Westover 
 - NikhilAshoka
 - Milton
 - Nabil Ananthamangalath
 - Vedangi Mittal

 ### Meetings Mins
 - Vue 3: https://gerrit.openbmc.org/c/openbmc/webui-vue/+/77464 merged 
 - Discussed SOL window resize issue with row and column: Open an issue 
 - Discussed https://gerrit.openbmc.org/c/openbmc/webui-vue/+/78776 and will provide feedback on review 


## Date 2/26/25
### Attendees
 - Jason Westover 
 - Kiran Kumar Ballapalli   
 - Vedangi Mittal
 - Milton

 ### Meetings Mins
 Discussed about https://gerrit.openbmc.org/c/openbmc/webui-vue/+/77464 and progress of vue3 upgradation.
 Discussed about SOL window resize issue with row and column 

## Date 1/29/25
### Attendees
 - Jason Westover 
 - Kiran Kumar Ballapalli 
 - NikhilAshoka
 - Surya Venkatesan 
 - Vedangi Mittal

 ### Meetings Mins
 Discussed about progressing vue3 upgradation activities and existing PR's.

 Discussed about PR#69566
 

## Date 11/20/24 (Moved up a week to avoid the US holiday thanksgiving)
### Agenda 
  - Frameworks bootstrap5 or bootstrap-vue-next

### Attendees
 - Aravinth S
 - GunnarM
 - Jason Westover 
 - Kiran Kumar Ballapalli
 - Nabil Ananthamangalath
 - NikhilAshoka
 - Nishant Tiwari
 - Surya Venkatesan 
 - Vedangi Mittal

 ### Meetings Mins
 - https://gerrit.openbmc.org/c/openbmc/webui-vue/+/75883 fixes kvm issue 
 - bootstrap-vue-next is easier 
 - concern is we could fall behind again with bootstrap-vue-next but bootstrap-vue-next is easier. bootstrap5 would cause a lot of rework 
 - bootstrap-vue-next is the preference 
 - will do bootstrap-vue-next page by page 
 - No one is volunteering to go to bootstrap5. Share concerns about bootstrap-vue-next but group feels bootstrap-vue-next is more realistic at this time 
 - Unit test fail, need to fix - Nikhil, Surya, and Kiran to look
 - next meeting in Jan, no Dec meeting due to holidays

## Date 10/30/24
### Attendees
 - Jason Westover 
 - Kiran Kumar Ballapalli
 ### Meetings Mins
 - Need to hear community members feedback on going with the latest frameworks bootstrap5 or bootstrap-vue-next 
   for next phase of implementation towards the goal of vue3 version upgrade. 
 - Discussed about customized Overview header banner for displaying enhanced Power Status icons like ON,OFF,Blinking Status etc..and will be upstream 
   to community by Jason.
 - Discussed about customization of extending or creating OEM component views based on requirements.  
 - Discussed about SSE - ServerSentEvents  vs WebSockets  

## Date 09/25/24
### Attendees
 - Aravinth S
 - Jason Westover 
 - GunnarM
 - Kiran Kumar Ballapalli
 - Nabil Ananthamangalath
 - NikhilAshoka
 - Surya Venkatesan 

### Meetings Mins
 - Fixed functionality related issues in vue3 branch and raised corresponding PR's.(https://gerrit.openbmc.org/q/branch:vue3)
 - As on today, vue3 branch ready for Master copy and discussed about process or plan to make it as Master.  
 - Suggesting for creating Tag version to keep existing Master(vue2 version) copy before merging vue3 branch and deleting vue3 branch. ?
 - Jason approach to implement the veevalidate it will support for typescript.
 - For Translations, language reviewer should be verify for correcting language strings. 
 - Once Master copy ready like mentioned above, need to check the feasibility of integrating bootstrap5 or bootstrap-vue-next.

### Agenda
 - Vue3 progress
   - clarify/update branch strategy 
 - Thoughts on switching to VeeValidate[https://vee-validate.logaretm.com/v4/] (Vue3)
   - TypeScript and optional zod support 
 - Translation process for language files
 - Firmware update design process for Vue3

## Date 08/28/24

### Attendees
 - Aravinth S
 - GunnarM
 - Jason Westover 
 - Kiran Kumar Ballapalli
 - Nabil Ananthamangalath
 - NikhilAshoka
 - Sivaprabu Ganesan
 - Surya Venkatesan 

### Meetings Mins
 - Testing each page on the vue3 page 
 - Could merge over vue3 multiple times 
 - First time -> after vue3 complete even in compact mode. Soon. 
 - To merge over the first time: Need to test each page and ensure all master commits are in vue3
 - Second time -> after bootstrap changes are made
 - Will continue to use vue3 branch for bootstrap changes

## Date 07/31/24

### Attendees
 - Aravinth S
 - GunnarM
 - Jason Westover 
 - Kiran Kumar B
 - Nabil Ananthamangalath
 - NikhilAshoka
 - Surya Venkatesan 
 - Vedangi Mittal

### Meetings Mins
 - vue3 branch is created. Discuss current efforts.  
   - AMI team is looking at user management, etc.

 - compat mode must be turned off to complete moving to vue3
   - Need to use a new bootstrap library. bootstrap-vue-next is least 

 -  Establish complete milestone. i.e. Functional parity with master, lint/build error threshold, unit test parity with master. Then can merge back to master.
    - Turn off compat mode 
    - Build without errors
    - CI pass
    - All master commits are merged into vue3
    - Make sure all pages function as intended

 - Establish a drop dead date.  i.e. If no progress is made within 3 months, the branch is deleted
    - As long as progress is made in the last 3 months, we will continue on the branch. 

 - TypeScript
   - Can we enable typescript but not enforce it?
   - Would be vue3 branch. Jason continueing to look. 

 - Firmware update 
   - Nvidia is working on the firmware update page 
   - ~10 commits coming 

 - Get vue3 on the README
   - Gunnar to own 


## Date 06/26/24
### Meetings Mins
- Gunnar to send an email about a new branch "vue3"
  - We know we will break some things when updating 
- Kiran and his team will own syncing at least bi-weekly any commits merged to master 
  - Going to suggest to developers to consider applying to the new branch
- Can we go straight to bootstrap 5? Drop bootstrap-vue-next..
- Talk about TypeScript next time


### Attendees
 - Aravinth S
 - GunnarM
 - Jason Westover 
 - Kiran Kumar B
 - Nabil
 - Nikhil
 - Renuka
 - Sivaprabu Ganesan
 - Surya Venkatesan 
 - Vedangi Mittal

## Date 05/29/24
### Meetings Mins 
-  Discussed about the ongoing https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959 PR changes and issues as per GIT task.(https://github.com/openbmc/webui-vue/issues/95)
-  Discussed about creating new branch for vue3 upgradation.
-  Exploring on vue-compat https://github.com/vuejs/core/tree/main/packages/vue-compat#readme for PR#67959
-  Exploring  on SASS styles for PR#67959
-  Need to work on document for PR#67959
-  Need to work on Vue3 Firmware update page.

### Attendees
 - Aravinth S
 - edtanous
 - Jason Westover 
 - Kiran Kumar B
 - Lakshmanan Kumar V
 - Renuka
 - Nikhil
 - Nabil
 - Vedangi
 - rsnair
 - Steffi Antony 
 - Surya 
 - Vemula 

## Date 04/24/24
### Meetings Mins 
- Vue3 
- https://gerrit.openbmc.org/c/openbmc/webui-vue/+/55438 vs https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959 
- Moving to Typescript one day? 

## Date 02/28/24
### Meeting Mins
- Vue3 Migration Plan
- Working on commit https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959
- Issue still with Websockets
- Next steps:
  Header enhancements,
  Toast implementation,
  Jest,
  Babel configurations - Need to check.
 
### Attendees
 - Renuka
 - Nikhil
 - Nabil
 - Vedangi
 - Jason

## Date 01/31/24
### Meeting Mins
- Vue3 Migration Plan
- Working on commit https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959 
- Faced Websocket issues in KVM/Virtual Media pages.
- Addressed the review comments and pushed the needed changes.
- Pushed the initial code changes of KVM/Virutal Media pages.
https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959/8..9

### Attendees
- Aravinth S
- GunnarM
- Kiran Kumar Ballapalli
- Nabil Ananthamangalath
- NikhilAshoka
- Renuka Sharanya
- Sivaprabu Ganesan
- Steffi Antony
- vedangimittal

## Date 01/03/24
### Meeting Mins 
- Vue3 Migration Plan
- Working on commit https://gerrit.openbmc.org/c/openbmc/webui-vue/+/67959 
- Have made progress, will continue to work 
- Will meet next Jan 31st 
- Need to prioritise to integrate WebSocketPlugin.js,  NBDServer.js plugins.
- Primary focus on to make it workable on major functionalities pages like KVM, Virtual Media etc.. pages.

### Attendees
- aravinth4215
- GunnarM
- Kiran Kumar Ballapalli
- Nabil Ananthamangalath
- NikhilAshoka
- Renuka Sharanya
- Sivaprabu Ganesan
- Steffi Antony
- Suryav
- Vedangi Mittal 

## Date 11/29/23
### Meeting Mins
- Vue3 Migration Plan
- Could use this chance to move from master to main. Let's do this later. 
- Will push Gerrit change
- Will meet next Jan 3rd 

### Attendees
- aravinth 
- GunnarM
- Kiran Kumar Ballapalli
- Milton
- NikhilAshoka
- Renuka Sharanya
- rsnair
- Sivaprabu Ganesan
- Suryav
- Thrinadh Kumar vemula


## Date 11/01/23
### Agenda
- Vue3 Migration Plan

### Attendees
- ben
- GunnarM
- Kiran Kumar Ballapalli
- Milton
- NikhilAshoka
- Renuka Sharanya
- sivaprabug
- Suryav

### Notes 
- Issues in upgrading to 2.7 https://github.com/openbmc/webui-vue/issues/108
- See console errors, store importing are some, https://gerrit.openbmc.org/c/openbmc/webui-vue/+/66867 
- Might try with Vue 3 directly - Let's try this 
- Let's be sure to continue to communicate in Gerrit and the issues 
- Vue 3 issue is https://github.com/openbmc/webui-vue/issues/95 
- Next call is Nov 29th 

## Date 09/27/23
### Agenda
- Vue3 Migration Plan

### Attendees
- aravinth
- Ayushi
- GunnarM
- Kiran Kumar Ballapalli
- NikhilAshoka
- Renuka Sharanya
- sivaprabug
- Suryav

### Notes
- Renuka gave an update on attempting to move to 2.7
- Facing route problems and store problems 
- Kiran and team also attempted move to 2.7  
- Login page works for them but other pages aren't working
- Both teams will push their code, will try to do this in the next few days
- https://github.com/openbmc/webui-vue/issues/108 is the issue for 2.7 
- backporting features of vue3   

## Date 08/30/23
### Agenda
- Vue3 Migration Plan

### Attendees
- aravinth
- dan.warzecha 
- GunnarM
- kalaivanan m
- Kiran Kumar Ballapalli
- NikhilAshoka
- Renuka Sharanya
- sivaprabug
- Suryav

### Notes
- Vue 2 goes end of life at the end of 2023
- No objections to moving to Vue 3
- Nikhil and Renuka have looked at the Vue 3 migration build
- Many errors though, probably will have to do 1 page at a time 
- Going to try this, at least initially, to do this in the master branch. If that doesn't work can create a separate Vue 3 branch
- Move to 2.7 first because it might help to move to Vue 3. Kiran to open a story to move to 2.7. 
https://github.com/openbmc/webui-vue/issues/108
- https://github.com/openbmc/webui-vue/issues/95 is the issue to move to Vue 3 
- Will meet again in 4 weeks
 

## Date 10/26/22
### Agenda

## Date 08/31/22
### Agenda

### Notes
- Following up on status of Gerrit commits and reviews board
- Joined code debugging and discovering new bug
- Talking about how to encourage more people to join:)

## 01/19/22
### Agenda
- Round table discussion

## 01/05/22
### Agenda
- Round table discussion

### Attendees
- Dixsie Wolmers
- Damian Celico
- Maciej
- Sandeepa Singh
- Jason Bills
- Kenneth Fullbright

### Notes
-

#### Discussion
- Reviewed Help wanted board https://github.com/openbmc/webui-vue/projects/2 and code review status in Gerrit


## 11/24/21
Cancelled due to holiday

## 11/10/21
### Agenda
- Welcome new team members
- Follow up on status of Gerrit commits and review [Helped Wanted](https://github.com/openbmc/webui-vue/projects/2) board
​
### Attendees
- Jason Bills (Intel)
- Dixsie Wolmers (IBM)
- Michal Szopinski (Intel)
- Damian Celico (Intel)
- Sandeepa Singh (IBM)
- Maciej Magdziarz (Intel)
- Kenneth Fullbright (IBM)
​
### Notes
​
#### Welcome
- Welcome to the team Kenny and Damian! 
- Grzegorz is not on the project anymore, his work will be picked up by Damian after he's more familiar with the codebase. Kenny will also be ramping up.
- We should make sure to add everyone as a reviewer if we want them to leave a review, or CC them to inform that a change is available.
​
#### Gerrit/Help wanted
- [44850: Remove hardcoded chassis in Manage power usage ]( https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/44850) should go in after [ 47141: Remove hardcoded api urls](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141) to avoid conflicts
- [ 47141: Remove hardcoded api urls](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141) is no longer being worked on by Grzegorz, Damian will take it over once he ramps up. He will also remove the JS.doc files ending in `d.js` in the review as it is not needed and will make it easier to review the change.
- [46960: Move TPM policy to Policies page](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/46960) is available in Gerrit, but based on feedback in Gerrit we want to wait to merge until the hardcoded endpoint is resolved. Intel was CC'd on the change
- [48197: Network settings redesign - interface settings](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/48197) is the parent commit for the network settings redesign. There will be multiple commits chained since it will be a large code drop. Everyone is in agreement that once approved we can merge it with the existing endpoint since this drop isn't adding new functionality- it is a redesign that will address existing bugs - Hostname can't be modified in DHCP mode from Network settings page [#70](https://github.com/openbmc/webui-vue/issues/70) and Display NIC status in Network settings tab [#59](https://github.com/openbmc/webui-vue/issues/59)
-  Keep alive not working in chromium browsers [#87](https://github.com/openbmc/webui-vue/issues/87) - due to a bmcweb change we have faced issues running locally where when running the UI from local host we are kicked out after attempting to log in. The `keep-alive` header was added in the vue config file, but this is only a partial fix because it only work in firefox and not chromium browsers. Added this issue to the help wanted board and would appreciate help digging into it some more.
- [Change loading event logs](https://github.com/openbmc/webui-vue/issues/80) and ["next" url forward](https://github.com/openbmc/webui-vue/issues/28) are still active reviews. 
- Kenny will work on bug fix for [#81](https://github.com/openbmc/webui-vue/issues/81), documentation changes [#57](https://github.com/openbmc/webui-vue/issues/57) and possibly [#75](https://github.com/openbmc/webui-vue/issues/75)
- Help is wanted on missing translations [#76](https://github.com/openbmc/webui-vue/issues/76) and is ready to be picked up
- If any new issues or questions pop up we will use the help wanted board to track

## 10/27/21
### Agenda
- Cancelled

## 10/13/21
### Agenda
- Discord voice channel
- Logging in with certificates
- [Hardcoding redfish endpoints - fix proposal](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141)
- [Changing event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)

### Attendees
- Jason Bills
- Dixsie Wolmers
- Sneha Patel
- Sukanya Pandey
- Sandeepa Singh
- Maciej Magdziarz
- Grzegorz Raguza

### Notes

#### Discord
- There were technical difficulties using Discord
- Intel may not be able to screen share using Discord because of VPN issues. Is anyone else in the community experiencing similar issues?
- Will meet in Discord voice channel for next WG meeting

#### Logging in with certificates
- Not available for review yet, WIP 

#### [Hardcoding redfish endpoints - fix proposal](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141)
- WIP, discussed comments in code review on Gerrit.

#### [Changing event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)
- WIP in Gerrit

## 9/29/21
### Agenda
- Logging in with certificates
- [Hardcoding redfish endpoints - fix proposal](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141)
- [Changing event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)
- Network settings

### Attendees
- Jason Bills
- Gunnar Mills
- Dixsie Wolmers
- Sneha Patel
- Sukanya Pandey
- Bruce Mitchell
- Derick Montague

### Notes
#### Logging in with certificates
- Need to determine which session is currently active when logged in to the UI
- Session has username and privilege level, how does bmcweb decide username? Which session is currently active?
- Redfish token stored in cookie is not the redfish session ID
- Decision: if username is empty when logging in with a certificate, harcode and display a generic username in the UI
- Will continue discussion in Gerrit  

#### [Hardcoding redfish endpoints - fix proposal](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/47141)
- WIP, will discuss next WG

#### [Changing event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)
- Discussed doing an initial call to fetch at least a page full of event logs (20) then getting the rest in the background (i.e. a lazy load).

#### Network settings redesign
- Mockup is available https://github.com/openbmc/webui-vue/issues/59#issuecomment-930078872
- Interfaces will be seperated by tabs
- Default gateway will be labeled using a pill component, the first ipv4 address will be labeled with default gateway


## 09/15/21
### Agenda
- Discuss hardcoding Redfish endpoints fix
- [#76: Translation for dynamically generated text](https://github.com/openbmc/webui-vue/issues/76)
- [46575: Change filtering virtual media](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/46575)
- [46511: Update overview layout](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/46511)
- [45230: Change loading event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)

### Attendees
- Dixsie Wolmers (IBM)
- Maciej Magdziarz (Intel)
- Grzegorz Raguza (Intel)
- Jason Bills (Intel)

### Notes
#### Translation for dynamically generated text
- Should not translate industry specific acronyms (cd, pxe, usb, etc)
- Should translate on/off, enable/disable and other text strings
- Available for anyone to pick up from the [Help Wanted](https://github.com/openbmc/webui-vue/projects/2) board

#### Code Review
- [46575: Change filtering virtual media](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/46575)
  - Bug fix, transferProtocolType were previously missing and not filtered correctly 
- [46511: Update overview layout](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/46511)
  - Needs review, are there any items that need to be added?
- [45230: Change loading event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)
  - Gunnar will follow up on Gerrit

#### Discuss hardcoding Redfish endpoints fix
- Grzegorz demo'd getting `/redfish/v1` in the index.js store and using watchers to get responses for each feature store
- This proposal solves hardcoding endpoints and making multiple calls to the same endpoint
- Will continue conversation on Gerrit with WIP commit

## 09/01/21
### Agenda
- Realtime Progress Indicators & Websockets
- Current code reviews
- Overview reedesign demo


### Attendees
- Dixsie Wolmers (IBM)
- Maciej Magdziarz (Intel)
- Michal Szopiriski (Intel)
- Jason Bills (Intel)
- Grzegorz Raguza (Intel)
- Sandeepa Singh (IBM)


## 08/18/21
### Agenda
- Enable certificate authentication
- [Network Settings](https://github.com/openbmc/webui-vue/issues/59#issuecomment-876071256)
- [Manage Power Usage](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/44850)
- [Change loading event logs](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230)

### Attendees
- Dixsie Wolmers (IBM)
- Maciej Magdziarz (Intel)
- Michal Szopiriski (Intel)
- Derick Montague (IBM)
- Dylan Burkhart (IBM)
- Jason Bills (Intel)
- Sandeepa Singh (IBM)
- Lukas Kepinski (Intel)

### Notes
#### Enable certificate authentication
- Intel asked for solutions on displaying user name in UI when a user is automatically logged in via certificate
- Need to research how certificate authentication works

#### Network settings
- IBM shared current network setting design, no one in the meeting had any objections or concerns regarding redesign
- Design is still in progress and needs user testing

#### Manage Power Usage
- Current changes in Gerrit do not break IBM
- Intel & IBM decided to move forward with change
- Will discuss and plan for traversing the Redfish paths outside of this commit

#### Change page loading event logs
- Derick will share Redfish specs for query parameters and have discussion in Discord

## 08/04/21
### Agenda
- [IA Update](https://gerrit.openbmc-project.xyz/q/topic:%22IA+Update%22+(status:open%20OR%20status:merged))
- Network settings design review

### Attendees	
- Dixsie Wolmers (IBM)
- Maciej Magdziarz (Intel)
- Michal Szopiriski (Intel)
- Derick Montague (IBM)
- Dylan Burkhart (IBM)
- Graguzax (Intel)
- Jason Bills (Intel)
​
​
### Notes
#### IA update
- https://gerrit.openbmc-project.xyz/q/topic:%22IA+Update%22+(status:open%20OR%20status:merged)
- Most stories have +1 or +2’s
- IBM tested and verified the IBM, Intel and default builds
- Intel is good to move forward with IA changes
- RU translation file out of sync, CC’d the committer who added the file that it will need to be updated (keys will default to English if they don’t exist)
​
#### Network settings redesign
- Need to show DHCP gateway in UI
- DHCP info (address, subnet and origin) will be displayed in the IP table
- Discussed gateway and IP address saving issues: static address needed to save gateway
- Will track conversation in Github story #59 Display NIC in Network Settings
​
#### Event Logs
- IBM needs to validate if all systems have a record count and determine how proposed changes affect IBM systems
- IBM will review https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45230 

## 07/21/21
### Agenda
- Server overview & header content - need to ask what information should be shown here.
- Key clear
- Virtual TTY
- Boot settings issue - https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45072
- Event logs pagination - https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45075

### Attendees
-  Dixsie Wolmers (IBM)
-  Maciej Magdziarz (Intel)
-  Michal Szopiriski (Intel)
-  Parishrut Bhatia (IBM)
-  Derick Montague (IBM)
-  Sandeepa Singh (IBM)

### Notes

#### Server overview & header content 
- IBM shared new design progress
- Tiles used to organize information
- Each section links to the page that manages a feature
- May be more changes, still iterating on design
- Network settings button on top section of overview was moved to the network settings tile. 
  - The button is replaced with view real time post codes button. 
  - Users shared that post codes has a higher value to be placed on top of the page
-  Need to further discuss with Jason/Intel
    - A design review story will be added to the webui-vue repo

#### Boot settings issue - https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45072 
-  Unclear what the issue is and just needs some testing
-  Will be reviewed in Gerrit


#### Event logs pagination 
- https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/45075
- Intel experiencing issues when having 1000+ entries
-  Backend limits log entries up to 1000
- Original design considered speed of pagination and filtering when all records are loaded
    - Server-side pagination and filtering will require a call to get each set of records from the API
-  IBM - should this be upstream/downstream?
-  Will revisit in Gerrit or next WG

#### Key clear
- Will discuss next time when Jason can join
- IBM shared current design

#### Virtual TTY
-  Will discuss next time when Jason can join

#### Network Settings
- https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/44628
- Intel also working on same fix
- If there are no static addresses, user is not able to set default gateway. Front end handles with error toast
- DHCP cannot be enabled without any DHCP addresses, will bring down machine so front end prevents this with error toast

#### Handle API error messages
- https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/43837
- Local user management provides detailed error messages for local user management 
- Message returned from Redfish repsonse does not provide useful information to the user
  - `The value test-user for the property UserName is of a different format than the property can accept.`
-  Backend error response cannot be translated in the UI, which is another reason we are not using the response returned in the response

## 07/7/21
Meeting cancelled

## 06/23/21
### Agenda
- PCIe Hardware Topology
- I/O Enclosure Settings 
- [Login Page Redesign](https://github.com/openbmc/webui-vue/issues/63)
- [KVM Bug Patch](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/44223)

### Attendees
- Dixsie Wolmers (IBM)
- Andrei (Intel)
- Sandeepa Singh(IBM)
- Parishrut Bhatia (IBM)
- Bruce Mitchell (IBM)
- Maciej (Intel)
- Jason Bills (Intel)
- Derick Montague (IBM)
​
### Notes
#### PCIe Hardware Topology (Low fidelity Mock-up)
- This page is to check status of cabling and links, cable type and length, port locations and link type/speed/width
- Resetting link shuts off link briefly - Modal is used to ask user’s if they are sure since this is a disruptive activity
- User’s are able to toggle location/identify LEDs
- Question 1: Is this a feature used by other community members? If yes, is there any part of this page you don’t use?
  - This is still being worked on w/ Redfish, this design is just a proposal based on user feedback. Table properties are TBD
  - Intel - this level of detail may not have been seen before
    - May be useful, but no certain
  - IBM - This page can be excluded using custom navigation
- This proposal is available on the mail list
​
#### I/O enclosure settings
- This feature allows users to access enclosure location, type, serial number, firmware and location LED status
- Question: Is this useful for community members? If yes, are there any terms that do not make sense?
  - Intel
    - does not have this feature
    - does not use Dumps page or resource dumps
    - plan to add host boot dumps in the future
- There is a kernel dump coming that may be valuable to the community
  - If true, the dump listing may have value, but not the ability to initiate dumps
  - Will evaluate in the future
​
#### Login Page Redesign
- Concern on “BMC System Management” page title
  - Can this be configurable? This title could vary by company
  - Title size should allow for visible hierarchy between brand logo, title and login section
  - Companies can customize this title via the translation files downstream
- Purpose of redesign is to focus on aesthetic-usability effect
  - Company branding over OpenBMC branding being the main focus
  - The cleaner design will help to foster a positive attitude about the web-ui starting at the login screen
- Discussed using temporary logo in place of brand logo that can be updated downstream
​
#### KVM
- Gerrit change has 2 +1’s
- Intel having concern with permissions on KVM
  - Current privilege settings allow pages to be shown or hidden based on privilege (upstream), redirects with 403 Unauthorized page
  - Hiding and showing parts of a page based on privilege is something to be discussed at a later date and based on problem statements that need resolution
​
#### Other
- Intel seeing event log time stamp after 24 hours ex: 24:24 [chrome bug](https://support.google.com/chrome/thread/29828561/chrome-80-shows-timestamp-24-xx-instead-of-00-00?hl=en)

## 06/09/21
### Agenda
- Login screen design update proposal (Derick)
- Network Settings progress (Derick)
- KVM connection bug - https://github.com/openbmc/webui-vue/issues/61
- Gerrit working agreement discussion
- BYOT - Bring Your Own Topic

### Attendees
- Maciej Magdziarz (Intel)
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)
- Jason Bills (Intel)
- Sandeepa Singh (IBM)
- Snehaben Patel (IBM)

### Notes

#### Login page
- all agreed in the direction
- Intel going to discuss OpenBMC logo and text with team as they have a solution already

#### Network Settings progress
- Intel wants to add Link status and speed
- IBM showed Network settings access
- All agreed that  direction was good
- Discussed if values are not present, we will use existing patter of "--" as value
- IBM will be posting the first iteration for feedback and to assure it meets the needs of the community

#### KVM connection bug - https://github.com/openbmc/webui-vue/issues/61 
- Bug is posted in Help Wanted board
- IBM does not use KVM and asks if others can review the bug

#### Gerrit working agreement discussion
- Changes will only be merged if all comments are resolved and acknowledged  (“Ack”) or marked as “done.”


## 05/26/21
### Agenda
- Information architecture review
- Network Settings progress
- Hardware status page - Hardware Type column in table ([Invision Mockup](https://ibm.invisionapp.com/share/VQO16ZXAGKE))
- POST codes and Real-time indicators ([Github story](https://github.com/openbmc/webui-vue/issues/62))
- BYOT - Bring Your Own Topic

### Attendees
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)
- Jason Bills (Intel)
- Parishrut Bhatia (IBM)
- Sandeepa Singh (IBM)
- Snehaben Patel (IBM)
- Sukanya Pandey (IBM)

### Notes

#### Information Architecture (IA) summary
- IBM is moving forward with IA changes based on feedback from users during a 3 month long IA study
   - Includes proposed name changes for pages and primary navigation items
   - First phase could take 2-4 weeks to implement
- Client sessions will be changed to Sessions upstream
    - IBM will be making changes downstream to add in the addition of management consoles to the menu name
- All UI translations will be downstream to mitigate issues with having to keep the translations in sync with the GUI content
- Firmware was missing from the IA
    - IA should have been listed in the `Operations` menu

#### Network settings redesign
- Trying to follow hardware status page patterns that use jump links that allow the user to quickly evaluate and jump to content within the page. This is similar to design changes that were shared for Hardware Inventory.

#### Hardware type table header
- Hardware type is a label used to represent the `name` property in Redfish
- It can have duplicative values to the `id` property and should not be part of any page header
- **Conclusion**: Use Redfish property name (`name`) instead of `hardware type` and move it to the details section for all tables
    - Users can search if they need to find a name
- Reviewed jump links
    - New design this will be a new pattern on longer pages moving forward
    - Allow the user to quickly evaluate and jump to content within the page.

#### POST codes and Real-time indicators 
- Post code shown in table header will be the 3rd arg in the PostCode log service
    - IBM is adding a 4th argument downstream to pass in the ASCII code required by users
- Export Log - Will create a downloadable JSON file
- Download additional data - Will download the file associated with the `AdditionalDataURI` property 
- View in real time button opens a new window that shows post codes updating in real-time
- To accommodate multiple call to action (CTA) buttons on the page, the `Export all logs` button has been moved closer to the logs table
- The export all logs button is a way for users to initiate a download of all logs so users do not need to select all the logs from the table and use the batch actions

## 05/12/21
### Agenda
- Redfish Hard coded end points progress
- [Display NIC status in Network settings](https://github.com/openbmc/webui-vue/issues/59)
- Firmware Update - AllowedActions
- Global and OEM content
- Gerrit Reviewers/CC
- Information architecture study progress
- BYOT - Bring Your Own Topic

### Attendees
- Bruce Mitchell (IBM)
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Michal Szopiriski (Intel)
- Nicole Conser (IBM)
- Sandeepa Singh (IBM)
- Sukanya Pandey (IBM)

### Notes

#### Redfish hardcoded endpoint progress
- oData value is what should be used to access endpoints 
    - Bmcweb is currently not supporting this due to some paths being hard-coded in bmcweb
- https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/42988 fixes the bug Intel was having
- Further discussion needed to decide what is optimal for resolving hard-coded endpoint issues
- Intel would like to update the manage power usage page hard-coded endpoint, sometimes Intel machines have more than one machine that needs to be managed on this page
- Removing hard coded paths will be a step process that is based on optimal vs practical implementation and ROI
   - Current plan is to resolve issues as they arise, similar to Chassis story
- Need a larger conversation with the community to discuss making Chassis discoverable from the service root

#### Display NIC status in Network Settings
- Network settings page redesign is in progress
- Need to assess how Default Gateway changes affect the UI https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/24106
- Intel has requested more information be added to the design.
    - IBM will add this to the design and share back to the group

#### Firmware Update - AllowedActions
- AllowedActions are the direction the group would like to use instead of creating additional logic on the frontend
- When AllowedActions aren’t used the UI will rely on env variables
- Env variables need to be reviewed and documented 
    - Should be added in the VuePress docs
    - Rename `Theming` section of docs to `Customization` and include env documentation

#### Language file translations
- How will language files be managed? Should it be upstream or downstream?
- Intel is currently not using translations, future translations may only be required in Chinese
- Verbiage and terms can vary by company. For example: Post codes v. Progress codes
- Upstream. Translation concerns are that languages other than English can become out of sync if they are not managed regularly
- IBM translations will be downstream to mitigate concerns with content changing upstream

#### Gerrit Reviewers/CC updated process
- Reviewers are required to review as code review owners
- Those tagged in CC can optionally review
- Intel will discuss internally how they want to proceed with reviews (CC/Reviewer) and bring feedback to next work group 
- IBM social contract specifies it is important to review community contributions as well

#### Information architecture study progress
- In progress study. With goal to gain alignment on what we are doing with the UI between IBM proprietary GUI and OpenBMC
- 36 total participants across 11 different companies
- IBM will share out results for community and if there are areas for concern that cannot be resolved, the path will be downstream customization


## 04/28/21
### Agenda
- Redfish Hard coded end points progress
- Event logs review export and delete buttons
- Post Code logs review ASCII and HEX content and how to support community need

### Attendees
- Bruce Mitchell (IBM)
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Manojkiran Eda (IBM)
- Michal Szopiriski (Intel)
- Nicole Conser (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pilli (IBM)
- Snehaben Patel (IBM)
- Sukanya Pandey (IBM)

### Notes
#### Redfish Hard coded end points progress
- /redfish/v1/Chassis/AC_Baseboard/Power is an Intel specific endpoint, "/redfish/v1/Chassis/chassis/Power" is IBM 
  - This is why it is important not to hardcode paths
  - We should loop through `members` and look through the resources instead
- Gunnar has sent out information to the mail list to discuss support for a single rack servers
  - Determined as we are waiting for backend changes, the UI will simply use the first item in the `Chassis` collection
    - There will only be support for one chassis until there is a community need that is raised and it is supported in Redfish

#### Post Code logs review ASCII and HEX content
- Conversation taking place now in Discord related to message content (boot count, TS, post code, code in ASCII)
- Post codes can be presented in HEX or ASCII
- Backend proposal is to split the message objects to have one that has a separate message to support ASCII
  - Intel suggested that the message args that set type as `number` are part of the challenge
    - Jason will comment on the Gerrit review to discuss the possibility of moving from type `number` to `string` to allow support for HEX or ASCII and remove the need for another message
- Design needs to add a "delete all entries" button similar to the one being introduced in event logs
  - Intel is creating an environmental variable that can be used to hide the trash action on individual table rows for systems that do not support the deletion of individual log entries

#### Event logs
- Toggle in table for resolve/unresolve introduced 
  - Intel would like to for there to be a way to show/hide depending on if it is available on the backend 
- This is similar to delete log entries, which isn't always supported either
- As functionality grows, to scale, we need to be able to add allowable actions so the GUI can rely on Redfish and not individual configuration variables
  - Configuration variables should be short term solutions and we should acknowledge that when adding them, we are increasing maintenance complexity and increasing the chance of errors
  - This should probably be considered technical debt


## 04/14/21
### Agenda
- Firmware Update - AllowedActions progress
- Event Logs - Delete all entries progress
- Redfish Hard coded end points progress
- Global and OEM content progress

### Attendees
- Bruce Mitchell (IBM)
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)
- Ed Tanous
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Sandeepa Singh (IBM)
- Sui Chen
- Sukanya Pandey (IBM)

### Notes
#### Firmware Update - AllowedActions progress
- We have not made much progress on this initiative. The conversation was started in Discord and Gerrit, but there has been minimal activity.
- We should discuss again in a future work group

#### Redfish Hard coded end points progress
- Intel has a bug regarding Chassis power
  - They will start the process of using the odata to get the chassis group and make changes to the Power management page
  - IBM agreed to help by providing design feedback and guidance for supporting multiple chassis's on the Power management page
  - This page is to serve as the first page using hypermedia links
- Ed Tanous asked if we could agree to not develop any more pages using hard coded endpoints
  - This was agreed upon and we should hold each other accountable
  - Any concerns or challenges can be discussed to find a path forward in Discord
  - Some concerns brought up in the [Help Wanted story](https://github.com/openbmc/webui-vue/issues/43) revolve around the [expand and filter support](https://github.com/openbmc/webui-vue/issues/43#issuecomment-805985558)
    - Ed suggested that there is some progress that should help make the implementation of these easier.

#### Event Logs - Delete all entries progress
- Discussed the page design for Intel since they do not support deleting individual log entries
  - Ed suggested we need to get support for the Allow header so we can base the UI on allowable actions
  - It was suggested that we try to plan for future support and test for the Allow header values for a resource and if not available, fallback to using an environmental value to support the Allow header without requiring UI changes
  - Intel is going to work on this initiative on the event logs page
- IBM was interested in if other community members use the EventId property in Redfish
  - They would like to add it to the event logs table header
  - This may not be a good use for all community members. Intel does not populate the EventId and it is an optional Redfish field
  - There was a suggestion to determine if there could be a dynamic table if it was critical to avoid requiring separate community member pages
  - It was suggested that possibly it was not needed in the table header
  - There wasn't consensus on this item as we hit the 1 hour work group time box

#### Global and OEM content progress
- Did not get to talk about this item
- This is still a problem that requires a solution
 

## 03/31/21
### Agenda
- Round table discussion

### Attendees
- Jason Bills (Intel)
- Lukasz Kepinski (Intel)
- Maciej Magdziarz (Intel)
- Dixsie Wolmers (IBM)
- Nicole Conser (IBM)
- Sukanya Pandey (IBM)
- Sandeepa Singh (IBM)
- Derick Montague (IBM)


### Notes
#### Firmware Update - Intel wants to remove copy to running functionality
- Intel does not support this functionality in their Web UI
- They are looking for collaboration and support for an AllowedActions update
    - [Discord conversation](https://discord.com/channels/775381525260664832/776550056391606352/826789448368783401)
    - [Gerrit patchset](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/41022)

#### Global and OEM content
- IBM requires translation and has a specific set of content guidelines that may not meet the needs of all community members
- Our goal is to find consensus when possible, but we do not have a path forward if consensus is not found
- One page now with IBM specific content in the Factory Reset page that  has helper text that is specific to IBM user needs

#### Event Logs - Intel does not support single delete. 
- They get a 405, which is corrected based on the Redfish spec
- Delete is supported by sending a DELETE call for the specific event log entry
    - Web UI meets spec, but is not a good experience
- Discussed if there is a need for the trashcan for deleting individual entries when the user can use the checkbox select and perform that action using the action toolbar
    - Yes, keyboard users need this in order to be able to easily delete entries. The action toolbox is a great for mouse users, but not usable for keyboard users
    - No easy way to delete all log entries. Actually, it's not possible if pagination is not set to show all as the selections are removed when paging
        - Unclear if this is a component limitation or an implementation issue
- When there are a large number of error logs, the performance is too slow and is not practical for non-mouse users
- IBM will look into a design update to accommodate the deletion of all event logs
- This issue will be discussed at the next work group

#### Hard coded Redfish endpoints
- There is a bug that Ed Tanous added that needs to be addressed
- Intel may have a bug that is related and will be adding information to the story

#### Issues with page redirect not working
- Intel has been working on page redirect as part of https://github.com/openbmc/webui-vue/issues/28
- The [patchset in Gerrit](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/36469) has been ongoing and has had more than one author
- Intel will be looking deepert in the feature

#### IA update
- IBM has conducted a significant amount of user research and are in the process of a large card sort to integrate IBM functionality into the Web UI
- A [design review story](https://github.com/openbmc/webui-vue/issues/56) was opened and the findings will be shared with the community 

#### We would like to increase community engagement with the work group and the Web UI
- Discord activity has increased
- Dixsie will keep track of the discussion topics that could be discussed at future work groups
- Dixsie will create a template and post weekly to promote the work group

## 03/17/21
### Agenda
- Firmware: Switch to backup - [Gerrit review](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/41022)
- Moving TPM out of Power server operations and into Security panel
- Intel hack-a-thon announcement
- Security confirmation modal

### Attendees
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Bruce Mitchell (IBM)
- Dixsie Wolmers (IBM)
- Nicole Conser (IBM)
- Sandeepa Singh (IBM)
- Derick Montague (IBM)

### Notes
#### Firmware: Switch to backup
- Everyone agreed that the path forward is to use Redfish Allowable Actions
- Maciej will lead this dicussion in Discord with the community
- Jason will do the work in BMCWeb
- One concerns surfaced:
    - Where will be have a list of all the actions that are supported
    - Will this be in the schema?
- Discussed that not all companies will limit file types allowed for upload to .tar files
    - Determination was to remove the .tar setting in the upload component and remove the helper text
    - This was only helpful for the UI indicating the files that matched that type
    - Help wanted story: https://github.com/openbmc/webui-vue/issues/55

#### Moving TPM
- IBM has suggested moving the Host TPM setting out of the Power server operations page and to the Security panel
- All agreed this was acceptable with the following requirement:
    - Label the TPM as `Host TPM` in order to make it clear to the user that are disabling the Host, not the BMC TPM

#### Intel Hack-a-thon
- Date: 4/19/21 - 4/23/21
- James (Intel) will also be discussing in the Security Work Group today
- Some will be security focused and Intel teams will be targeting the GUI
- Intel volunteered to fix some of the issues, but any issues requiring community triage still need a place to live
    - Hope that James (Intel) and Joseph (IBM) will have a suggestion for managing any vulnerabilities surfaced by the event

#### Security confirmation modal
- Intel discussed an idea about a popup notification, possibly at login, indicating to a user that the server settings have left the system in a debug or vulnerable state
- Bruce suggested this could surface the opportunity and possibly make the state known to bad actors
- The current solution is to use the Event log service to surface these concerns
- Discussed possibly making a list of states and potentially having them surfaced on the overview page or in the header to show important states to users.


## 03/03/21
### Agenda
- Discuss [PostCode support](https://github.com/openbmc/webui-vue/issues/51)
- Review Factory reset

### Attendees
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Sui Chen
- Bruce Mitchell (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Sandeepa Singh (IBM)
- Derick Montague (IBM)

### Notes
#### PostCode support
- IBM will be designing a PostCodes page and will share with the community
- This will be a community facing page
- Intel has questions about the design as theirs supports multiple boots and is interested in reviewing the design
- Discussion about PostCodes is happening in the [General Discord channel](https://discord.gg/JBwRBGmB) currently

#### Review of Factory Reset
- Using the following Redfish API end points:
    - /redfish/v1/Systems/system/Bios/Actions/Bios.ResetBios
    - /redfish/v1/Managers/bmc/Actions/Manager.ResetToDefaults
- Some helper text is IBM-centric and does not reflect other community member implementations
- Intel has a BMC only and a Host (BIOS) only reset
- IBM has a BMC and Host or a Host (BIOS) only reset
- May need to work on determining what options are avaialable based on Redfish to determine GUI interface
- **Still not clear how we are going to support different content design needs**, i.e. copy or verbiage that is org specific

#### D-Bus profiler
- Sui stated that work is still moving forward
- Some have used the tool to uncover issues

### 

## 02/17/21
### Cancelled due to winter storm

## 02/03/21
### Agenda
- Review WIP
- Review `Help Wanted` project stories
- Review `Design Review` project stories

### Attendees
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Michal Szopinski (Intel)
- Sui Chen
- Ed Tanous
- Yoshie Muranaka (IBM)
- Bruce Mitchell (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Derick Montague (IBM)

### Notes
#### Gerrit reviews
- Agreed that org specfic pages do not require other community members added to the review
- Anyone interested in repo activity can have Gerrit send email notifications to stay informed

#### Strategy for shared components
Part of the Gerrit review conversation led to the topic of shared pages that possibly have features or functions included that are organiztion specific. The solutions discussed were:

- Use Redfish `AllowedValues` to determine what content should be displayed on the page
- Some work would be required in D-Bus
    - Derick and Gunnar will meet to discuss some of these needs

#### D-Bus Profiler
Sui will be updating some of the code and  pushing to Gerrit for community review
- This is a development only feature that seems well received from various community members

## 01/20/21
### Agenda
- Review help wanted stories

### Attendees
- Jason Bills (Intel)
- Maciej Magdziarz (Intel)
- Michal Szopinski (Intel)
- Sui Chen
- Bruce Mitchell (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Yoshie Muranaka (IBM)

### Notes
- Short meeting due to minimal agenda items
- Briefly discussed what Intel and IBM are currently working on
    - Intel working downstream behind environmental flags
    - IBM working upstream behind environmental flags
- Intel will have time to contribute more code to community in future
- Reviewed stories in help wanted project
- Sui working on DBUS profiler and has some questions about performance that he is posting in Discord

## 01/06/21
### Agenda
- Review dumps layout and copy
- Discuss strategy for handling functionality and/or content (copy, terminology) that does not share community consensus or need

### Attendees
- Jason Bills (Intel)
- Clive Souter
- Javaneh
- Bruce Mitchell (IBM)
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Parishrut Pillai (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Derick Montague (IBM)

### Notes
#### Dumps review
- IBM has implemented a Dumps page behind their environment flag
- The dumps table is reusable as it is just displaying the results of the log server
- Initiating dumps is done using Redfish, but dump types that can be initiated are static
- Intel has different set of dumps and may include a page like this in the future and would add it behind the Intel environmental variable most likely
- Layout and design aesthetic were complimented and agreed on

#### Impementation strategy for functionality, content, or terminology
- Discussed how we could handle content and the locales files.
    - Not sure how we can support the entire communit with one file
    - Concerns about what is being translated when and by who
    - Typically each translation will be slightly different
    - Will be timing issues based on releases
    - **Currently going to try and use one file and try to resolve issues as they arise**
    - **May be necessary to update content downstream and allow each org to determine when/if/what needs to be translated**
- Discussed how issues with pages that are behind an environmental flag, but share functionality
    - Goal was to minimize the burden of merge conflicts downstream and maximize the transparency by developing upstream
    - Could lead to maintenance issues and potential bugs maintaining multiple files with the same functionality
    - **No clear solution.  A future conversation will be required when/if we experience this issue**
    - **Group members will share out proprietary pages as they are being designed and/or implemented in order to maintain transparency and maximize open source value**
- Discussed custom navigation and routing and need to replicate default routing and navigation for each org that implements a custom solution behind their environmental variable (flag)


## 12/23/20
Cancelled - **Happy Holidays and Happy New Year**

## 12/09/20
### Agenda
- Will anyone be available for the 12/20 meeting?
- Discuss potential Information Architecture changes to accommodate more GUI features
- Review [Client Sessions design](https://ibm.invisionapp.com/share/TBO0R65JC5D#/screens)
- FW Update
    - Is it possible to have a backend notification of the requirement to shut down host>
    - IBM will be using eMMC flash and which will require both the host and BMC FW images to be uploaded. Expectation is that backend in place for other organizations
- DBus Virtualizer demo

### Attendees
- Jason Bills (Intel)
- Lukasz Kepinski (Intel)
- Maciej Magdziarz (Intel)
- Michal Szopinski (Intel)
- Sui Chen
- Pasha
- Bruce Mitchell (IBM)
- Rahul Maheshwari (IBM)
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Parishrut Pillai (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
### Information Architecture
- Nicole Conser showed functionality that IBM needs to integrate into the OpenBMC GUI
- Will be sharing out more as any changes become clear to find consensus with community
- Experimenting with new top level navigation grouping

### Client Sessions - https://github.com/openbmc/webui-vue/issues/46
- Discussed the text contained on the page and how it impacts other organizations
- The term `Management Console` is not shared. Intel used `Rack Manager`
- Feature is needed by other organizations like Intel
- IBM will remove or find better terminology for the page

### Firmware Update - https://github.com/openbmc/webui-vue/issues/44
- Verified that the only difference between single file and two file upload is the display of the different FW images (Host and BMC)
    - Upload component is not image type specific
- Backend to handle the actual updates are handled downstream by all orgs, so IBM's requirement for both host and BMC images to be part of the file upload doe snot impact other organizations
    - Not clear where there is commonality between organizations
- Not all organizations allow for the host to be updated by the BMC GUI
- IBM will only support `ApplyImmediate` which is part of the FW single-file view that is currently only used by IBM. It is upstream and referenced in IBMs .env file
    - IBM requires a server shutdown in order to apply the update, which is also part of the single-file upload view used by IBM
    - Common page, which is the two-file upload page will have both Redfish options avaialble
    - Changes needed by other orgs can be made downstream or new views can be created and referenced in an org specific .env file

## 11/25/20
Cancelled

## 11/11/20
### Agenda
- [Help Wanted stories](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)

### Attendees
- Jason Bills (Intel)
- Ed Tanous
- Bruce Mitchell (IBM)
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
#### webui-vue hardcodes redfish addresses
- Discussed the value this provides
    - Would not have to work with BMCWeb
- Ed noted we are not following the Redfish spec
- Requires a significant amount of rework and changes to the store
- There are some changes needed to BMCWeb in order to fully accommodate this functionality
- Need to create a plan for updating it in phases
- Chasis could be first since it's not part of BMCWeb

#### Firmware Design updates
- Intel has contractors willing to help with any FW work
- Discussion about Redfish v1 and if there will be a v2
- Discussion about GRPC conversatoins with DMTF community
- Parishrut will be posting initial FW designs for community feedback

## 10/28/20
### Agenda
- [Mutual TLS](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/36918)
- Do we need to version the GUI?
- [Help Wanted stories](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)
- Concerns with different FW Update requirements
- Review DBus Profiler Prototype

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Ed Tanous
- Sui Chen
- Pasha
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Parishrut Pillai (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
#### Mutual TLS
- Determined not to revert untested code merged to support mTLS
- Jason B will reach out to Intel team that is using the webui-vue GUI and ask them to test if it is still needed

---

#### Do we need to version the GUI?
- Group sees some value
- Prefer that the releases be aligned with BMC Web
    - Currently at v2.8.0
- Derick not sure that starting GUI at v2.8.0 makes sense, but onboard if there is value to the community
- Primary benefit being able to easily see what has been changed between releases.

---

#### Help Wanted
- Discussed https://github.com/openbmc/webui-vue/issues/43 and the value of the story
    - Story was moved to the `To Do` column
    - IBM will look into this, but also happy to accept any and all help from the community

---

#### Design Review
- Brief overview of the designs in progress

---

#### Concerns with different FW Update requirements
- Intel is interested in using the single file upload pattern
    - Intel currently does not have the same use case as IBM. The host does not need to be powered down in order to upload a new FW image
- Intel does not support TFTP FW uploads
- Bruce M. asked brought up use case about a single file upload that was BMC Only and did that require a host to be powered off in order to apply the update
 
##### Actions
- Research Redfish spec and the `allowed` property to see how to dynamically render GUI elements
- Send email to community email list to start discussion about single file update with BMC only update use case

---

#### DBus Performance Profiler
- Pasha demo'd a browser based prototype of the profiling tool
- Asked if anyone had concerns with using a visualization library
    - Concerns about size if being bundled with production code
    - Suggestions were to make back-end changes needed and run client-side code locally to avoide bundle size increases
    - Planning to use tree-shaking and hoping to keep size increase to minimum
    - Sui suggested writing visualization code from scratch
        - Ed T worried about performance if the capture size were large
- Further discussion about using Redfish
    - Ed T offered guidance if needed
    - Gunnar M and Jason B discussed how to use the trigger that is part of the Refish Log services

##### Outcome
- Tool will be helpful to many community members
- Group prefers avoiding having to maintain that code and finding a way to move forward with a supported third-party library

## 10/16/20
### Agenda
- Using Travis CI to build docs to GitHub pages
- CSP update
- BMC Web Login page
- [DBus Performance Profiling](https://github.com/openbmc/webui-vue/issues/41)
- [Help Wanted stories](https://github.com/openbmc/webui-vue/projects/2)

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Sui Chen
- Pasha
- Anginieszka Orlowska
- Lukasz Kepinski
- Maciej
- Michal Szopiriski
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Parishrut Pillai (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
#### Open BMC Learning Series
- Dixsie presented on [getting started with webui-vue](https://github.com/openbmc/openbmc/wiki/Presentations)
#### Build and publish documentation to GitHub pages
##### Discussion Topics
- Discussed using Travis CI
    - Travis CI requires account sign up
- Jason Bills suggested using GitHub CI and events
##### Outcome
- Research and try and use GitHub CI

#### Content Security Policy (CSP) update
- Vue build using Vue CLI uses runtime-only for production which is CSP compliant 
- Possible that the issue is in Bootstrap or Bootstrap-vue
- Still a WIP

#### BMC Web Login status
- webui-vue will use the flags suggested in the [Move login state machine to BMC web](https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/35457)
- Upstream build will remain as it is without a separate login bundle for now
    - Will look into the possibility of consolidation in the future
    - Do not want to lose the ability to theme and translate the page using the vue-i18n plugin
    - The security implications of this decision will be discussed in a future [OpenBMC Security Workgroup meeting](https://github.com/openbmc/openbmc/wiki/Security-working-group)


#### DBus Performance Profiling
A development tool created by Sui Chen and Pasha that uses a DBus PCAP file to help troubleshoot performance issues. Sui built a prototype using Electron. It is modeled after Chrome Performance profiling developer tools. The use case is that it would be used by BMC developers during the development process
#### Discussion points
- Can the profiler be included for local development only since it would not be needed in production?
    - Need to create this as a Single File Component (SFC) and find a way to include if for the development build only
- Are there any security issues?
    - No, the process will end up using Redfish
- Can this be done without having to alter the Redfish spec to save development effort?
    - Yes, Jason Bills suggested using the PCAP file with the Redfish log service
    - Gunnar posted the API info
    `https://redfish.dmtf.org/schemas/v1/LogService.v1_2_0.json`
    ```
        "#LogService.CollectDiagnosticData": {
            "$ref": "#/definitions/CollectDiagnosticData"
         },
    ```

- Are any visualization libraries needed?
    - Currently none are being use
    - If should not matter if any are used since it will not be deployed as part of production and should not impact our bundle size
- Can IBM Design team help in any way with the efforts?
    - Yes, IBM will provide guidance through Gerrit reviews
#### Outcome
- Pasha and Sui will reach out to the community using the email group
- Pasha and Sui will be the primary developers
- IBM Design team will provide feedback, but does not have the bandwidth to own design for this tool

#### Help Wanted stories
- Maciej working on [next URL forward](https://github.com/openbmc/webui-vue/issues/28) and [DHCP Network Settings](https://github.com/openbmc/webui-vue/issues/36)
- Yoshie working on [Mutual TLS](https://github.com/openbmc/webui-vue/issues/300)(under review) and [Firmware two file upload](https://github.com/openbmc/webui-vue/issues/9)(under review)
- Derick working on [Content Security Policy errors](https://github.com/openbmc/webui-vue/issues/32)
- [CSRF Allow List](https://github.com/openbmc/webui-vue/issues/29) is the last remaining phosphor-webui story currently identified
## 9/29/20
Cancelled

## 9/16/20
### Agenda
- KVM and SOL layout consistency review
- Discuss parity with and the deprecation of phosphor-webui
- Help wanted items
- Design Review items

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Andrey Kartashev
- Yoshie Muranaka (IBM)
- Priyanka Bhatia (IBM)
- Parishrut Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
TBD

## 9/2/20
### Agenda
- Support for deprecating AngularJS
- Moving login page to BMC Web

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Andrey Kartashev
- Yoshie Muranaka (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Gunnar Mills (IBM)
- Derick Montague (IBM)

### Notes
#### Support for deprecating AngularJS
- Intel and Phoenix planning to use webui-vue and will show public support for deprecating AngularJS
- Need to create deprecation timeline with all needed work to meet parity with AngularJS GUI

#### Moving login to BMC Web
- Security is important
- How can we support theming, language translation, and security
- Intel and Phoenix will discuss their needs and opinions in the [Gerrit review](https://gerrit.openbmc-project.xyz/c/openbmc/bmcweb/+/35457)
## 8/19/20
### Agenda
- Changes to BMC Web Login and continued work on phosphor-webui
- ~~Use utility classes~~
- ~~Discuss Server LED layout - https://github.com/openbmc/webui-vue/issues/18~~
- ~~Discuss button styles on Local user management page -https://github.com/openbmc/webui-vue/issues/12~~
- ~~Help wanted items~~
- ~~Design Review items~~
- ~~Demo of working Web UI progress~~

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Kiran Kumar
- Yoshie Muranaka (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Rahul Maheshwari (IBM)
- Gunnar Mills (IBM)
- Derick Montague (IBM)

### Notes
_Addressing concerns brought up by Ed Tanous in regards to new webui-vue repo:_
- Work in progress to move away from lazy loading routes, we can bundle js into fewer, larger chunks. This also saves us ~180kb
- Intel's plan is to move to Vue–assumed phosphor-webui would be deprecated after Vue reached feature parity
- Gunnar will scan through phosphor-webui commits and make a list of deficiencies (especially those related to security)
- All agreed that a consolidated effort (total rewrite) was the better option over a piecemeal approach that would have also caused a larger footprint
- Gunnar will send out a community email to see if anyone has issues with deprecating phosphor-webui

## 08/05/20
### Agenda
- Bringing "System Name" back to the GUI header - System name vs Host name
- Revisit process for sharing progress on GUI designs with community members
- ~~Discuss Server LED layout - https://github.com/openbmc/webui-vue/issues/18~~
- ~~Discuss button styles on Local user management page -https://github.com/openbmc/webui-vue/issues/12~~
- ~~[Help wanted items](https://github.com/openbmc/webui-vue/projects/2)~~
- ~~[Design Review items](https://github.com/openbmc/webui-vue/projects/1)~~
- ~~Demo of working Web UI progress~~

### Attendees
- Jason Bills (Intel)
- Lukasz Kepinski (Intel)
- Mateusz Gapski (Intel)
- Bruce Mitchell (Phoenix)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Rahul Maheshwari (IBM)
- Derick Montague (IBM)

### Notes
#### System Name in Header
##### Resolution
Add the user controlled system name to the page header and page title

##### Discussion
- This is a user created name for the system and is different from interface host name
- Lukeasz felt it was reasonable to add it to the header and suggested having it appear in the tab (Add to page title)
- Discussed if it needed to be added to the login page
    - Unclear that value that adds
- Current GUI (AngularJS has an IP Address
    - Bruce requested no IP address as it becomes confusing for users when we have multiple interfaces and multiple IP addresses per interface

##### Action Items
1. IBM to design and review with users and reshare with the community in a future workgroup

#### Process for sharing designs with the community
##### Resolution
1. Send email to community on kickoff
1. Share either PDF or screenshots for major iterations in Github with link to InVision
1. Send email to community on final design

#### Discussion
- Sent email to community, did anyone notice it
    - Bruce: Yes, but not my focus
- Reasons GitHub is the best solution
    - Can subscribe to GitHub issues which is hard to follow with Invision comments (Yoshie)
    - History remains in GitHub for anyone to look back to understand the design decisions
    - Invision link may not persist which is why we are sharing changes in GitHub
    - Some companies may not use Invision and would like to keep the same process for all design contributions
- Although the commenting works great for designers, it is not the best experience for the community. IBM will continue to use Invision commenting for internal feedback on the mockups, which will be captured in design changes that will be added to the GitHub story.

##### Action Items
1. Document the process in the contributing section of the repo (IBM)

## 07/22/20
### Agenda
- [Review KVM and SOL pages](https://github.com/openbmc/webui-vue/issues/6#issuecomment-662129447)
- Progress custom theming upstream
- [Review new issues with questions](https://github.com/openbmc/webui-vue/issues?q=is%3Aissue+is%3Aopen+label%3Aquestion+)
- [Progress on adding logos upstream](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/34094)
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)
- Demo of working Web UI progress and WIP

### Attendees
- Jason Bills (Intel)
- Lukasz Kepinski (Intel)
- Angieskza Orlowska (Intel)
- Mateusz Gapski (Intel)
- Bruce Mitchell (Phoenix)
- Yoshie Muranaka (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Derick Montague (IBM)

### Notes
#### Review KVM and SOL pages
- Spent most of meeting discussing consistency within the UI
- Determined navigation naming convention for consoles
- Determined layout expectations that provide the best user experience and consistency
- Two stories were created based on the group's consensus
    - KVM: https://github.com/openbmc/webui-vue/issues/24
    - SOL: https://github.com/openbmc/webui-vue/issues/25



## 07/08/20
### Agenda
- How to create upstream theming options
- Determine where image files such as logos should be stored, e.g. repo upstream, repo downstream, meta data layer
- ~~Demo of working Web UI progress and WIP~~
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
    - Virtual Media is In Progress: https://github.com/openbmc/webui-vue/issues/7
- ~~[Design Review items](https://github.com/openbmc/webui-vue/projects/1)~~

### Attendees
- Jason Bills (Intel)
- Lukasz Kepinski (Intel)
- Angieskza Orlowska (Intel)
- Mateusz Gapski (Intel)
- Bruce Mitchell (Phoenix)
- Yoshie Muranaka (IBM)
- Gunnar Mills (IBM)
- Dixsie Wolmers (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Ben Bacon (IBM)
- Derick Montague (IBM)

### Notes
#### How to support logos upstream
- Mateusz has started the process upstream in this [Gerrit review](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/34094)
- Decisions on upstream support documented in the [Gerrit review](https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/34094) and below:
    - There will be two logos. One for login and one for the header
    - A common naming convention is used that will be determined in the Gerrit review.
    - Logos will be added to the organization's Meta Data layer
    - A company name variable will be added to the .env file and used as the alt attribute value on the log img elements

#### How to support theme customization upstream
- Yoshie is working on a theming proposal in a future Gerrit commit
- The theme will be determined by passing witch .env file to use in the organization's Meta Data layer

#### Virtual Media and KVM over IP GUI work
- Intel is starting work on these features upstream in the webui-vue repository

## 06/24/20
### Agenda
- Demo of working Web UI progress and WIP
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Jacob Yundt (Digital Ocean)
- Jeremy Griffith (Digital Ocean)
- Matt Glatt (Digital Ocean)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
- 3 first time attendees from Digital Ocean
- Demo of the UI
- Demo of documentation
- Intel contributions to Vue Web UI
    - New team member contributing to the GUI with code review in progress
    - Discussed Intel working on KVM IP and the process

## 06/24/20
### Agenda
- Demo of working Web UI progress and WIP
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)

## 06/10/20
### Agenda
- Demo of working Web UI progress and WIP
    - Review GUI Automation Test Hooks
    - Review Contributions documentation progress
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)

## Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Edgar Chacon (External)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Rahul Maheshwari (IBM)
- Yoshie Muranaka (IBM)
- Ben Bacon (IBM)
- Derick Montague (IBM)

### Notes
#### Vue Rewrite Progress
- Gerrit reviews in progress
    - Pulled down stories and demoed local build
        - Profile page
        - Hardware Inventory
        - Network Settings
        - Responsive site header and how responsive design provides an accessible interface when browser zoom feature is used
#### Discussed need for IP Address and Hostname in header or navigation
- AngularJS application has host name and IP in header which is problematic since there could be multiple depending on the possibility of multiple interfaces
- Discussed what value having this information globally provides to the user
- Agreement in group that having this info on the overview page and the network settings page is meets the users needs
#### Discussed AngularJS timestamp associated with refresh button in header
- Agreement that the date does not provide enough value to the user to change the current design to find a way to include it
- Refresh action is fast and group agreed that the date and time stamp is not a critical piece of information
#### Help Wanted and Design Review projects
- Discussed that there will be possible changes coming to improve consistency and experience for form layout and interaction patterns
- No new stories in either section


## 05/27/20
### Agenda
- Demo of working Web UI progress
- [Help wanted items](https://github.com/openbmc/webui-vue/projects/2)
- [Design Review items](https://github.com/openbmc/webui-vue/projects/1)

## Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Edgar Chacon (External)
- Nicole Conser (IBM)
- Rahul Maheshwari (IBM)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)
- Ben Bacon (IBM)
- Derick Montague (IBM)

## Notes
### Vue Progress Demo
- Reviewed the theme documentation and how to customize (Brief overview of the section in docs)
- Reviewed features currently in Gerrit waiting on review
- Discussed adding CI for code formatting (merged to master on 6/1/20)
- Reviewed the contributor.md file that contains the information on how to contact IBM to be part of user research sessions

### Discussion for the Contribution guidelines from the BMC Docs repo and each of the two UI repos, phospohor-webui (AngularJS) and webui-vue.
- Need to add documentation the openbmc/docs repo that separates the two and links to content that is repo specific rather than documenting in the openbmc/docs repo - https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md#javascript
- In the development section of openbmc/docs, we agreed that we need links to each of the UI repos that define the guidelines for development (https://github.com/openbmc/docs/blob/master/development/web-ui.md)

### Help Wanted
- Reviewed the stories in the [Help Wanted project](https://github.com/openbmc/webui-vue/projects/2)

### Design Review
- Reviewed the stories in the [Design Review project](https://github.com/openbmc/webui-vue/projects/1)


## 05/13/20
### Agenda
- Demo of working Web UI progress
- IBM FPA Overview
- Event Logs design review

### Attendees
- Jason Bills (Intel)
- Forrest Clark (Phoenix)
- Edgar Chacon (External)
- Nicole Conser (IBM)
- Ryan Arnell (IBM)
- Rahul Maheshwari (IBM)
- Joseph Reynolds (IBM)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)
- Ben Bacon (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Derick Montague (IBM)

### Notes
#### Vue Web UI Progress
- Overview of work completed in last sprint
- Overview of work in review
- Demo of UI loading progress indicator
    - Intel found it to be intuitive and in support

#### IBM FPA Share
- Nicole shared the FPA and asked for emails from anyone that wants to review the FPA
- Reviewed the two How to Contribute files, OpenBMC Docs and WebUI Vue
    - Will share email address to reach out to IBM team for anyone that wants to participate in the OpenBMC Design research
    - The information will be added to the webui-vue contrib file
    - Will add information in the OpenBMC Docs contrib file that links webui-vue repo

#### Event logs design review
- Ryan shared the current progress of event logs to better understand the needs of the community
- Intel will not have any values for the Reference column
- IBM trying to understand if logs could all live together
    - Intel suggested they are proposing a PostCode logging service spec to include BIOS messages  
    - Some logs are not event logs and would need to be separated
- Audit logs and Security Audit logs were discussed between IBM and Intel
    - Both agree these should be two different log services in Redfish
    - IBM following up with the community and in Security workshop (Joseph Reynolds)

#### Target delivery goal of Vue rewrite
- Intel asked if the date, June 2020, listed in the Vue repo is still accurate
    - There could be some slippage, but it will be close with the exception of IP KVM and Virtual media which are scheduled for July
    - Since the goal is to use only the Redfish API, there may be delay based on outstanding Redfish spec proposals and implementation
- Intel is adding developers that could possibly contribute to the GUI in the future

## 04/29/20
### Agenda
- Demo of working Web UI progress
- Discuss how to conduct Web UI research with non-IBM systems users
- Event Logs 

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Forrest Clark (Phoenix)
- Edgar Chacon (External)
- Phillip Poten (External)
- Nicole Conser (IBM)
- Ryan Arnell (IBM)
- Rahul Maheshwari (IBM)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
#### Demo Web UI Progress 
- Demo of completed UI pages merged to master
- Reviewed Gerrit WIP list

#### How to conduct research with non-IBM users
- Determining the importance of user anonymity
    - IBM requires user to complete form that protects the user and IBM proprietary work.
    - Users are protected under GDPR from sharing any information outside of the design team
- Determined that users should advocate to be included rather than being recruited
    - Concerns around announcements of non-public engagements
    - Could provide form that allow users to sign up
    - Should add contribution info to the contribute.md file in openbmc/webui-vue repository
- Anyone can leave comments on Github or Invision prototypes linked from Github issues
    - Github has issue templates for logging bugs, feature enhancements, and design reviews
- Need to protect customer info to avoid any customer poaching
    - Github might not be the best place for customers to provide UI feedback

#### Event Logs review
- Ryan showed the design for Event Logs using Redfish
- Discussed need to design and code for potential data not being sent with the API response based on permission level of the signed in user
    - Intel only using `Event` log type and not showing any granular data


## 04/15/20
### Agenda
- Feature toggle
- Unit testing
- ~~Hardware Inventory~~
- Security Panel (enabling/disabling BMC protocols)

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Forrest Clark (Phoenix)
- Edgar Chacon (External)
- Jason Tran (External)
- Joseph Reynolds (IBM)
- Yoshie Muranaka (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Sushil Singh (IBM)
- Derick Montague (IBM)

### Notes
#### Feature Toggle
- Demo and overview of toggling features that are only needed for specific organizations
- Workgroup members all liked the direction 
    - Gerrit review: https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/29079
- Q & A

    ##### How to use this feature with Yocto?
    Not fully clear, but seems there are opportunities that can be researched and discussed further at a later date

    ##### Should the UI pages and .env files live upstream
    If they do, it will help clarify different needs and create transparency needed to collaborate more efficiently. 
- Goal
    - Moving towards Redfish and minimizing the need for too many differences in order to benefit all BMC users regardless of Platform

### Unit Testing
- Quick overview of Unit Testing in application navigation and application header components
- Testing documentation being written to clarify unit testing best practices

#### Reviewed the Design Research Project
- https://github.com/openbmc/webui-vue/projects/1
- Discussed the need to find a way for non-IBM users to be able to participate in the research
- Briefly discussed Hardware inventory redesign using Redfish
- Briefly reviewed Security settings design progress

### Questions about skillsets needed to contribute to the Web UI rewrite
- HTML, SCSS/CSS, JavaScript, Vue
- Anyone that wants to contribute is invited to look at the [Help Wanted project](https://github.com/openbmc/webui-vue/projects/2)


## 04/01/20
### Agenda
- Vue rewrite progress
- Design Reviews
- Help Wanted stories in webui-vue repo

### Attendees
- Jason Bills (Intel)
- Robert (External)
- Bruce Mitchell (Phoenix)
- Forrest Clark (Phoenix)
- Ryan Arnell (IBM)
- Yoshie Muranaka (IBM)
- Parishrut Bhatia (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Gunnar Mills (IBM)
- Sushil Singh (IBM)
- Derick Montague (IBM)

### Notes
#### Help Wanted stories
There is a [project for Help Wanted stories](https://github.com/openbmc/webui-vue/projects/2)
- IP KVM
- Virtual Media

#### Design Reviews
There is a [project for design review stories](https://github.com/openbmc/webui-vue/projects/1)
- Date and Time Settings
- Hardware Status
- Security Settings

#### Vue Development Progress
**Completed**
- Reboot BMC
- Server Power Operations
- Sensors
- Local User management (Manual unlock feature)

**WIP**
- Certificate Management
- Manage Power Cap
- Server LED
- Feature toggle


## 03/18/20
### Agenda
- Discuss Vue rewrite progress
- Inspect and adapt design review process in Github
- Hardware status and sensors discussion
- Documentation progress

### Attendees
- Jason Bills (Intel)
- Bruce Mitchell (Phoenix)
- Forrest Clark (Phoenix)
- Ryan Arnell (IBM)
- Yoshie Muranaka (IBM)
- Priyanka Pillai (IBM)
- Nicole Conser (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)

### Notes
#### Discuss Vue rewrite progress
In Progress
- Responsive header - Design
- Research on consistent save patterns on forms - Design
- Sensors - Development
- Hardware Inventory - Design
- Network settings - Development

Complete
- Reboot BMC
- Power Server Operations
- Showing language in dropdown in native language

#### Inspect and adapt design review process in Github
- Date and time review in openbmc/webui-vue repo
- Using Github Projects to track Design changes for the community to review
- Will be adding a Project for `Help Needed` and adding stories that need work

#### Hardware status and sensors discussion
- Ryan Arnell looking for Use Case examples and discussing sensors and their relation to HW Inventory (FRUs)
- Phoenix
    - Connecting sensors to FRU is extremely helpful
    - Would be interested in live status for making adjustments. Would be valuable for prepping systems to be delivered to the data center
- Intel
    - Redfish provides us APIs for inventory with sensor status. Displaying them would be useful for troubleshooting.
    - Redfish has Health Roll Up where item has a status. Yoshie (IBM) noticed some inconsistencies that she was trying to work through 
- Can view Intel's Redfish implementations in their [phoshphor-webui public repo](https://github.com/Intel-BMC/phosphor-webui)

#### Documentation progress
- Alerts, Buttons, Toasts and Components overview done and in code review
- Theme customization is WIP and getting close to completion
- Intel and Phoenix were agreed it looked good and will be helpful

#### Miscellaneous
- Intel has new UI team member in Bangalore focused on phosphor-webui bugs
- IBM needs help with KVM and SoL work that has been set to a lower priority for June release
- IBM will not be able to do the work for setting RTC in the Date and Time settings. Design supports downstream changes, but they are currently focused on Manual and NTP.

### Action Items
- IBM to add more design stories to webui-vue for community feedback
    - Responsive header
    - Consistent save patterns
    - Event logs redesign

## 03/04/20
### Agenda
- Discuss roadmap progress
- Review Color palette
- Review Date and Time
- Review Local User management
- Reference Id table column name in Event Logs

### Attendees
- Jason Bills (Intel)
- Gunnar Mills (IBM)
- Bruce Mitchell (Phoenix)
- Rahul Maheshwari (IBM)
- Sushil Singh (IBM)
- Ryan Arnell (IBM)
- Yoshie Muranaka (IBM)
- Parishrut Bhatia (IBM)
- Priyanka Pillai (IBM)
- Derick Montague (IBM)

### Notes
#### Road Map
- Reviewed IBM's WIP ZenHub board for their current sprint
  - Translation progress
  - Feature toggle to provide support for more upstream development to support different systems
  - Date and Time research and design
  - Local user management implementation progress
  - Reboot BMC implementation
  - Power server operations is WIP
  - Overview page using Redfish API to display data

#### Design story progress and feedback tracking
- Determined that we will continue the pattern for tracking design reviews in a Github story in the `webui-vue` branch
  - Github story will contain link to Invision prototype
  - Comments are best captured in Github, but can be created in Invision as well. Designer will add comments to Github story as needed
  - Design evolution and final design should be screen captured and added to the Github story where it can be preserved
  - IBM design team will begin this process which will be evaluated for improvements in future workgroup meetings 

#### Color Palette
- IBM has proposed a refined color palette based on the Bootstrap frameworks Theming guidelines (https://gerrit.openbmc-project.xyz/c/openbmc/webui-vue/+/29965)
- Reviewed the colors and an overview of how they can be easily updated downstream for branding purposes
- Slightly more extensive color palette to improve the theming of components
- Full documentation is partially completed explaining customization and the theming process
- Workgroup was happy with the proposal

#### Event Logs and the Reference Code column
IBM needs a table column that contains a code the users and customer support can use to troubleshoot issues. The column name was previously based on an IBM proprietary naming. Through user testing the IBM OpenBMC design squad has updated the column title to `Reference Id`.

- Will not be needed for Intel systems currently
- Intel systems need ID (currently can be toggled off in Intel GUI), status, and description
- Intel does not use the `Systems Log` page that is upstream.
- Phoenix expressed the need for a solution for improving the experience on small screens and make it easier to view the most important information. All workgroup members agreed this was description.
- New Event Log design with filter menu had not been seen by the current Workgroup members. IBM will create a Github story and send more requests for feedback to the community.
- Phoenix suggested not needed a redundant column displayed in the table during filtering, e.g. hide severity column if filter is based on a severity value
  - Determined this may be a future enhancement following priority work in process
- Need to write the GUI to have a dynamic event log table that only displays a column if present in the JSON response
  - Another option might be some type of page flag that can be set either globally or in a single file component

#### Language Translation
- Intel and Phoenix noted that languages should be displayed in the native language, e.g. Spanish should be Español
- IBM asked for for feedback on or a use case for the user being able to change the language after login since currently the user makes their language preference on the login screen.
  - Pros for and against. IBM will conduct more research to determine if there is a need and the best pattern for enabling if needed.

#### Date and Time Design
- Phoenix discussed a "sync to ntp" use case there during setup the system is connected to the internet in order for the admin to connect to an NTP server to set the Host RTC and then disconnect from the internet
  - Intel noted that they ask admins to update the time in the BIOS to set the Host RTC.
  - Possible future enhancement
- Design for Date and Time will allow flexibility for different functionality, e.g IBM systems allow for NTP or manual time entry, while Intel systems offer NTP or RTC only.
  - Need a toggle or flag to allow for both options to live upstream.

#### Action Items
- Start adding design review stories to Github
  - Update event logs prototype and send to community
  - Date and Time
  - Color palette with alert and toast components
- Update language menu options to display in native language

## 02/19/20
### Agenda
- Small screen navigation demo
- Documentation progress and opportunities for reviews
- Date and Time Settings review
- Q & A

### Attendees
- Jason Bills (Intel)
- Edgar (Phoenix)
- Jason Trans (?)
- Derick Montague (IBM)
- Ryan Arnell (IBM)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)

### Notes
#### Small screen navigation demo
- Intel happy with direction of the navigation
- Questions about keyboard users and conversation in Gerrit review
  - Keyboard users can escape tabbing into empty navigation using the skip link button
  - This is a shortcoming of the application trying to support accessibility and usability with the hamburger menu that is not nested within the nav element that contains the list of links.
  - Screen reader access is supported by the navigation pattern since it is only hidden visually

#### Documentation Demo
- Good progress made and will be helpful to the community

#### Date and Time Review
- Intel systems do not offer manual, they only offer NTP or RTC
- Does IBM have a strong use case for manual or can they use RTC as well?
- If supporting both manual and RTC, need a way to offer either manual or RTC based on configuration to minimize maintenance. We don't want to support multiple pages if it is not necessary.

#### Translation
- Discussed the translation process and if there were any concerns with the direction

#### Q & A
- IBM asked if there were any developers that previously contributed to the WebUI that would be interested in contributing to the Vue efforts.

#### Action items
- Determine date and time use cases and update design accordingly
- Add items that community can work on in webui-vue repo

## 02/05/20
### Agenda
- Discuss webui-vue roadmap/progress
- Discuss recipe for the new Vue application
- Discuss logo dimension guidelines (if ready)
- Discuss updated layout mockups

### Attendees
- Derick Montague (IBM)
- Gunnar Mills (IBM)
- Bruce Mitchell (Phoenix)
- Rahul Maheshwari (IBM)
- Ryan Arnell (IBM)
- Yoshie Muranaka (IBM)
- Dixsie Wolmers (IBM)
- Jason Bills (Intel)
- Jonathon/Timothy

### Notes
#### Layout
- Menu will be updated and put in alphabetical order versus by usage priority
- Kathy (Intel) had implemented graphics/graphs on the overview page that is available to share
  - IBM: has not seen the proposed graphs before
  - Intel: demo'd graph designs
- IBM: will be working on mobile/ small screen layout design
- Quicklinks redesigned based on Intel's proposal, IBM will share during next workgroup

#### Logo
- Need to determine ideal logo dimension size
- Exploring logo placement options: navigation or header
- If the logo is in the navigation, would it be an issue if logos are hidden when the navigation is collapsed?
  - Intel: would like logo shown all the time and would likely opt for the header placement than have it potentially hidden in the navigation

#### Updates
- Phoenix: SSL changes will be coming up soon, may require UI updates for certificates

#### Action items
- Next meeting: IBM will share progress on Vue repo and branding guideline recommendations

## 01/22/20
### Agenda
* Review proposed layout updates
* Review Style Guide mockup (if ready)
* WebUI Vue repo overview
* User Profile Settings (Low Fidelity Prototype)

### Attendees
- Sushil Singh (IBM)
- Rahul Maheshwari (IBM)
- Nicole Conser (IBM)
- Yoshie Muranaka (IBM)
- Ryan Arnell (IBM)
- Jandra Aranguren (IBM)
- Forest Clark (Phoenix Technologies)
- Bruce Mitchell (Phoenix Technologies)
- Jason Bills (Intel)
- Gunnar Mills (IBM)
- Jhon R. (?)
- Wepes Cintro (?)
- Kall (?)
- Derick Montague (IBM)
- Dixsie Wolmers (IBM)

### Notes

#### User Profile Settings 
- Reviewed current design: https://ibm.invisionapp.com/share/Q6NZ13M3A5B#/screens/319377577 (still testing with users)
- This is the last change being made within the Angular UI 

#### Style Guide shared by IBM
- [https://ibm.invisionapp.com/share/QANZHJKP74E](https://ibm.invisionapp.com/share/QANZHJKP74E)
- Colors are the same as original UI; naming conventions changed to match bootstrap naming
- Typography: Font is Helvetica, minor changes from original to font sizes and color
- Discussed elements of style guide that will be overrideable (via Bootstrap theming) in order to accommodate customer preferences: colors, typography, rounded buttons, rounded modals... 
	- The goal is to build with minimal customization first, to make theming easier later
- Discussed the vertical space taken up by page titles – open to alternative proposals as long as user can clearly establish where they are
- Shared: 
	- single and 2 column modal specs
	- warning confirmation modal
	- form field and validation specs
	- checkbox, radio buttons, toggle, date range field, and upload components as implemented by the original UI
	- buttons, button states and button icons
	- table with batch operation
	- toast notification colors and icons
- Updated header buttons with Intel proposed icon changes for health and power states
- Jason commented on the header length and how it doesn’t accommodate long vertical logos 
	- IBM: Proposes defining guidelines/recommendations for maximum logo width & height
- Page layout skeleton defined (page, section, content, button actions)
- Expand/collapse side navigation, shared nav item states, and host information at the bottom of nav

#### Proposed layout updates
- Jason (Intel) asked if you can still search for keywords that are in the scrollable section in the collapsible navigation menu 
- Yoshie: concerned about the yellow warning icon in status icons. May not render well on black background
- Jason: Is there a way to do rounded buttons?
	- Yoshie: Yes, there is a global sass variable to trigger rounded corners

#### Vue repo
- New production repo https://github.com/openbmc/webui-vue
- Currently migrating changes from the Vue prototype to the new repo
- Will be building out documentation with the new repo
- Intel may be dropping the fork Kathy was working on, but would like to keep some of the concepts she was working on. 
- Intel will move to Vue with IBM 
- Bruce (Phoenix Technologies) asked about an Angular-to-Vue timeline. 
	- IBM: Our goal is to reach parity with Angular by June 2020 (plus adding language translation & Redfish adoption) 
- Companies can still use the Phosphor WebUI (default repo until June) — Phosphor will always exist 

#### Action items
- Add presenting roadmap to Wiki + next workgroup meeting agenda
- Gunnar working on a recipe for the new Vue application
- Create logo dimension guidelines + add to project documentation 
- Consider how to handle logos that do not meet these guidelines 
- Consider adding “username” somewhere in UI


## 01/08/20
### Agenda
* GUI Design Reviews
* Vue prototype overview
* OpenBMC GUI Documentation Prototype
* ~~User Profile Low Fidelity Prototype~~

### Attendees
- Kathy Pine (Intel)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Dixsie Wolmers (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM)
- Forest Clark (Phoenix Technologies)
- Bruce Mitchell (Phoenix Technologies)

### Notes
#### Vue Prototype Discussion
- IBM shared Vue prototype:
    - Tracking done through Zenhub - https://github.com/gtmills/phosphor-webui-vue
    - IBM: Considering having prototype as a separate repo as opposed to having a separate branch of the current Angular.js repo
    - Running with web sockets, will need to use https to login
    - Shared current Login, Overview, Navigation, Local user management and Unauthorized page in master 
    - Shared PR (pull request) process
    - Demo’d Navigation, Quicklinks PR
    - Noted improved performance 
    - Discussed Vue standards/rules 
- Discussed Documentation
    - In `docs` folder within the project repo
    - Uses VuePress, driven by markdown, runs separately, served by GitHub Pages
    - Will contain agreed upon style changes
    - Will be built in-sync with project; eases maintainability
    - Intel: This (documentation) is something that Intel has wanted
- IBM Demo’d documentation VuePress site
- IBM Prototype is not branded, meant to be a baseline design to be customized through theming
    - Discussed design tokens via bootstrap vue
    - Discussed color naming via bootstrap vue
    - Hex values for theming can easily be changed downstream
    - Shared overrides agreed on by the community
-  Intel: proposed using standard bootstrap colors
    - Prototype is currently using existing project colors
- Phoenix: Suggested including company theme colors in colors sass file
- IBM: goal is to utilize bootstrap with less overrides. Colors can be changed from the sass file versus changes it on multiple pages/files
    - Documentation will explain how to use theming for companies to brand their interfaces
- Intel: likes using the color map naming (example: primary-light)
- Intel: Would like to see a way to map text and background colors
    - IBM: Understands this as dark/light theming; this may be something to consider after MVP

#### Mockup Design Conversation
- IBM design share: 
    - Navigation collapsed in hamburger menu, manually collapsed by user; could be carried over to mobile if mobile design needed
        - “X” close button to collapse the menu
    - When all items in nav are expanded a scrollbar can be used to navigate
    - Shared backgrounds colors for each area (white & gray)
    - Shared spacing for containers/sections/buttons
    - Shared active/hover/focus states on navigation
- Intel feedback: 
    - Thinks the hamburger works well; but should show only when the collapsed
    - IBM agrees should be defaulted to open
    - “X” to close is not preferred, interferes with branding/ logo next to it
    - Is there a more intuitive way to expand/collapse nav items? 
    - Intel/IBM agreement on nav background as gray 
- IBM: background of hamburger menu should match background of navigation
- Agree on “X” on hamburger is confusing
​
#### Action items
- Gunnar will send follow up to email regarding Vue prototype becoming new repo for webui; push to deprecate angularjs repo
- Determine pattern for hamburger menu and close icon for collapse/expand of the navigation

## 12/18/19
### Agenda
1. ~~Review Vue prototype~~
1. Discuss IBM and Intel mockups for Header, Footer, and Server LED

### Attendees
- Kathy Pine (Intel)
- Yoshie Muranaka (IBM)
- Ryan Arnell (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM) 
- Bruce Mitchell (Phoenix Technologies)
- Dave (?) - Did not provide intro or feedback
- Luiz(Ext) (?) - Did not provide intro or feedback
- Nouza Torres (?) - Did not provide intro or feedback

### Notes
#### General

* Intel in agreement with Vue rewrite, but concerned about the process and the impact of their initiative to move to redfish
    * IBM is replacing use of the REST API with Redfish in the Vue rewrite if the Redfish API has support for the BMC UI needs
* Intel wants to continue to push changes to the AngularJS phospor-webui repo to move Redfish changes in
    * IBM asked that the changes not be coupled with design changes and follow OpenBMC PR best practices of scoping reviews to small specific tasks
* IBM wondering if we should model the changes in Gerrit for the navigation design since it does not represent either IBM's or Intel's suggested future look and feel
    * Kathy will update the existing and create a new Gerrit review to model after the agreed upon design
* Bruce from Phoenix asked about:
    * Design for devices like phone
        * IBM has conducted user research and found customers are only using the GUI on laptops other than some internal users
        * Plan is to create a responsive experience since it enhances accessibility and usability for users that magnify the browser
    * Ability for companies to brand the UI
        * Hard to do in existing UI
        * Vue rewrite will be easily skinned to reflect company brand
* Did not have time to talk about Vue prototype
    * Kathy tried to pull down the prototype, but wasn't successful
    * Gunnar sent an email to community about prototype and that we added to a build and tested it on a server
    * IBM has two screens and login working

#### Design Conversation
* Agree on the need for a background color on primary nav to separate content from primary navigation
* Agree on font size to be 16px for top level primary nav links/menu expand collapse buttons
* Agree on font size for sub-menu links to be 14px;
    * Agreement not unanimous on the sub-menu links being smaller. Need to decide which to use for upstream. This can all be easily customized downstream.
*  Agree on the need to collapse the entire primary navigation
    * **No decision** on the pattern to be used.
        * Hidden on small screen sizes and displayed using hamburger menu (IBM preference). Always displayed on screens above an agree upon breakpoint
        * Only show icons and then use hover over sub-menus (Intel design)
        * Allow user to expand and collapse at any time (Intel design)
    * Intel likes the hamburger menu
    * IBM is concerned about the ROI on the initial Intel design based on the amount of effort required to make the UI patterns compliant with accessibility guidelines, as well as making the experience easy to use for both keyboard and mouse users.

### Action items
* Determine the pattern to use for hiding or minimizing the primary navigation
* Finalize color palette for upstream UI
* Start focusing on smaller components since larger layout issues are agreed upon
* Kathy to update the nav changes for the existing UI based on gerrit review comments
* Derick to finalize notes and send info to community email list



## 12/12/19
### Agenda
Intel and IBM to discuss and compare mockups for Header, Footer, and Server Led

### Attendees
- Kathy Pine (Intel)
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Gunnar Mills (IBM) 

### Notes
#### IBM Mockups
* [Server Overview](https://ibm.invisionapp.com/share/QANZHJKP74E#/screens/319360097)
* [Server LED](https://ibm.invisionapp.com/share/QANZHJKP74E#/screens/319360098)

#### Intel Mockups
* [Server LED A](https://projects.invisionapp.com/share/EDV8VCJ3JX6#/screens)
* [Server LED B](https://projects.invisionapp.com/share/X3V8VFI54UC#/screens)
* [Server LED C](https://projects.invisionapp.com/share/9NV8VFWEQAJ#/screens)
* [Server LED D](https://projects.invisionapp.com/share/2GV8VG0ZKWD#/screens)
* [Server LED E](https://projects.invisionapp.com/share/57V8VG7EF6N#/screens)

#### Discussion and Decisions
1. Header layout
    * Determined better design for all community would be full width header with primary navigation and main content below. This will allow the most flexibility for branding 
    * Agreed on reducing the height of the header
    * Intel added new icons to better differentiate what the icon represents on small screens
        * IBM felt that based on agreement on full width header the icon text may not need to be hidden from the user
        * IBM believes we need text, color, and icons that change based on state in order to provide an inclusive user experience
1. Primary Navigation
    * Agreed the accordion pattern for expanding and collapsing navigation will provide the best user experience
    * Agreed that this menu should be easily expanded and collapsed at small screen sizes
    * Agreed to using a hamburger icon that will trigger the show and hide of the navigation at smaller screen sizes
    * Agreed to navigation text size being 16px (1rem since 16px is our root font size)
1. Branding
    * Agree to find neutral layout that is polished enough to use out of the box
    * Vue is being rewritten to make theming downstream simple. Current layout would need almost as much effort as a rewrite to support theming efficiently
    * Agree to move away from courier font family use. Bootstrap 4 has a better monospace family stack used by many projects that adds courier as one of the last options.
1. Main Content Section
    * Agree their needs to be some form of visual separation between the navigation and the content
    * Intel wants to find a standard location for quick links and buttons
        * IBM agrees but feels there one size will not fit all and needs to be based on content. Shouldn't put buttons in an area due to designation if it violates usability heuristics regarding proximity.
    * Agree that we need a component that can be toggled on and off for setting a border boundary around some page sections. This is similar to the IBM overview page section and the Intel Server LED section. The design and when to use these boundaries is not a shared point of view between Intel and IBM. 
1. Small screen layout
    * IBM only has internal teams that use the GUI on devices other than laptops.
    * Intel agreed that the effort for full mobile screen size support may not have strong return on investment
    - [ ] Need to determine minimum screen size for breakpoints
1. Vue Rewrite
    * Gunnar Mills will send email to the community for feedback about using a new branch vs a new respository

    
## 12/4/19
### Agenda
Suggested topics (TBD):
1. Transition to VueJS
1. Goals & Improvements
    * Style preference consensus
    * Design library vs Style guide
1. ~~Process for logging issues~~
1. ~~Current work in pipeline~~

### Attendees
- Kathy Pine (Intel)
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Rahul Maheshwari (IBM)
- Gunnar Mills (IBM) 

### Notes
#### Transition to VueJS
* AngularJS sunsets on 6/21 and IBM has proposed to the community mailing list on multiple occasions that we want to migrate the front-end framework from AngularJs to Vue. 
* Kathy believes that Intel is onboard with the framework migration and is going to check with Intel team and finalize by the next workgroup meeting on 12/18
* IBM is working on a [Vue prototype](https://github.com/gtmills/phosphor-webui-vue)
* Gunnar is planning to send an email to the community to discuss the need for a new branch since the migration will be a complete rewrite


#### Goals and Improvements
* The change to Vue will allow for the workgroup to find a base design consensus that works for the community
* The Vue rewrite will be structured to minimize the effort needed to customize the product downstream. If for some reason the Vue rewrite was not the right path forward, the phosphor-webui codebase will need to be rewritten to remove the Foundation component library and rewrite the majority of the structural layer to take advantage of the Bootstrap component library. Currently, both Bootstrap and Foundation are included in the library.
* Jandra and Kathy are creating mockups of the Server LED page that will be used to find consensus on the differences in design of the global header and primary navigation components.
    * Derick will try to set up a meeting prior to 12/18 due to holiday vacation schedules. If we can't meet prior to 12/18, the design consensus may have to wait for the next meeting which would be 1/15/20 due to first scheduled meeting falling on New Years day.
* Discussed the value in a style guide for future design and development. More discussion is needed, but there is consensus that this guide will benefit any future GUI designers and developers to be able to ramp up quickly on the GUI architecture and best practices. This is a secondary effort that IBM is happy to take ownership of.
    * We will need to determine where this documentation lives. It is possible to use VuePress and serve a living style guide using Github pages from the existing documentation repo. More conversation with the community is required prior to moving forward with this initiative. 


## 11/20/19
### Agenda
- Discuss use of Carbon Design System for icons and components
- Discuss framework update from AngularJS to Vue
- Discuss primary navigation changes and collaborative work between Intel and IBM

### Attendees
- Kathy Pine (Intel)
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Scoot (?)
- Gunnar Mills (IBM) 

**Discuss use of Carbon Design System for icons and components**
*  Intel suggests React Bootstrap; likes Carbon system alerts better. IBM would propose looking at Vue Bootstrap since we are trying to move the framework to that.
*  Prefers not to use Carbon because it does not match with the same modern aesthetic that Intel is looking for. Carbon has very small text and believes bigger is more modern. Also, Carbon uses square vs rounded corners and believes, round is more friendly
*  Discussed which elements of Carbon could be resolved through styling so that all contributors can achieve their definition of modernity. Colors and sizes can be themed.
*  Examples of modernity provided by Intel: Salesforce, Salesfusion, Google Analytics
*  Another design system Intel looked at is Salesforce lightning design system
*  Agreed achieving consensus on a style library is the immediate next step and the discussion will be continued on the mailing list with each party providing alternatives they would be willing to accept.


**Discuss framework update from AngularJS to Vue**
* The community has not responded to emails regarding the change
* Intel was in agreement with the application framework moving to Vue
* IBM has started building out a prototype using Carbon components. We need to decide on a style guide before going down this path too far

**Discuss primary navigation changes and collaborative work between Intel and IBM**
* Intel pushed a commit yesterday with an updated navigation. This keeps the existing background color until we can create theming and resolve color downstream.
* Discussed active, hover, and focused states. Determined focus and hover states should be the same. The active state needs a color update to meet accessibility and so that it stands out more at a glance.
* Agreed the commit does not need to add carets to the navigation pattern since it is an existing problem with the UI. However, it should be addressed in the future to give users an affordance of hidden text.
* Intel to make changes and send a screenshot to the email list:
1. Add vertical space above ‘Overview’.
2. Determine a color for the active state.

**Next steps (after agreeing on Design Library)**
* Want to discuss header next. Brief discussion occurred in the meeting regarding the styling of 'Health' and 'Power'. For IBM, these elements don't look clickable, which reflects a greater need for a consistent button/link styling that would be applied in this instance.
* Intel believes it is not vital that 'Health' and 'Power' are obviously clickable because it is a shortcut and expects users to use the main navigation to access these pages.
* Decided on breaking down the commits into 3. First commit the navigation, then full height, then the header.  


## 11/06/19
### Agenda
- Kathy to present Intel goals for UI
- Review the design solutions as presented in https://gerrit.openbmc-project.xyz/c/openbmc/phosphor-webui/+/26539
- Determine steps to move forward with integration of these proposed solutions

### Attendees
- Kathy Pine (Intel)
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)

### Notes
#### Review of Intel goals
- Create a modern look and feel
  - Community members not all in agreement on the subjective nature of the design changes
  - Will continue to collaborate to find solution that works for all community members
- Improve overall usability
  - Agreement that the accordion pattern for the primary navigation is an improvement
    - Jandra and Kathy collaborating on design
- Maximize use of screen real estate
  - Minimize height of header
    - Agreement in the changes to minimize height
    - Accessibility issues need to be addressed to assure keyboard and screen readers can access the information

#### Community guidelines and best practices
- Small focused changes to keep the reviews quick as documented in the [OpenBMC Docs](https://github.com/openbmc/docs/blob/master/CONTRIBUTING.md#organizing-commits)

#### Best steps forward
- Kathy will break down, as best possible, the reviews to meet guidelines and best practices
- Kathy and Jandra will collaborate on the design and user experience

## 10/23/19
### Agenda
- Dumps: Low fidelity prototyping
- Firmware license agreement research
- Date and Time research
- Change expired password progress
- Toast notifications and upcoming alert components
- Intel Delete Certificate implementation design review

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)
- Rahul Maheshwari (IBM)

### Notes

#### Dumps: Low fidelity prototyping
- Discussed the low-fidelity templates to share with SME's and users
- Discussed the flow of dumps page to support multiple different types of dumps
- Focused on the critical information needed by the user for dumps

#### Firmware license agreement research
- Questions about value to community
- Determines ability for customer to update firmware
- Customers rarely update their firmware unless there are problems, even if their are patch releases

#### Date and Time research
- Requires more user and secondary research
- Trying to determine the problem being solved by having the time zone indicated on the page
    - Keeps user from having to do the time conversion manually
- The majority of users have the time sync'd with up to 3 NTP servers

#### Change expired password progress
- Reviewed the design implementation of the expired password UI for meeting new security legislation in California
- Small changes needed to the overall UI, but work meets design guidelines and has been submitted to Gerrit for review

#### Toast notifications and upcoming alert components
No conversation on this topic due to time constraints.

#### Intel Delete Certificate implementation design review
- Reviewed changes to the GUI to add a delete certificate button
- Discussed overall layout and usability and posted comments to Gerrit review

## 10/09/19
### Agenda
- Firmware upload error messaging
- BMC Reboot messaging
- Date and Time require reboot messaging
- Min/Max Power Settings Design review
- GUI Save pattern consistency review

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)

### Notes

#### Firmware upload error messaging
oBMC prototype: https://ibm.invisionapp.com/share/4XNZ0JAMJ7B#/319212821_4-8-D-1_Home

- Discussed how the file upload input works and what is needed to support the current design pattern
  - It is not clear that it can be supported and more research is required
- Experimented with different file upload design patterns to accommodate upload errors
  - More research is required and the community can provide feedback in the prototype

#### BMC Reboot Messaging
We need a consistent way to warn users that the Settings in “Server Power Operations” are set to “cold” (if/whenever they are). User should be warned about this hidden setting whenever they click Reboot or Shut Down anywhere in the GUI (ex: when they perform a Firmware update + reboot).

- Discussed early prototype that will soon be posted to the community for feedback

#### ~~Date and Time require reboot messaging~~
Did not discuss due to time constraints

#### Min/Max Power Settings Design review
Prototype: https://ibm.invisionapp.com/share/QKNZAGECYNF#/319278728_01-Min-Max

- Reviewed the design and determined there are ways to improve the design
- Changes will be made to the prototype. Hoping for the community to provide feedback there as well

#### GUI Save pattern consistency review
**Use Case**
As a user I want a consistent save experience across all panels so that I have no doubts if something is saved or not.

**Currently:**
There is not a consistent design pattern for saving backend call changes. Some panels (ex. Local user management) have backend calls where we automatically save changes for the user, while in other panels (ex. Network settings) we require them to actively save changes with a 'save settings' button.

- Jen Spatz has reviewed all the pages for consistency and created issues that the IBM Design team will work to improve. 

## 9/25/19
### Agenda
- Firmware upgrade

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Jen Spatz (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)

### Notes
- OpenBMC Firmware Design update
  - The current design has been confusing to users during IBM user research sessions.
  - There is a single image (BMC and Host) implementation to support IBM Systems
  - The single image and double image upload and interface should be similar to accommodate users that have both types of systems
  - Single image prototype - https://ibm.invisionapp.com/share/4XNZ0JAMJ7B#/319207131_4-8-S-2A_TFTP_Server
  - Double image prototype - https://ibm.invisionapp.com/share/4XNZ0JAMJ7B#/319212821_4-8-D-1_Home


## 9/11/19
### Agenda
Cancelled

## 8/28/19
### Agenda
- ~~Updates on Intel-specific icon changes mentioned last meeting (Intel)~~
- ~~Share research findings and updates on design layout (Intel)~~
- Share research findings regarding Dumps (IBM)
- Review Power Operations design (IBM)
- Show firmware update (single file and double file) (IBM)

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Rahul Maheshwari (IBM)
- Derick Montague (IBM)
- Nicole Conser (IBM)

### Notes
#### Dump Research
1. Research to indicate what dumps are disruptive
2. First user feedback session today
3. Unclear if the work IBM is doing has value to the rest of the community

#### Server Power Operations
1. Discussed IBM specific Power Operations needed to support IBM systems
2. Discovery is ongoing to determine how users will understand which firmware image will be running
    - How important is it to know the Firmware version that will be run on the next boot from the Power Server Operations page for single image

#### Firmware Single / Double Image Upload
1. Demo of firmware redesign to support single image and incorporate user feedback regarding confusion around the current `active` and `functional` design.
2. Discussed how major versions will require updating both the `running` and `idle` images when `activated`
    - Will the user be confused when the running and idle are the same versions?
    - Will the user be confused by the boot selection if both selections are the same version?
3. Questions surfaced about new single image Firmware reboot
    - When rebooting from Firmware page, is it always `orderly` or will the reboot respect any settings saved on the Power Server operations page
4. Posted changes to the mail list on 8/9/19 with links and details. No feedback from community.
    - Single file upload prototype: https://ibm.invisionapp.com/share/4XNZ0JAMJ7B#/319207132_4-8-S-1_Home
    - Double file upload prototype: https://ibm.invisionapp.com/share/4XNZ0JAMJ7B#/319212821_4-8-D-1_Home
    - Github story: https://github.com/openbmc/phosphor-webui/issues/92

## 8/14/19
### Agenda
- Login - expired password
- Server Power Operations
- Firmware update
- Local User Management review (TBD)
- Changes to the navigation structure (TBD)
- CPU / GPU Throttling (TBD)
- Event Logs (TBD)
- IF THERE IS INTEL REPRESENTATION - Updates on Intel-specific icon changes mentioned last meeting (Intel)
- IF THERE IS INTEL REPRESENTATION - Share research findings and updates on design layout (Intel)

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Rahul Maheshwari (IBM)

### Notes
* Reviewed Login - expired password
  - No need to ask for current password again
  - Is the copy the appropriate message? Not clear if this is only for the first login or for all expired password scenarios
* Reviewed Firmware
  - Not clear 'Reboot host and bmc' button becomes disabled because the settings have not been saved.
  - Verified with FED that Activating and Rebooting toast messages are doable.
  - Consider adding a visual queue to clearly indicate the next boot image has been changed after activation without reboot.
* Reviewed Power Operations
  - Is there a scenario in which a customer might only have AIX, only Linux, or only IBMi?
  - Make 'Default partition environment' dropdown the same width as the others for easy eye scan 
  - Left and top margins on server settings sections
* Local User Management (Progress Status - FED)
  - Decided to move root to first row
  - Discussed the order of checkmarks in the privilege tables and decided to leave it as is because roles might change and it isn't intuitive to order just for visual checkmark cleanliness.


## 7/31/19
### Agenda
- Firmware update
- Local User Management review
- Server Power Operations
- Changes to the navigation structure
- CPU / GPU Throttling
- Event Logs
- IF THERE IS INTEL REPRESENTATION - Updates on Intel-specific icon changes mentioned last meeting (Intel)
- IF THERE IS INTEL REPRESENTATION - Share research findings and updates on design layout (Intel)

### Attendees
- Yoshie Muranaka (IBM)
- Jandra Aranguren (IBM)
- Ryan Arnell (IBM)
- Mira Murali (IBM)
- Dixsie Wolmers (IBM)
- Rahul Maheshwari (IBM)
- Derick Montague (IBM)

### Notes
- Reviewed Boot Options and TPM Enable/Disable GUI (Design sign-off)
- Reviewed CPU/GPU Throttle prototype (Design review)
- Local User Management (Progress Status - FED)
- Firmware Update / Code Update (Design Review)

## 7/17/19
### Agenda 
1. Review progress on Boot Options front-end development (IBM)
2. Share initial designs for Firmware (IBM) 
3. Discuss final changes made to Event Logs (IBM)
4. Discuss final changes for Local User Management panel (IBM)
5. TENTATIVE - Review progress on IPV4 Network Settings front-end development (IBM) 
6. IF THERE IS INTEL REPRESENTATION - Updates on Intel-specific icon changes mentioned last meeting (Intel)
7. IF THERE IS INTEL REPRESENTATION - Share research findings and updates on design layout (Intel)

### Notes
- Only IBM community members joined
- Reviewed firmware designs
- Reviewed Event Logs design changes
- Discussed design changes to Local User Management (formerly User Management)

## 7/3/19
### Agenda (carried over from last session)
1. Updates on Intel-specific icon changes mentioned last meeting (Intel)
2. Share research findings and updates on design layout (Intel)
3. Review gathered user feedback on User Management panel and discuss a possible redesign (IBM)
4. Current System log page design features discussion (IBM)
5. Review TPM Required Policy mockups (IBM)

### Notes
Only IBM Design team was present.
#### Reviewed Network Settings designs
- Decided the fields DNS servers and IP address tables would always be text input fields (as opposed to in read-only mode with an edit mode that can trigger input fields.
- No need for a 'add static IP address' button until we support zeroconfig. 
- Agreed to review test plan early next week.

#### Reviewed Local User Management designs
- Showed proposals for how a sys admin might perform a manual unlock of a user; need to revisit and determine if there is an API for unlocking a user, or what happens when the timeout value is set to 0. 
- Updated the password requirements displayed in the mockups. 


## 6/19/19
### Agenda (carried over from last session)
1. Updates on Intel-specific icon changes mentioned last meeting (Intel)
2. Share research findings and updates on design layout (Intel)
3. Review gathered user feedback on User Management panel and discuss a possible redesign (IBM)
4. Current System log page design features discussion (IBM)
5. ~~Button consolidation and icon directive~~

## Notes
* Only IBM community members were present.
* Agenda item #5:  https://gerrit.openbmc-project.xyz/c/openbmc/phosphor-webui/+/22396
   - Discussed how the `btn` and `btn-primary`, `btn-secondary`, and `btn-tertiary` button style
   - Discussed how to use the icon directive `<icon class="nav-icon" file="name-of-svg-in-svg-dir.svg"></icon>`

## 6/5/19 
### Agenda (carried over from last session)
1. Updates on Intel-specific icon changes mentioned last meeting (Intel)
2. Share research findings and updates on design layout (Intel)
3. Review gathered user feedback on User Management panel and discuss a possible redesign (IBM)
4. Current System log page design features discussion (IBM)

### Notes
Only IBM Design team was present. Meeting was adjourned at 7:45.

## 5/22/19 
### Agenda
1. Updates on Intel-specific icon changes mentioned last meeting (Intel)
2. Share research findings and updates on design layout (Intel)
3. Review gathered user feedback on User Management panel and discuss a possible redesign (IBM)
4. Current System log page design features discussion (IBM)

### Notes
Only IBM Design team was present. Meeting was adjourned at 7:45.

## 5/8/19 _(5/1 Meeting cancelled and moved to 5/8)_
### Agenda
1. Discuss Intel issues and task list
2. Discuss icon implementation process and discussion of downstream icon customization

### Notes
#### TESTING
  * Just tested KVM and Virtual Media
  * What panels are going to come in the following weeks? And how should we inform the test team? 
  * We need to start testing before a feature is merged
  * **Will continue discussing the possibility of adding a label, lane, or assignment on issues so that the test team can be aware of what is ready to test and when.**

#### DESIGN
  * Intel has many customers, they've been getting feedback and plan to change aspects of the existing designs.       Kuiying has been tasked with this and will share updates on what the changes are and the status next time we meet. 
      * **Planning to do some layout changes (ex. Overview, log sensors, navigation bar, etc.)** 
      * **Intel will share through a demo and will share what the comments from customers were** 
      * Have heard that customers want to customize the UI (to match their branding) 
  * Intel and IBM both actively using Carbon
      * However, **Intel has 10 icons** (Ex. logo, home, power, reboot) that they want to change. In the next meeting, we will discuss if these are merged upstream or downstream, so that the upstream has visually consistent icons and components
  * IBM shared design proposals for Remote Logging and Boot Options:
  * **Boot Options:** https://ibm.invisionapp.com/share/8ENYRVXAPFD#/319095138_1-_Boot_Options_-_System_On 
      * Got feedback on the immediate/orderly terminology; Intel suggested cold/warm
      * Intel asked about 'Boot to BIOS'; this is currently called 
      * Github Issue: https://github.com/openbmc/phosphor-webui/issues/82 
  * **Remote Logging:** https://ibm.invisionapp.com/share/8ENYRVXAPFD#/319095138_1-_Boot_Options_-_System_On
      * Github Issue: https://github.com/openbmc/phosphor-webui/issues/82 


## 4/17/19
Nicole Conser (IBM), Jandra Aranguren (IBM), Ryan Arnell (IBM), Kuiying Wang (Intel), Appu Puli (Intel), Dixsie Wolmers (IBM), Derick Montague (IBM)


### Agenda:
1. Discuss transparency of work
  * How to determine if someone is actively working on an issue
  * How to indicate that a design is ready for UI development to begin
2. Review Generate Certificate UI

### Notes
#### Intel
* Work from an internal private list of work
    * Briefly discussed how our work is open and attached to phosphor-webui issues 
* Q2 plan to finish all customer requirements
* Will create bugs and stories upstream in phosphor-webui
* Will use the design prototypes linked in the phosphor-webui design tickets

#### Need for Transparency of Work
If picking up design for implementation:
1. Email community of the intent
2. Comment on the issue and mention the person assigned to the issue
3. Open new ticket in phospor-webui for GUI Work
4. Add description and the work to be completed
5. Request in IRC/Maillist/Comment in ticket to have Ed or other maintainers assign the issue and update the status

#### Icon Discussion
* Using Carbon icons * https://github.com/IBM/carbon-icons
* Intel asking how they can add new icons
* Brief discussion on custom downstream icons. Previous agreements were that all icons would come from one open library unless that icon didn't exist.
* Any work being completed should have an associated issue in phosphor-webui describing the work

#### Design Reviews
* Generate Certificates InVision Prototype (https://ibm.invisionapp.com/share/K8NYRVZVEC5#/319081092_1A--)
    * Kwin had a question about empty states. Jandra showed the mockup
    * Questions about where to find the icons (and other assets) came up 
    * Reviewed the Style Guide and briefly discussed the agreement to use Carbon Icons

* Style Guide (https://ibm.invisionapp.com/d/main#/console/15339466/318902250/preview)

### Announcements
* ❗️Appu will no longer be attending calls

### Action Items
* ~Jandra: Send out link to Carbon icons to the mail list~
* Kwin: Add upstream issues Intel needs to focus on in Q2 to phosphor-webui
* Discuss moving SVG sprite stories to phosphor-webui to be picked up by community
* Determine how to indicate when a design story in the `Design Review` column is ready for implementation
* Determine how to indicate that a community member is actively working on a story that is tracked outside of phosphor-webui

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
