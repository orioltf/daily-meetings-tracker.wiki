# Roadmap

This document outlines the planned features and enhancements for the Daily Stand-up Meetings application. The roadmap is organized into key development areas, with features prioritized based on user needs and technical dependencies. Each section represents a major focus area for development, with specific features and improvements listed in approximate implementation order.

Key development areas:

- Data Management: Improving storage, history tracking, and analytics
- Integration Features: Adding external tool connectivity
- Enhanced Iteration Management: Advanced sprint and goal tracking
- Enhanced Project Management: Additional project metadata and organization

The roadmap is flexible and will be adjusted based on user feedback and changing requirements. Features may be reprioritized or modified as the application evolves.

## Data Management

1. Iteration History per project
   - View past iterations
   - Archive old sprint data
   - Export/import functionality (format TBD)
2. Analytics features
   - Sprint metrics
   - Team velocity tracking
3. Optimistic updates for better UX
4. Batch operations to reduce storage writes
5. Migration utilities for future schema changes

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
4. Concurrent tab access: changes made in one tab be immediately reflected in other open tabs

## Enhanced Iteration Management

1. Sprint Goals Progress Tracking
   - Percentage complete tracking
   - Visual progress indicators
2. Advanced Data Organisation
   - Separate storage per iteration
   - Better data structuring
   - Search and filter capabilities
3. Transitions for participant list movements
4. Add "Duration length" to the Iteration configuration as a possibility to calculate the end date of the iteration
5. Add support for data export before cleanup
6. Implement batch cleanup operations
7. Add data migration support for schema changes
8. Consider implementing automatic data compression

## Enhanced Project Management

1. Add additional Fields to the project:
   - ID (auto-generated)
   - Name (string)
   - Code (string)
   - Client (string)
   - Current iteration (string)
2. Show the current iteration status for each project in the list
3. Add option to archive projects
4. Give users the option to sort projects by different options: alphabetically, last accessed, creation date
5. Maintain a history of recently accessed projects
6. Handle corrupted project data by offering to duplicate an existing project (TBD how)

## UX features

1. Specific UI/UX design preferences
   1. Brand-able design (for projects and/or corporate integration)
2. Add undo/redo functionality

## Additional Features

1. Automated cleanup for new iterations
2. Meeting timer functionality
3. Remote participant status indicators (?)
4. Collaboration features (e.g., rooms, real-time updates, commenting)
5. Scalability expectations
6. Compliance and security requirements
7. Storage optimization and cleanup strategies
8. PWA support
