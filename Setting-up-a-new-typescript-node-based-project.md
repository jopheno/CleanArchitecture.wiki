# Initializing new node project

Using the following command will start the project configuration, you may use _-y_ option to use default configuration.  
`npm init`

Create a _.gitignore_ file in order to disable committing _node_modules_ and _dist_ folders that must not be included in version control.
* _node_modules_: is responsible for holding all the dependencies from the project, this folder can be really heavy on storage once it includes application binaries, change-logs, typescript as also javascript files, license information, minified and non-minified scripts versions etc.
* _dist_: will hold all typescript converted files (translated into javascript) and is basically the *build* folder of the project. Dist is short for distribution.

## Installing typescript

Install using node package control typescript and @types/node packets.

After installing typescript, a configuration file must be created in order to enable auto-translation of files.

```
{
  "compilerOptions": {
    "outDir": "./dist",
    "module": "commonjs",
    "target": "es2019",
    "esModuleInterop": true,
    "allowJs": true
  }
}
```

## ESLinter - Extension that will provide fixes and warnings based on code implementations and styling

After configuring typescript, it's optional - however common sense - to install a linter extension that will show syntax and fix common mistakes, as well as it will ensure that the code styling will be appropriated for the specification evaluated.

Please be sure that your IDE is compatible with the linter, and install the extension - on VSCode it's called ESLint.

And then, install the dependency using node package manager.
`npm i -D eslint`

In order to set it up, you must execute `eslint --init`, and answer some questions it will ask. This will generate a file named _.eslintrc.json_ (if json was selected).

It's possible to make the lint ignore some files (normally used to ignore node_modules and dist scripts), to do so, just create a file _.eslintignore_ and fill it up the same way as _.gitignore_.  


## Husky - Commit supervisor

This package will be responsible for evaluating if a commit is good enough to be made, evaluating code smells, and other custom evaluations.  
Husky can be configured to do whatever you want just before a commit is made, so if something goes wrong husky will notify and prevent commit to be made.

To install Husky is also really easy, and can be made through node package manager.

`npm i -D husky`

In order to configure husky, create a file _.huskyrc.json_ and include the following code in order to execute a linter for code smells.

```
{
  "hooks": {
    "pre-commit": "lint-staged"
  }
}
```

In order to evaluate only the staged files, you will use another lint dependency, the lint-staged (this will be configured to call eslint only for specific files).

So... `npm i -D lint-staged`

Create the configuration file _.lintstagedrc.json_ that will execute for typescript files the eslint. The option --fix will try to fix the code automatically.

```
{
  "*.ts": [
    "eslint 'src/**' --fix"
  ]
}
```

## Jest - Test framework for typescript and javascript

First install the jest dependency with node package manager.
`npm i -D jest @types/jest ts-jest`

After the installation, install _jest-cli_ globally in order to use jest command.

`npm i -g jest-cli`

Jest will also need a configuration file, however, this may be done simply by executing `jest --init`

* We want to use jest and the default test script
* There is no need to use typescript configuration file for jest
* Jest will be run in a node environment
* We would like to receive coverage reports
* v8 is the commonly used provider
* Please, clear mock calls and instances between every test

At _.eslintrc.json_ add to _env_ another item, **jest**.

```
  "env": {
    "browser": true,
    "es2021": true,
    "jest": true
  },
```

**OBS**: You can re-organize the file in order to make it easier to change configurations. You should use simple-quotes in order to be accepted by ESLint.

<details>
  <summary>Example test for tests purposes</summary>
```
describe('', () => {
  test('', () => {
    expect(1).toBe(1)
  })
```
</details>

### Optional

Install node _git-commit-msg-linter_ package in order apply some commit message rules in accordance with [Conventional Commits](https://www.conventionalcommits.org), some of the rules can be found just below:

<details>
  <summary>Some specifications</summary>
  
  The commit message should be structured as follows:
> {type}[optional scope]: {description}  
> [optional body]  
> [optional footer(s)]

  The commit contains the following structural elements, to communicate intent to the consumers of your library:

1. fix: a commit of the type fix patches a bug in your codebase (this correlates with PATCH in semantic versioning).
2. feat: a commit of the type feat introduces a new feature to the codebase (this correlates with MINOR in semantic versioning).
3. BREAKING CHANGE: a commit that has a footer BREAKING CHANGE:, or appends a ! after the type/scope, introduces a breaking API change (correlating with MAJOR in semantic versioning). A BREAKING CHANGE can be part of commits of any type.
4. types other than fix: and feat: are allowed, for example @commitlint/config-conventional (based on the the Angular convention) recommends build:, chore:, ci:, docs:, style:, refactor:, perf:, test:, and others.
5. footers other than BREAKING CHANGE: <description> may be provided and follow a convention similar to git trailer format.

Additional types are not mandated by the Conventional Commits specification, and have no implicit effect in semantic versioning (unless they include a BREAKING CHANGE). A scope may be provided to a commit’s type, to provide additional contextual information and is contained within parenthesis, e.g., feat(parser): add ability to parse arrays.

Source: https://www.conventionalcommits.org/en/v1.0.0/
</details>