## How odo sprint planning works

- 3-week sprints
- Planning happens using Github Projects boards https://github.com/openshift/odo/projects
- "For Consideration" column is for "pre-planning". Issues are first put into this column and then the team decides which one they can take up for the upcoming sprint and put them into "To Do" column.
- Every issue in "To Do" column needs to have a clear definition of the work that needs to be done.
- Every issue in "To Do" column needs to be sized (`points/*`) label
- Every issue in "To Do" should not take longer than one sprint to complete


## Planning calls:

- Monday call - Preparation and Issue Triage
  - Board for the last sprint is reviewed, incomplete tasks are either moved to the next sprint or put back to the backlog.
  - Issues that the team would like address are placed into "For Consideration"
    - The team should review all priority/high kind/bugs issues and if possible address them in the coming sprint.
    - The team should review active milestone and if possible try to move forward on the issues from the milestone.
  - All issues in "For Consideration" are reviewed and the team makes sure that the definition of the work is complete (it has valid and actionable acceptance criteria)
    - If the issue doesn't have actionable acceptance criteria one of the team members is assigned to do the research and complete acceptance criteria till next week. The team member assigned to do the research doesn't have to be the same one who is going to complete the issue.
- Sprint Planning (Thursday - Part 1 (QE), Wednesday - Part 2 (Dev))
  - Team picks issus from "For Consideration" (at this point all issues in this Column should be actionable (have actionable acceptance criteria))
  - For each issue teams votes and estimates number of points for given issue (at this point no-one is assigned to the issue yet).
  - If the issues scores more than 10 points it is clear that it is bigger than one sprint and it should be broken down into smaller pieces.
  - After the issues is pointed the team decides who is going to work on this. The decision should be mainly made on individual persons capacity. 

## Sprint planning poker (task sizing)

- 1 point represents 1 working day
- Sizing should happen before the issue is assigned

