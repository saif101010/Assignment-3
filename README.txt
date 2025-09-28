MAD 307 Assignment 3 - Submission Package
=========================================

What this package contains (skeleton):
- package.json (version set to 0.2.0 as required)
- src/app/
  - app.component.html (includes <textarea> and <app-content-list> tag)
  - app.component.ts
  - app.module.ts
  - IContent.ts (interface)
  - content-list/ (component)
    - content-list.component.ts
    - content-list.component.html
    - content-list.component.css
  - content-list-item/ (component)
    - content-list-item.component.ts
    - content-list-item.component.html
    - content-list-item.component.css
- src/assets/ (placeholder image files img1.jpg..img4.jpg)
- README.txt (this file)
- Submission instructions below

How to use:
1. Place this folder inside an Angular workspace (for example inside a project generated with `ng new`).
2. Copy the src/app/* files into the Angular project's src/app/ directory and src/assets/* into src/assets/
3. Run `npm install` and `ng serve` inside your Angular workspace to view the app.
4. Ensure your package.json version is 0.2.0 in the project root (this package.json is included for reference).

Branch & commit guidance (per assignment):
- Create a branch off of Assignment 2 called `Assignment3` (or `Assignment-3`).
- Commit messages should be descriptive. Examples:
  - "chore: bump version to 0.2.0"
  - "feat(content-list): generate content-list and content-list-item components"
  - "feat(content-list): add sample IContent data and ngFor binding"
  - "style(content-item): add 2px border and odd/even background styles"

Files created based on the assignment prompt provided by the instructor.
