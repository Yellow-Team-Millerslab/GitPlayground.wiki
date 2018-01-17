When you file a pull request, all you’re doing is requesting that another developer (e.g., the project maintainer) pulls a branch from your repository into their repository. [ref](https://www.atlassian.com/git/tutorials/making-a-pull-request)

Use Case: When multiple programmers are working on a big project, it is easier for project admin to which branch should be merged into the master branch for the next release. It also avoids some accident merges go into the master branch. 
It is one of the important steps in the [Github workflow](https://guides.github.com/introduction/flow/)


1. In your test branch, make some changes to readme.md

2. In `Team Explorer` under Home tab, click `Pull Request`

   ![](https://i.imgur.com/xO0iW9K.png)

3. It will switch to GitHub extension. Click `Create New`. (Require [Github extension](https://visualstudio.github.com/))
   ![](https://i.imgur.com/boT3oiL.png)

4. Enter title and click `Create pull request`

   ![](https://i.imgur.com/KMNhtKQ.png)

5. Go to [Github](https://github.com/MillersProfessionalImaging/GitPlayground/pulls) to verify the Pull Request.

The whole process
![](https://i.imgur.com/JBUOyNK.gif)