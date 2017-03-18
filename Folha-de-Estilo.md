## 1. Introdução

  Este documento tem como objetivo definir uma folha de estilo a ser usada pelos desenvolvedores do software _Organizaê_, de maneira a definir um padrão a ser utilizado no código. Voltado para o frontend da aplicação, este documento irá definir padrões a serem utilizados em arquivos **Typescript**.

## 2. Padrões de Estilo

## 2.1 Padrões gerais

  Foi definido por meio de discussão do grupo na [reunião](https://github.com/tecprog12017/Organizae-Frontend/wiki/Ata-de-Reuniao-17-03-2017) do dia 17 de março de 2017 que os seguintes padrões seriam utilizados:

* **2.1.1** Dois espaços para identação;
* **2.1.2** Na identação de funções deve se abrir as chaves após um espaço em branco dos parenteses, além de um espaço em branco entre o nome da função e os parenteses;
* **2.1.3** Deve se utilizar uma linha em branco para separação de cada método;
* **2.1.4** Deve se comentar o método uma linha antes de sua declaração.

## 2.2 Padrões de Typescrpit

  Foi definido pelos membros do grupo que se utilizaria os padrões para utilização de Typescript sugeridos pelo framework [Angular](https://angular.io/docs/ts/latest/guide/style-guide.html), tendo em vista que é o framework que a equipe utilizará no projeto. Os seguintes padrões devem ser seguidos e respeitados.

### Regra do Um

* **2.2.1** Definir apenas um componente ou serviço por arquivo, de maneira a facilitar a leitura e entendimento de cada arquivo.

* **2.2.2** Definir funções pequenas, de maneira a facilitar a leitura de cada uma delas. Uma prática recomendada é a transformação funções grandes em várias pequenas funções.

### Convenções para Nomes

* **2.2.3** Utilizar um padrão para nomeamento de arquivos, de maneira a definir primeiramente seu nome e depois seu tipo. Além disso, deve se utilizar nomes significativos para cada arquivo.
  - Exemplo: Arquivo do componente login seria login.component.ts

* **2.2.4** Utilização de pontos e traços para a definição de um arquivo, de maneira a utilizar traços para separar palavras no nome e pontos para separar nome e tipo.
  - Exemplo: register-account.service.ts

* **2.2.5** Utilização de nomes de componentes padrões do Angular, de maneira a criar tipos de componentes apenas quando extremamente necessário.

* **2.2.6** Utilização de nomes signifativos para as classes instanciadas no arquivo, utilizando upper camel case e o reaproveitamento do nome do arquivo para classe.
  - Exemplo: O arquivo student.component.ts teria a classe StudentComponent.

* **2.2.7** Utilização de lower camel case para criação de pastas.

* **2.2.8** Reaproveitamento do nome de arquivos para criação do selector deste de maneira a não confundir com HTML.
  - Exemplo: O arquivo student-login.component.ts teria o selector 'student-login'

* **2.2.9** Utilização do nome da feature para criação de pipes.
  - Exemplo: O pipe @Pipe({ name: 'elipisses' })(...) seria do arquivo elipisses.pipe.ts.

* **2.2.10** Utilização do mesmo nome de arquivos para o arquivo teste, apenas adicionando o sufixo spec antes após o nome do arquivo.
  - Exemplo: O arquivo student.component.ts teria como arquivo de teste student.component.spec.ts.

* **2.2.11** Use o sufixo Module para arquivos que contenham Ng Module. Além disso, para arquivos de rotas deve-se adicionar o sufixo ''-routing''.
  - Exemplo: Arquivo de rotas seria heroes-routing.module.ts e o padrão seria heroes.module.ts.