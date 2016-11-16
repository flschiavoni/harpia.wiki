Para fazer o merge de branchs no repositório local e submeter a alteração para o repositório remoto: 

### 1. Executar o checkout do branch para onde deseja fazer o merge

    git checkout <branch>

### 2. Fazendo o merge

    git merge <branch com alterações>

### 2.1 Caso queira deletar o branch

    git branch -d <branch>

### 3. Atualizando o remoto

    git push <link do remoto> <branch que recebeu o merge>

## Exemplo

![](https://git-scm.com/figures/18333fig0313-tn.png)

    git checkout master
    git merge hotfix

![](https://git-scm.com/figures/18333fig0314-tn.png)

    git branch -d hotfix

![](https://git-scm.com/figures/18333fig0315-tn.png)


### Referência:
https://git-scm.com/book/pt-br/v1/Ramifica%C3%A7%C3%A3o-Branching-no-Git-B%C3%A1sico-de-Branch-e-Merge