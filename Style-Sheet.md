------------------------------------

| Version | Date | Editor | Edit Reason |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 18/03/2017 | Matheus Joranhezon | Creating style sheet |
| 1.1 | 18/03/2017 | Matheus Joranhezon | Creating summary |
| 1.2 | 18/03/2017 | Matheus Joranhezon | Adding image example|
| 1.3 | 19/03/2017 | Fabíola Malta | Adding General Patterns topics|
| 1.4 | 19/03/2017 | Renata Souza  | Review |
| 1.5 | 19/03/2017 | Matheus Joranhezon | Review |
| 1.6 | 21/03/2017 | Fabíola Malta | English Translation |
| 1.7 | 22/03/2017 | Luis Gustavo | Review and English Translation |
| 1.8 | 22/03/2017 | Luis Gustavo | Finishing translating |
| 1.9 | 04/04/2017 | Vitor Menezes | Review |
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

* **2.1.1** Two-space indents;
* **2.1.2** On function indentation, bracket must be open after one white space from parentheses and there must be a white space between function name and parentheses;
* **2.1.3** There must be a white line separating methods;
* **2.1.4** There must be a comment a line before a method declaration;
* **2.1.5** It should be used lower camel case for variables and methods names;
* **2.1.6** It should be used upper camel case for classes names;
* **2.1.7** Constants must be represented with suffix  _const_.

  - Example: [[images/CommentLineExample.png]]

* **2.1.8** There is a limit of 80 characters per code line;
* **2.1.8** It should be used single quotes unless it's a JSON being written. For example:
    
    var foo = 'bar'; **Correct**

    var foo = "bar"; **Incorrect**


## 2.2 Typescript Patterns

 It was defined by team members that it will be applied Typescript patterns suggested by [Angular](https://angular.io/docs/ts/latest/guide/style-guide.html) framework, since it's our project framework. The following patterns should be used and respected.

### Rule of One

* **2.2.1** Define one thing, such as a service or component, per file, making it easier to read and understand each file.
  Example: 

**Incorrect**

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

**Correct**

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

* **2.2.2** Define small functions, making it easier to read each one of them. A recommended practice is transforming functions with lots of lines in multiples functions with fewer lines. The line limit for a function is 80.

### Name Convention

* **2.2.3** Using a pattern to name files, in a way that it must be defined first its name and then its type. Besides that, it must be used meaningful names for each file.
  - Example: File for login components would be login.component.ts

* **2.2.4** Define file name using dots and traces, in a way that traces separate words in name and dots separate name and type.
  - Example: register-account.service.ts

* **2.2.5** Components must be named in Angular's patterns, creating all kinds of components only when extremely required.

* **2.2.6** Using meaningful names for the instanced classes in the file, using upper camel case and reusing the name of the file for the class.
  - Example: The file student.component.ts would have the class StudentComponent.

* **2.2.7** Using lower camel case to create folders.

* **2.2.8** Reusing the name of the files to create for the creating of this selector, so as not to confuse with HTML.
  - Example: The file student-login.component.ts would have the selector 'student-login'

* **2.2.9** Using the name of the feature to create pipes.
  - Example: The pipe @Pipe({ name: 'elipisses' })(...) would be of the file elipisses.pipe.ts.

* **2.2.10** Using the same name of the files for the test file, only adding the suffix spec after the name of the file.
  - Example: The file student.component.ts would have the test file student.component.spec.ts.

* **2.2.11** Using the suffix module to files that has Ng Module. Besides that, to route files it should be added the suffix ''-routing''.
  - Example: Route File would be heroes-routing.module.ts and the standard would be heroes.module.ts.

### Folder convention

* **2.2.12** Creating folders with meaningful names for the features, in lower camel case.
  - Example: To the files referring to login system, should be created the Login folder.

* **2.2.13** Organize files in folders that refer to such functionality.
  - Example: The files which refer to login must belong to the Login folder.

* **2.2.14** Every component must have it's own folder, in order to organize and improve understanding of the relationship between files.

### Component convention

* **2.2.14** Every component must have a selector, in order to facilitate the call of such template in another component.

* **2.2.15** Every component must have an html file with the same name as it, in order to locate the style that such component should follow.
  - Example: The component hero.component.ts must have a corresponding component called hero.component.html

* **2.2.16** Every component must have an css file with the same name as it, in order to locate the details and patterns that such component should follow.
  - Example: The component hero.component.ts must have a corresponding component called hero.component.css