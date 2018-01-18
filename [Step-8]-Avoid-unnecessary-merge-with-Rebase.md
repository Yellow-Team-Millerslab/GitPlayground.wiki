This is a more an advanced topic. You don't use it day-to-day, but it is nice to know.

It is for moving the current feature branch to the latest parent branch.

so it would make this ![](https://wac-cdn.atlassian.com/dam/jcr:01b0b04e-64f3-4659-af21-c4d86bc7cb0b/01.svg?cdnVersion=jh)

become this ![](https://wac-cdn.atlassian.com/dam/jcr:5b153a22-38be-40d0-aec8-5f2fffc771e5/03.svg?cdnVersion=jh)

Here is a good [reference](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) if you decide to use this feature.

Explain Rebase vs Merge in 1 picture

![](https://pbs.twimg.com/media/DJU3Hf6V4AArO86.jpg:large)

1. Currently we have 2 branches from `master`. Checkout `master` branch and edit `.gitignore` file and commit it as `fix: update git ignore`. It would be like this if you use SourceTree to review the graph of branches.
    ![](https://i.imgur.com/Di2mgxY.png)

2. Checkout the test branch and right-click on the branch and click `Rebase Onto`

    ![](https://i.imgur.com/TKCEQKk.png)

3. In Onto branch, select master and click `Rebase`. Since there is no conflict, it will commit the changes right away.

    ![](https://i.imgur.com/krYYBfE.png)

4. the history will be like this in Sourcetree. The current branch looks like just branched out from the latest master commit.

    ![](https://i.imgur.com/7ffKQog.png)


Note: 

* if there are conflicts, you can either merge or abort this operation.

   command-line: `git rebase --abort`

* if the process is done, use `git reset --hard` to the commit before rebase. [ref](https://stackoverflow.com/a/135614/667767)



The whole process

![](https://i.imgur.com/SFPRADi.gif)