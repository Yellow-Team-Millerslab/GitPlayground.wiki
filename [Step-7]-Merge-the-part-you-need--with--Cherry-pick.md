Case: When there is a change in other branch needs to apply to your branch and you don't want to merge these 2 branches.

You can copy paste the code or you can use Cherry-pick.

1. From step 6, we have 2 branches so far. Add some changes to Readme.md and commit it as `fix: patch` in the message.

2. In `Branches` tab, right-click on these 2 branches and click `View History`
   ![](https://i.imgur.com/s3j0aBh.png)

3. Switch to the other branch, by double click on the branch name in Branches tab.

4. In history tab of the previous branch, right-click on `fix: patch` commit and click `Cherry-Pick` 
   ![](https://i.imgur.com/3f6Fp03.png)

5a. If there is nothing conflict, it will just commit the change after clicking `continue`. 

   ![](https://i.imgur.com/I4CdHOF.png)

5b. If there are conflicts, it will switch to `Resolve Conflicts` tab to begin the merge process

   ![](https://i.imgur.com/GU9R6aj.png)

6. You should see a new commit called `fix: patch` in your checkout branch. You can go to `Solution Explorer` and check the file change by right-click on file and click `View History' > right click on the latest commit > `compare with the previous...`.

The whole process

![](https://i.imgur.com/VZ431gu.gif)

