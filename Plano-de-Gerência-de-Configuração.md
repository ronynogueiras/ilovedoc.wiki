Plano de Gerência de Configuração
------
versão 1.2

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
| GP | Gerente de Projeto |
| GC | Gerente de Configuração |
| ILD | I Love Documentation (nome da aplicação) |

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

* **Observação:**
	* Os artefatos produzidos deverão ter um breve comentário, identificando o que foi produzido ou alterado.
	* Antes de cada "Commit" é obrigatório a comunicação com todo o grupo, via rede social, que será enviada uma alteração ou uma produção de artefato no repositório. Isso serve para que o repositório se mantenha sempre bem organizado.
	* A revisão dos artefatos produzidos por cada integrante da equipe deverá ser realizada pelo _GP_ ou _GC_ (preferencialmente), **antes** de cada "Commit", verificando se é necessária a inclusão de tal artefato no repositório e se a identificação e descrição do mesmo está em conformidade com o seu conteúdo e com o que é proposto neste PGCS.
	* Todos deverão realizar o "Pull" para atualizar o repositório antes de realizar o "Commit" e "Push".

## Configuração e Controle de Mudança

O processo para requerimento de mudanças e aprovação é identificado por um documento padrão (PFM), seguindo um conjunto de regras (template). Esse documento deve constar todas as informações referentes a decisão de se realizar uma mudança (identificador do documento de mudança ou problema, informações do interessado, data, título e subtítulo referentes à mudança ou problema, comportamento atual do sistema, motivação, comportamento esperado, entre outras informações não menos importantes). Após todas as informações necessárias forem preenchidas, este documento será vinculado à um outro documento de controle de problemas e mudanças, onde neles estarão contidas o identificador do documento de mudança ou problema, interessado e data, título, caminho em que o documento se encontra, entre outras informações não menos importantes presentes no documento. Assim sendo, possuímos uma forma efetiva e eficiente de rastrear documentos de mudança ou problema e possuir um controle a respeito de tais informações, assim como verificar prioridades presentes no sistema, e assinaturas de aprovação.
Após tal controle, verificaremos se tal mudança é irrelevante, relevante ou relevante com previsão de impacto. Se for irrelevante, informaremos o Solicitante que tal mudança não irá ser realizada. Caso ela seja relevante e sem previsão de impacto, já passaremos diretamente a efetuar a mudança e logo ela será aprovada pelo Gerente de Configuração do Projeto. E se a mudança tenha relevância, mas haja alguma previsão de impacto nos demais artefatos ou no andamento do processo de desenvolvimento do **ILD**, este possível impacto terá que ser analisado e posteriormente discutido em uma reunião a fim de chegar em uma decisão aprovando tal mudança e prosseguindo com a implementação da mesma ou desaprovando-a e informando ao Solicitante.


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
| Gabriel Barbosa | Desenvolvedor |
| Guilherme Caixeta | Gestor da Qualidade|
| João Henrique | Desenvolvedor |
| Lucas Vinicios | Desenvolvedor |
| Pedro Victor | Gerente Configuração e Desenvolvedor |
| Raphael Ferreira | Desenvolvedor |
| Rony Nogueira | Gerente de Projeto e Desenvolvedor |

* **Desenvolvedor:** Responsável por desenvolver a aplicação **ILD**.
* **Gestor da Qualidade:** Responsável por verificar os documentos produzidos e os que faltam produzir, de acordo com os níveis de maturidade do MPS.BR designados; Produzir relatórios que estão em falta.
* **Gerente de Configuração:** Responsável pela configuração do projeto, pelo PGCS e pelo repositório.
* **Gerente de Projeto:** Responsável pelo acompanhamento do Projeto, pelo PPR e pela designação das atividades para a equipe.

# Treinamentos

A tabela a seguir contém a descrição dos treinamentos efetuados para os integrantes da nossa equipe e os demais usuário do software **ILD**.

|Treinamento|Objetivo|Público Alvo|
|---------|------|---------|
|GitHub| Treinamento para a capacitação da nossa equipe de como acessar o repositório através de uma máquina cliente, como realizar os principais comandos (commit, pull, push, fetch, etc.), como incluir novos itens (Itens de Configuração) dentro do repositório e também como remover do mesmo.|Toda a equipe.|
|Trello| Capacitação com a finalidade que todos conheçam o sistema de quadro virtual para gerenciamento de tarefas que segue o método "kanban".|Toda a equipe.|
|Utilização do **ILD**| Capacitação aos usuários, a fim de que possam utilizar todas as funcionalidades desenvolvidas por nossa equipe.| Usuários do Sistema.|

# Políticas

As politicas utilizadas para o desenvolvimento do projeto e que são previstas pelo PGCS são derivadas do modelo MPS.Br Nível G e SCRUM, para o gerenciamento do projeto e aplicação das regras definidas no modelo.

# Planejamento da Equipe

##Horário

As tabelas abaixo identificam a disponibilidade que cada membro da equipe tem ao longo das semanas de trabalho.

**Semana 23/05 - 29/05** (_Horários planejados sábado, dia 21/05_)

| #             | Gabriel Barbosa | Guilheme Caixeta | João Henrique| Lucas Vinicios | Pedro Victor | Raphael Ferreira| Rony Nogueira|
|---------------|-----------------|------------------|--------------|----------------|--------------|-----------------|--------------|
|**Segunda**    |-                |-                 |-             | -              | _1h_     | _1h_        |_1h_      |
|**Terça**      |  _1:30h_     |-                 | _2h_    | _1h_       |_1:30h_             | _1h_        |_1h_      |
|**Quarta**     |-                |-                 |-             | _1h_       | _1h_     | _1h_        |_1h_      |
|**Quinta**     | _1:30h_         |2h                 | _1h_     |-               | _2h_    | _1h_        |_1h_      |
|**Sexta**      |-                |-                 |-             |-               | _2h_    | _1h_        |_1 h_      |
|**Sábado**     | _2h_       |2h                 | _1h_     | _1:30h_     |-             |-                |_1h_      |
|**Domingo**    |-                |1h                 |  _1h_    |  _1:30h_    | _0:30h_             |-                |_1h_      |
|**Total**      | _**5 h/s**_     | _-_              |_**5 h/s**_   |_**5 h/s**_     |_**8 h/s**_   |_**5 h/s**_      |_**7 h/s**_   |

**Semana 30/05 - 03/06** (_Horários a serem planejados domingo, dia 29/05_)

| #             | Gabriel Barbosa | Guilheme Caixeta | João Henrique| Lucas Vinicios | Pedro Victor | Raphael Ferreira| Rony Nogueira|
|---------------|-----------------|------------------|--------------|----------------|--------------|-----------------|--------------|
|**Segunda**    |-                |-                 |-             | -              | _-_     | _-_        |_-_      |
|**Terça**      |  _-_     |-                 | _-_    | _-_       |-             | _-_        |_-_      |
|**Quarta**     |-                |-                 |-             | _-_       | _-_     | _-_        |_-_      |
|**Quinta**     | _-_         |-                 | _-_     |-               | _-_    | _-_        |_-_      |
|**Sexta**      |-                |-                 |-             |-               | _-_    | _-_        |_-_      |
|**Total**      | _**...**_     | _-_              |_**...**_   |_**...**_     |_**...**_   |_**...**_      |_**...**_   |

* _Sendo que:_
	* **h -> hora(s)**;
	* **s -> semana**.

##Atividades

As tabelas abaixo identificam as atividades que cada membro realizará ou realizou ao longo das semanas de trabalho.

**Semana 23/05 - 29/05**

| Responsável |Atividades Designadas|Aprovação - Gerente de Projeto| Aprovação - Gerente de Configuração|
|----|-----|----|----|
|Gabriel|[Atividade](https://trello.com/c/WQCF2lyf)|||
|Guilherme|[Atividade 1](https://trello.com/c/ZPf3ngvn), [Atividade 2](https://trello.com/c/990UP66K)|||
|João|[Atividade](https://trello.com/c/t5vHL76J)|||
|Lucas|[Atividade](https://trello.com/c/IxitjO78)|||
|Pedro|[Atividade 1](https://trello.com/c/E1NWPg4Q), [Atividade 2](https://trello.com/c/mK2LhrnC)|||
|Raphael|[Atividade](https://trello.com/c/iQks1O16)|||
|Rony|[Atividade 1](https://trello.com/c/990UP66K), [Atividade 2](https://trello.com/c/EdmiaSVf)|||

**Semana 30/05 - 03/06**

|Responsável|Atividades Designadas|Aprovação - Gerente de Projeto| Aprovação - Gerente de Configuração|
|----|-----|----|----|
|Gabriel|_Link da atividade no Trello_|||
|Guilherme|_Link da atividade no Trello_|||
|João|_Link da atividade no Trello_|||
|Lucas|_Link da atividade no Trello_|||
|Pedro|_Link da atividade no Trello_|||
|Raphael|_Link da atividade no Trello_|||
|Rony|_Link da atividade no Trello_|||

* **Observação:** A aprovação do **Gerente de Projeto** implica nas observações quanto às atividades realizadas e o prazo de finalização das mesmas, conforme acordado com cada membro, que o tempo de trabalho que seria de no minímo 5 (cinco) horas por semana e com esse tempo seria possível produzir artefatos no Projeto. A aprovação do **Gerente de Configuração** se dá a partir da análise se cada membro seguiu rigorosamente o _Programa de Gerência de Configuração_ e todos os demais tópicos contidos neste _PGCS_.
* A aprovação é realizada um dia após terminar a semana de trabalho.
* **Como é feita a aprovação dos Gerentes?**
	* Cada Gerente irá dar uma aprovação baseada em 5 (cinco) possíveis:
		* **Péssimo:** O integrante da equipe não realizou nada do que foi planejado, tanto na visão do _GP_, quanto na visão do _GC_;
		* **Ruim:** Para o _GP_, o integrante produziu artefatos, mas não tudo o que foi planejado e extrapolou o tempo. Para o _GC_, o integrante produziu mas não seguiu em nada o que foi planejado na Gerência de Configuração;
		* **Regular:** Para o _GP_, o integrante produziu os artefatos solicitados, fora do prazo; Para o _GC_, o integrante produziu, mas trabalhou em dias que não haviam sido planejados para que trabalhasse. Produziu apenas para ficar livre das obrigações;
		* **Bom:** O cronograma foi seguido. O integrante não procurou os _Gerentes_ para tirar possíveis dúvidas se ele estava no caminho certo e se os artefatos estavam sendo identificados e produzidos corretamente. Mas seguiu os documentos de Planejamento. Não informou quando iria realizar algum "Commit";
		* **Excelente:** O integrante usou as suas hóras préviamente planejadas sabiamente. Produziu os artefatos que foram solicitados (_GP_), os identificou corretamente, comunicou a equipe antes de fazer algum "Commit" no repositório e trabalhou apenas nas datas planejadas (_GC_). Entrou em contato com cada _Gerente_, tirando possíveis dúvidas, quanto ao projeto e também quanto ao cronograma.