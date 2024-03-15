# Working with GitHub Projects

Our team uses GitHub Projects to manage our workflow effectively. This guide outlines how we use the board to track progress from the initial drafting of tickets to the final deployment of features or fixes.

## Workflow Overview

Our GitHub Projects board is divided into several columns to reflect the lifecycle of a ticket. Here’s how to use each column:

### 1. Backlog

- **Purpose**: All draft tickets are initially placed in the Backlog.
- **Action**: No direct action required. Tickets in this column are pending prioritization or further specification.

### 2. To Do

- **Purpose**: Contains tickets that are ready to be worked on.
- **Action**: You can take tickets from this column when you're ready to start a new task. Ensure you have no other tickets in progress.

### 3. In Progress

- **Purpose**: Indicates that work has started on a ticket.
- **Action**: When you begin working on a ticket from the To Do column, move it here. It's recommended to have only one ticket in progress per person to maintain focus.

### 4. Blocked

- **Purpose**: Shows tickets that cannot proceed due to external dependencies or issues.
- **Action**: If you're blocked and cannot continue with your ticket, move it to this column. Provide a comment explaining the reason and what's needed to proceed.

### 5. In Review

- **Purpose**: For tickets with completed work and an associated pull request (PR).
- **Action**: Once you create a PR for your ticket, move it here. This signals to reviewers that the work is ready to be checked.

### 6. Staging/Testing

- **Purpose**: Indicates that the ticket is deployed in a staging or test environment for final checks.
- **Action**: After a PR is approved and the changes are deployed to staging or testing, move your ticket to this column. It's crucial to monitor the ticket for any issues that arise during this phase.

### 7. Done/Deployed

- **Purpose**: Confirms that the work on the ticket is complete and the changes are live on production.
- **Action**: Once everything is tested and confirmed working in the production environment, move the ticket to this column. Celebrate your success!

## Best Practices

- Regularly update the status of your tickets to reflect real-time progress.
- Limit yourself to one In Progress ticket at a time to ensure focused and efficient work.
- Communicate clearly in ticket comments, especially when moving a ticket to the Blocked column. Detailing the issue can expedite resolution.
- Participate actively in the review process, both as a submitter and a reviewer, to maintain high-quality standards and a smooth workflow.

By following these guidelines, we can all contribute to a more organized and effective development process.
