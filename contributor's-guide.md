# Contributor's Guide

This page collects guidelines for contributing to `refund`.

## General procedure

### for anybody not in the `refunders` group:

* please create a fork of the repository and check out a new branch off of `\devel` to work on
* modify the `recipients` lines in https://github.com/refunders/refund/blob/devel/.travis.yml so **you** get the report from TravisCI about the success of `R CMD check`, not Rayman or Fabian.
*  once you're satisfied with your changes and `R CMD check` passes, please create a pull request without the changed `.travis.yml` file
* please remember to use Github's issue tracker -- if your changes are related to an issue there, please reference the issue in your commit messages / in the description of your pull request, see [here](https://help.github.com/articles/closing-issues-via-commit-messages/). 

### for `refunders` group members developing new features:

* open a new branch from branch `/devel` 
* modify the `recipients` lines in https://github.com/refunders/refund/blob/devel/.travis.yml so **you** get the report from TravisCI about the success of `R CMD check`, not Rayman or Fabian.
*  once you're satisfied with your changes and `R CMD check` passes, merge your changes back into `/devel` and then revert the induced changes in the `.travis.yml` file (sorry, automating this surpasses my Git skills)
* please remember to use Github's issue tracker -- if your changes are related to an issue there, please reference the issue in your commit messages, see [here](https://help.github.com/articles/closing-issues-via-commit-messages/). You can also reference/describe commits in the discussion, see [here](https://help.github.com/articles/autolinked-references-and-urls/#commit-shas).

### for `refunders` group members fixing bugs:

* same as above, except that bug fixes should be merged into both `/master` and `/devel`. Especially for changes to `/master`, it's critical to make sure that R CMD check passes with your changes **before** pushing your changes to the remote. If that doesn't work out for you, create a pull request from your modified branch and let the other team members help you.


## Coding standards

We don't really have a lot of those at the moment, so please use your common sense and good taste. 
In order to contribute successfully, you must have a basic understanding of Git and Github (local and remote repositories, forks, branches, pull requests, issue tracking, etc..)  and R package structure. Every commit that is pushed to the remote repository triggers R CMD check performed on the preceding, current and development versions of R on Travis CI. If any of those fail, read the error messages carefully and fix them before merging anything into `/devel` or `/master` or issuing a pull request.

### Rules:

1. We use `roxygen2` for documentation. Do not write `.Rd` files manually.
2. We use `testthat` for testing. If you add new functionality, you must write tests for that functionality as well.

### Recommendations:

1. Take a good look at existing functionality in `refund` before implementing new features or functions and aim for argument names and function behavior that are as similar as possible to the stuff we already have.
2. Try to avoid adding new external dependencies -- `refund` imports a **lot** of other packages as it is, we do not want this list to become even longer. More dependencies mean more difficult maintenance, longer `R CMD check` times on Travis CI
