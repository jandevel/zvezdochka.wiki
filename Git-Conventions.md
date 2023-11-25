## Commit Message Guidelines

The header has a special format that includes a type, a scope and a subject:

`<type>(<scope>): <subject>`

### Type
Must be one of the following:

- `feat`: Adding a new feature
- `refactor`: Rewriting code (improving performance, ui, etc) without changing the functionality
- `fix`: Fixing a bug
- `build`: Changes to the build process, deployment, auxiliary tools and libraries
- `test`: Adding missing tests or correcting existing tests
- `chore`: Miscellaneous commits (e.g. formatting, modifying .gitignore, etc)

### Scope
The scope should be the name of the domain affected.

The following is the list of supported scopes:
- frontend
- backend
- database

### Subject
The subject contains a succinct description of the change:
- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end