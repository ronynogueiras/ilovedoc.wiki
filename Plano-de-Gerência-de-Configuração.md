Plano de Gerência de Configuração
------
versão 1.1

# Introdução

## Propósito

Este documento tem a finalidade de propor o Plano de Gerência de Configuração para os projetos desenvolvidos na disciplina de Gerência de Projeto UFG 2016-1.
Todos os envolvidos no projeto devem ter acesso a este documento.

## Escopo

Este documento tem a finalidade de organizar a Gerência de Configuração que será empregada nos projetos da equipe, de modo a auxiliar na criação de documentação e outros artefatos relacionados ao software.
Os demais planejamentos são descritos no **Plano de Projeto**.

## Termos chave, acrônimos, abreviaturas

Nesta seção está descrito os termos, acrônimos e abreviaturas utilizadas nos artefatos do projeto. As definições estão na tabela a seguir:

|Termo/Acrônimo/Abreviação | Significado|
|--------------------------|------------|
| PGCS| Plano de Gerência de Configuração de Software|
| PPR | Plano de Projeto|
| PRI | Plano de Riscos |
| PFM | Pedido Formal de Mudança |

## Referências bibliográficas

A elaboração deste documento segue o padrão proposto pela IEEE 828-2012, que são estudados na disciplina de Gerência de Configuração com o responsável Professor Rubens de Castro.

# O Programa de Gerência de Configuração
## Identificação dos Itens de Configuração

Os itens que serão armazenados no repositório do projeto são os artefatos referentes a documentação do software, código fonte e demais artefatos da configuração do software.
A adição de itens ao repositório deve ser controlada pelo responsável descrito na seção **Responsabilidades** do **PPR**.
O padrão de nomenclatura para os documentos adicionados ao repositório é descrito a seguir:

`IDENTIFICADOR-UNICO_DATA_VERSÃOX.Y`

* IDENTIFICADOR-UNICO
	* Deverá ser adicionado um identificador único ao artefato, para que seja de fácil identificação dentro do repositório.
* DATA
	* Deverá ser adicionada a data de criação ou modificação do artefato
* VERSÃO X.Y
	* Todos os artefatos deverão possuir um número de versão, iniciado em 1 (um) e incrementado a medida que for necessário.

Todos os artefatos referentes a documentação deverão possuir a extensão `.md` para serem adicionados a _Wiki_ do repositório.

## Configuração e Controle de Mudança

O processo para requerimento de mudanças e aprovação é identificado por um documento padrão (PFM), seguindo um conjunto de regras (template). Esse documento deve constar todas as informações referentes a decisão de se realizar uma mudança (identificador do documento de mudança ou problema, informações do interessado, data, título e subtítulo referentes à mudança ou problema, comportamento atual do sistema, motivação, comportamento esperado, entre outras informações não menos importantes). Após todas as informações necessárias forem preenchidas, este documento será vinculado à um outro documento de controle de problemas e mudanças, onde neles estarão contidas o identificador do documento de mudança ou problema, interessado e data, título, caminho em que o documento se encontra, entre outras informações não menos importantes presentes no documento. Assim sendo, possuímos uma forma efetiva e eficiente de rastrear documentos de mudança ou problema e possuir um controle a respeito de tais informações, assim como verificar prioridades presentes no sistema, e assinaturas de aprovação.
Após tal controle, verificaremos se tal mudança é irrelevante, relevante ou relevante com previsão de impacto. Se for irrelevante, informaremos o Solicitante que tal mudança não irá ser realizada. Caso ela seja relevante e sem previsão de impacto, já passaremos diretamente a efetuar a mudança e logo ela será aprovada pelo Gerente de Configuração do Projeto. E se a mudança tenha relevância, mas haja alguma previsão de impacto nos demais artefatos ou no andamento do processo de desenvolvimento do **ilovedoc**, este possível impacto terá que ser analisado e posteriormente discutido em uma reunião a fim de chegar em uma decisão aprovando tal mudança e prosseguindo com a implementação da mesma ou desaprovando-a e informando ao Solicitante.


# Limitações que afetam o PGCS

O PGCS pode ser afetado no seu planejamento devido a restrições de tempo dos integrantes da equipe, que possuem trabalhos externos ao projeto.
Apenas os recursos humanos afetam a elaboração do projeto e o não seguimento do planejado pelo PGCS, pois as ferramentas utilizadas são _Open Source_ (Código Aberto) e possuem diversas alternativas no mercado para a substituíção sem alterações no resultado final.
As atividades desempenhadas pelos membros da equipe podem sofrer alterações do planejado, cada membro da equipe possui horários indefinidos ao longo do para o desenvolvimento do projeto. No **PPR** é definido a carga horária de cada integrante da equipe e a disponibilidade em cada dia da semana. As atividades realizas são monitoradas utilizando as ferramentas descritas no **PPR** na seção de **Recursos**.

# Organização do Projeto

A GCS possui uma organização de papéis e responsabilidades de total importância para um bom controle de todos os produtos gerados no decorrer do desenvolvimento. Dentre elas, estão presentes o Gestor de Configuração do Projeto, Gestor de Ferramentas de Gerência de Configuração, Gestor de Configuração de Software, Auditor de Configuração de Software e o desenvolvedor. O Gestor de Configuração do Projeto é responsável pelo acompanhamento das mudanças/alterações nos itens de configuração do projeto. O Gestor de Ferramentas de Gerência de Configuração é responsável pela infraestrutura utilizada para se realizar um bom controle e funcionamento da GCS. O Gerente de Configuração de Software é aquele responsável por gerenciar e coordenar a equipe de Gerência de Configuração de Software. O Auditor de Configuração de Software possui como responsabilidade a organização das auditorias de configuração no projeto. Por último encontra-se o desenvolver, que será aquele responsável por produzir os produtos que serão gerenciados e controlados.

# Responsabilidades

As responsabilidades do membros da equipe são descritas na tabela a seguir:

|Nome | Responsabilidade|
|-----|---------------|
| Gabriel Barbosa |a|
| Guilherme Caixeta |b|
| João Henrique |c|
| Lucas Vinicios |d|
| Pedro Victor | Gerente Configuração |
| Raphael Ferreira |f|
| Rony Nogueira | Gerente de Projeto |

* As responsabilidades podem ser alteradas ao longo do desenvolvimento do projeto.

# Treinamentos

A tabela a seguir contém a descrição dos treinamentos efetuados para os integrantes da nossa equipe e os demais usuário do software **ilovedoc**.

|Treinamento|Objetivo|Público Alvo|
|---------|------|---------|
|GitHub| Treinamento para a capacitação da nossa equipe de como acessar o repositório através de uma máquina cliente, como realizar os principais comandos (commit, pull, push, fetch, etc.), como incluir novos itens (Itens de Configuração) dentro do repositório e também como remover do mesmo.|Toda a equipe.|
|Trello| Capacitação com a finalidade que todos conheçam o sistema de quadro virtual para gerenciamento de tarefas que segue o método "kanban".|Toda a equipe.|
|Utilização do **ilovedoc**| Capacitação aos usuários, a fim de que possam utilizar todas as funcionalidades desenvolvidas por nossa equipe.| Usuários do Sistema.|

# Políticas

As politicas utilizadas para o desenvolvimento do projeto e que são previstas pelo PGCS são derivadas do modelo MPS.Br Nível G e SCRUM, para o gerenciamento do projeto e aplicação das regras definidas no modelo.

# Atividades Planejadas

As tabelas abaixo identificam as atividades que cada membro realizará ou realizou ao longo das semanas de trabalho.

**Semana 23/05 - 29/05**

| Responsável |Atividades Designadas|Aprovação - Gerente de Projeto| Aprovação do Gerente de Configuração|
|----|-----|----|----|
|Gabriel|_Link da atividade no Trello_|||
|Guilherme|_Link da atividade no Trello_|||
|João|_Link da atividade no Trello_|||
|Lucas|_Link da atividade no Trello_|||
|Pedro|_Link da atividade no Trello_|||
|Raphael|_Link da atividade no Trello_|||
|Rony|_Link da atividade no Trello_|||

**Semana 30/05 - 03/06**

|Responsável|Atividades Designadas|Aprovação - Gerente de Projeto| Aprovação do Gerente de Configuração|
|----|-----|----|----|
|Gabriel|_Link da atividade no Trello_|||
|Guilherme|_Link da atividade no Trello_|||
|João|_Link da atividade no Trello_|||
|Lucas|_Link da atividade no Trello_|||
|Pedro|_Link da atividade no Trello_|||
|Raphael|_Link da atividade no Trello_|||
|Rony|_Link da atividade no Trello_|||

* **Observação:** A aprovação do **Gerente de Projeto** implica nas observações quanto às atividades realizadas e o prazo de finalização das mesmas, conforme acordado com cada membro, que o tempo de trabalho que seria de no minímo 5 (cinco) horas por semana e com esse tempo seria possível produzir artefatos no Projeto. A aprovação do **Gerente de Configuração** se dá a partir da análise se cada membro seguiu rigorosamente o _Programa de Gerência de Configuração_ e todos os demais tópicos contidos neste _PGCS_.