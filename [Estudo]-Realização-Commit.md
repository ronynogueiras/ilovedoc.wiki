Tutorial para realizar o Commit das alterações no GitHub
---

versão 1.0

Para passar as criações/modificações de código do Ambiente de Desenvolvimento Cloud 9 parao repositório, siga os passos a seguir:

#### No prompt do Cloud 9:

![prompt.PNG](https://github.com/ronynogueiras/ilovedoc/blob/sprint3/static/img/prompt.PNG?raw=true)

1. Digite **git pull origin sprint3** - `Enter`;
2. Agora, digite **git status** e verifique quais os arquivos que foram alterados (_modified_) `Changes not staged for commit` e/ou criados `Untracked files`;
3. Adicione suas alterações com o comando **git add 'arquivo'**, por exemplo, _git add controllers/projeto.php_, adicionando os arquivos alterados/criados um por um;
4. Logo após adicionar todos os arquivos que se desejam commitar, **git commit -m 'Sua mensagem informando o que há no Commit'**;
5. E por fim **git push origin HEAD:sprint3**. Digite seu usuário e sua senha do Git e aperte `Enter`;
6. Verifique se não ocorreu nenhum erro e se os arquivos estão no repositório, na branch sprint3, no GitHub;

**OBSERVAÇÃO: No momento em que for adicionar as alterações/criações, não adicione o arquivo `modified:   config/config.php` porque este arquivo serve apenas para seu ambiente e qunado os demais integrantes forem fazer o "pull", atualizar os ambientes de desenvolvimento, devem ter os respectivos nomes no arquivo 'config.php' e não o seu.**

