# Technical Specifications

## Key Technical Principles

- Minimize JavaScript usage where CSS can handle the functionality
- Use container queries for responsive layouts instead of media queries
- Store dates in UTC, display in local time
- Leverage browser's local storage for all data persistence
- Component-level state management without external libraries
- Data Validation using Zod

## Tech Stack

- Frontend:
  - TypeScript
  - Next.js with App Router
  - Styling:
    - Primary: shadcn/ui with:
      - minimal CSS Modules
      - `default` style
      - `rsc` true
      - `tsx` true
      - `cssVariables` true
      - next-theme
    - No Tailwind!
    - Theme support: CSS light-dark() function
      ```css
      :root {
      	color-scheme: light dark;
      }
      body {
      	color: light-dark(#333b3c, #efefec);
      	background-color: light-dark(#efedea, #223a2c);
      }
      ```
    - Responsive Design: CSS Container Queries for component-level responsiveness
  - Shadcn/ui for components, with
  - Backend: None
- Storage: localStorage (see separate technical document for detailed analysis)
- State Management: React's built-in features and custom hooks only
- Data Persistence: Single iteration per project model
- Deployment: Vercel or Netlify (TBD)

## Storage

- Browser-based storage
- Data persistence across browser sessions
- Project-specific data separation

Key considerations

- Data structure complexity: We have nested data (projects, iterations, goals, updates, etc.)
- Storage size: localStorage is limited to ~5MB while IndexedDB has much higher limits
- Query needs: We'll need to query by project and iteration
- Performance: We need fast access for real-time updates during daily sessions

## Route Structure

```
/                   # Project selection
/project/[id]       # Project dashboard
/project/[id]/iteration  # Iteration management
```

## Project Structure

```
app/
  layout.tsx
  page.tsx (project selection)
  iteration/
    page.tsx
  project/
    [projectId]/
      layout.tsx (project context)
      page.tsx (daily view)
```

## Component Structure

Use CSS container queries instead of media queries to make components more reusable.
This allows to:

- Make components responsive to their container rather than viewport
- Reduce JS usage for responsive layouts
- Improve reusability

## State Management

Use a hooks-based approach:

- Custom hooks for IndexedDB/localStorage interactions
- React's useReducer for complex state
- URL state for project selection
- Local component state for UI elements

## User Interface

- Clean, intuitive design
- Responsive layout
- No authentication required

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Progressive Web App capabilities for offline access

## Performance

- Fast loading times (<2s initial load)
- Efficient local data management

## Data Security

- All data stored locally
- No server-side storage
- Data backup/export capabilities (future enhancement)

## Error handling

- Structured error types with severity levels
- Custom error boundary component to catch React rendering errors
- Toast notification system using shadcn/ui for user-facing errors
- Specific handlers for storage, validation, and state errors

Key error scenarios to handle:

- Storage quota exceeded
- Data corruption in localStorage
- JSON parsing errors
- Invalid date inputs
- Project/iteration state conflicts

### Implementation Notes

- All error handlers should be wrapped in try-catch blocks
- Use the error toast system for user-facing errors
- Implement error boundaries at key component boundaries
- Log errors for debugging (consider adding error tracking in the future)

## Data Validation Rules

- Date validation utilities
- Project and iteration data integrity checks
- Sanitization and type checking
- Key benefits of using Zod:
  - Runtime type safety
  - Automatic TypeScript type inference
  - Rich validation API
  - Composable schemas
  - Better error messages

### Implementation Notes

- Validate data before storage operations
- Implement sanitization for user inputs
- Perform date validations before storage operations
- Add type checking for all data structures

## Storage cleanup policies

- New iteration cleanup with configurable options
- Project deletion functionality
- Storage quota management
- Warning system for storage limits

### Implementation Notes

- Implement cleanup confirmations for destructive actions
- Add recovery mechanisms for failed cleanup operations
- Monitor storage usage and show warnings at 80% capacity
- Provide clear feedback for cleanup operations
