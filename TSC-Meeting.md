The TSC meets every other Tuesday at 2PM Eastern Time.  Agenda and minutes will
be posted here.

## 11/6/18
### Agenda

### Minutes

## 11/6/18
### Agenda

Hack2@Intel Review/feedback (All)
Share collected feedback

Hack3@OCP Summit WIP (Sai)
Submit talks deadline approaching 11/30

OpenBMC Name usage (Nancy)

TSC’s Definition (Brad)
What does TSC do?
How does new members join TSC
Publishing minutes of meeting
Mailing List for any TSC issues (e.g. Governance)

Thoughts on scaling project (~111 repos)
Split userland vs. BSP?
Need meta-layers per company?

Encourage new company (e.g Lenovo)
Why, How?
Code Contribution vs. Adoption

Community Health
Any issues needing for TSC intervention?

Open Floor

### Minutes
```
sai - any feedback from the hackathon?
ali - I’m still asking around
james - people treated as a conf and not a hackathoon
james - people wanted more hardware available
nancy - didn’t seem like people wanted to be with hardware
james - we did have hardware.  tiogapass, and remote access to others.
sai - everyone working on their own proprietary hardware.
james - would eval boards be better?
james - we had access to that too, but weren’t used
sai - nuvoton brought hardware and demonstrated
james - salesforce had their board there too
james - salesforce liked working with Intel developers
sai - the takeaway is, if you want to come and hack, bring your own hardware
sai - is the complaint about the timing?
james - same problem as the first - conflict vs sessions vs hacking.
sai - can we get dedicated time for hackathon?
james - one issue was wanting hardware for doing yocto builds
sai - adding more eval boards - would it solve the problem?
james - maybe have demos on where to start?
james - knowing how to pull in the repos you want?
james - maybe a tutorial
sai - so its more than just hardware.  how do you get started?
james - yeah, how to add a sensor
sai - its more of a guided tutorial
james - more presentations from developers was another feedback item
james - noone was stepping up to present on topics
james - how do you get developers engaged
nancy - people are shy about presenting
sai - so we need to push the development team to present?
james - correct
sai - any other feedback?
james - some of the presentations were topics that have already been discussed
james - we could have a development day
brad - what about splitting it up to twice a year - top half manager types, second half hackers/devs.

sai - so the next hackathon.  ocp summit
nancy - is anyone presenting at ocp?
sai - we need to give a coherent message
sai - it could be workgroup based, planning, security, redfish
nancy - in terms of presenting at ocp?
sai - yes

ali - do you want a track dedicated for openbmc?
sai - depends on number of topics
sai - 5,6,7 would need its own room/track
sai - if we have a hackathon, we can get a room for two days
sai - first day - tech talks.  what is our thinking?
sai - one talk per company?
james - talks should be based on workgroups
nancy - yes, want to focus on workgroups
brad - agreed
ali - agree, but requires to identify an owner for each workgroup
sai - within the next three weeks
ali - what if a company has a good topic?  security, or roadmap?
sai - first step, each workgroup, good assumption?
brad - can the workgroups really talk for 30 minutes?
nancy/james - sure.  should not be a problem.
james - do we have to tie into ocp?
sai - yeah
james - they are a customer of the project?
sai - yes
james - maybe ocp partners can give some feedback
sai - ocp foundation has a software guy that can explain how openbmc can fit into the ocp ecosystem
james - good idea
sai - need to submit talks in next three weeks
sai - who can present?  who can commit?
james - I can hit up my team members
sai - I will send out to the mailing list
sai - it is really fast.
james - like the idea of having a room dedicated to hacking.
sai - it won’t be specific to openbmc (shared with other open firmware groups)
james - that’s fine
nancy - for the presentations we should focus on the community and not individual companies
nancy - is it worth how we are using it?
sai - we could have a panel?  we can share our thoughts and open for questions
nancy - want to get the idea across that there is lots of interest

sai - next topic - openbmc name
nancy - its happened a number of times over the last month
nancy - references to facebook openbmc
nancy - I’ve gotten links to project olympus openbmc
nancy - it doesn’t seem there is a single source
sai - everything is about linux foundation now
sai - I don’t talk about facebook openbmc anymore
sai - over a period of time, it should get better.
nancy - is there a notice on the facebook openbmc repo that would redirect?
sai - not at the moment
james - should there be something there?
sai - good idea, let me check with my team
sai - linux foundation comes up first in search results
sai - linkedin wanted to use facebook openbmc
sai - I pointed them to linux foundation openbmc
sai - I’m pointing everyone to linux foundation project
sai - hopefully it will be more clear next year

sai - project scaling. have grown to ~111 repos
sai - split userland vs bsp
sai - have a lot of meta layers
james - brad had mentioned the project not being scalable
james - if we were to start putting our intel things on 01.org?
james - is that a better choice?  brad?
brad - the scaling issue is more about meta layers, not number of repos or where they are hosted
sai - I prefer the current approach
sai - otherwise the project will just diverge again
sai - I want to unify.  not split up
sai - it is hard for people to find things.  too many choices.
james - GitHub.com/openbmc would be the goto place
james - if there was an intel layer, it can pull from 01.org.
nancy - if we had our own repos, we’d have to be careful with naming
nancy - easy to find, but doesn’t cause confusion
nancy - naming would have to be careful.  don’t want confusion
nancy - doesn’t yocto have a layer index?
brad - yep, they are there
nancy - is that the model we want?
```
