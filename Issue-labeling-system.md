# Issue labelling system
This document describes how the project makes use of different labels and what they mean.

## Kind
A `kind/*` label helps distinguish among the different kinds of issues:
* `kind/epic` - An Epic is a high level description of the desired functionality
* `kind/user-story` - An Epic is broken down into various User Stories. A User Story helps explain the feature from an odo user's point of view. It can have multiple Acceptance Criteria.
* `kind/task` - Each Acceptance Criteria of a User Story is broken down into an issue of its own called tasks.
* `kind/bug` - A bug is a defect in the tooling that needs to be fixed as soon as possible.
* `kind/documentation` - An issue for adding/removing/modifying the content from [odo's website](https://odo.dev).

## Milestones
Milestones are set to track odo versions (both major and minor). We generally add Epics (high-level features) to the milestones so that someone interested in knowing new stuff coming to odo has to only go through a milestone to get an idea. Example milestone - [2.3](https://github.com/openshift/odo/milestone/15).

We also have labels for each milestone (`milestone/2.3`, `milestone/2.4`, etc.) These labels are generously applied to all Epics, User Stories, Tasks, Bugs, Documentation, and any other kind of issues to have more detailed information about what needs to be done to achieve the goal tracked by the milestone. Example milestone label - [`milestone/2.3`](https://github.com/openshift/odo/issues?q=is%3Aopen+is%3Aissue+label%3Amilestone%2F2.3). This information is helpful for the odo community to help with what's immediately important in terms of feature, bug fix, etc.

## Triage
If the issue has no `triage` label, it means that it is in project backlog and analysis hasn't started yet.
![](https://docs.google.com/drawings/d/e/2PACX-1vQNa3tXKdAzbZiGD_MPZa7wfni1D2Ra72jilPRYZ5_ixeffnc8bGGdb90ru8w1j0x4yF-X1iSkxbOKH/pub?w=1291&h=687)

([drawing source](https://docs.google.com/drawings/d/1g9lVn2zyPbwA-ZcDvluCa-Vlc9uBgkzLAL6ewy4gD7I/edit?usp=sharing))

- **triage/needs-information**
The issue is actively being analyzed. Not everything has been properly defined yet. It is not clear how it should be implemented.

- **triage/ready**
The issue has been fleshed out. All the required information is there, and all the necessary design decisions have been made. Implementation work can start.

## points
1 point = 1 human day. Currently, we have below labels for points:
 - **points/1** 
 - **points/2** 
 - **points/3** 
 - **points/5** 
 - **points/8** 
 - **points/13** 
 - **points/21** 


## priority
 - **priority/Low** - Nice to have issue. It's not immediately on the project's roadmap to get it done.
 - **priority/Medium** - Nice to have issues. It's soon going to be required. Getting it done before it becomes `priority/High` would be a good idea. 
 - **priority/High** - Important issue; should be worked on before any other issues (except `priority/Critical` issue(s)).
 - **priority/Critical** - Stop doing everything and fix this ASAP. It is making the project unusable.
