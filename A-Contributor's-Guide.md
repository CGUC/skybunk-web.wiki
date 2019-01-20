As Skybunk is a project from Grebelites, for Grebelites, there is a unique opportunity for users of the platform to not only use, but also contribute to the app! Whether there is a feature you would really like to see and implement yourself, you want to help taking down bugs and/or backlog items or simply want to buff up your resume and do some coding, the Skybunk team would love your help!

Before getting into it, take a quick read through these tips on how to go about contributing in the smoothest way possible. If you have questions at any point in the process, please don't hesitate to reach out to someone on the Skybunk dev team! :slightly_smiling_face: 


### Git Best Practices
Git is a tool used for version control, basically a way of keeping all our files up-to-date and synced up while different people work on (hopefully) different parts of the codebase (and it helps when they work on the same parts too!). If you aren't familiar with Git, it would be good to read up a bit on it first - maybe start [here](https://guides.github.com/introduction/git-handbook/)!

#### Workflow for a new feature
##### Sync local with remote
The first thing to do when working on a new feature is to make sure all the code you have locally is the same as the most recent code in the main repository. For a refresher on how to do this, checkout out the [workflow described in the Web README](https://github.com/CGUC/skybunk-web/blob/master/README.md#staying-up-to-date-with-the-cguc-repository)!

##### Check out feature branch
When everything is up-to-date, make a new branch off of `master` that you will work on for the feature. The command line instructions would look something like: `git checkout -b "wip/gif-support"`. On this new branch, go ham! The changes you make here will be isolated from the main code branch so you can test out whatever you want without worrying about breaking anything. If something gets really screwed up along the way, peruse the internet for the `git reset --hard` command.

##### Commit along the way
As you finish up pieces of functionality for the feature you're working on, it's a good idea to commit the changes to help document the process of your work, and so you have somewhere to go back to if you want to scrap the last few lines of code you wrote but not start all over. While you commit locally, you should also be pushing these changes to a remote branch that mirrors your local one. The first time you do this, you will need to create this remote branch. On command line, that looks something like `git push -u origin [your-branch-name]`. In subsequent commits, you should be able to just do `git push`.

##### Sync local with remote, part 2
Once you've finished writing and testing on your branch, it's time to merge in your sick new feature! First, we should make sure the code you've written on your feature branch is still up-to-date with the main codebase in the CGUC repository - maybe someone else changed some of the files you worked on since you checked out your branch! If you encounter a merge conflict when merging the updated master into your feature branch, it means someone changed the same code your did. Resolve the conflict using your best discretion, and don't hesitate to reach out to the author of those changes to make sure you understand how the two changes might co-exist. Once that's sorted out, continue the merge.

##### Make PR
To make a pull request (PR - basically a request to other contributors in the repo to merge in your changes), go to github, navigate to the branch on your remote fork you want to merge in, and create a pull request into CGUC:master. In the description put in a quick summary of the feature and work you did, and add reviewers to notify and include them in the review process. If you have a task for the feature on waffle, write #[task number] anywhere in the description and wafflebot will automatically move the task to the appropriate location. Your reviewers will take a look through the code you wrote, maybe request some changes be made, and once everything looks good, approve the request and merge in the code.

And you're done! Everything you wrote is now in the main codebase, and you're an official contributor to Skybunk! Congratulations, and thanks for the help :smile: 