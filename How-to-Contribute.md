
# Contributing to Bot Builder
There are many ways to contribute to the Bot Builder SDK V4 project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

## Contributing code
Before you contribute to Bot Builder, make sure you read the [Contributer License Agreement](Contributer-License-Agreement) (CLA). 

To contribute code you will need to [build the sdk](Building-the-SDK)

### Work Branches
Even if you have push rights on the Microsoft/BotBuilder-python repository, you should work of a personal fork and create feature branches as needed. This keeps the main repository clean and your personal workflow cruft out of sight.

### Submitting a Pull Request (PR)
Before you submit your Pull Request (PR) consider the following guidelines:

1. Search [GitHub](https://github.com/Microsoft/botbuilder-python/pulls) for an open or closed PR
  that relates to your submission. You don't want to duplicate effort.
1. Please agree to our [Contributor License Agreement (CLA)](#https://cla.microsoft.com) before sending PRs.
  We cannot accept code without this.
1. Fork the Microsoft/botbuilder-python repo.
1. Make your changes in a new git branch:

     ```shell
     git checkout -b my-fix-branch master
     ```

1. Create your patch, **including appropriate test cases**.
1. Run the full test suite by running `pytest`.
1. Make sure you follow the Black code format by:
     ```shell
     pip install black
     black libraries
     ```
1. Make sure the linter don't throw any errors.
     ```shell
     pip install pylint
     pylint --rcfile=.pylintrc libraries
     ```
1. Commit your changes using a descriptive commit message.

     ```shell
     git commit -a
     ```
    Note: the optional commit `-a` command line option will automatically "add" and "rm" edited files.

1. Push your branch to GitHub:

    ```shell
    git push origin my-fix-branch
    ```

1. In GitHub, send a pull request to `botbuilder-python:master`.
* If we suggest changes then:
  * Make the required updates.
  * Re-run the full test suites to ensure tests are still passing.
  * Rebase your branch and force push to your GitHub repository (this will update your Pull Request):

    ```shell
    git rebase master -i
    git push -f
    ```

That's it! Thank you for your contribution!

#### After your pull request is merged

After your pull request is merged, you can safely delete your branch and pull the changes
from the main (upstream) repository:

* Delete the remote branch on GitHub either through the GitHub web UI or your local shell as follows:

    ```shell
    git push origin --delete my-fix-branch
    ```

* Check out the master branch:

    ```shell
    git checkout master -f
    ```

* Delete the local branch:

    ```shell
    git branch -D my-fix-branch
    ```

* Update your master with the latest upstream version:

    ```shell
    git pull --ff upstream master
    ```

### Contributor License Agreement (CLA)
Before we can accept a pull request from you, you'll need to sign a [Contributer License Agreement](Contributer-License-Agreement) (CLA). It is an automated process and you only need to do it once.

To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our Coding Guidelines and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.

## Reporting Security Issues
Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) at secure@microsoft.com. You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be found in the Security TechCenter.