## Building the Project

### Prerequisites:
- [Node.js](https://nodejs.org/en/)
- [Homebrew and MySQL](https://gist.github.com/nrollr/3f57fc15ded7dddddcc4e82fe137b58e)

## Project Set-up

1. `npm install sails -g` to install Sails.js.

2. `npm install` to install project dependencies.

3. `brew services start mysql` to start the Homebrew MySQL service. If this doesn't work see the Homebrew and MySQL prerequisite to make sure that Homebrew and MySQL are installed.

4. Download a MySQL client like to connect to the database. Here are some options:

- [MySQL Workbench](https://www.mysql.com/products/workbench/)
- [pgAdmin](https://www.pgadmin.org)
- [TablePlus](https://tableplus.com/)

5. Connect to the development database in Sequel Pro by entering the following connection details and clicking connect.
- Name: `127.0.0.1`
- Host: `127.0.0.1`
- Username: `MyUsername` e.g. `sparkuser`
- Password: `MyPassword` e.g. `sparkuser` (Optional for local development)
- Database: `sparkeats`

## Seeding data
To propagate data in your database, assign an environmental variable of `CLEARDB_DATABASE_URL` to the URL of your local development database. For example, if you have a username of `MyUsername` and a password of `MyPassword`, your `.env` might contain the following:

`CLEARDB_DATABASE_URL=mysql://MyUsername:MyPassword@localhost:3306/sparkeats` (Omit `:MyPassword` if not using a password`.

To seed the data, first download the migrate CLI by running `npm install knex -g`. Once installed, run `knex migrate:latest` to seed the data.

## Local Development
`npm run dev` will build the project locally.

## Basic auth

- Create a `/.env` folder.
- Copy the environment variables from `.env.example` to set a basic access authentication username and password for development.

## Deployment
Right now, the site deploys automatically to eats.seesparkbox.com through Heroku. In order to view the site, however, you will need to log in. The username and password are stored in 1Password.

## Conventions
Please style commit messages using the following guidelines:

Format of the commit message

`<type> (scope): <subject>
<additional details>`

First line cannot be longer than 70 characters. To add more details to a commit message, write them on another line.

Allowed types:
- feat (new feature)
- fix (bug fix)
- docs (changes to documentation)
- style (formatting, missing semi colons, etc; no code change)
- refactor (refactoring production code)
- test (adding missing tests, refactoring tests; no production code change)
- chore (updating grunt tasks etc; no production code change)
