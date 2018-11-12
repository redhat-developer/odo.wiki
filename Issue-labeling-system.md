# Issue labeling system

## state
Simple issue lifecycle. If the issue has no `state` label it means that it is in backlog and analysis haven't started yet.

- **state/In Analysis**
The issue is actively being analyzed. Not everything has been properly defined yet. It is not clear how it should be implemented.

- **state/Ready**
The issue has been fleshed out. All required information is there, and all necessary design decisions have been made. Implementation work can start.

## size
Size is not just estimation on how much time the task will take to finish, but also on how much risk in involved in it. Risk can be in form of not finishing it in time, or risk in form of breaking existing functionalities and introducing new bugs.
 
 - **size/S** Small straightforward change. No risk. 
 - **size/XL** Large and complex task requiring almost the whole sprint. It is a big risk.
 - **size/L** Larger, more complex task. Multiple days of coding, but finished within a sprint. Some risk. 
 - **size/XS** Tiny, just a few lines. For example updating messages without changing logic. No risk.
 - **size/M** At least a full day of coding (not more than a week). Straightforward. Almost no risk. 
 - **size/XXL** Huge. More than a sprint. This is more like an epic.


## priority
 - **priority/Low** Nice to have issue. Can be easily worked on by anyone. Good as a starting point to contribute to the project.
 - **priority/Medium** 
 - **priority/High** Important issue, should be worked on before any other issues (expect Critical one).
 - **priority/Critical** Stop doing everything and fix this ASAP. It is making the project unusable. 