# OpenBMC documentation dash
A documentation dash is not a sprint.  It is a session for developers to improve the documentation needed by architects, testers, users, and new developers.

Use a documentation dash for your area when:
 - developers own the docs (typically your repo’s README file).
 - the docs are missing basic details. 
 - someone needs to more details to do their job.

Before the session:
 - You need a development leader (like a maintainer or reviewer).
 - You need someone with a vital interest in the docs.
 - Consider using a facilitator and a scribe.
 - Review existing docs and generate ideas.

The facilitators will:
 - Set up a video conference or teleconference so all can see live doc updates.
 - Try to understand why doc changes are needed, and how they will be used.
 - Listen for implicit information that should be added to the doc’s intro.
 - Facilitate a Gerrit doc review: oversee the first push, marshall reviewers, etc.

For developers:
 - You’ll learn more about how your work fits into a bigger picture.
 - You’ll have more relevant docs.  That will enable better reviews of your area.
 - But remember to keep your documentation brief and technical.  For example, you can reference an entire set of interfaces by pointing into the code.

## Examples

See:
 - Basics: https://en.wikipedia.org/wiki/Software_documentation
 - Interfaces: https://gerrit.openbmc-project.xyz/#/c/openbmc/phosphor-dbus-interfaces/+/12861/1/xyz/openbmc_project/Object/Properties/Update.interface.yaml
 - Meta-layers: http://git.yoctoproject.org/cgit/cgit.cgi/meta-raspberrypi/about/

As a tester I need:
 - a basic design, so I can begin to understand the interfaces.
 - scenarios for how to use each intended interface.
 - a list of test cases

Consider the following areas:
- An introduction, answers questions about what kind of thing this is:
   + if this is a device driver, daemon, or web app.
   + What kind of hardware, software interface, or standard applies
 - A basic design, so I can begin to understand what this area does how it works.  I’ll need this for a code walk through to validate the implementation.
 - A way to learn all the features and interfaces, so I can get an idea of the attack surfaces.
 - An introduction to the test cases (preferably described as scenarios) so I can check the security functions for myself

## Upcoming documentation dashes

TBD ... possibly concurrent with fix-it week or a hackathon

