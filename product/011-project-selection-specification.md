# Project Selection Technical Specification

## Data Structures

```typescript
interface Project {
	id: string; // UUID v4
	name: string; // Unique, required
	teamMembers?: string[];
	currentIterationName: Iteration; // required
	lastAccessed?: string; // ISO date string
}

interface ProjectValidation {
	name: {
		required: true;
		unique: true;
		minLength: 1;
		maxLength: 100;
	};
	currentIterationName: {
		required: true;
		unique: false;
	};
}
```

## Features and Requirements

### 1. Project Creation

#### Required Fields

- Project Name (unique, required)
- Current Iteration (required)
- ID (auto-generated UUID v4)

#### Validation Rules

- Project name must be unique across all projects
- Project name cannot be empty
- Project name maximum length: 100 characters
- Auto-generated ID must be unique

### 2. Project Display

#### List View

- Projects sorted alphabetically by name
- Visual indicator for last accessed project
- Project card/list item shows:
  - Project name
  - Visual indicator if it was last accessed
  - Edit and delete actions

#### Quick Access

- Projects dropdown in header for quick switching
- Current project name displayed in header
- "Back to project list" navigation option

### 3. Project Management

#### Edit Functionality

- Allow editing of:
  - Project name (maintaining uniqueness)
  - Current iteration name

#### Delete Functionality

- Confirmation modal before deletion
- Remove all associated data from localStorage
- Redirect to project list after deletion if there are more, or to the project creation if there aren't any projects left

### 4. Storage and Data Integrity

#### Data Structure in localStorage

```typescript
{
  'projects': string[];  // Array of project IDs
  'project_${id}': Project;
  'lastAccessedProject': string;  // Project ID
}
```

#### Data Validation

```typescript
const validateProject = (project: unknown): Project => {
	const schema = z.object({
		id: z.string().uuid(),
		name: z.string().min(1).max(100),
		teamMembers: z.array(z.string()).optional(),
		currentIterationName: iterationSchema,
		lastAccessed: z.string().datetime().optional(),
	});

	return schema.parse(project);
};
```

#### Corruption Handling

1. Attempt to load project data
2. If validation fails:
   - Display error toast
   - Delete corrupted project data
   - Redirect to project creation
   - Log error details (development only)

### 5. State Management

#### Project Context

```typescript
interface ProjectContextValue {
	projects: Project[];
	currentProject: Project | null;
	lastAccessedProject: string | null;
	actions: {
		createProject: (project: Omit<Project, "id">) => void;
		updateProject: (project: Project) => void;
		deleteProject: (id: string) => void;
		selectProject: (id: string) => void;
	};
}
```

#### Actions

```typescript
type ProjectAction =
	| { type: "CREATE_PROJECT"; payload: Project }
	| { type: "UPDATE_PROJECT"; payload: Project }
	| { type: "DELETE_PROJECT"; payload: string }
	| { type: "SET_CURRENT_PROJECT"; payload: string }
	| { type: "SET_LAST_ACCESSED"; payload: string };
```

### 6. Navigation Flow

#### Routes

```typescript
"/projects"; // Project list
"/project/[id]"; // Project dashboard
"/project/[id]/new"; // New project creation
"/project/[id]/edit"; // Project editing
```

#### Navigation Rules

1. After project creation:
   - Redirect to `/project/[id]`
   - Mark as last accessed
2. After project selection:
   - Redirect to `/project/[id]`
   - Update last accessed timestamp
3. After project deletion:
   - Redirect to `/projects`
   - Clear last accessed if deleted project was last accessed

### 7. Error Handling

#### Validation Errors

```typescript
interface ProjectError {
	type: "VALIDATION" | "STORAGE" | "CORRUPTION";
	message: string;
	field?: string;
}
```

#### Error Scenarios

1. Name uniqueness violation
2. Storage quota exceeded
3. Data corruption
4. Invalid project data structure

#### Error Responses

1. Display error in toast notification
2. Show inline validation errors in forms
3. Provide recovery options where applicable
4. Log errors in development environment

### 8. UI Components

#### Project List

```typescript
interface ProjectListProps {
	projects: Project[];
	onSelect: (id: string) => void;
	onDelete: (id: string) => void;
	onEdit: (id: string) => void;
}
```

#### Project Quick Switch

```typescript
interface ProjectQuickSwitchProps {
	projects: Project[];
	currentProjectId: string;
	onSwitch: (id: string) => void;
}
```

### 9. Implementation Notes

1. **Performance Considerations**

   - Memoize sorted project list
   - Implement throttling for storage operations
   - Use windowing if project list grows large

2. **Storage Optimization**

   - Clean up orphaned project data
   - Implement storage quota monitoring
   - Compress project data if needed

3. **Development Guidelines**

   - Implement comprehensive error boundaries
   - Add detailed logging in development
   - Include data integrity checks

4. **Testing Requirements**
   - Validate unique name constraints
   - Test corruption recovery
   - Verify navigation flows
   - Test concurrent localStorage access
