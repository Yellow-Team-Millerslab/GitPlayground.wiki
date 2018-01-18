![](https://www.atlassian.com/dam/jcr:5c4cb0f2-856c-4d39-b014-9340ef1d05e4/hero.svg) [ref](https://www.atlassian.com/git/tutorials/undoing-changes/git-reset)

After step 5, let's say the merge commit was a mistake. We want to undo it.

1. Go to `Synchronization` tab, click `Actions > View History`

   ![](https://i.imgur.com/iAZvlPh.png)

2. It brings up a History tab

   ![](https://i.imgur.com/oY245Vl.png)

3. In the checkout branch, right-click on the commit **before** the merge commit we just did in step 5 to bring up the context menu. 

4. Hover over `Reset` and you can either 
   * Keep Changes, which means the commit will be removed but the change is still there in your workplace 
   * Delete Changes, which means the commit and changes will be removed.

   Need more info? [ref](https://stackoverflow.com/a/3528483/667767)
 
   ![](https://i.imgur.com/9kICZlA.png)

   Let's try `keep changes` and re-commit and try `Delete changes`.

5. Click `Keep Changes`, and click `Refresh` in the history tab. Review the new branch graph

   ![](https://i.imgur.com/Olc9vMy.png)

6. In `Team Explorer`, go to `Changes` tab, there should be changes, which is the merge changes we made before.
 
   ![](https://i.imgur.com/GatAPZv.png)

7. If we commit it again now, it will just be a normal commit instead of merge commit. Enter commit message and click `Commit All`. It will look like this.

    ![](https://i.imgur.com/N9NXJkj.png)

8. In History tab, right-click on the previous commit, and click `Reset > Delete Changes`. This will undo the last commit and discard the changes in the workplace. It will be like this after refresh.

    ![](https://i.imgur.com/p2ofQ1N.png)


The whole process 

![](https://i.imgur.com/1B2dnhk.gif)

[Do it in SourceTree](http://www.bogotobogo.com/cplusplus/Git/Git_GitHub_Source_Tree_4_Reset.php)

Related Commands:

* git reset --hard "HEAD^"
* git reset --soft "HEAD^"
* git reset --hard ORIG_HEAD
* git commit --amend
   
