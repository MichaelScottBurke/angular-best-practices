
# Angular CLI Cheat Sheet (v17)

## Workspace Setup
```bash
ng new my-app               # Create a new Angular app
ng add @angular/material    # Add Angular Material to your project
ng update                   # Check for updates to Angular and dependencies
```

## Generate Code
```bash
ng generate component my-component     # Create a new component
ng generate service my-service         # Create a new service
ng generate module my-module           # Create a new module
ng generate directive my-directive     # Create a new directive
ng generate pipe my-pipe               # Create a new pipe
ng generate guard my-guard             # Create a new route guard
```
> Tip: You can use shorthand like `ng g c my-component` for components.

## Serve & Build
```bash
ng serve                      # Run the app locally (default port 4200)
ng serve --port 4300          # Run on a custom port
ng build                      # Build the app for production
ng build --configuration=production  # Explicit production build
```

## Testing
```bash
ng test                       # Run unit tests via Karma
ng e2e                        # Run end-to-end tests (if configured)
```

## Routing & Modules
```bash
ng generate module my-module --routing  # Create a module with routing
```

## Linting & Formatting
```bash
ng lint                       # Run linting (if ESLint is configured)
```

## Other Useful Commands
```bash
ng version                    # Show Angular CLI version
ng config                     # View or set Angular config options
ng analytics off              # Disable usage analytics
```


## When to Run `npm install`

### For a New Project
After running:
```bash
ng new my-app
```
Angular CLI automatically installs dependencies. You only need to run `npm install` if you skipped the install step.

### For an Existing Project (e.g., cloned from GitHub)
Yes, run:
```bash
npm install
```
This installs all required packages listed in `package.json`.

### After Adding a New Dependency
If you add a package manually or run:
```bash
npm install some-package
```
Angular installs it and updates `package-lock.json`.

### After Pulling Changes That Affect Dependencies
If your team updated dependencies and you pulled those changes, run:
```bash
npm install
```
to sync your environment.
