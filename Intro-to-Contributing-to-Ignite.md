Contributing to Ignite helps the community be even better!   We put aside time to assist those in learning and advancing Ignite, because we know how important Open Source support is.

If you're eager to get started contributing, this is a great place to get reading!

## Cloning the Repo
If you're using [`git-extras`](https://github.com/tj/git-extras) you can simply type: `$ git fork infinitered/ignite`

If you're not using `git-extras`, you can do this manually by clicking the [Fork](https://github.com/infinitered/ignite#fork-destination-box) button on Ignite, and then doing the following:
```shell
git clone git@github.com:<your_github>/ignite.git
cd ignite
git remote add upstream git@github.com:infinitered/ignite.git
```

## The Ignite Folder Structure

#### Ignite is broken into 3 parts:
* The Application Template Base
* The CLI wrapper
* The Generator (Yeoman)

Each of these 3 parts work together to make Ignite!  2 of these items are [NPM packages](https://docs.npmjs.com/how-npm-works/packages), and 1 is a functioning testable app template.

### 📂 Application Template Base - `ignite-base` Folder
If you want to advance the default project, this is where you start.  `ignite-base` is a React Native project that comprises all new Ignite projects.  You can run this project, and it should look very similar to any freshly ignited project (that used master).

The major difference is that whatever project you create will have a different name, and for that reason you'll see some `*.template` files lurking in this folder.  These files are used in a freshly ignited project, overwriting their non-template counterparts, so that they can have the correct name.  

For this reason you may see two files that serve the same purpose, like `package.json` and `package.json.template`.  `pacakge.json` is there so we can run `ignite-base`, but `package.json.template` is there so that when the file is copied, it has a nice template to read from.  Some CI processes like `fireDrill.sh` enforce the line-to-line equality between project files and their corresponding templates.  This helps us ensure that our generated projects match `ignite-base`.

> When performing a pull-request on `ignite-base` be mindful of running your project on all supported platforms, and passing the `fireDrill.sh` checks.  Tests must also pass.

### 📂 The Ignite CLI - `ignite-cli` Folder

### 📂 The Ignite Generators - `ignite-generator` Folder

