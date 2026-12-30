# Experiment 01 – Kanban Board for Task Visualization using Jira

**Student:** P Dhanush  
**Register number:** 192525141  
**Course outcome:** CO1  
**Tool:** Jira Software

## Aim
To create a Kanban board in Jira with To Do, In Progress, In Review and Done columns, add sample tasks, and move the tasks across the workflow.

## Problem statement
Create a Kanban board to visualize project tasks. Add at least five sample tasks and move them across the columns to simulate the workflow.

## Software / tools required
- Jira Software Cloud
- Web browser
- Atlassian account

## Theory
Kanban is a visual method of managing work. Tasks are represented by cards and arranged in columns that represent workflow stages. It helps the team visualize work, limit work in progress, identify bottlenecks and continuously improve the process. Unlike Scrum, Kanban supports a continuous flow and does not require fixed-length sprints.

## Proposed project configuration
- Project name: Task Management Board
- Project type: Team-managed Kanban
- Workflow: To Do → In Progress → In Review → Done
- Work types: Epic, Feature, Task, Story and Bug
- Sample work items: Disabled

## Sample work items and intended final status

| Task | Final status |
|---|---|
| Restaurant Listing | To Do |
| Add Food to Cart | To Do |
| User Registration | In Progress |
| Payment Integration | Done |
| Design Login Page | Done |
| Collect Project Requirements | To Do |
| Design UI Mockups | To Do |

## Procedure
1. Sign in to Jira at https://id.atlassian.com/login.
2. Create a Kanban project named **Task Management Board** and select the team-managed project template.
3. Configure the workflow columns as To Do, In Progress, In Review and Done.
4. Add the seven sample tasks listed above.
5. Move User Registration to In Progress.
6. Move Design Login Page to In Review and then to Done.
7. Move Payment Integration to Done.
8. Keep Restaurant Listing, Add Food to Cart, Collect Project Requirements and Design UI Mockups in To Do.
9. Verify that each task appears in its intended final column.

## Expected output
A Jira Kanban board containing seven sample tasks distributed across the workflow stages. The board should show pending, active and completed work.

## Result
The required Kanban workflow and sample task arrangement are documented. The live Jira board has not yet been created in this account: the connected Jira workspace currently exposes an existing project named **My Kanban Project**, and creating a separate project named **Task Management Board** is not available through the current Jira permissions. No existing project was modified without confirmation.

## Viva voce questions
**1. What is Kanban?**  
A visual workflow-management method that uses a board, columns and cards to show work status.

**2. What is a WIP limit?**  
The maximum number of work items allowed in a workflow column at one time.

**3. How does Kanban differ from Scrum?**  
Kanban uses continuous flow, whereas Scrum organizes work into fixed-length sprints.

**4. What are lead time and cycle time?**  
Lead time is the time from a request to delivery. Cycle time is the time from starting work to completion.

**5. Name two reports available on a Jira Kanban board.**  
Cumulative Flow Diagram and Control Chart.
