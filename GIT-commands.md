

* Limpar repositorio local (-f arquivos, -d diretorios)

  `git clean -fd`
***


* push your local repo into a new branch

  `git push origin branch-base-name:new-branch-name`
***


* Editar mensagem errada no commit anterior

  > `git commit --amend -m "new commit message"`

  > `git push origin branch-dest`
***
* Comparar um branch local com um remoto

  `git diff masterbranch remotebranch`

* Deletar ultimo commit local

  > Veja o ID do ultimo commit com `git reset --hard`

  > Depois remova ele com o comando

  > `git reset --hard HEAD~ID`