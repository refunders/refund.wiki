# Contributor's Guide

This page collects guidelines for contributing to `refund`.

## General procedure

### for anybody not in the `refunders` group:

* please create your own fork of the repo and create a new branch off of `\devel` that contains your commits
* modify the `recipients` lines in https://github.com/refunders/refund/blob/devel/.travis.yml so **you** get the report from TravisCI about the success of `R CMD check`, not Rayman or Fabian.
*  once you're satisfied with your changes and `R CMD check` passes, create a pull request without the changed `.travis.yml` file

### for `refunders` group members developing new features:

* open a new branch from branch `/devel` 
* modify the `recipients` lines in https://github.com/refunders/refund/blob/devel/.travis.yml so **you** get the report from TravisCI about the success of `R CMD check`, not Rayman or Fabian.
*  once you're satisfied with your changes and `R CMD check` passes, merge your changes back into `/devel` and then revert the induced changes in the `.travis.yml` file (sorry, automating this surpasses my Git skills)
* please remember to use Github's issue tracker -- if your changes are related to an issue there, please reference the issue in your commit messages, see [here](https://help.github.com/articles/closing-issues-via-commit-messages/). You can also reference/describe commits in the discussion, see [here](https://help.github.com/articles/autolinked-references-and-urls/#commit-shas).

### for `refunders` group members fixing bugs:

* same as above, except that bug fixes should be merged into both `/master` and `/devel`. Especially for changes to `/master`, it's critical to make sure that R CMD check passes with your changes **before** pushing your changes to the remote. If that doesn't work out for you, create a pull request (see below) from your modified branch and let the other team members help you.


