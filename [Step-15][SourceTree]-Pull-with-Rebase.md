Goal: To pull the latest code from remote and rebase with it when there are uncommitted local changes.


1. Add a custom action from tool > option

![](https://i.imgur.com/j1Gqn3t.png)

2. In custom action, add a new actions like

![](https://i.imgur.com/8Qi7pMc.png)

script to run: `C:\Program Files\Git\bin\git.exe`

paramaters: `pull --rebase --autostash`

3. In Worktree view, right click to access context menu to run custom action.