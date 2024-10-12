# Trabalho realizado na semana #4

# SEED Labs – Environment Variable and Set-UID Program Lab | CosmicSting

## Introdução

- Com base no tutorial presente em https://seedsecuritylabs.org/Labs_20.04/Software/Environment_Variable_and_SetUID/, foi elaborado o seguinte trabalho na aula de dia 11 de outubro. 


## Exploração das _tasks_
###  Task 1: Manipulating Environment Variables
- Nesta tarefa, estudamos os comandos que podem ser usados para definir e remover variáveis de ambiente no Bash. As variáveis de ambiente são variáveis dinâmicas que influenciam o comportamento dos processos em execução num sistema. Elas podem ser vistas e manipuladas de várias formas e aqui abordamos as principais técnicas.

####  Explicação Teórica
- As variáveis de ambiente são armazenadas numa área de memória que é passada de um processo pai para os seus processos filhos. Estas variáveis podem afetar o comportamento de programas e comandos, como o local onde um programa procura binários executáveis (através da variável PATH) ou o diretório de trabalho atual (PWD).
- No sistema Linux, as variáveis de ambiente podem ser visualizadas e manipuladas através de comandos como **printenv**, **env**, **export**, e **unset**.

**printenv/env:** Mostram as variáveis de ambiente e os seus valores.
**export:** Define ou altera o valor de uma variável de ambiente.
**unset:** Remove uma variável de ambiente.

####  Passo a Passo

**1) Verificar variáveis de ambiente:**
- Para listar todas as variáveis de ambiente, usamos o comando:
`printenv`

- Se quisermos verificar uma variável específica, como o diretório de trabalho atual (PWD), usamos:
`printenv PWD`

- Alternativamente, podemos usar o comando env:
`env | grep PWD`

**2) Definir uma variável de ambiente:**
- Para definir uma variável de ambiente no Bash, usamos o comando export:
`export MY_VAR="Hello World"`

**3) Remover uma variável de ambiente:**
- Para remover (unset) uma variável de ambiente, usamos o comando unset:
`unset MY_VAR`
Nota: A variável MY_VAR deixará de estar disponível após este comando.



*Figuras 1-: Capturas de ecrã do trabalho desenvolvido na aula durante a task_1*
