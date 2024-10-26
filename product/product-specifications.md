- [Product Overview](#product-overview)
- [Key Features](#key-features)
- [MVP Features](#mvp-features)
  - [Core Functionality](#core-functionality)
    - [**1. Project Selection**](#1-project-selection)
    - [**2. Sections setup**](#2-sections-setup)
    - [**3. Start a new iteration**](#3-start-a-new-iteration)
    - [**4. Date (and time) management**](#4-date-and-time-management)
  - [Main Sections](#main-sections)
    - [1. General Information](#1-general-information)
    - [2. Iteration Goals](#2-iteration-goals)
    - [3. Update focus points](#3-update-focus-points)
    - [4. Impediments](#4-impediments)
    - [5. Participants Section](#5-participants-section)
  - [Technical Specifications](#technical-specifications)
    - [Tech Stack](#tech-stack)
    - [Storage](#storage)
    - [User Interface](#user-interface)
    - [Browser Compatibility](#browser-compatibility)
    - [Performance](#performance)
    - [Data Security](#data-security)
- [Development Phases](#development-phases)
  - [Phase 1 (MVP)](#phase-1-mvp)
  - [Phase 2](#phase-2)
  - [Phase 3](#phase-3)
  - [**Success Metrics**](#success-metrics)
- [Future Enhancements Backlog](#future-enhancements-backlog)
  - [Data Management](#data-management)
  - [Integration Features](#integration-features)
  - [Enhanced Sprint Management](#enhanced-sprint-management)
  - [Additional Features](#additional-features)

---

# Product Overview

This is browser-based application designed to streamline and enhance the management of dailies or stand-up meetings. The application aims to help improve team communication, track iteration progress, and maintain focus on iteration goals, without requiring authentication, while storing data locally in the browser.

---

# Key Features

- Intuitive user interface with different sections: General Information, Iteration Goals, Update focus points, Impediments, and Participants
- All sections and their configs visible at once
- Each section is configurable to adapt to team-specific needs
- Real-time updates
- Responsive design for accessibility across devices
- Theme-able design (light-dark)
- Configuration and state persistent across browser sessions

---

# MVP Features

## Core Functionality

### **1. Project Selection**

- Ability to create and switch between different projects
- Project configurations stored separately
- No authentication required

### **2. Sections setup**

- Each section contains a display and a configuration areas, both visible all the time
- Configuration settings stored per project to support multiple projects
- Sections settings stored per project to support multiple projects

### **3. Start a new iteration**

- Functionality:
  - It’s triggered:
    - the first day after the end date of the current iteration or
    - when the application is started new and there’s no stored data from the app
  - It sets the Code freeze date
  - It sets the iteration end date
  - It sets the iteration name
- Display:
  - Modal, screen or route, with:
    - Configuration options from “General Information”
    - If there was a previous iteration:
      - A checked checkbox with a text that warns that the goals will be cleaned
      - An unchecked checkbox with a text that warns that the update focus points will be cleaned

### **4. Date (and time) management**

- Functionality
  - Date and time management should be based on UTC for storing that kind of data
- Display
  - Date and time bits of data should be transformed to local date and time

## Main Sections

### 1. General Information

Configures and displays the current iteration name and relevant dates

- Configuration Options:
  - Code freeze date picker
  - Iteration end date picker
  - Iteration name text field
- Display:
  - Shows the introduced Iteration name
  - Shows current iteration details:
    - Amount of days till code freeze
    - Amount of days left till iteration end
  - Persistent across browser sessions
- Functionality:
  - General information persists throughout the iteration
  - It sets the iteration name
  - It sets the Code freeze date
  - It sets the iteration end date
  - It calculates the amount of days left till code freeze in local date and time
  - It calculates the amount of days left till iteration end in local date and time

### 2. Iteration Goals

Configures and displays the current iteration goals

- Configuration options:
  - Initial input field
  - "Add Goal" button to add the introduced goal to the display list
- Display:
  - Shows the list of iteration goals as checkboxes
  - Shows a “cross” icon next to each goal to remove the goal
- Features:
  - Goals persist throughout the iteration
  - Goals completion state persist throughout the iteration
  - Goals can be removed from the list using the “cross” icon next to each goal
  - Text introduced in the input field can be added to the list of goals when clicking the “Add Goal” button
  - Checkbox for each Goal to mark as resolved
  - Visual distinction between resolved/unresolved blockers
  - Multiple goals support

### 3. Update focus points

Allows the Scrum Master to define the focus points of the team members for the daily

- Configuration options:
  - Input field for adding update focus point
  - "Add Update focus point" button to add the introduced update focus to the display list
- Display:
  - The list of “Update focus points”
  - Shows a “cross” icon next to each “Update focus” point to remove the update focus point
- Features:
  - Update focus points persist throughout the iteration
  - Update focus points can be removed from the list using the “cross” icon next to each update focus point
  - Text introduced in the input field can be added to the list of Update focus points when clicking the “Add Update focus points” button
  - Multiple Update focus points support

### 4. Impediments

Allows the Scrum Master to create a list of impediments exposed by participants during the Stand-up meeting

- Configuration Options:
  - Input field for adding blocker item
  - "Add Impediment" button
- Display:
  - Shows the list of blockers as checkboxes
  - Shows a “cross” icon next to each goal to remove the blocker
- Features:
  - Impediments persist throughout the iteration
  - Impediments completion state persist throughout the iteration
  - Blockers can be removed from the list using the “cross” icon next to each goal
  - Text introduced in the input field can be added to the list of Impediments focus points when clicking the “Add Impediment” button
  - Checkbox for each impediment to mark as resolved
  - Visual distinction between resolved/unresolved blockers
  - Multiple Impediments support

### 5. Participants Section

Displays the list of meeting participants

- Configuration options:
  - Text area for entering the team’s members name, comma separated
  - Team List: list of the team members as checkboxes
- Display:
  - List of participants as buttons
  - List of already spoken participants as buttons
- Features:
  - No attendance tracking
  - Team members persist always locally, not only throughout the iteration
  - Convert the comma separated list of names from the text-area to the Team List
  - Updating team members in the text-area updates the Team List and the list of participants. If a participant is removed from the text-area it is removed from every list
  - Checking team members in the Team List populates the List of participants
  - Clicking participants buttons in the “List of participants” or in the “List of already spoken participants” toggles the clicked participant to the alternative list

## Technical Specifications

### Tech Stack

- Frontend:
  - TypeScript
  - Next.js with App Router
  - CSS (with PostCSS) and CSS Modules where strictly required only. No Tailwind
  - Shadcn/ui for components, with
    - `default` style
    - `rsc` true
    - `tsx` true
    - `cssVariables` true
    - next-theme
- Backend: None
- Database: IndexedDB or localStorage (browser)
- Deployment: Vercel

### Storage

- Browser-based storage (specific implementation TBD)
- Data persistence across browser sessions
- Project-specific data separation

### User Interface

- Clean, intuitive design
- Responsive layout
- No authentication required

### Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Progressive Web App capabilities for offline access

### Performance

- Fast loading times (<2s initial load)
- Efficient local data management

### Data Security

- All data stored locally
- No server-side storage
- Data backup/export capabilities (future enhancement)

---

# Development Phases

## Phase 1 (MVP)

1. Core UI implementation
2. Local storage setup
3. Basic configuration functionality
4. All main sections implementation

## Phase 2

1. Integration with Azure DevOps
2. Integration with Jira
3. Sprint history tracking
4. Enhanced data management

## Phase 3

1. Advanced features from backlog
2. Performance optimisations
3. Additional user experience improvements

## **Success Metrics**

1. Reduced time spent in daily sessions
2. Improved tracking of sprint goals
3. Better blocker management
4. Enhanced team collaboration

---

# Future Enhancements Backlog

## Data Management

1. Iteration History
   - View past iterations
   - Archive old sprint data
   - Export/import functionality (format TBD)
2. Analytics features
   - Sprint metrics
   - Team velocity tracking

## Integration Features

1. Azure DevOps Integration
   - Pull work items
   - Display in separate section
   - Read-only integration
2. Jira Integration
   - Pull work items
   - Display in separate section
   - Read-only integration
3. Sprint metrics and reporting

## Enhanced Sprint Management

1. Sprint Goals Progress Tracking
   - Percentage complete tracking
   - Visual progress indicators
2. Advanced Data Organisation
   - Separate storage per iteration
   - Better data structuring
   - Search and filter capabilities

## Additional Features

1. Specific UI/UX design preferences
   1. Brand-able design (for projects and/or corporate integration)
2. Automated cleanup for new iterations
3. Meeting timer functionality
4. Remote participant status indicators (?)
5. Collaboration features (e.g., rooms, real-time updates, commenting)
6. Scalability expectations
7. Compliance and security requirements
