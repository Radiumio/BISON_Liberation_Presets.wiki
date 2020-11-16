## Starting your Preset
_Note: This guide **assumes** you have a basic understanding of code and that you are using Visual Studio Code and GitHub Desktop. Apply logic as per your circumstance, and ask for help if you're not sure._

So, you're now going to create a preset for whatever faction you want. First things first, you must **fork this repository** so you can start making the changes in your own area. Click the **Fork** button at the top right.

**This is important**, because to later merge your changes into the main repository I own, you must be able to make a pull request. So, by forking the repository, you can later compare your version with the main repo version and be able to create a PR.

Before we continue, let's understand the terminology if you're not familiar.
### TERMINOLOGY
**REPO:** Repository, the thing that contains all your code.
**PUSH:** Moving changes up onto a branch from your machine.
**PULL:** Downloading changes from a branch to your machine.
**BRANCH:** As it is in the name, normally a split-off of the main branch. Allows you to work on things separately without making direct changes to the master branch.
**FORK:** Clone a repository and create your own version of it. You have full access to the repo once forked and will be able to make changes directly.
**PULL REQUEST:** Abbreviated as PR, this is a request to move changes from one branch to another, either across repos or within a repo. Once a PR is made between your repo and ours here, we'll be able to review it and collaborate on the code.

There are not many other terms you need to understand, so let's continue.

Now that you've **forked** this repository, you need to go your version of the repo and create a **new branch**. To make things easier, follow a naming convention for your branches, like so:
`factionName_creatorName`

For example, if I made a NATO preset, I'd name my branch like so:
`nato_radium`

I'd recommend getting an app like **GitHub Desktop** to easily clone changes onto your PC for direct-editing, but this isn't completely necessary.

