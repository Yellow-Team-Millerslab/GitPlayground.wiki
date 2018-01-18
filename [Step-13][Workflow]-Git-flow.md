[Ref](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

1. Always have Develop and Master Branches. (**Project admin** should set develop branch as default branch)

![](https://wac-cdn.atlassian.com/dam/jcr:2bef0bef-22bc-4485-94b9-a9422f70f11c/02%20(2).svg?cdnVersion=jh)

2. Feature Branches, it only interacts with `Develop` branch. It is like Github flow, but interacting with the `Develop` branch.

![](https://wac-cdn.atlassian.com/dam/jcr:b5259cce-6245-49f2-b89b-9871f9ee3fa4/03%20(2).svg?cdnVersion=jh)

   * Create a branch.
   * Make some changes and commit.
   * Merge the latest code from `develop` branch and create a pull request.
   * **Project admin** merge the pull request 
   * **Project admin** create a `release` branch from `develop` branch. (This branch is only for bug fix)
   * When it is ready to release, **Project admin** merge `release` branch into `master` branch and tag it.
   * **Project admin** merge `release` branch back to `develop` branch
  
Release Branch:
   ![](https://wac-cdn.atlassian.com/dam/jcr:a9cea7b7-23c3-41a7-a4e0-affa053d9ea7/04%20(1).svg?cdnVersion=jh)

3. Handling Hotfix. (In Github flow it is just another branch)
   ![](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=jh)
   
   * Create a branch from `master`. (**Only Hotfix** can branch from `master`)
   * Make some changes and create a pull request.
   * **Project admin** merge it back to `master` and `develop` branch (or the current `release` branch) 

Here is the testing repo for this workflow [GitPlayGround-Git-Flow](https://github.com/Sam-Lin-MillersLab/GitPlayGround-Git-Flow)


[Use Git Flow with SourceTree](http://www.bogotobogo.com/cplusplus/Git/Git_GitHub_Source_Tree_3_Git_WorkFlow.php)