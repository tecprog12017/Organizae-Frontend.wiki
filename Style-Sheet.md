------------------------------------

| Versão | Data | Editor | Motivo da Edição |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 18/03/2017 | Matheus Joranhezon | Criando a folha de estilo |
| 1.1 | 18/03/2017 | Matheus Joranhezon | Criando sumário para navegação da folha |
| 1.2 | 18/03/2017 | Matheus Joranhezon | Adicionando imagem para exemplo em padrões gerais|
| 1.3 | 19/03/2017 | Fabíola Malta | Adicionando tópicos de padrões gerais|
| 1.4 | 19/03/2017 | Renata Souza  | Revisão |
| 1.5 | 19/03/2017 | Matheus Joranhezon | Revisão |
| 1.6 | 21/03/2017 | Fabíola Malta | English Translation |
------------------------------------

## Summary

* 1 [Introduction](https://github.com/tecprog12017/Organizae-Frontend/wiki/Folha-de-Estilo#1-introdu%C3%A7%C3%A3o)
* 2 [Style Patterns](https://github.com/tecprog12017/Organizae-Frontend/wiki/Folha-de-Estilo#2-padr%C3%B5es-de-estilo)
  - 2.1 [Default Patterns](https://github.com/tecprog12017/Organizae-Frontend/wiki/Folha-de-Estilo#21-padr%C3%B5es-gerais)
  - 2.2 [Typescript Patterns](https://github.com/tecprog12017/Organizae-Frontend/wiki/Folha-de-Estilo#22-padr%C3%B5es-de-typescript)

## 1. Introduction

 This document has the goal to define a style sheet that will be used by the team of the software _Organizaê_, to ensure that a pattern is followed while the team produces the code. This style sheet is focused on the frontend patterns that will be followed, as well as **Typescript** and **Javascript** default patterns.

## 2. Style Patterns

## 2.1 General Patterns

  It was defined during our [meeting](https://github.com/tecprog12017/Organizae-Frontend/wiki/Ata-de-Reuniao-17-03-2017) which happened on 17th march that the following patterns would be followed in the project, being  our code typescript or javascript:

* **2.1.1** Two indents spaces;
* **2.1.2** Na indentação de funções, deve-se abrir as chaves após um espaço em branco dos parênteses, além de um espaço em branco entre o nome da função e os parênteses;
* **2.1.3** Deve-se utilizar uma linha em branco para separação de cada método;
* **2.1.4** Deve-se comentar o método uma linha antes de sua declaração.
* **2.1.5** Deve-se utilizar lower camel case para nomes de variáveis e métodos.
* **2.1.6** Deve-se utilizar upper camel case para nomes de classes.
* **2.1.7** Utilização do sufixo _const_ para variáveis em que o valor será constante durante todo o ciclo da aplicação.

  - Exemplo: [[images/CommentLineExample.png]]

* **2.1.8** Limite de 80 caracteres por linha de código;
* **2.1.8** Deve-se utilizar aspas simples a não ser que esteja escrevendo um texto em JSON. Exemplo: 
    
    var foo = 'bar'; **Correto**

    var foo = "bar"; **Incorreto**


## 2.2 Padrões de Typescript

 Foi definido pelos membros do grupo que serão aplicados os padrões para utilização de Typescript sugeridos pelo framework [Angular](https://angular.io/docs/ts/latest/guide/style-guide.html), tendo em vista que é o framework que a equipe utilizará no projeto. Os seguintes padrões devem ser seguidos e respeitados.

### Regra do Um

* **2.2.1** Definir apenas um componente ou serviço por arquivo, de maneira a facilitar a leitura e entendimento de cada arquivo.
  Exemplo: 

**Incorreto**

```
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { BrowserModule } from '@angular/platform-browser';
import { NgModule, Component, OnInit } from '@angular/core';
class Hero {
  id: number;
  name: string;
}
@Component({
  selector: 'my-app',
  template: `
      <h1>{{title}}</h1>
      <pre>{{heroes | json}}</pre>
    `,
  styleUrls: ['app/app.component.css']
})
class AppComponent implements OnInit {
  title = 'Tour of Heroes';
  heroes: Hero[] = [];
  ngOnInit() {
    getHeroes().then(heroes => this.heroes = heroes);
  }
}
@NgModule({
  imports: [ BrowserModule ],
  declarations: [ AppComponent ],
  exports: [ AppComponent ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
platformBrowserDynamic().bootstrapModule(AppModule);
const HEROES: Hero[] = [
  {id: 1, name: 'Bombasto'},
  {id: 2, name: 'Tornado'},
  {id: 3, name: 'Magneta'},
];
function getHeroes(): Promise<Hero[]> {
  return Promise.resolve(HEROES); // TODO: get hero data from the server;
}
```  

**Correto**

```
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { BrowserModule } from '@angular/platform-browser';
import { NgModule, Component, OnInit } from '@angular/core';
class Hero {
  id: number;
  name: string;
}
@Component({
  selector: 'my-app',
  template: `
      <h1>{{title}}</h1>
      <pre>{{heroes | json}}</pre>
    `,
  styleUrls: ['app/app.component.css']
})
class AppComponent implements OnInit {
  title = 'Tour of Heroes';
  heroes: Hero[] = [];
  ngOnInit() {
    getHeroes().then(heroes => this.heroes = heroes);
  }
}
@NgModule({
  imports: [ BrowserModule ],
  declarations: [ AppComponent ],
  exports: [ AppComponent ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
platformBrowserDynamic().bootstrapModule(AppModule);
const HEROES: Hero[] = [
  {id: 1, name: 'Bombasto'},
  {id: 2, name: 'Tornado'},
  {id: 3, name: 'Magneta'},
];
function getHeroes(): Promise<Hero[]> {
  return Promise.resolve(HEROES); // TODO: get hero data from the server;
}
```

* **2.2.2** Definir funções com poucas linhas, de maneira a facilitar a leitura de cada uma delas. Uma prática recomendada é a transformação de funções com muitas linhas em várias funções de poucas linhas. O limite de linhas para função é de 80 linhas.

### Convenções para Nomes

* **2.2.3** Utilizar um padrão para nomear arquivos, de maneira a definir primeiramente seu nome e depois seu tipo. Além disso, deve-se utilizar nomes significativos para cada arquivo.
  - Exemplo: Arquivo do componente login seria login.component.ts

* **2.2.4** Utilização de pontos e traços para a definição de um arquivo, de maneira a utilizar traços para separar palavras no nome e pontos para separar nome e tipo.
  - Exemplo: register-account.service.ts

* **2.2.5** Utilização de nomes de componentes padrões do Angular, de maneira a criar tipos de componentes apenas quando extremamente necessário.

* **2.2.6** Utilização de nomes significativos para as classes instanciadas no arquivo, utilizando upper camel case e o reaproveitamento do nome do arquivo para classe.
  - Exemplo: O arquivo student.component.ts teria a classe StudentComponent.

* **2.2.7** Utilização de lower camel case para criação de pastas.

* **2.2.8** Reaproveitamento do nome de arquivos para criação do selector deste de maneira a não confundir com HTML.
  - Exemplo: O arquivo student-login.component.ts teria o selector 'student-login'

* **2.2.9** Utilização do nome da feature para criação de pipes.
  - Exemplo: O pipe @Pipe({ name: 'elipisses' })(...) seria do arquivo elipisses.pipe.ts.

* **2.2.10** Utilização do mesmo nome de arquivos para o arquivo teste, apenas adicionando o sufixo spec após o nome do arquivo.
  - Exemplo: O arquivo student.component.ts teria como arquivo de teste student.component.spec.ts.

* **2.2.11** Utilização do sufixo module para arquivos que contenham Ng Module. Além disso, para arquivos de rotas deve-se adicionar o sufixo ''-routing''.
  - Exemplo: Arquivo de rotas seria heroes-routing.module.ts e o padrão seria heroes.module.ts.

### Convenções para Pastas

* **2.2.12** Criação de pastas com nomes significativos para as features, em upper camel case.
  - Exemplo: Para os arquivos referentes ao sistema de login, deve ser criada a pasta Login.

* **2.2.13** Organização de arquivos nas pastas que são referentes a tal funcionalidade.
  - Exemplo: Os arquivos referentes a login devem pertencer a pasta Login.

* **2.2.14** Todo componente deve ter sua própria pasta, de maneira a organizar e melhorar o entendimento do relacionamento entre arquivos.

### Convenções para Componentes

* **2.2.14** Todo componente deve possuir um selector, de maneira a facilitar a chamada de tal template em outro componente.

* **2.2.15** Todo componente deve possuir um arquivo html com o mesmo nome que ele, de maneira a localizar o estilo que tal componente deve seguir.
  - Exemplo: O componente hero.component.ts deve possuir um correspondente chamado hero.component.html

* **2.2.16** Todo componente deve possuir um arquivo css com o mesmo nome que ele, de maneira a localizar os detalhes e padrões que tal componente deve seguir.
  - Exemplo: O componente hero.component.ts deve possuir um correspondente chamado hero.component.css