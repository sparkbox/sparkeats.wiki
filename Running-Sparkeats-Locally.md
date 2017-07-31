# Building the Project
Prerequisites:
* Node

## Project Set-up
From the main project directory, run `npm install`. The project will compile to the `dist/` directory.

# Local Development
`npm run dev` will build and start up the project, watching all handlebars, data, styles, and webpack changes.

`npm test` will run all tests, including validation of all yaml data

# Deployment
Right now, the site deploys automatically to eats.seesparkbox.com through Heroku. In order to view the site, however, you will need to log in. The username and password are stored in 1Password.

# Conventions
Please style commit messages using the following guidelines:

Format of the commit message

`<type> (scope): <subject>
<additional details>`

First line cannot be longer than 70 characters. To add more details to a commit message, write them on another line.

Allowed types:
* feat (new feature)
* fix (bug fix)
* docs (changes to documentation)
* style (formatting, missing semi colons, etc; no code change)
* refactor (refactoring production code)
* test (adding missing tests, refactoring tests; no production code change)
* chore (updating grunt tasks etc; no production code change)
