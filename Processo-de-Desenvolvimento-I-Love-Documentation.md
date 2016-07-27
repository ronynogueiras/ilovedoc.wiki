Índice
--- 

1. [Propósito](#prop%C3%B3sito)
2. [Escopo](#escopo)
3. [Políticas](#pol%C3%ADticas)
4. [Diretrizes](#diretrizes)
5. [Processo do Projeto](#processo-do-projeto)
6. [Processo de Qualidade](#processo-de-qualidade)
7. [Processo de Elicitação dos Requisitos](#processo-de-elicita%C3%A7%C3%A3o-dos-requisitos)
8. [Processo da Gerência de Configuração](#processo-da-ger%C3%AAncia-de-configura%C3%A7%C3%A3o)

--- 

### Propósito
	
O documento de processo de desenvolvimento tem a finalidade de definir e planejar as etapas do desenvolvimento do projeto, para garantir que o projeto está sendo executado conforme o esperado.
Este documento fornece o detalhamento das etapas que o projeto possui, a fim de verificar possíveis desvios do planejado.
A atualização do processo utilizado ocorre a medida que a organização evolui.

### Escopo

O processo adotado fornece a base para a utilização do SCRUM associado ao nível F do MPS.Br. 

### Políticas

As políticas definidas são: 

- Aderência ao Nível F do MPS.Br
- O ciclo de vida deve seguir o modelo iterativo e incremental proposto pela metodologia SCRUM
- A iteração (Sprint) deve ser planejada
- Marcos e pontos de controle devem ser definidos
- O cronograma deve ser definido

### Diretrizes 

As diretrizes definidas são: 

- Dados relevantes do projeto 
  - Utilizar ferramenta para controle de acesso, armazenamento e disponibilização dos artefatos do projeto para os envolvidos no projeto.
- Modelo do ciclo de vida 
  - O modelo de ciclo de vida adotado deve ser de acordo com a metodologia SCRUM, iterativo e incremental.
- Estimativa e Custos
  - Deve ser estimado o custo para a concepção do projeto, utilizando técnicas adequadas de medição do custo de desenvolvimento. 
- Responsabilidades
  - As responsabilidades dos envolvidos deve ser definida e disponiblizada para todos os envolvidos

## Processo do Projeto

![Processo](https://s32.postimg.org/mvjr80o45/Processo_ILDv_1_1.png)

### Atividades do Processo do Projeto
	
As atividades previstas para serem executadas no desenvolvimento do produto são:
	
1. **Planejamento do Sprint 1**
2. **Planejamento do Sprint 2**
3. **Execução do Sprint**
   1. Reunião diária
   2. Revisão do Sprint
   3. Retrospectiva do Sprint
4. **Entrega do Produto** 

- **Planejamento do Sprint 1** 
  - Definição das atividades que possuem maior prioridade de entrega
  - Saída: _Backlog do Produto_
- **Planejamento do Sprint 2** 
  - Projeto e definir as tarefas e histórias que serão executadas no Sprint
  - Saída: _Backlog do Sprint_
- **Execução do Sprint**
  - As tarefas definidas para o Sprint são executadas 
  - Saída: _Produto_ 
  1. **Reunião Diária**
	- Realização de reunião para a identificação de impedimentos na execução das atividades
	- Saída: _Backlog de Impedimentos_
  2. **Revisão do Sprint**
	- Realização do Sprint para verificação da atividades desenvolvidas
	- Saída: _Documento de Revisão do Sprint_
  3. **Retrospectiva do Sprint**
	- Realização de reunião com todos os envolvidos no projeto para demonstrar as lições aprendidas no projeto.
	- Saída: _Documento de Retrospectiva do Sprint_
- **Entrega do Produto**
  - Realização da entrega de funcionalidades que agregam valor ao projeto
  - Saída: _Novas funcionalidades_


## Processo de Qualidade

![Processo](https://s31.postimg.org/cv1kg4l8r/bpmngqa.jpg)

### Atividades do Processo de Qualidade
	
As atividades previstas para serem executadas no desenvolvimento do produto são:
	
1. Realizar Checklist de Qualidade
  * Uma vez em cada Sprint, na etapa de Correção da Sprint apos a execução da sprint, fica estipulado para o gerente de qualidade executar o checklist de qualidade em todos artefatos do projeto
2. Satisfação dos parâmetros do Checklist
  * Fica estipulado pelo Gerente de Qualidade a avaliação de adequação dos artefatos de acordo com  os parâmetros do checklist
3. Artefato Satisfatório
  * Quando satisfatório é finalizado o processo de qualidade e o artefato é aprovado pelo Gerente de Qualidade
4. Artefato Não Satisfatório
  * Quando o artefato não satisfaz algum item do checklist de gerencia de qualidade o mesmo é reprovado
5. Refatoração do Artefato
  * Caso o artefato tenha sido satisfatório o processo é finalizado na etapa 3, caso o artefato seja não satisfatório, fica estipulado a etapa de Refatoração do Artefato. Onde é criado um cartão de não conformidade na ferramenta Trello, e este encaminhado ao Gerente de Projetos para ser reencaminhado a equipe responsável, onde este cartão aponta as irregularidades do artefato para que o mesmo seja refatorado, e então apos refatoração o artefato passa por um novo ciclo de qualidade voltando para a primeira etapa, a de Realizar Checklist de Qualidade.


##Processo de Elicitação dos Requisitos

Segue abaixo as atividades que deverão ser seguidas para efetuar o levantamento de requisitos junto ao **Product Owner**, como pricipal conhecedor dos requisitos o Product Owner fará neste processo o papel de fornecedor dos requisitos.

###Atividas a serem executadas para Elicitação de **NOVOS** Requisitos:
<table>
<tr><td>nº</td><td>Descrição</td></tr>
<tr><td>01</td><td>Entrevista com **Product Owner**</td></tr>
<tr><td>02</td><td>Capturar os requisitos funcionais como **Product Owner**</td></tr>
<tr><td>03</td><td>Documentar as histórias de usuário e documentar ultilizando as diretrizes de documentação</td></tr>
<tr><td>04</td><td>Após levantamento de história com o usuário reunir-se com o **Scrum Master**, para acetar os pontos: análise de impacto, viabilidade, prazo estimado</td></tr>
<tr><td>05</td><td>Reunir-se com a equipe para obter comprometimento da equipe para com as histórias levantadas</td></tr>
</table>
##Atividas a serem executadas para  **Mudança de Requisitos**:
<table>
<tr><td>nº</td><td>Descrição</td></tr>
<tr><td>01</td><td>Conversa/Entrevista com **Product Owner**, junto com **Scrum Master**</td></tr>
<tr><td>02</td><td>Verificar quanto(s) requisito(s) sofreram alterações</td></tr>
<tr><td>03</td><td>Localizar todos os requisitos que sofreram alterações e corrigir os cartões na ferramenta trello.com</td></tr>
<tr><td>04</td><td>Reunir-se com a equipe para obter comprometimento da equipe para com as histórias que sofreram alteração</td></tr>
</table>
## Atividas a serem executadas para  **Acompanhamento dos Requisitos**:
<table>
<tr><td>nº</td><td>Descrição</td></tr>
<tr><td>01</td><td>Semanalmente, analisar quais requisitos foram desenvolvidos</td></tr>
<tr><td>02</td><td>Quais requisitos foram alterados</td></tr>
<tr><td>03</td><td>Comunicar ao Scrum Master sobre qualquer atrazo, na entrega de qualquer requisito</td></tr>
<tr><td>04</td><td>Verificar concistencia dos requisitos entregues.</td></tr>
</table>
***

**Diretrizes - Documentação dos Requisitos:** Para a documentação dos requisitos, este processo usara da estratégia de cartões, sendo estes cartões a única maneira de documentar requisitos, funcionais e não-funcionais, e vedado qualquer outra forma de documentação de requisitos. Para auxilio na documentação deverá necessáriamente usar da ferramenta trello.com, pois a mesma auxilia a criação de cartões. Para controle data, nivel de urgência, responável  deverá ser ultilizado os recursos da ferramenta trello.com. Para rastreabilidade deverá ser associado o link do commit junto ao comentário do requisito concluído.


##Processo da Gerência de Configuração
![Configuracao.PNG](https://github.com/ronynogueiras/ilovedoc/blob/master/static/img/Configuracao.png?raw=true)

### Atividades do Processo de Gerência de Configuração
	
As atividades previstas para serem executadas no desenvolvimento do produto são:
	
1. Realizar estabelecer um Sistema de Gerência de Configuração é mantido
  * A utilização do Github com auxílio do GitKraken são nossas ferramentas de repositório para Controle da Configuração;
2. Os itens de configuração são identificados com base em critérios estabelecidos
  * No Inicío do Sprint 3 fora estabelecido um Plano de Gerência de Configuração a se seguir, contendo todas as instruções e padrões a serem seguidos;
3. Baseline dos Itens de Configuração
  * Quando necessário e/ou ao final de cada Sprint o Gerente de Configuração ou o Gerente de Projeto estabelecem Baselines ao longo do Projeto;
  * Estas estão especificados no Plano de Gerência de Configuração; 
4. Registro e disponibilização das Baselines
  * As baselines serão criadas e disponibilizadas no repositório para todos os membros do Projeto;
5.  Mudanças nos itens de configuração são controladas
	* Caso haja necessidade de solictar mudança, o membro da equipe solicitará via Trello para os Gerentes do Projeto, tal mudança, que será analisada, aprova ou rejeitada e posteriormente implementada, vislumbrando possíveis impactos;
6.  O armazenamento, o manuseio e a liberação de itens de configuração e baselines são controlados
	* Os Gerentes ficam a par a cada manuseio do repositório;
7.  Conferências são realizadas para verificação
	* O Gerente de Configuração de tempos em tempos analisa o andamento do projeto, a fim de averiguar se os padrões definidos no Plano de Gerência de Configuração estão sendo seguidos.


## Todos os cartões deverão obrigátoriamente segui o seguinte Layout
<table>
<tr><td>ID</td><td>Descrição</td></tr>
<tr><td>001</td><td>xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx</td></tr>
</table>
##Artefatos Produzidos:
Cartões da ferramenta trello.com.


   
  
### Recursos

Os recursos para o desenvolvimento do produto, como ferramentas e estudos devem ser definidos na documentação do projeto, de modo que esteja em conformidade com as [Diretrizes](#diretrizes) definidas no processo.

