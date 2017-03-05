_PLEASE NOTE: This information is for Ignite 1.x. With the release of Ignite 2.0, this is no longer accurate. Read the CONTRIBUTING.md file in ./.github/ to learn more._

---

Contributing to Ignite helps the community be even better!   We put aside time to assist those in learning and advancing Ignite, because we know how important Open Source support is.

If you're eager to get started contributing, this is a great place to get reading!

## Cloning the Repo
**Note**: Before starting, make sure you are running Node version 5.1 or later. If you install the packages using an older version of Node, you may experience many errors because Node could not properly install the babel-react-native preset.

If you're using [`git-extras`](https://github.com/tj/git-extras) you can simply type: `$ git fork infinitered/ignite`

If you're not using `git-extras` do the following:

**Step 1:** [Fork](https://github.com/infinitered/ignite#fork-destination-box) this repo.

**Step 2:** Clone your fork to your local dev environment.
```shell
git clone git@github.com:<your_github>/ignite.git
```
**Step 3:** cd to the cloned repo:
```shell
$ cd ignite
```
**Step 4:** Add ignite upstream
```shell 
$ git remote add upstream git@github.com:infinitered/ignite.git
```

## Understanding Ignite Structure

#### Ignite is broken into 3 parts:
* The Application Template Base
* The CLI wrapper
* The Generator ([Yeoman](http://yeoman.io/generators/))

Each of these 3 parts work together to make Ignite!  Commands start at the CLI, and then (if needed) get handed off to the Generators, which (if needed) pull resources from the base.  The first 2 of these items are [NPM packages](https://docs.npmjs.com/how-npm-works/packages), and the last is a functioning testable app template.  Though most edits happen to the `ignite-base` template, we'll follow the code to identify the full Ignite process.

### 📂 The Ignite Command Line Interface - `ignite-cli` Folder
The Ignite CLI is starting point for any Ignite command.  All commands start here, and then get fed through to their designated generators/code.  The Ignite CLI is driven by a library called [commander](https://github.com/tj/commander.js), which ultimately powers the NPM module [react-native-ignite](https://www.npmjs.com/package/generator-react-native-ignite).  

Once a command has been checked for validity, the CLI will then either run the designated generator, OR run the non-generator code (things like update and doctor would fit this category).

To enforce that the CLI and the generators have parity, a `post-install` command has been placed in the `package.json` of the CLI.  This is why Generators should always be deployed before CLI NPM packages.
![postinstall for generators](http://i.imgur.com/tLjhAQk.png)

The CLI is found in it's ES6 form in the `src` folder.  It is transpiled to ES5 upon `npm publish` or `npm run compile`.

### 📂 The Ignite Generators - `ignite-generator` Folder
The Ignite generators folder is composed of [Yeoman](http://yeoman.io/generators/) generators.  If you're unfamiliar with the Yeoman lifecycle, you can review it on their website.  Each folder is a specified yeoman command.

These are called by the CLI, and result in copying templates and generating code in the user's project.  It is always possible to call a yeoman generators without the CLI if you are familiar with the `yo` command. 

Templates are kept outside the `src` folder, to follow the correct structure as templates should not be Babel compiled.  All generators are located in their ES6 form, inside the `src` folder.

When published, this code is the source of [generator-react-native-ignite](https://www.npmjs.com/package/generator-react-native-ignite).  The naming of this NPM package (starting with `generator`) is essential to yeoman, and that's why we have chosen to keep it separate from the CLI.

### 📂 Application Template Base - `ignite-base` Folder
If you want to advance the default project, this is where you start.  `ignite-base` is a React Native project that comprises all new Ignite projects.  You can run this project, and it should look very similar to any freshly ignited project (that used master).

The major difference is that whatever project you create will have a different name, and for that reason you'll see some `*.template` files lurking in this folder.  These files are used in a freshly ignited project, overwriting their non-template counterparts, so that they can have the correct name.  

For this reason you may see two files that serve the same purpose, like `package.json` and `package.json.template`.  `pacakge.json` is there so we can run `ignite-base`, but `package.json.template` is there so that when the file is copied, it has a nice template to read from.  Some CI processes like `fireDrill.sh` enforce the line-to-line equality between project files and their corresponding templates.  This helps us ensure that our generated projects match `ignite-base`.

> When performing a pull-request on `ignite-base` be mindful of running your project on all supported platforms, and passing the `fireDrill.sh` checks.  Tests must also pass.

