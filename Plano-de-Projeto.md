------
versão 1.7

# 1. Escopo do Projeto

A criação deste projeto tem o objetivo de auxiliar empresas e alunos na criação da documentação, controle, comunicação e execução de projetos de software em diferentes modelos/guias de implementação. Inicialmente a ferramenta disponiblizará os recursos de identificação do processo mais adequado para a empresa seguindo uma série de diretrizes pré-estabelecidas, modelos de implementação como MPS.Br Nível G e o desenvolvimento de um projeto utilizando a metodologia SCRUM.

O `I LOVE DOC`, tem o objetivo de facilitar a documentação, controle e organização de um projeto em desenvolvimento, oferecendo suporte à modelos e metodologias de desenvolvimento, inicialmente, será oferecido suporte a metodologia SCRUM e o modelo MPS.Br nível G.
O `I LOVE DOC` oferecerá templates de documentos referentes ao modelo/metodologia escolhido, o controle dos papéis dos integrantes da equipe, a comunicação entre os envolvidos no projeto e demais funcionalidades de apoio.

#2. Estratégia Organizacional

Para o desenvolvimento deste projeto foi escolhido o ciclo de vida iterativo incremental em conjunto com a metodologia SCRUM. As modelagens, processos e detalhes da estrategia organizacional esta disponível no Processo de Gerencia de Projetos

* **[Clique aqui](https://github.com/ronynogueiras/ilovedoc/blob/master/docs/Processo%20de%20Gerencia%20de%20Projetos.pdf)  para conferir o Processo e Estrategias em detalhes.**

#3 Cronograma

O cronograma do projeto é definido levando em consideração a disponibilidade da equipe e o ciclo de vida adotado para o desenvolvimento. As estimativas de cronograma são definidas abaixo:

| Etapa | Tempo Estimado |
|--------|--------|
| Análise | 1 semana |
| Projeto | 3 semanas |
| Construção | 4 semanas |
| Testes | 1 semana |

O projeto terá início em 23/05/2016 e deverá ser encerrado ao final da disciplina de Gerência de Projeto.

* **[Clique aqui](https://github.com/ronynogueiras/ilovedoc/wiki/Plano-de-Atividades)  para conferir o cronograma em detalhes.**

#4 Pontos de Controle e Marcos 

Os pontos de controle são definidos para que ocorram entre a transição das fases do ciclo de vida do software, que foi descrito na Estratégia Organizacional.

#5 Riscos

Nesta seção são apresentados métricas e tipos de riscos que podem afetar o desenvolvimento do produto de software.

##5.1 Métricas de Risco

As métricas adotadas para o controle e identificação dos riscos são descritas na tabela abaixo:

Equipe

| Métrica | Classificação | Valor|
|--------|--------|----------|
|O risco afeta apenas um membro da equipe|  Baixo | 1|
|O risco afeta vários indivíduos | Alto | 2|

Projeto

| Métrica | Classificação | Valor|
|--------|--------|----------|
|Afeta apenas uma área específica|  Baixo | 1|
|Afeta várias áreas do projeto| Médio | 2|
|Afeta o projeto todo| Alto | 3|

A classificação de prioridade de um risco pode ser calculado através do **produto dos valores** da tabela acima, o resultado da classificação pode ser:

| Métrica | Prioridade |
|--------|--------|
|Entre 1 e 2 |  Baixo |
|Entre 3 e 4 | Médio |
|Entre 5 e 6 | Alto |

##5.2 Tipos de Risco

Os riscos identificados e descritos são relacionados à riscos de equipe e riscos técnicos, riscos referentes a ambiente de desenvolvimento e ferramentas não são considerados nesse plano de projeto, devido o uso de ambiente de desenvolvimento em nuvem.

* Riscos de equipe

|Identificador|Risco| Classificação de prioridade |
|-------|-----|---------------|
|R01|Saída de um membro da equipe| Alto - **6**|
|R02|Não conhecimento de um tecnologia| Baixo - **2**|
|R03|Doença| Baixo - **2**|
|R04|Desistência da disciplina | Médio - **4**|

* Riscos técnicos

|Identificador|Risco | Classificação de Prioridade|
|------|------|--------------------------|
|R05|Defeito no computador| Baixo - **1** |
|R06|Indisponibilidade de ferramenta (nuvem)| Alto - **6**|

* Riscos de Recursos Humanos

|Identificador| Nome | Classificação |
|-------------|-------|---------------|
|R07| Doença|  Baixo - **2**|
|R08| Saída de um membro | Médio - **3**|
|R09| Entrada de um membro | Médio - **3**|
|R10| Inexperiência| Médio - **3**|

#6 Recursos 

##6.1 Recursos Humanos

Este projeto possui como recursos humanos o grupo formado pelos alunos na disciplina de Gerência de Projeto. Os membros integrantes da equipe são descritos na seção **Responsabilidades**.

##6.1.1 Responsabilidades e Papeis

As responsabilidades foram atribuídas de acordo com a necessidade do projeto. As responsabilidades são descritas na tabela a seguir.

|Nome | Responsabilidade - Papel| Capacidade - Competencia|
|-----|---------------|----------|
| Gabriel Barbosa | Desenvolvedor - Dev.Team| Cap. referente ao 5º período de ES da UFG|
| Guilherme Caixeta | Gestor da Qualidade - Dev.Team| Cap. referente ao 5º período de ES da UFG|
| João Henrique | Desenvolvedor - Dev.Team | Cap. referente ao 5º período de ES da UFG|
| Lucas Vinicios | Desenvolvedor - Dev.Team | Cap. referente ao 5º período de ES da UFG|
| Pedro Victor | Gerente Configuração e Desenvolvedor - Dev.Team | Cap. referente ao 5º período de ES da UFG|
| Raphael Ferreira | Desenvolvedor - Dev.Team | Cap. referente ao 5º período de ES da UFG|
| Rony Nogueira | Gerente de Projeto e Desenvolvedor - Product Owner - Scrum Master | Cap. referente ao 5º período de ES da UFG|

* **Desenvolvedor:** Responsável por desenvolver a aplicação **ILD**.
* **Gestor da Qualidade:** Responsável por verificar os documentos produzidos e os que faltam produzir, de acordo com os níveis de maturidade do MPS.BR designados; Produzir relatórios que estão em falta.
* **Gerente de Configuração:** Responsável pela configuração do projeto, pelo PGCS e pelo repositório.
* **Gerente de Projeto:** Responsável pelo acompanhamento do Projeto, pelo PPR e pela designação das atividades para a equipe.
* **Dev. Team:** Equipe de desenvolvimento Scrum
* **Product Owner:** Gerente do Produto Scrum
* **Scrum Master:** Lider do projeto Scrum

##6.2 Recursos de desenvolvimento

Neste projeto são utilizadas as seguintes ferramentas:

| Ferramenta | Finalidade |
|--------|--------|
|Git| Controle de Versão |
|GitHub | Servidor de Controle de Versão|
|Hangouts| Comunicação e reuniões online |
|WhatsApp | Comunicação diária da equipe|
|Trello| Controle de Tarefas|
|Visual Studio| Editor de código |
|Sublime Text | Editor de código |
|Draw.io | Desenhos de diagramas e fluxos |
|Astah Community | Desenhos de diagramas |
|GitKraken| Controle de versão desktop|
|Cloud 9 | Plataforma de desenvolvimento em nuvem|

Devido a utilização de ferramentas e serviços _Open Source_ (Código aberto), os custos financeiros com ferramentas utilizadas nas fases de **Análise, Projeto, Implementação, Verificação** não são aplicados neste projeto.
As ferramentas utilizadas serão descritas na seção **Recursos**.

##6.3 Recursos Físicos

|Tipo | Especificação | Custo |
|--------|--------|--------|
|Ambiente de trabalho| Utilizado ambiente home-station e laboratórios da UFG| Sem custo
|Equipamentos| Utilizados computadores dos laboratórios da UFG e pessoais | Sem custo

Devido a utilização de ambiente de trabalho acadêmico ou particular, os custos referentes com recursos físicos no projeto não foram aplicados

#7 Estimativas de Esforço e Custos

##7.1 Estimativas de Esforço

Estimativa de esforço para realização de uma funcionalidade com base no tempo:

|Métrica | Classificação | Valor |
|--------|---------------|-------|
|Menor ou igual a **1 dia** | Baixo | 1 |
|Entre **2 e 4 dias** | Médio | 2 |
|Maior que **4 dias** | Alto | 3|

Estimativa de esforço com base no escopo:

|Métrica | Classificação | Valor |
|--------|---------------|-------|
|Manutenção de Artefato | Alto | 3 |
|Revisão de Artefato | Médio | 2|
|Novo Artefato | Baixo | 1 |

##7.2 Custos

_Por ser um projeto acadêmico e por utilizar tecnologias Open Source (Código Aberto) e ambiente físico acadêmico, os custos financeiros não são aplicáveis a este projeto._

#8 Dados Relevantes do Projeto

O projeto será desenvolvido utilizando linguagens de programação e ferramentas _Open Source_ (Código Aberto).
O software será desenvolvido para ser utilizado na plataforma **Web**, utilizando as linguagens **PHP** para processamento de informações no servidor  com banco de dados **MySQL** e **Angular2** para o processamento de informações no cliente.


##8.1 Armazenamento dos artefatos e códigos

Os artefatos referentes a este projeto estão armazenados na Wiki e no GitHub, e para os codigos foi utilizado o Cloud9, segue em anexo o link dos repositórios:

* **[Clique aqui](https://github.com/ronynogueiras/ilovedoc)  para conferir o diretório no GitHub.**
* **[Clique aqui](https://github.com/ronynogueiras/ilovedoc/wiki)  para conferir o diretório no Wiki.**
* **[Clique aqui](https://https://c9.io/)  para conferir o diretório no Cloud9**

##8.2 Controle de acesso

Abaixo estão especificados as permissões de acesso para o dado conforme o integrante ou o perfil do integrante do projeto:

| Integrante ou Perfil | Leitura | Edição | Execução |
|--------|--------|--------|--------|
| Todos colaboradores (todos possuem o mesmo perfil) | Sim | Sim | Sim |

##8.3 Termos chave, acrônimos, abreviaturas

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


##8.4 Detalhamento dos Artefatos

Os artefatos gerados durante o processo possuem **Grau de Importância**, que varia de 0 a 10 levando em consideração o impacto no projeto, veja a tabela seguinte:

| Métrica | Importância |
|--------|--------|
|Entre 1 e 3| Baixo|
|Entre 4 e 7| Médio|
|Entre 8 e 10| Alto|
* Tabela para classificação do grau de importância.

Definição dos artefatos gerados em cada etapa do ciclo de vida são definidos na tabela abaixo:

| Artefato | Funcionalidade | Fase |Importância|
|----------|----------------|-----|-----------|
|Plano de Projeto| Definições gerais do projeto, como: custo, cronogramas, artefatos esperados, ciclo de vida e outros itens esperados nas etapas do ciclo de vida| Projeto | 10 |
|Relatório de Riscos | Definição dos possíveis riscos que poderão ocorrer durante o ciclo de vida do projeto| Análise | 5 |
| Relatório de Mudança | Responsável por armazenar informações relativas a mudanças de artefatos do projeto. | Todo o ciclo de vida | 7 |
| Código Fonte | Códigos produzidos durante a implementação e manutenção do produto de software ao longo do ciclo de vida| Implementação/Manutenção | 3 |
* Tabela com o detalhamento dos artefatos gerados no ciclo de vida

#9 Monitoramento

Os artefatos gerados e modificados no projeto deverão ser monitorados ao longo do desenvolvimento, a fim de estabelecer se o plano de projeto está sendo seguido ou não.
O monitoramento deve ser realizado pelo responsável indicado no item **Responsabilidades**, utilizando as ferramentas descritas na seção de recursos.

#10 Manutenção

Os pedidos de mudança deverão ser realizados utilizando o _Issues_ do repositório. As mudanças realizadas deverão ser documentadas no **Relatório de Mudanças** pelo responsável indicado na seção de **Responsabilidades**.

#11 Análise de Viabilidade

Com base na avaliação do plano de projeto, consideramos que o projeto é viavél nos seguintes aspectos:

| Aspecto | Viável? | Se não, porquê? |
|-----------|---------|---------|
| Comercial | Sim | |
| Financeiro | Sim | |
| Humano | Sim | |
| Tempo | Sim | |
| Técnico | Sim | |

#12 Aprovação Formal

O Plano de Projeto foi aprovado por todos colaboradores

* **[Clique aqui](https://github.com/ronynogueiras/ilovedoc/blob/master/docs/Aprovacao.jpg)  para conferir a Aprovação no GitHub.**
