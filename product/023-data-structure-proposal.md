# Data structure proposal

This document outlines the data structure design for the Daily Stand-up Meetings application. The application uses a hierarchical data model centered around Projects and Iterations. Each Project contains a single active Iteration, and each Iteration contains collections of Goals, Update Points, Impediments and Participants.

The data structures are designed with the following principles:

- Type safety through TypeScript interfaces
- Data validation using Zod schemas
- Efficient storage in localStorage
- Clear relationships between entities

Below are the detailed specifications for each data structure:

1. Project

| Field            | Type      | Description                    |
| ---------------- | --------- | ------------------------------ |
| id               | string    | UUID v4                        |
| name             | string    | Unique, max 100 chars          |
| teamMembers      | string[]  | Optional, populated through UI |
| currentIteration | Iteration | The active iteration           |
| lastAccessed     | string    | ISO date string                |

2. Iteration

| Field          | Type                     | Description                             |
| -------------- | ------------------------ | --------------------------------------- |
| id             | string                   | UUID v4                                 |
| name           | string                   | The name of the iteration               |
| codeFreezeDate | string                   | UTC ISO string                          |
| endDate        | string                   | UTC ISO string                          |
| goals          | Iteration.Goals[]        | Optional, Array of iteration goals      |
| updatePoints   | Iteration.UpdatePoints[] | Optional, Array of daily updates        |
| impediments    | Iteration.Impediments[]  | Optional, Array of blockers/impediments |
| participants   | Iteration.Participants[] | Optional, Array of meeting participants |

2.1 Iteration Goals

| Field     | Type    | Description                    |
| --------- | ------- | ------------------------------ |
| id        | string  | UUID v4                        |
| text      | string  | A Goal description             |
| completed | boolean | If it has been achieved or not |

2.2 Iteration Update Points

| Field | Type   | Description                |
| ----- | ------ | -------------------------- |
| id    | string | UUID v4                    |
| text  | string | A daily update description |

2.3 Iteration Impediments

| Field | Type   | Description                      |
| ----- | ------ | -------------------------------- |
| id    | string | UUID v4                          |
| text  | string | A blocker/impediment description |

2.4 Iteration Participants

| Field     | Type    | Description |
| --------- | ------- | ----------- |
| name      | string  |             |
| hasSpoken | boolean |             |
