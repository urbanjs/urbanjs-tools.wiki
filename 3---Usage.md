## Usage

`Urbanjs-tools` implements the necessary tools as gulp tasks. These can be enabled in your project as we have an [opt-in](https://github.com/urbanjs/urbanjs-tools/wiki/1---Concept#design-guidelines--principles) solution. You can do it in your `gulpfile.js`:

```
const gulp = require('gulp');
const tools = require('urbanjs-tools');

tools.initialize(gulp, {
  babel: true,
  checkDependencies: true,
  checkFileNames: true,
  conventionalChangelog: true,
  eslint: true,
  jsdoc: true,
  mocha: true,
  nsp: true,
  retire: true,
  tslint: true,
  webpack: true
}); 
```

After the initialize method call the enabled tasks are available on your gulp instance. Furthermore `urbanjs-tools` gives you presets. Presets are subsets of the enabled gulp tasks.

### Available tasks
- `babel` for transpiling the source code, the output will be generated to the `dist` folder  
- `jsdoc` for generating documentation based on the jsdoc comments, the documentation will be generated to the `help` folder
- `eslint` for linting the source code (JavaScript)
- `eslint:fix` for fixing linter errors
- `check-dependencies` - for finding outdated & unused dependencies  
- `check-file-names` - for validating the file names, default is `param-case`
- `conventional-changelog` - for updating CHANGELOG.md file based on commits
- `jsdoc` - for generating documentation based on JSDoc comments
- `mocha` - for running tests
- `mocha:watch` - for running tests continuously
- `nsp` - for finding vulnerabilities in the used packages
- `retire` - for finding vulnerabilities in the used packages
- `tslint` - for linting the source code (TypeScript)
- `tslint:fix` - for fixing linter errors
- `webpack` - for bundling the source code
- `webpack:watch` - for bundling the source code continuously

### Available presets
- `dist` (`webpack`, `babel`)
- `doc` (`jsdoc`)
- `changelog`: (`conventional-changelog`)
- `test` (`mocha`)
- `analyse` (`eslint`, `check-dependencies`, `check-file-names`, `nsp`, `retire`, `tslint`)
- `pre-commit` (`analyse`, `test`)
- `pre-release` (`pre-commit`, `doc`, `dist`, `changelog`)

**Note:**
Presets and tasks are simple gulp tasks. The preset abstraction helps you to improve the configuration level. You can overwrite/replace any of the tasks or presets in your project as you want.

### Defaults
All of the `tasks` have a configuration object which can be used to modify the behaviour. Defaults are configured based on these recommendations:
- source files are expected to be found in the `/src` folder
- test files are expected to be found in the `/src/tests` folder or under `/src` suffixed with `-tests.js` or `-tests.ts`
- `babel` uses `stage-0`, `babel-preset-es2015` and `babel-preset-react` presets extended with `babel-plugin-transform-decorators-legacy` plugin
- [airbnb](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) guidelines (eslint)

You don't need to bother to configure the tasks at all unless you would like to change any of the conditions above.

Please check [this](https://github.com/urbanjs/urbanjs-tools/wiki/3.3-How-to-configure-tasks) section for further information.

### Globals
There are common settings that are used by multiple tasks, these are called `globals` in `urbanjs-tools`. The following global settings are available:
- `babel`
- `typescript`
- `sourceFiles`

You can change these settings in your `gulpfile.js`:

```
const tools = require('urbanjs-tools');
tools.setGlobalConfiguration({
  sourceFiles: ['./lib/**'],
  babel: { /*...*/ },
  typescript: {/*...*/}
});
```

Please check [this](https://github.com/urbanjs/urbanjs-tools/wiki/3.4-How-to-use-globals) section for further information.
