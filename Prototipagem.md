## **Nome/Propósito:**
 _INSERIR NOME PARA O SISTEMA_ 
- Linkar grupos de ajuda que necessitam de doações com potenciais doadores por proximidade e itens.

## **Business Case:**
 Existem no Brasil diversos grupos organizados em prol do bem alheio, que se reúnem para ajudar outros em situação de rua, que estão com fome, com frio, envolvidos com substâncias danosas ao seu próprio corpo e sem alento. Sem muito apoio financeiro, acabam retirando de seus próprios bolsos ou vão às ruas da forma que podem para que o projeto se mantenha. Do outro lado, temos indivíduos que possuem casa, comida, roupa e amor, e que querem ajudar o próximo e não sabem como, ou que simplesmente não conseguem dar o pontapé inicial para isto. O _INSERIR NOME PARA O SISTEMA_ vem para juntar estes dois lados em uma única causa, relacionando os itens que os grupos mais próximos do doador precisam (como roupas de frio, cobertores, alimentos não perecíveis, óleo usado, etc) com os que o doador pode prover. 

## **Processo de Negócio Principal:** 
Primeiro o grupo de ajuda cadastra suas informações de identificação, juntamente com a sua localização para recebimento das doações e os itens que utiliza em seu projeto. Da mesma forma, o doador irá cadastrar o itens que está disposto a doar. Após isto, o doador realizará uma busca no sistema utilizando seu endereço cadastrado ou algum outro endereço no momento da busca, e o sistema irá trazer os grupos mais próximos da localização informada e quais dos itens que ele está disposto a doar, eles recebem.

## **Entidades:**
- Grupo 
- Doador
- Item 
- Doação
- Chat

## **Casos de uso**: 
- Manutenção das necessidades do grupo (4 casos de uso - CRUD - Create, Read, Delete e Update)
- Manutenção das doações do doador (4 casos de uso - CRUD - Create, Read, Delete e Update)
- Buscar grupo por nome
- Buscar grupo por localidade
- Manutenção de Chat (2 casos de uso - CR - Create, Read)

## **Telas a projetar em HTML:** 
- Cadastro do grupo de ajuda
[![Cadastro-do-grupo---CADASTRO-DO-GRUPO-v2.png](https://imagensbrasil.org/images/2021/08/02/Cadastro-do-grupo---CADASTRO-DO-GRUPO-v2.png)](https://imagensbrasil.org/image/x4eUa)


- Cadastro de itens do doador
[![Cadastro-do-Doador---CADASTRO-DO-DOADOR-v2.png](https://imagensbrasil.org/images/2021/08/02/Cadastro-do-Doador---CADASTRO-DO-DOADOR-v2.png)](https://imagensbrasil.org/image/x4qb7)


- Busca de grupo de ajuda por localidade
[![Busca-de-grupo-de-ajuda-por-localidade---BUSCA-POR-LOCALIDADE7747026a31712536.png](https://imagensbrasil.org/images/2021/07/28/Busca-de-grupo-de-ajuda-por-localidade---BUSCA-POR-LOCALIDADE7747026a31712536.png)](https://imagensbrasil.org/image/xu2vL)


- Busca de grupo de ajuda por nome
[![Copy-of-Busca-de-grupo-de-ajuda-por-nome---BUSCA-POR-NOME.png](https://imagensbrasil.org/images/2021/07/28/Copy-of-Busca-de-grupo-de-ajuda-por-nome---BUSCA-POR-NOME.png)](https://imagensbrasil.org/image/xunuA)

## **Matriz CRUD**
|Funcionalidade\Entidades|Grupo|Doador|Item|Doação|Chat|
|-|-|-|-|-|-|
|Cadastrar Grupo|**C**||||
|Cadastrar Doador||**C**|||
|Buscar Grupo||**R**|||
|Buscar Doador|**R**||||
|Atualizar Cadastro|**U D**|**U D**|||
|Criar Doação||||**C**|
|Ver Doação|**R**|**R**||**U D**|
|Criar Mensagem|||||**C**|
|Ler Mensagem|||||**R**|

## **Matriz Perfil X Funcionalidade**
|Funcionalidade\Perfil|Grupo|Doador|
|-|-|-|
|Cadastrar Grupo|**X**||
|Cadastrar Doador||**X**|
|Buscar Grupo||**X**|
|Buscar Doador|**X**||
|Atualizar Cadastro|**X**|**X**|
|Criar Doação||**X**|
|Ver Doação|**X**|**X**|
|Criar Mensagem|**X**|**X**|
|Ler Mensagem|**X**|**X**|

## **Priorização dos requisitos**
1. Cadastro de grupo
2. Cadastro de Doador
3. Atualizar Cadastro
4. Criar Doação
5. Ver Doação
6. Buscar Grupo
7. Buscar Doador
8. Criar Mensagem
9. Ler Mensagem

