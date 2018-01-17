Use case: 

* To denote specific release versions of your code. 
* Or just treat it like a post-it note that refers to one commit. (So you can do `git reset --hard TAG_NAME` to revert your change locally).

1. In History tab, right-click on a commit and click `create tag`.

   ![](https://i.imgur.com/BXflFKm.png)

2. Team Explorer will switch to `Commit Details`

   ![](https://i.imgur.com/wz7vOZ6.png)

3. Enter tag title and click `Create Tag`. History will be like

   ![](https://i.imgur.com/eyaBv5n.png)

4. To remove the tag

   Do it in command line:  `git tag --delete TAG_NAME`

The whole process
![](https://i.imgur.com/ORi6ysB.gif)

[ref](https://stackoverflow.com/a/5480292/667767)

Related Commands:

* git tag
* git tag [tagname]
* git tag [tagname] -a
* git tag [tagname] -d