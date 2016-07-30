
## How `urbanjs-tools` can help you?
> standard development stack out of the box

### Sets up development pipeline
- Offers commands to support regular [development phases](https://github.com/urbanjs/urbanjs-tools/wiki/3.1---How-to-start-new-project#use-the-given-npm-commands)
- Supports both [typescript](https://www.typescriptlang.org) and [javascript](http://vanilla-js.com) as sourcecode
    - Tasks transpile the sourcecode internally
- Solves common issues around transpilers & bundlers
    - Generates `sourcemap file` during the transpilation
    - Generates [declaration file](https://www.typescriptlang.org/docs/handbook/writing-declaration-files.html) from `typescript`
    - Transpiles `typescript` to ES5 even if async-await pattern is used
- Ensures that [common configuration](https://github.com/urbanjs/urbanjs-tools/wiki/3---Usage#globals) will be in sync between the tasks

### Prevents security vulnerabilities
- Checks for outdated packages
- Validates dependencies by using [nsp](https://www.npmjs.com/package/nsp) & [retire](https://www.npmjs.com/package/retire)

### Analyzes your code
- Introduces standard code style checkers with the most popular configuration
    - [eslint](http://eslint.org/) & [jscs](http://jscs.info/) with [airbnb](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) configuration
    - [tslint](https://palantir.github.io/tslint/) with [microsoft](https://github.com/Microsoft/tslint-microsoft-contrib) recommendation
- Validates file names
    - `param-case` by default
- Finds missing & unused dependencies