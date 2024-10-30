# Technical Specifications

This technical specification outlines the architecture, technology choices, and implementation guidelines for the Daily Stand-up Meetings application. The application is designed as a browser-based tool for managing daily stand-up meetings, with a focus on reliability, type safety, and progressive enhancement.

Key aspects covered in this specification:

- Architecture principles and decisions
- Technology stack and dependencies
- State management approach
- Data persistence strategy
- UI/UX implementation guidelines
- Error handling and validation
- Testing requirements

The specification serves as the primary reference for development, ensuring consistency across the codebase and alignment with the project's technical goals.

## Architecture Principles

- Browser-only application
- No external dependencies for state management
- Type-safe throughout
- Progressive enhancement

## Tech Stack

1. Core Technologies

   - Next.js with App Router
   - TypeScript
   - React Server Components

2. UI Framework

   - Radix UI or Mantine (TBD)
   - CSS Modules for styling
   - Container queries for responsiveness

3. Data Management
   - localStorage for persistence
   - React Context for state
   - Zod for validation
   - UTC dates for consistency, display in local time
   - Version tracking for future migrations

## Key Technical Principles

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

#### Proposal for schemas and Zod validation

```ts
import { z } from "zod";

// Base schemas for common fields
const idSchema = z.string().uuid();
const dateSchema = z.string().datetime();
const nameSchema = z.string().min(1).max(100);

// Schema for items with completion status
const completableItemSchema = z.object({
	id: idSchema,
	text: z.string().min(1),
	completed: z.boolean(),
});

// Schema for update points
const updatePointSchema = z.object({
	id: idSchema,
	text: z.string().min(1),
});

// Schema for participants
const participantSchema = z.object({
	name: z.string().min(1),
	hasSpoken: z.boolean(),
});

// Schema for iterations
const iterationSchema = z
	.object({
		name: nameSchema,
		codeFreezeDate: dateSchema,
		endDate: dateSchema,
		goals: z.array(completableItemSchema),
		updatePoints: z.array(updatePointSchema),
		impediments: z.array(completableItemSchema).optional(),
		participants: z.array(participantSchema).optional(),
	})
	.refine((data) => new Date(data.codeFreezeDate) < new Date(data.endDate), {
		message: "Code freeze date must be before iteration end date",
		path: ["codeFreezeDate"],
	});

// Schema for projects
const projectSchema = z.object({
	id: idSchema,
	name: nameSchema,
	teamMembers: z.array(z.string().min(1)),
	currentIteration: iterationSchema.optional(),
});

// Type inference
export type Project = z.infer<typeof projectSchema>;
export type Iteration = z.infer<typeof iterationSchema>;
export type CompletableItem = z.infer<typeof completableItemSchema>;
export type UpdatePoint = z.infer<typeof updatePointSchema>;
export type Participant = z.infer<typeof participantSchema>;

// Validation utilities
export const validateProject = (data: unknown) => {
	return projectSchema.safeParse(data);
};

export const validateIteration = (data: unknown) => {
	return iterationSchema.safeParse(data);
};

// Partial validation schemas for updates
export const partialProjectSchema = projectSchema.partial();
export const partialIterationSchema = iterationSchema.partial();

// Validation utilities for partial updates
export const validatePartialProject = (data: unknown) => {
	return partialProjectSchema.safeParse(data);
};

export const validatePartialIteration = (data: unknown) => {
	return partialIterationSchema.safeParse(data);
};

// Custom validation hooks
export const useProjectValidation = () => {
	const validateNewProject = (data: unknown) => {
		const result = validateProject(data);
		if (!result.success) {
			const errors = result.error.errors.map((err) => ({
				path: err.path.join("."),
				message: err.message,
			}));
			return { success: false, errors };
		}
		return { success: true, data: result.data };
	};

	const validateProjectUpdate = (data: unknown) => {
		const result = validatePartialProject(data);
		if (!result.success) {
			const errors = result.error.errors.map((err) => ({
				path: err.path.join("."),
				message: err.message,
			}));
			return { success: false, errors };
		}
		return { success: true, data: result.data };
	};

	return { validateNewProject, validateProjectUpdate };
};

// Storage validation wrapper
export const createValidatedStorage = () => {
	const MAX_STORAGE_SIZE = 4 * 1024 * 1024; // 4MB safe limit

	const checkStorageQuota = () => {
		let totalSize = 0;
		for (let key in localStorage) {
			if (localStorage.hasOwnProperty(key)) {
				totalSize += localStorage[key].length * 2; // UTF-16 characters = 2 bytes
			}
		}
		return {
			size: totalSize,
			percentUsed: (totalSize / MAX_STORAGE_SIZE) * 100,
			isNearLimit: totalSize > MAX_STORAGE_SIZE * 0.8,
		};
	};

	const setItem = async <T extends keyof StorageSchemas>(
		key: T,
		value: unknown
	): Promise<void> => {
		const schema = storageSchemas[key];
		const result = schema.safeParse(value);

		if (!result.success) {
			throw new Error(`Invalid data for ${key}: ${result.error.message}`);
		}

		const serialized = JSON.stringify(result.data);
		const quota = checkStorageQuota();

		if (quota.isNearLimit) {
			throw new Error(
				`Storage quota nearly exceeded (${quota.percentUsed.toFixed(1)}% used)`
			);
		}

		localStorage.setItem(key, serialized);
	};

	const getItem = <T extends keyof StorageSchemas>(
		key: T
	): z.infer<StorageSchemas[T]> | null => {
		const data = localStorage.getItem(key);
		if (!data) return null;

		const schema = storageSchemas[key];
		const parsed = JSON.parse(data);
		const result = schema.safeParse(parsed);

		if (!result.success) {
			console.error(`Invalid data in storage for ${key}:`, result.error);
			return null;
		}

		return result.data;
	};

	const queryProjects = (
		predicate: (project: Project) => boolean
	): Project[] => {
		const projects = getItem("projects") || [];
		return Array.isArray(projects) ? projects.filter(predicate) : [];
	};

	const getCurrentIteration = (projectId: string) => {
		const project = queryProjects((p) => p.id === projectId)[0];
		return project?.currentIteration || null;
	};

	return {
		setItem,
		getItem,
		checkStorageQuota,
		queryProjects,
		getCurrentIteration,
	};
};

// Add backup/export utility
export const createStorageExport = () => {
	return {
		exportData: () => {
			const projects = localStorage.getItem("projects");
			const settings = localStorage.getItem("settings");

			return {
				version: "1.0",
				timestamp: new Date().toISOString(),
				data: {
					projects: projects ? JSON.parse(projects) : null,
					settings: settings ? JSON.parse(settings) : null,
				},
			};
		},

		importData: async (importData: unknown) => {
			// Add validation for import data structure
			const importSchema = z.object({
				version: z.string(),
				timestamp: z.string().datetime(),
				data: z.object({
					projects: projectSchema.nullable(),
					settings: storageSchemas.settings.nullable(),
				}),
			});

			const result = importSchema.safeParse(importData);
			if (!result.success) {
				throw new Error("Invalid import data format");
			}

			// Implement actual import logic
			// ...
		},
	};
};

// Example usage with error handling
export const useValidatedStorage = () => {
	const storage = createValidatedStorage();

	const safeSetItem = async <T extends keyof StorageSchemas>(
		key: T,
		value: unknown
	) => {
		try {
			await storage.setItem(key, value);
			return { success: true };
		} catch (error) {
			if (error instanceof z.ZodError) {
				return {
					success: false,
					errors: error.errors.map((err) => ({
						path: err.path.join("."),
						message: err.message,
					})),
				};
			}
			throw error;
		}
	};

	const safeGetItem = <T extends keyof StorageSchemas>(key: T) => {
		try {
			const data = storage.getItem(key);
			return { success: true, data };
		} catch (error) {
			if (error instanceof z.ZodError) {
				return {
					success: false,
					errors: error.errors.map((err) => ({
						path: err.path.join("."),
						message: err.message,
					})),
				};
			}
			throw error;
		}
	};

	return { safeSetItem, safeGetItem };
};

// Storage schemas type mapping
type StorageSchemas = {
	projects: z.ZodArray<typeof projectSchema>; // Change to array type
	settings: z.ZodObject<{
		theme: z.ZodEnum<["light", "dark"]>;
		lastActiveProject: z.ZodString;
		storageVersion: z.ZodString; // Add version tracking
	}>;
};

const storageSchemas: StorageSchemas = {
	projects: z.array(projectSchema), // Enforce array type
	settings: z.object({
		theme: z.enum(["light", "dark"]),
		lastActiveProject: z.string().optional(),
		storageVersion: z.string().default("1.0"),
	}),
};

// Add a more developer-friendly hook
export const useProjects = () => {
	const storage = useValidatedStorage();

	return {
		getAllProjects: () => storage.safeGetItem("projects"),
		getProjectById: (id: string) =>
			storage.queryProjects((p) => p.id === projectId)[0] || null,
		getCurrentIteration: (projectId: string) =>
			storage.getCurrentIteration(projectId),

		// Add atomic update operations
		updateProject: async (projectId: string, updates: Partial<Project>) => {
			const projects = storage.getItem("projects") || [];
			const updatedProjects = projects.map((p) =>
				p.id === projectId ? { ...p, ...updates } : p
			);
			return storage.safeSetItem("projects", updatedProjects);
		},

		// Add error-safe operations
		safeDeleteProject: async (projectId: string) => {
			try {
				const projects = storage.getItem("projects") || [];
				const updatedProjects = projects.filter((p) => p.id !== projectId);
				return storage.safeSetItem("projects", updatedProjects);
			} catch (error) {
				console.error("Failed to delete project:", error);
				return { success: false, error };
			}
		},
	};
};

// Add type-safe error handling
export type StorageError = {
	type: "QUOTA_EXCEEDED" | "VALIDATION_ERROR" | "PARSE_ERROR";
	message: string;
	details?: unknown;
};

// Add error utilities
export const createStorageError = (
	type: StorageError["type"],
	message: string,
	details?: unknown
): StorageError => ({
	type,
	message,
	details,
});
```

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
