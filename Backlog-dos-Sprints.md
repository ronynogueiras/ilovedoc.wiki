### Sprint backlog

#### Sprint 02 


| ID | Nome | Importância | Estimativa | Demonstrar | Notas |
|----|-----|------------|-------------|-------------|-------|
| [RF1](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/usuario.php#L27)  | Cadastro de Usuário | 3 | 1 | Como usuário eu gostaria de realizar o cadastro no sistema| Deve ser informado Nome da Pessoa, E-mail válido e Senha, não pode haver dois usuários com o mesmo e-mail |
| [RF2](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/usuario.php#L141)  | Redefinir Senha | 2 | 1 | Como usuário eu gostaria de redefinir minha caso eu tenha esquecido | Deve ser informado o e-mail e ser validado se o e-mail está cadastrado no sistema |
| [RF3](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/projeto.php#L60)  | Criar Projeto | 8 | 2 | Como usuário eu gostaria de criar um novo projeto| Para a criação de um novo projeto deve ser verificado se o usuário está autenticado e deve ser informado um nome para o projeto e uma descrição |
| [RF4](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/projeto.php#L99) | Apagar Projeto | 3 | 1/2 | Como usuário eu gostaria de apagar um projeto que já foi criado | Deve ser verificado se o usuário está autenticado para a exclusão de um projeto |
| [RF6](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/projeto.php#L10) | Listar Projetos | 5 | 1 | Como usuário eu gostaria de listar todos os meus projetos | A listagem dos projetos deve ser ordenada por nome ascendente |
| [RF13](https://github.com/ronynogueiras/ilovedoc/blob/master/controllers/usuario.php#L93) | Sair da Conta | 1 | 1/2 | Como usuário eu gostaria de sair da minha conta | Deve ser disponibilizado a possibilidade de sair da conta em qualquer área do sistema|


#### Sprint 03 

| ID | Nome | Importância | Estimativa | Demonstrar | Notas |
|----|-----|------------|-------------|-------------|-------|
| RF5 | Adicionar Pessoas | 8 | 3 | Como usuário eu gostaria de adicionar outras pessoas ao meu projeto | Para a adição de pessoas ao projeto deve ser informado o projeto e o e-mail do usuário, verificar se o e-mail está cadastrado no sistema, se não estiver, enviar um e-mail para a pessoa |
| RF7 | Escolher Modelo de Documentação| 8 | 5 | Como usuário eu gostaria de escolher o modelo que minha documentação deve seguir | Deve ser apresentado as possibilidades disponíveis para modelo de documentação | 
| RF8 | Complexidade dos Modelos | 5 |  13 | Como usuário eu gostaria de verificar a complexidade de adotar algum modelo de documentação proposto no sistema | A medição da complexidade deve levar em consideração diversos fatores como: tamanho da equipe, experiência da equipe, tecnologia utilizada, o modelo |
| RF9 | Avaliar Modelo para o Projeto | 8 | 13 | Como usuário eu gostaria de verificar qual o melhor modelo de documentação para o meu projeto | Para a indicação de um modelo para o projeto, deve ser considerado diversos fatores que foram abordados no RF8 | 
| RF10 | Progresso da Documentação | 5 | 8 | Como usuário eu gostaria de acompanhar o progresso da documentação dos meus projetos quando eu for o Gerente de Projeto ou o Cliente (Dono do Produto) | Para a verificação do progresso deve ser levado em consideração a quantidade de itens preenchidos, não preenchidos e o total de itens do projeto. O progresso deve ser informado em porcentagem (%) para cada projeto | 
| RF11| Comentar a Documentação | 3 | 3 | Como usuário eu gostaria de realizar comentários na documentação que está sendo elaborada. | Para escrever um comentário o usuário deve estar autenticado, o comentário é composto pelo nome do usuário e o texto do comentário, deve ter a opção de resposta ao comentário | 
| RF12 | Revisar Documento | 13 | 8 | Como usuário eu gostaria de visualizar o histórico de revisões dos documentos do projeto | As revisões dos documentos devem estar disponíveis a todos os envolvidos no projeto|
| RF14 | Exportar Documentos | 8 | 13 | Como usuário eu gostaria de realizar a exportação da documentação gerada no sistema | A exportação dos documentos deve possuir o formato PDF | 
| RF15 | Definir Papéis | 8 | 8 | Como usuário eu gostaria de definir os papéis dos envolvidos no projeto | A definição dos papéis só pode ser realizada após a inclusão do membro no projeto|
| RF16 | Nível de Acesso | 8 | 5 | Como usuário eu gostaria de através dos papéis atribuídos definir o nível de acesso a documentos | O nível de acesso a um documento do projeto deve possuir a validação de acordo com o nível estabelecido pelo Gerente de Projeto |
