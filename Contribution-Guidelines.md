# Pacu Contributions

Used Pacu and found something that could be improved? You're in luck! Contributions to Pacu are greatly appreciated.

Pacu is still in its early stages, and bug reports are essential to improving the project. Please submit it via [Pacu's issue tracker](https://github.com/RhinoSecurityLabs/pacu/issues/new?title=Briefly%20describe%20your%20idea%20or%20bug%20&body=Bug%20reports%3A%20please%20make%20sure%20to%20describe%20what%20happened%2C%20what%20you%20expected%20to%20happen%20instead%2C%20the%20steps%20that%20you%20took%20to%20trigger%20the%20bug%20(if%20any)%2C%20and%20provide%20any%20screenshots%20that%20you%20can.%20Error%20logs%20and%20sessions%20are%20also%20very%20helpful%2C%20but%20please%20make%20sure%20to%20remove%20any%20confidential%20information%20from%20them%20before%20upload.%0A%0AIdeas%20for%20new%20features%3A%20please%20provide%20as%20much%20detail%20as%20you%20can%2C%20including%20mockups%2C%20screenshots%2C%20pseduo-code%2C%20and%20most%20importantly%20why%20you%20think%20your%20idea%20would%20benefit%20Pacu.%0A%0ALastly%2C%20thank%20you%20-%20your%20contribution%20is%20appreciated!).

If you'd like to help make Pacu itself better than ever by submitting a pull request, read on.

## Git Flow
**master**

This branch is sacred, and should always have functional and correct code. If you do find any issues on while testing or reviewing the `master` branch, please submit an [issue](https://github.com/RhinoSecurityLabs/pacu/issues/new).

**dev**

Code in the `dev` branch doesn't have to be perfect, but it should be runnable. The `dev` branch is generally where new features or bugfixes are developed and tested, either as direct commits or within feature branches based off of `dev`.

**Feature Branches**

The dividing line between a branch-worthy feature and a direct-to-dev commit is generally a common-sense decision. A substantial feature should have its own branch, where "substantial" means something that involves a lot of code, multiple commits, or a significant amount of testing.

In general, developers are in charge of their own feature branch, and it's inconsiderate to push to another developer's feature branch without talking to them first. Developers self-manage their feature branches and merging is the responsibility of the developer.

**Hotfixes**

If possible, we want to avoid commits directly to master, but sometimes there will have no choice. Breaking bugs and security vulnerabilities good examples of things that need to be patched ASAP. Applying hotfixes should be done very carefully, and should always be verified as functional _before_ the merge.

**A Note on Testing**

No matter what branch code is pushed too, developers are responsible for writing runnable code. If a developer is unable to perform the necessary basic testing by themselves, they should ask for help, and follow up with testers to make sure everything is working. Feature branches are an exception. It is perfectly fine to have non-functional commits for others to review or work on, and it's only the pre-merge commit that should be tested. 

## Contributing Code

- Python code in Pacu should generally follow Python's style conventions, favoring readability and maintainability above all.
  - [flake8](https://github.com/PyCQA/flake8), a Python syntax and style linter, is a development dependency for Pacu, and its notifications should mostly be resolved before code contributions are accepted. A `.flake8` configuration file is included with Pacu and contains a small number of specific rules that flake8 will ignore during Pacu's early development, but which may or may not eventually be removed. Use good judgment (or even a code formatter, if you like!) when making code style decisions.
- Use descriptive commit messages. Shorter is usually, but not always, better. Consider the [50/72 rule](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) when writing commit messages.
- Pacu code should always use the BSD 3-clause license.


## Making pull requests

- Pull requests should be targeted at the *master branch*.
- Use a descriptive title.
- Write a description, and reference related issues in the description, as applicable.
- Respond to comments on pull requests, don't fire and forget.

# Submitting bug reports

- Report vulnerabilities in Pacu directly to us via email: pacu-beta@rhinosecuritylabs.com.
- If you have a feature request, an idea, or a bug to report, please [submit them here](https://github.com/RhinoSecurityLabs/pacu/issues/new?title=Briely%20describe%20your%20idea%20or%20bug%20&body=Bug%20reports%3A%20please%20make%20sure%20to%20describe%20what%20happened%2C%20what%20you%20expected%20to%20happen%20instead%2C%20the%20steps%20that%20you%20took%20to%20trigger%20the%20bug%20(if%20any)%2C%20and%20provide%20any%20screenshots%20that%20you%20can.%20Error%20logs%20and%20sessions%20are%20also%20very%20helpful%2C%20but%20please%20make%20sure%20to%20remove%20any%20confidential%20information%20from%20them%20before%20upload.%0A%0AIdeas%20for%20new%20features%3A%20please%20provide%20as%20much%20detail%20as%20you%20can%2C%20including%20mockups%2C%20screenshots%2C%20pseduo-code%2C%20and%20most%20importantly%20why%20you%20think%20your%20idea%20would%20benefit%20Pacu.%0A%0ALastly%2C%20thank%20you%20-%20your%20contribution%20is%20appreciated!). Please include a description sufficient to reproduce the bug you found, including tracebacks and reproduction steps, and check for other reports of your bug before filing a new bug report. Don't submit duplicates.