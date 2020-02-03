# Guide to using Git on the DE Africa Sandbox <img align="right" src="https://github.com/digitalearthafrica/deafrica-sandbox-notebooks/blob/master/Supplementary_data/DE_Africa_Logo_Stacked_RGB_small.jpg">

## Setup
On launch, the sandbox is pre-populated with notebooks from the `deafrica-sandbox-notebooks` repo.
Specifically, with copies of the notebooks on the master branch of the repo.
However, for development and review, you'll need your own copy of the `deafrica-sandbox-notebooks` repo that won't be overwritten by the sandbox's launch behavior.

To get your own copy of the repository:
1. Open a terminal from the JupyterLab Launcher (click the "+" New Launcher button on the top-left of JupyterLab, then click "Other > Terminal")
2. Make a new directory to work in by typing:

    `mkdir dev`

3. You should see the `dev` directory appear in the file structure. Enter the new directory by typing:

    `cd dev`

4. Clone the notebooks repository by typing:

    `git clone https://github.com/digitalearthafrica/deafrica-sandbox-notebooks.git`

5. Enter the notebooks directory by typing:

    `cd deafrica-sandbox-notebooks`

#### Recommended: getting access to the revised and updated notebooks and code on the `develop` branch of `deafrica-sandbox-notebooks`

6. The [`develop` branch located here](https://github.com/digitalearthafrica/deafrica-sandbox-notebooks/tree/develop) has become the default, with the master branch containing the 'stable release' built and tested code; you can checkout the `develop` branch by typing:

    `git checkout --track origin/develop`

## Starting a new branch
1. Start a new branch (using `develop` as the base) by typing:
    * If you are working on the Notebook refresh, name your `branch_to_work_on` in the following format: `notebook-notebookname`. 
Replace `notebookname` with a simple unique name for the notebook you’re working on. 
The `notebook-` preface will help people find branches where we’re making new notebooks

    `git checkout -b branch_to_work_on develop`

## Working on an existing branch
1. Checkout an existing branch by typing:

    `git checkout --track origin/branch_to_work_on`

## Committing changes and pushing to GitHub
1. See which files you've changed by typing:

    `git status`

2. See the changes to notebooks by clicking the `git` extension button in the notebook
3. Add the files you want to commit by typing `git add` followed by the filenames you want to add or `--all` to add everything
4. Commit the files with a message by typing:

    `git commit -m "Simple commit message"`

5. Push your changes by typing `git push`
    * If this is the first push from this branch, you'll need to type:

    `git push --set-upstream origin branch_to_work_on`

## Creating a pull request

1. When you’ve pushed your changes and are ready for feedback, visit the pull requests page on the DE Africa Notebooks repository: 

    https://github.com/digitalearthafrica/deafrica-sandbox-notebooks/pulls


2. Your recent push should appear in yellow. Click the green "Compare and make pull request" button to the right.
3. This will take you to the 'Open pull request' page. 
Make sure you change the `base:` dropdown to set it to merge `branch_to_work_on` to `develop` (rather than `master`)
4. Add a description of your changes, and select people you’d like to review it
5. Post it in Slack and ask for feedback

## Contributing to someone else's pull request

1. To make changes/updates/edits to someone else's pull request, first check out the branch you want to edit (e.g. `pull_request_branch`):

    `git checkout --track origin/pull_request_branch`

2. Commit and push any changes you make, which will become part of the open pull request

## Staying up-to-date
* You should regularly run `git fetch` to check if your branch is behind what's on GitHub
    * You can update your branch by checking it out, then typing `git pull`
    * You should regularly do this for the `develop` branch
* If you're planning to perform a pull request, update the branch you want to merge to, and then merge it into your own branch to check for conflicts, for example:

    `git checkout develop`

    `git pull`

    `git checkout branch_to_work_on`

    `git merge develop`

* When the text message pops up to give the commit a name, it will be in the Vi editor. To accept the default message, hit `Esc` on your keyboard, followed by `:wq`
