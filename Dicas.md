* Corrigindo mensagens de commit no git:

> If it is the most recent commit, you can simply do this:
> 
> `git commit --amend -m "new message"`


> This brings up the editor with the last commit message and lets you edit the message. (You can use -m if you want to wipe out the old message and use a new one.)
> And then when you push, do this:
> 
> `git push --force <repository> <branch>`


more in
[stackoverflow topic](http://stackoverflow.com/questions/8981194/changing-git-commit-message-after-push-given-that-no-one-pulled-from-remote)