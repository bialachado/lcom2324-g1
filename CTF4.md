# Writeup da Semana #4 - CTF 

## Contexto:
O desafio envolve um servidor web que corre num sistema Linux, disponível no endereço http://ctf-fsi.fe.up.pt:5002. O objetivo era identificar uma vulnerabilidade específica associada a uma CVE, explorá-la e obter uma flag do sistema.


## Tarefa 1: Identificação da Vulnerabilidade
 
Inicialmente, o grupo analisou as dependências do site e iniciou uma pesquisa sobre as potenciais vulnerabilidades das mesmas, tendo obtido uma "lista" das mesmas. 

Então, tendo essa lista em mente, começou-se por explorar o servidor mais a fundo. Após algumas tentaivas erradas,decidiu-se utilizar pedidos curl para vários caminhos do sistema, como `/`, `/home`, `/etc`, e `/var`. Esta abordagem permitiu obter informações sobre a estrutura do sistema de ficheiros e listar diretórios e ficheiros que poderiam conter a **flag**.

Durante a exploração, descobriram-se ficheiros interessantes, em particular no diretório `/var/flag/`. Contudo, não se conseguiu aceder diretamente ao conteúdo destes ficheiros devido a restrições de permissões. Isto sugeriu que o servidor poderia estar vulnerável a uma vulnerabilidade conhecida que permitisse a injeção de comandos.

Com base nos resultados das interações com a linha de comandos e nos comportamentos observados, deduziu-se que o servidor estava provavelmente vulnerável à vulnerabilidade "Shellshock" (CVE-2014-6271). Esta vulnerabilidade permite a exploração da forma como o Bash processa variáveis de ambiente.



## Tarefa 2: Exploração da Vulnerabilidade

O exploit para a vulnerabilidade Shellshock pode ser realizado através da manipulação de variáveis de ambiente que são processadas pelo Bash. Usando um comando que abusa desta falha, tentou-se ler o conteúdo do ficheiro flag.txt no diretório /var/flag/.

O comando utilizado foi:
`env 'VAR=() { :;}; cat /var/flag/flag.txt'`

Este comando tira partido da vulnerabilidade para injetar o comando cat /var/flag/flag.txt, que lê o conteúdo do ficheiro da flag.

Obteve-se o conteúdo da flag através da submissão do código apresentado no "browser" do site, que foi, posteriormente, submetida no formato pedido.

![print1](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/Screenshot_2024-10-25_at_12.24.22.png)
![print2](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/Screenshot_2024-10-25_at_12.24.30.png?ref_type=heads)

_Figuras 1 e 2 - Execução do CTF_

## Contramedidas

Para evitar o sucesso deste tipo de ataque, existem várias contramedidas que poderiam ter sido implementadas no sistema:

**Atualização do Bash:** A vulnerabilidade **Shellshock (CVE-2014-6271)** foi corrigida nas versões mais recentes do Bash. Manter o Bash atualizado teria evitado a exploração da falha, uma vez que o bug foi corrigido nas versões subsequentes. Um patch para a vulnerabilidade foi lançado rapidamente após a sua descoberta.

**Validação de Entradas:** A implementação de uma validação rigorosa de entradas, especialmente no que diz respeito a variáveis de ambiente e comandos passados ao Bash, teria prevenido a execução de código arbitrário. O sistema deveria garantir que variáveis de ambiente não podem conter código que possa ser interpretado como comandos pelo Bash.

**Limitar Permissões:** O servidor deveria ter políticas de acesso mais restritivas para diretórios sensíveis, como o /var/flag/. O uso de permissões adequadas teria evitado que um atacante lesse ficheiros importantes, mesmo após explorar a vulnerabilidade.

**Desativação de CGI:** Como o ataque aproveita scripts CGI que executam o Bash, a desativação ou substituição de CGI por soluções mais seguras poderia ter reduzido a superfície de ataque.

**Monitorização de Segurança:** Ferramentas de monitorização de segurança, como IDS (Intrusion Detection Systems), poderiam ter sido configuradas para detetar tentativas de exploração de variáveis de ambiente anómalas. Isso teria permitido uma resposta rápida a tentativas de ataque.



## Referências 
https://stackoverflow.com/questions/26022248/is-the-behavior-behind-the-shellshock-vulnerability-in-bash-documented-or-at-all
https://nvd.nist.gov/vuln/detail/cve-2014-6271










