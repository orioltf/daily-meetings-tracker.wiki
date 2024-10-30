# Daily meetings tracker wiki

Welcome to the daily-meetings-tracker wiki!

Here is an overview from this wiki's organization:

```
src/
  types/
    project.ts       # Source of truth for Project interfaces
    iteration.ts     # Source of truth for Iteration interfaces
    validation.ts    # Zod schemas and validation types
    errors.ts        # Error types and handling
    storage.ts       # Storage types and interfaces

docs/
  specifications/
    010-product-overview            # High-level product overview
    011-project-specifications      # Project management features
    012-iteration-specifications    # Iteration management features
    020-technical-specifications    # Tech stack, architecture decisions
    021-storage-specifications      # Storage approach
    022-state-management         # State management approach
    023-data-structure          # Data structure and types
    030-development-phases      # Development phases and roadmap
    040-ui-components           # UI/UX guidelines and component specs
```

## Next steps

### Specifications

- [x] Add a detailed storage analysis (IndexedDB vs localStorage)
- [x] Do a State management technical specification
- [ ] Focus on any specific section to detail further
- [ ] Add accessibility specifications

### Business logic

- [ ] Add more specific error handling cases?
- [ ] Add more specific validation rules for any of the schemas?
- [ ] Create additional utility functions for common validation scenarios?
- [ ] Add examples of integration with form handling?

### Components

- [ ] Do a complete directory structure
- [ ] Create the initial React component structure based on this specification
