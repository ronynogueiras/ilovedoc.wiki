Tutorial para a configuração do Ambiente no Cloud 9
---

versão 1.0

Para a configuração do ambiente de desenvolvimento do projeto, siga os passos a seguir:

#### Criação do Ambiente

1. Entre em https://c9.io./ e realize o login
2. Clique em `Create a new workspace` 
3. Insira um nome para o projeto (Exemplo: ilovedoc-[seu_nome])
4. No item `Clone from Git or Mercurial URL`, informe a URL `https://github.com/ronynogueiras/ilovedoc.git`
5. Em `Chose a Template`, selecione `PHP, Apache & MySQL`
6. Clique em `Create workspace`

#### Configuração do MySQL

1. Abra o projeto criado
2. Clique no item `Window` do menu superior e selecione `New Terminal` ou pressione `Alt + t`
3. Digite `mysql-ctl install` e aguarde o fim da instalação


### Configuração do PHPMyAdmin

1. Abra o projeto criado
2. Clique no item `Window` do menu superior e selecione `New Terminal` ou pressione `Alt + t`
3. Digite `phpmyadmin-ctl install` e aguarde o fim da instalação
4. Clique em `Run project` no menu superior 
5. Acesse o site do projeto `https://[nome-do-projeto]-[seu-usuario].c9users.io/phpmyadmin`
6. Insira seu nome de usuário do cloud9 e clique em `Executar`
7. Selecione o banco de dados `c9`
8. Baixe o arquivo do banco de dados nesse endereço [c9.sql](https://drive.google.com/open?id=0B_YJDBCvj54sVEtKOGttSERkcnc)
9. Clique em `Importar` no menu superior e selecione o arquivo baixado
10. Aguarde o fim da configuração
11. Volte ao projeto e entre no arquivo `config/config.php` e altere as linha [17](https://github.com/ronynogueiras/ilovedoc/blob/master/config/config.php#L17) do arquivo, colocando o seu nome de usuário
12. Agora, realize suas atividades pendentes!