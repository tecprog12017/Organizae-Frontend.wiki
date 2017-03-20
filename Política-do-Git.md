| Versão | Data | Editor | Motivo da Edição |
| ------ | ---- | ------ | ---------------- |
| 1.0 | 20/03/2017 | Matheus Joranhezon | Criação da política do git |

-----------------------------------------------------------------------------

## 1. Política de Branch

  As branchs devem ser criadas apenas para resolução de histórias de usuário, utilizando upper camel case, com o seguinte padrão: numerodaissue_historia. Exemplo: Para a história de usuário "01 - Realizar login" deve-se criar a branch 01_realizarLogin. Além disso, ao finalizar a histórias e checar os testes e as builds, deve-se utilizar o comando rebase na branch dev.

## 2. Política de Commits

  Os commits devem ser dados apenas em inglês, de maneira que devem ser dados apenas quando uma funcionalidade estiver funcionando, seguido de um commit de testes para a mesma funcionalidade.
  