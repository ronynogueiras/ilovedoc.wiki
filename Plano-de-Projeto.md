# 1. Escopo do Projeto

A criação deste projeto tem o objetivo de auxiliar empresas e alunos na criação da documentação, controle, comunicação e execução de projetos de software em diferentes modelos/guias de implementação. Inicialmente a ferramenta disponiblizará os recursos de identificação do processo mais adequado para a empresa seguindo uma série de diretrizes pré-estabelecidas, modelos de implementação como MPS.Br Nível G e o desenvolvimento de um projeto utilizando a metodologia SCRUM.

## 1.1. Objetivos

O `NOME_DO_PROJETO`, tem o objetivo de facilitar a documentação, controle e organização de um projeto em desenvolvimento, oferecendo suporte à modelos e metodologias de desenvolvimento, inicialmente, será oferecido suporte a metodologia SCRUM e o modelo MPS.Br nível G.
O `NOME_DO_PROJETO` oferecerá templates de documentos referentes ao modelo/metodologia escolhido, o controle dos papéis dos integrantes da equipe, a comunicação entre os envolvidos no projeto e demais funcionalidades de apoio.

## 1.2. Estratégia Organizacional

Para o desenvolvimento deste projeto foi escolhido o ciclo de vida iterativo incremental em conjunto com a metodologia SCRUM.

![Ciclo de Vida](http://s32.postimg.org/hv704k6ol/Estrat_gia_Organizacional_YGG.png)

O ciclo de vida adotado é composto por:

- Análise
 - Análise e correções para fases seguintes
- Projeto
 - Planejamento da execução das fases seguintes
- Implementação
 - Execução do planejamento
- Verificação
 - Verificação da conformidade com o planejamento
- Liberação
 - Entrega da versão para teste de aceitação

Ao final do ciclo é realizada a **Liberação** de uma versão funcional do produto para o _Product Owner_ realizar o teste de aceitação, após a aceitação, a versão é colocada em produção, caso não haja aceitação pelo _Product Owner_, será avaliada as incosistências e realiazada as correções, e o ciclo de vida retorna ao início.

## 1.3 Detalhamento dos Artefatos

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
|Plano de Gerência de Configuração| Definição do controle de configuração do projeto, como nomenclatura, acessibilidade, armazenamento e controle de versão do projeto.| Análise | 8 |
|Relatório de Riscos | Definição dos possíveis riscos que poderão ocorrer durante o ciclo de vida do projeto| Análise | 5 |
| Relatório de Mudança | Responsável por armazenar informações relativas a mudanças de artefatos do projeto. | Todo o ciclo de vida | 7 |
| Código Fonte | Códigos produzidos durante a implementação e manutenção do produto de software ao longo do ciclo de vida| Implementação/Manutenção | 3 |
* Tabela com o detalhamento dos artefatos gerados no ciclo de vida

## 1.4 Estimativas de Esforço

Nesta seção é apresentada a estimativa de esforço em recursos humanos, financeiros e físicos do projeto.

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

Estimativa de esforço com base no custo:

_Por ser um projeto acadêmico e por utilizar tecnologias Open Source (Código Aberto), os custos financeiros não são aplicáveis a este projeto._

#2 Custo do Projeto

Devido a utilização de ferramentas e serviços _Open Source_ (Código aberto), os custos financeiros com ferramentas utilizadas nas fases de **Análise, Projeto, Implementação, Verificação** não são aplicados neste projeto.
As ferramentas utilizadas serão descritas na seção **Recursos**.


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

#4 Recursos

As ferramentas utilizadas para auxílio do desenvolvimento do produto de software são _Open Source_ (Código Aberto), e não possuem custo de utilização.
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

#5 Pontos de Controle 

Os pontos de controle são definidos para que ocorram entre a transição das fases do ciclo de vida do software, que foi descrito na Estratégia Organizacional.

#6 Gerencia de Riscos

Nesta seção são apresentados métricas e tipos de riscos que podem afetar o desenvolvimento do produto de software.

##6.1 Métricas de Risco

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

#6.2 Tipos de Risco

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


#7 Recursos Humanos

Este projeto possui como recursos humanos o grupo formado pelos alunos na disciplina de Gerência de Projeto. Os membros integrantes da equipe são descritos na seção **Responsabilidades**.

##7.1 Responsabilidades

As responsabilidades foram atribuídas de acordo com a necessidade do projeto. As responsabilidades são descritas na tabela a seguir.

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

##7.2 Riscos de Recursos Humanos

Os riscos de recursos humanos são descritos a seguir, o plano de contingência utilizado é descrito no documento **Gerência de Riscos**.

|Identificador| Nome | Classificação |
|-------------|-------|---------------|
|R07| Doença|  Baixo - **2**|
|R08| Saída de um membro | Médio - **3**|
|R09| Entrada de um membro | Médio - **3**|
|R10| Inexperiência| Médio - **3**|

#8 Detalhamento de Projeto

O projeto será desenvolvido utilizando linguagens de programação e ferramentas _Open Source_ (Código Aberto).
O software será desenvolvido para ser utilizado na plataforma **Web**, utilizando as linguagens **PHP** para processamento de informações no servidor  com banco de dados **MySQL** e **Angular2** para o processamento de informações no cliente.


##8.1 Armazenamento dos artefatos

Os artefatos gerados no projeto serão armazenados conforme o **Plano de Gerência de Configuração**. A partir do nível F do MPS.BR.

#9 Monitoramento

Os artefatos gerados e modificados no projeto deverão ser monitorados ao longo do desenvolvimento, a fim de estabelecer se o plano de projeto está sendo seguido ou não.
O monitoramento deve ser realizado pelo responsável indicado no item **Responsabilidades**, utilizando as ferramentas descritas na seção de recursos.

#10 Manutenção

Os pedidos de mudança deverão ser realizados utilizando o _Issues_ do repositório. As mudanças realizadas deverão ser documentadas no **Relatório de Mudanças** pelo responsável indicado na seção de **Responsabilidades**.

#11 Aprovação Formal

A aprovação deverá ser realizada por todos os envolvidos no projeto.