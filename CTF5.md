#CTF5 

**1. Configuração do ambiente**

1.1.: Ferramentas necessárias:
- checksec
- gcc-multilib
- pwntools

**2. Análise Inicial**

2.1.: O comando checksec foi utilizado para verificar as proteções do binário:

`checksec program`

![1](assets/CTF5_images/CTF5_1.jpeg)

**3. Análise do Código Fonte**

3.1.: No ficheiro main.c, foi identificado que o programa abria e lia ficheiros, como o rules.txt.

3.2.: Descobriu-se que era possível manipular a entrada do programa para alterar o nome do ficheiro a ser lido.

3.3.: Identificou-se uma vulnerabilidade de buffer overflow numa função que copiava a entrada do utilizador para um buffer fixo, sem verificar o tamanho da entrada.

3.4.: Conclusão:
Foi determinado que seria possível explorar a vulnerabilidade para substituir o ficheiro lido por flag.txt.


**4. Exploração da Vulnerabilidade**

4.1.: Testes Locais:
- Iniciou-se a exploração localmente utilizando o script exploit-template.py.
- Modificou-se o script para enviar uma entrada longa o suficiente para causar o overflow e redirecionar o programa para abrir o ficheiro flag.txt.

![2](assets/CTF5_images/CTF5_2.jpeg)

E encontrámos a `flag{4dm1n_fun_w45_0wn3d}`

4.2.:Exploit Desenvolvido:

O exploit final consistia no envio de um payload que sobrescrevia o buffer e alterava o comportamento do programa. 




