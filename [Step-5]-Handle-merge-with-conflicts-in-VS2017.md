You can select your merge and diff tool. Here we use VS2017 built-in feature. ([See how to do it in SourceTree](https://confluence.atlassian.com/get-started-with-sourcetree/merge-changes-from-one-branch-to-another-git-847359121.html))

1. Create another branch from master just like what we have done in step 4 and make some change in `readme.md` and commit it. It should look like this. There are 2 branches in sam/test/commit. Current branch commit2 is checkout.

   ![](https://goo.gl/2MYo3H)

2. Since the readme.md file is modified in both branches when we merge branch `sam/test/commit` to `sam/test/commit2`, there will be conflicts. 

3. Go to `Team Explorer > Branches > Merge`. In `Merge from branch` drop-down, select `test/commit` (the branch created in step 4).  Click `Merge`.

   ![](https://i.imgur.com/DEmRyCc.png)

4. You will see there are conflicts. Click `Conflicts: `. It will jump to Resolve Conflicts tab

   ![](https://i.imgur.com/vgWbPk9.png)

5. Select the file in the conflicts list and click `Merge`

   ![](https://i.imgur.com/2H0I80z.png)

6. It brings up a merge tab, click `Accept Merge` after resolving conflicts. 

   ![](https://i.imgur.com/ED5UEeX.png)

7. Click `Commit Merge` from Resolve Conflicts tab.
   
   ![](https://i.imgur.com/lWkMotD.png)

8. Enter commit message and click `Commit Staged`

   ![](https://i.imgur.com/5HiqV4l.png)

9. Click Sync from to yellow notification message to go to `Synchronization tab`

   ![](https://i.imgur.com/psAeJzu.png)

10. In `Synchronization tab`, You can 
    * Click `Sync` to pull and push the change you have committed locally
    * Click `Fetch`, `Pull`, `Push` to do things just like in Mercurial
    * Click `Actions > View History` to show you the branch graph

(To continue next step, you can leave things without doing any action like sync or push)

The whole process:

![](https://i.imgur.com/MDQa3FC.gif)


[Do it in SourceTree](http://www.bogotobogo.com/cplusplus/Git/Git_GitHub_Source_Tree_2_Branching_Merging.php)

[Using Visual Studio as diff/merge tool in Git and SourceTree](https://blog.dudak.me/2016/using-visual-studio-as-diffmerge-tool-in-sourcetree/)