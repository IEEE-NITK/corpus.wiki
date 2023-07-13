## Purpose

The selling point of IEEE NITK is the cutting-edge projects that we undertake as yearlong projects (and Envision projects for first year student members). The process of seeing a project from ideation to completion involves a lot of resource people, consistent management and resource sharing. Members need to find people with similar interests, brainstorm a good project idea, chalk out a timeline, get constant feedback from seniors/mentors, write out proposals, estimate budgets, schedule reviews and in general ensure the project goes well. The Projects Module will serve as an end-to-end project management platform to ease the process of completing yearlong projects for mentors, mentees and reviewers.

## Features

- Executive Members can form teams and propose projects.
- Project Heads can review project proposals.
- Treasurers can review project budgets.
- Executive Members can onboard project mentees.
- Project Heads can schedule project review meets and provide feedback on projects.

## Pages

- Project Creation page
- Project Proposal form
- Project Dashboard
- Individual Project page
- Project Review page

## Models

> The models in the Projects Module use a NoSQL database. The reason for this choice is because a lot of the properties on the data are not fully structured. For example, a project can have any number of goals, any number of phases in the timeline (it does have a theoretical upper bound), the project reviews can have many number of fields, etc. The ER Diagram for this module is separately hosted [here](https://drive.google.com/file/d/121HLty_oquLteWy9EU_OIEVYI6kpFfKJ/view?usp=sharing). 

- Project
  - type
  - title
  - abstract
  - domain
  - sig
  - links

- Member
  - exec_member
  - role

- Proposal
  - project
  - goals
  - 

- Review

TODO

## Who can access?

- Executive Members can access the project pages, and in the proposal phase can access project creation and proposal pages.
- Project Heads can access the Project Review page
