This section is more for project administrators.

To merge a pull request, you can do it on Github or you can do it locally when there are too mnay conflicts.

To do it locally, it requires to set up repo config.

1. In SourceTree, click `Repository` on menu, and click `Repository Settings`

   ![](https://i.imgur.com/4zslLCq.png)

2. In the popup, click `Edit Config File...`

   ![](https://i.imgur.com/sbJSwhs.png)

3. Add a line like below in `[remote "Origin"]` section [ref](https://gist.github.com/piscisaureus/3342247)

   `fetch = +refs/heads/*:refs/remotes/origin/pr/*`

4. Click Fetch, it will show a `pr` branch under `REMOTES` \ `origin`

   ![](https://i.imgur.com/X6eQ0kA.png)

5. Double click the branch under `pr` and it will popup a modal for `Checkout`

   ![](https://i.imgur.com/Gvm1yig.png)

6. In VS2017 `Team Explorer`, Switch back to `master` branch, right click on that pull request. (which is treated as a branch)

   ![](https://i.imgur.com/sjV4Gjc.png)

7. Click `Merge From`, from here it works just like merging a branch. 

8. After merge and push out the commit, Github will close the pull request automatically
