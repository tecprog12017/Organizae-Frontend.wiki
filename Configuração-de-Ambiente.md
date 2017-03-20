------------------------------------

| Versão | Data | Editor | Motivo da Edição |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 20/03/2017 | Hugo Neves de Carvalho | Criando configuração de ambiente |
------------------------------------


## 1. Instalação nodeJS

Vamos comecar a configuração instalando primeiro o NodeJS, vamos utilizar a versão __v6.10.0__.  
Para instalar o __NodeJS__, insira:
```
$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
  
Obtendo sucesso nas etapas acima, execute e verifique se as versões são compatíveis:
```
$ nodejs -v
v6.10.0

$ npm -v
3.10.10
```
## 2. Instalação Cordova e Ionic

O próximo passo é a instalação dos frameworks __Cordova e  Ionic__.
  
Execute o seguinte comando:
```
$ sudo npm install -g ionic cordova
```
  
Após o sucesso na instalação dos frameworks, verifique as versões utilizando:
```
$ ionic -v
2.2.1

$ cordova -v
6.5.0
```

__Pronto, a configuração está finalizada.__

## 3. Testando instalação

Para um teste mais visível da instalação você pode criar um app de teste.  
Primeiro crie um projeto:
```
$ ionic start Teste1 --v2
```
  
Acesse a pasta do projeto e em seguida inicie o servidor ionic:
```
$ cd cutePuppyPics
$ ionic serve
```
  
Para observar o sucesso navegue até: http://localhost:8100/ e note a presença de um layout padrão.
