# Trabalho realizado na semana #4

# SEED Labs – Environment Variable and Set-UID Program Lab 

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


![print1](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print1.png)
![print3](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print3.png)
![print4](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/Screenshot_2024-10-18_at_10.55.28.png)
![print5](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print5.png)

*Figuras 1-4: Capturas de ecrã do trabalho desenvolvido na aula durante a task_1*


###  Task 2: Passing Environment Variables from Parent Process to Child Process
- Nesta tarefa, estudamos como um processo filho herda as variáveis de ambiente do seu processo pai. No Unix, o comando `fork()` é utilizado para criar um novo processo duplicando o processo chamador. O processo resultante (chamado de processo filho) é uma cópia exata do processo chamador (pai), mas alguns elementos não são herdados. A nossa intenção é verificar se as variáveis de ambiente são herdadas do processo pai para o filho.

####  Explicação Teórica

- Quando um processo é duplicado usando o comando `fork()`, o processo filho herda a maioria dos atributos do processo pai, incluindo as variáveis de ambiente. Isso significa que as variáveis de ambiente que estavam disponíveis para o processo pai também estarão disponíveis para o processo filho, a menos que sejam explicitamente modificadas.

- O comando `fork()` é um dos blocos fundamentais de construção em sistemas Unix para criar novos processos. O comportamento do processo filho é uma cópia quase idêntica do pai, exceto alguns detalhes, como o ID do processo. No entanto, o ambiente do pai, incluindo variáveis de ambiente, é copiado para o filho.


####  Passo a Passo

**1) Criação, compilação e execução do código:**
- Para este passo, utilizamos o seguinte programa `myprintenv.c`: 

```
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

extern char **environ;

void printenv() {
    int i = 0;
    while (environ[i] != NULL) {
        printf("%s\n", environ[i]);
        i++;
    }
}

void main() {
    pid_t childPid;
    switch(childPid = fork()) {
        case 0: /* child process */
            printenv();  // ➀
            exit(0);
        default: /* parent process */
            //printenv();  // ➁
            exit(0);
    }
}
```

- O código acima cria um processo filho usando `fork()` e executa a função `printenv()` para listar as variáveis de ambiente no processo filho.

- O código pode ser compilado com o comando:

`gcc myprintenv.c -o myprintenv`

- Em seguida, executamos o binário gerado e guardamos a saída num ficheiro:

`./myprintenv > output_child.txt`



**2) Modificar o código para o processo pai:**

- Agora, comentamos a função `printenv()` na secção do processo filho (➀) e descomentamos a função `printenv()` no processo pai (➁). 
- O código fica da seguinte forma:

```
void main() {
    pid_t childPid;
    switch(childPid = fork()) {
        case 0: /* child process */
            //printenv();  // ➀
            exit(0);
        default: /* parent process */
            printenv();  // ➁
            exit(0);
    }
}
```

- Compilamos novamente o programa e executamos para guardar a saída do processo pai:

`./myprintenv > output_parent.txt`


`3) Comparar as saídas:`
- Para comparar os dois ficheiros de saída, usamos o comando `diff`:

`diff output_child.txt output_parent.txt`


####  Obervações
**1 - Saída do Processo Filho:** Quando a função `printenv()` foi chamada no processo filho, todas as variáveis de ambiente herdadas do processo pai foram listadas. Isso demonstra que o processo filho herda as variáveis de ambiente do processo pai.

**2 - Saída do Processo Pai:** Quando a função `printenv()` foi chamada no processo pai, observamos a mesma lista de variáveis de ambiente que no processo filho, confirmando que, no caso básico, as variáveis de ambiente são copiadas do pai para o filho.

**3 - Comparação:** O comando diff não mostrou diferenças entre as duas saídas, o que confirma que as variáveis de ambiente são herdadas sem alterações pelo processo filho.


![print6](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print6.png)
![print7](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print7.png)
![print8](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/Screenshot_2024-10-18_at_11.59.21.png)
*Figuras 5-7: Capturas de ecrã do trabalho desenvolvido na aula durante a task_2*



####  Conclusão 
- Através desta experiência, podemos concluir que, quando um processo é duplicado utilizando o comando `fork()`, as variáveis de ambiente são corretamente herdadas do processo pai para o filho. Isso é esperado, uma vez que o ambiente do processo é copiado durante a chamada `fork()`. No entanto, alguns atributos específicos podem não ser herdados.




###  Task 3: Environment Variables and execve(): 
- Nesta tarefa, estudamos como as variáveis de ambiente são afetadas quando um novo programa é executado através da função `execve()`. Ao contrário de outras funções de criação de processos, o `execve()` não cria um novo processo; em vez disso, ele sobrepõe o texto, os dados e a pilha do processo chamador com os do novo programa carregado. O nosso objetivo é verificar se as variáveis de ambiente são automaticamente herdadas pelo novo programa.

####  Explicação Teórica
A função `execve()` é usada para executar um novo programa no contexto do processo chamador. Quando `execve()` é chamado, o programa carregado substitui o conteúdo do processo chamador, incluindo as suas variáveis de ambiente, a menos que sejam explicitamente passadas durante a chamada da função.

Existem três argumentos principais para a função `execve()`:

- O caminho para o programa a ser executado (argv[0]).
- Uma lista de argumentos para o programa (argv).
- Um array contendo as variáveis de ambiente que o novo programa deve usar (environ).

Se o último argumento (`environ`) for `NULL`, o novo programa pode não herdar as variáveis de ambiente do processo chamador, o que nos leva ao primeiro passo desta tarefa.


####  Passo a Passo
**1) Compilar e Executar o Código:**

- O seguinte programa `myenv.c` executa o programa `/usr/bin/env`, que imprime as variáveis de ambiente do processo atual:

```
#include <unistd.h>

extern char **environ;

int main() {
    char *argv[2];
    argv[0] = "/usr/bin/env";
    argv[1] = NULL;
    execve("/usr/bin/env", argv, NULL);  // ➀
    return 0;
}
```

- Compila-se o programa com o comando:

`gcc myenv.c -o myenv`


- Ao executar o binário gerado, observamos o seguinte:

./myenv


**Observação:** Ao usar `NULL` como o terceiro argumento no `execve()`, o novo programa `/usr/bin/env` não herda as variáveis de ambiente do processo chamador. Assim, o programa imprime uma lista vazia de variáveis de ambiente.


**2) Modificar a chamada do `execve()`:**

- Agora, alteramos a chamada do `execve()` na linha ➀ para incluir explicitamente o array environ:

`execve("/usr/bin/env", argv, environ);`


- Compilamos novamente e executamos o programa:

```
gcc myenv.c -o myenv
./myenv
```


**Observação:** 

Desta vez, o novo programa `/usr/bin/env` herda corretamente as variáveis de ambiente do processo chamador, imprimindo todas as variáveis que estavam definidas antes de o `execve()` ser chamado.


![print10](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print10.png)
*Figura 8: Captura de ecrã do trabalho desenvolvido na aula durante a task_3*



####  Conclusão 
- Através desta experiência, observamos que, quando o argumento `environ` é definido como `NULL` na função `execve()`, o novo programa não herda as variáveis de ambiente do processo chamador.
- No entanto, quando passamos explicitamente o array `environ` ao `execve()`, o novo programa herda corretamente todas as variáveis de ambiente.
- Isto demonstra que o comportamento das variáveis de ambiente no novo programa depende do conteúdo do terceiro argumento da função `execve()`.




###  Task 4: Environment Variables and system() 
Nesta tarefa, estudamos como as variáveis de ambiente são afetadas quando um novo programa é executado através da função `system()`. Ao contrário de `execve()`, que executa diretamente um comando, a função `system()` invoca o shell (`/bin/s`h) para executar o comando. Isso significa que o comando é executado no contexto do shell, e as variáveis de ambiente do processo chamador são passadas para o shell e, consequentemente, para o programa invocado.


####  Explicação Teórica
A função `system()` é uma função da biblioteca de C que facilita a execução de comandos de sistema diretamente a partir de um programa. No entanto, ao contrário de `execve()`, que substitui o processo corrente por um novo processo executando o comando especificado, `system()` usa o shell (`/bin/sh -c`) para executar o comando. Isto significa que a função `system()` invoca primeiro o shell, e depois o shell executa o comando. As variáveis de ambiente são passadas para o novo programa através do shell.


Por outras palavras, a função `system()` segue este processo:
- Executa `/bin/sh`.
- O shell invoca o comando passado como argumento para `system()`.
- O comando é executado dentro do contexto do shell, herdando as variáveis de ambiente do processo pai.

####  Passo a Passo
**1) Compilar e Executar o Código:** 

- Utilizamos o seguinte programa, que executa o comando /usr/bin/env através da função system():

```
#include <stdio.h>
#include <stdlib.h>

int main() {
    system("/usr/bin/env");
    return 0;
}
```

- O comando `system("/usr/bin/env")` invoca o programa `/usr/bin/env` através do shell (`/bin/sh`), que imprime as variáveis de ambiente do processo em execução.

- Compilar o programa com o comando:

`gcc system_env.c -o system_env`


- Depois de compilar, executa o binário:

`./system_env`


**Obervações:**

- Ao executar o programa, verificamos que o comando `/usr/bin/env` é invocado e imprime todas as variáveis de ambiente que estavam definidas no processo pai.
- Isto confirma que a função `system()`, ao invocar `/bin/sh`, passa as variáveis de ambiente do processo pai para o processo filho (neste caso, o shell `/bin/sh` e, subsequentemente, o comando `/usr/bin/env`).


![print11](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print13.png)
*Figura 9: Captura de ecrã do trabalho desenvolvido na aula durante a task_4*


####  Conclusão 
- Através desta tarefa, podemos concluir que as variáveis de ambiente do processo chamador são transmitidas para o novo programa invocado pela função `system()` através do shell. Isso ocorre porque a função `system()` utiliza o shell `/bin/sh`, que herda as variáveis de ambiente do processo chamador. Assim, qualquer programa executado dentro do contexto do shell herdará essas variáveis.




###  Task 5:  Environment Variable and Set-UID Programs
O Set-UID (Set User ID) é um mecanismo de segurança fundamental nos sistemas operativos Unix. Quando um programa Set-UID é executado, ele assume os privilégios do seu proprietário. Por exemplo, se o proprietário do programa for o `root`, ao ser executado por qualquer utilizador, o programa adquire os privilégios de `root`. No entanto, essa escalada de privilégios também traz riscos, pois um utilizador pode influenciar o comportamento do programa Set-UID através de variáveis de ambiente.

O objetivo desta tarefa é determinar se as variáveis de ambiente de um utilizador são herdadas por um processo Set-UID e, se forem, como isso pode afetar a execução do programa.


####  Explicação Teórica
Os programas Set-UID permitem que utilizadores normais executem ações com os privilégios do proprietário do programa. No entanto, o comportamento desses programas pode ser influenciado por variáveis de ambiente, como `PATH` ou `LD_LIBRARY_PATH`, que definem onde os binários e bibliotecas são procurados. Isso pode ser perigoso, pois um utilizador malicioso pode tentar manipular o ambiente para executar comandos ou carregar bibliotecas de locais não confiáveis.

Quando um programa Set-UID é executado, ele cria um novo processo filho que, por padrão, herda as variáveis de ambiente do processo pai. O objetivo desta tarefa é verificar se as variáveis de ambiente do utilizador influenciam o processo filho Set-UID e se o comportamento do programa pode ser alterado dessa forma.


####  Passo a passo

**1) Escrever e compilar o programa:**

- Utilizamos o seguinte programa para imprimir todas as variáveis de ambiente do processo atual:

```
#include <stdio.h>
#include <stdlib.h>

extern char **environ;

int main() {
    int i = 0;
    while (environ[i] != NULL) {
        printf("%s\n", environ[i]);
        i++;
    }
    return 0;
}
```

- Compila-se o programa:

gcc -o foo foo.c


**2) Modificar as permissões e alterar a propriedade:**

- Mudamos a propriedade do programa para `root` e definimos as permissões para torná-lo um programa Set-UID:

```
sudo chown root foo
sudo chmod 4755 foo
```

**3) Definir variáveis de ambiente no shell:**
- No shell de um utilizador normal (não `root`), definimos algumas variáveis de ambiente:

```
export PATH=/home/user/custom_path:$PATH
export LD_LIBRARY_PATH=/home/user/custom_lib
export MY_VAR="Test Variable"
```


**4) Executar o programa Set-UID:**
- Executamos o programa `foo` e verificamos se as variáveis de ambiente que definimos são herdadas:

`./foo`


**Obervações:**

**Herança de Variáveis de Ambiente:** Observámos que as variáveis de ambiente definidas no shell do utilizador normal foram, de fato, herdadas pelo processo filho Set-UID. O programa `foo` foi capaz de imprimir todas as variáveis de ambiente, incluindo `PATH`, `LD_LIBRARY_PATH`, e `MY_VAR`, que foram definidas pelo utilizador antes de executar o programa Set-UID.

**Comportamento Potencialmente Perigoso:** Se um utilizador puder definir variáveis como `PATH` ou `LD_LIBRARY_PATH`, ele pode redirecionar o programa para utilizar binários ou bibliotecas de locais maliciosos, comprometendo a segurança do sistema. Isso demonstra a importância de controlar o ambiente de execução de programas Set-UID.


![print16](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print16.png)
*Figura 10: Captura de ecrã do trabalho desenvolvido na aula durante a task_5*


####  Conclusão 
Através desta tarefa, confirmamos que as variáveis de ambiente do processo pai (o shell do utilizador) são herdadas pelo processo filho Set-UID. Esta herança pode ser perigosa se variáveis como `PATH` ou `LD_LIBRARY_PATH` forem manipuladas, pois podem alterar o comportamento do programa. Portanto, os programas Set-UID devem ser cuidadosamente protegidos contra modificações maliciosas no ambiente.


###  Task 6:  The PATH Environment Variable and Set-UID Programs

Nesta tarefa, estudamos como a variável de ambiente `PATH` pode ser explorada em programas Set-UID, particularmente em cenários onde o comando `system()` é usado para invocar programas externos. O uso de caminhos relativos dentro de um programa Set-UID pode abrir vulnerabilidades, permitindo que um utilizador malicioso manipule a variável `PATH` para redirecionar a execução de comandos para binários maliciosos.

####  Explicação Teórica
A variável de ambiente `PATH` define a lista de diretórios onde o sistema operativo procura por executáveis quando um comando é invocado sem fornecer o caminho absoluto. Num programa Set-UID, o uso do comando `system()` sem especificar o caminho absoluto para os binários (como `ls`, por exemplo) pode ser perigoso. Isso acontece porque o comando `system()` invoca o shell (`/bin/sh`) para executar o comando, e o comportamento do shell pode ser influenciado pelas variáveis de ambiente, como o `PATH`.

Se um programa Set-UID utilizar o `system("ls")`, o comando ls será procurado no diretório especificado pela variável `PATH`. Se um utilizador malicioso modificar o `PATH` para incluir um diretório onde ele colocou um programa `ls` falso (malicioso), este programa será executado com os privilégios do proprietário do programa Set-UID (potencialmente `root`), criando uma vulnerabilidade grave de escalada de privilégios.


####  Passo a Passo

**1) Compilar e Executar o Código:**

- O programa Set-UID que vamos compilar usa o comando `system()` para executar o `ls`:

```
#include <stdlib.h>

int main() {
    system("ls");
    return 0;
}
```

- Compilamos o programa:

`gcc -o myls myls.c`


**2) Alterar Propriedade e Definir Set-UID:**
- Alteramos a propriedade do programa para `root` e definimos as permissões para torná-lo um programa Set-UID:

```
sudo chown root myls
sudo chmod 4755 myls
```

**3) Modificar a Variável PATH:**
- Definimos um diretório malicioso no início da variável `PATH`, onde colocamos um programa `ls` falso:

```
mkdir /home/user/malicious
echo -e '#!/bin/bash\n/bin/echo "Malicious Code Executed"' > /home/user/malicious/ls
chmod +x /home/user/malicious/ls
export PATH=/home/user/malicious:$PATH
```

- Agora, ao executar o programa `myls`, o sistema irá procurar pelo ls no diretório `/home/user/malicious` antes de procurar no diretório padrão, fazendo com que o nosso script malicioso seja executado.


**4) Executar o Programa Set-UID:**

- Executamos o programa Set-UID enquanto o PATH inclui o diretório malicioso:

`./myls`


**Observações:**
- **Efeito do Ataque:** Ao manipular a variável `PATH`, conseguimos fazer com que o programa Set-UID executasse o nosso script malicioso em vez do verdadeiro `/bin/ls`. No entanto, devido a contramedidas implementadas no shell `/bin/dash`, que é o padrão em muitas distribuições, a escalada de privilégios foi bloqueada. O `/bin/dash` detecta quando é executado num processo Set-UID e automaticamente altera o ID efetivo do utilizador para o ID real, evitando que o programa Set-UID execute com privilégios elevados.

- **Contramedidas em `/bin/dash`:** Como mencionado, o `/bin/dash`, que é usado como `/bin/sh` em muitas versões do Ubuntu, tem uma contramedida que impede a execução de programas com privilégios elevados em processos Set-UID. Essa contramedida essencialmente remove os privilégios de `root`, tornando o ataque ineficaz.


**4) Alternativa com `/bin/zsh`:**
- Para contornar esta contramedida, podemos alterar a ligação simbólica de `/bin/sh` para o shell `zsh`, que não possui essa proteção:

`sudo ln -sf /bin/zsh /bin/sh`

- Ao repetir o ataque com `/bin/zsh`, conseguimos executar o código malicioso com os privilégios de `root`, uma vez que o `zsh` não altera os IDs de utilizador automaticamente.


![print20](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print20.png)
![print21](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/print21.png)
*Figuras 11 e 12: Capturas de ecrã do trabalho desenvolvido na aula durante a task_6*



####  Conclusão 
Esta tarefa demonstra o risco de usar caminhos relativos em programas Set-UID que invocam comandos através do `system()`. Ao manipular a variável `PATH`, conseguimos redirecionar a execução do comando `ls` para um binário malicioso. Embora o `shell /bin/dash` tenha uma contramedida eficaz para mitigar este tipo de ataque, a substituição por um shell vulnerável, como o `zsh`, pode resultar na execução de código malicioso com privilégios de `root`.


###  Task 8 (Step 1):  Invoking External Programs Using `system()` versus `execve()`
Nesta tarefa, comparamos a segurança e o comportamento de dois métodos de invocação de programas externos: o uso de `system()` e `execve()`. Em particular, analisamos como o uso de `system()` num programa Set-UID pode ser perigoso, uma vez que o `system()` invoca o shell (`/bin/sh`), permitindo que variáveis de ambiente, como `PATH`, influenciem o comportamento do comando executado. Além disso, o uso do `system()` pode expor o programa a outros tipos de vulnerabilidades não relacionadas com variáveis de ambiente.

####  Cenário 
Imaginemos que Bob, um auditor, precisa de investigar uma empresa por suspeita de fraude. Vince, o superutilizador do sistema, cria um programa Set-UID que permite a Bob visualizar qualquer ficheiro no sistema usando o comando `/bin/cat`, garantindo que Bob só poderá ler ficheiros, mas não poderá modificá-los. No entanto, o uso do `system()` neste programa pode abrir uma brecha de segurança, permitindo que Bob execute comandos maliciosos com privilégios elevados.

O código abaixo implementa esse programa Set-UID, no qual o comando `/bin/cat` é chamado para mostrar o conteúdo de um ficheiro especificado por Bob:

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char *v[3];
    char *command;

    if (argc < 2) {
        printf("Please type a file name.\n");
        return 1;
    }

    v[0] = "/bin/cat";
    v[1] = argv[1];
    v[2] = NULL;
    
    command = malloc(strlen(v[0]) + strlen(v[1]) + 2);
    sprintf(command, "%s %s", v[0], v[1]);

    // Use only one of the following:
    system(command);
    // execve(v[0], v, NULL);

    free(command);
    return 0;
}
```
*código do ficheiro catall.c* 


####  Passo a passo
**1) Compilar o Programa e Definir Set-UID:**
- Compila-se o programa `catall.c`:

`gcc -o catall catall.c`


- A seguir, definimos o programa como um Set-UID pertencente ao `root`:

```
sudo chown root catall
sudo chmod 4755 catall
```


**2) Testar a vulnerabilidade com `system()`:**
- O programa usa o comando `system()` para invocar o `/bin/cat`. No entanto, o uso do `system()` permite que variáveis de ambiente, como `PATH`, influenciem a execução do comando. Além disso, o `system()` invoca o shell (`/bin/sh`), o que pode abrir espaço para execuções perigosas.
- Se Bob, o utilizador, manipular a entrada ou as variáveis de ambiente, pode comprometer a integridade do sistema. Por exemplo, Bob pode explorar o programa para remover ficheiros que não tem permissão para alterar.

**3) Explorar a vulnerabilidade:**
- Bob pode tentar uma entrada maliciosa para remover ficheiros não acessíveis normalmente. Por exemplo, ele pode criar um ficheiro com o nome ; `rm -rf /`, e ao executar o programa `catall`, o comando gerado pelo `system()` será:

`/bin/cat ; rm -rf /`

- Isto executaria tanto o comando `/bin/cat` como o comando malicioso `rm -rf /`, resultando na eliminação de ficheiros críticos do sistema com privilégios de `root`.

**4) Solução com `execve()`:**
- Em vez de usar `system()`, podemos optar por `execve()`, que executa diretamente o comando sem invocar o shell. Isso evita que o `PATH` e outros fatores do ambiente possam ser manipulados por utilizadores maliciosos.
- Se alterarmos o programa para usar `execve()`:

`execve(v[0], v, NULL);`

- O comando `/bin/cat` será executado diretamente, sem chamar o shell, e assim o controlo da variável `PATH` pelo utilizador não terá qualquer efeito.


####  Observações
- **Comportamento com system():** Ao usar o `system()`, qualquer utilizador pode tentar injetar comandos maliciosos que o shell irá interpretar e executar com privilégios elevados. Isso torna o `system()` inadequado para programas Set-UID, especialmente em situações onde o controlo de segurança é crítico.

- **Comportamento com `execve()`:** A função `execve()` elimina a vulnerabilidade associada ao `system()`, uma vez que o shell não é invocado e o controlo das variáveis de ambiente, como `PATH`, não influencia a execução do comando. Dessa forma, o programa mantém a segurança esperada e o utilizador malicioso não consegue explorar a execução de comandos.



####  Conclusão
A comparação entre `system()` e `execve()` em programas Set-UID demonstra que o uso de `system()` pode ser perigoso, uma vez que o shell pode ser influenciado por variáveis de ambiente ou entradas maliciosas. O `execve()`, por outro lado, oferece uma abordagem mais segura, executando diretamente o programa desejado sem passar pelo shell, mitigando assim várias formas de exploração. Portanto, é recomendado evitar `system()` em programas Set-UID para evitar vulnerabilidades de segurança.
