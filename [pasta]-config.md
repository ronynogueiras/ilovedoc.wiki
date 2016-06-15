### config

#### config.php

`conexaoBancoDados()`

Responsável por realizar a conexão com o Banco de Dados da Aplicação.

**Return**: Instância da conexão 

--- 

`query($sql,$parametros=null,$todos=true)`

Responsável por realizar uma consulta no banco de dados ( CRUD ).

**Parâmetros**

- **$sql** (string) - String de consulta no Banco de Dados 
- **$parametros** (array) - Parâmetros utilizados no SQL 
- **$todos** (boolean) - Flag para quantidade de resultados, se `true`, retorna todos os registro, se `false` retorna apenas um registro.

**Return**
 - array 

**Exemplo** 

``` 
$query  = query("SELECT * FROM tabela WHERE tb_campo=? AND tb_campo2=? ORDER BY tb_id DESC",array($campo,$campo2));
``` 
--- 

``site_url($str='')`` 

Responsável por retornar a URL do site com index.php, concatenada com o caminho passado.

**Parâmetros**

- **$str** (string) - Caminho da URL 

**Return** 
- string

--- 

``base_url($str='')`` 

Responsável por retornar a URL do site som index.php, concatenada com o caminho passado.

**Parâmetros**

- **$str** (string) - Caminho da URL 

**Return** 
- string 

---

``redirect($url)`` 

Responsável por redirecionar para a URL informada, se o caminho for vazio (''), redireciona para a home do site.

**Parâmetros**

- **$url** (string) - Caminho da URL 

**Return** 
- string 

--- 

``getResultJSON($status,$mensagem='',$url='',$dados='')`` 

Responsável por retornar um `JSON` padronizado para requisições AJAX. 
Visualizar padronização do retorno JSON [aqui]().

**Parâmetros**

- **$status** (string) - Status do processamento, 'success' ou 'error'
- **$mensagem** (string) - Mensagem de resultado do processamento
- **$url** (string) - URL para redirecionamento após a conclusão da requisição
- **$dados** (mixed) - Dados que podem ser utilizados após a requisições

**Return** 
- string 

--- 

``getView($view,$args=null)`` 

Responsável por carregar uma página de visualização que será exibida ao usuário.

**Parâmetros**

- **$view** (string) - Caminho para view, composto por pasta e nome do arquivo, para arquivos `php` não é necessário informar a extensão do arquivo.
- **$args** (array) - Variáveis que serão utilizadas dentro da view.  

**Return** 
- void 

**Exemplo** 
``` 
Controller

function exemplo(){
   getView('exemplo',array('nome'=>'Exemplo'));
}

View 

<h1><?php echo $nome;?></h1>

```
---

``getController($url)`` 

Responsável por carregar um controller e suas funções

**Parâmetros**

- **$url** (string) - URL da requisição 

**Return** 
- void 

--- 

``isJSON($string)`` 

Responsável por verificar se uma $string é json ou não.

**Parâmetros**

- **$string** (string) - String que será verificada 

**Return** 
- boolean