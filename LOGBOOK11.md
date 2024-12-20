# Trabalho realizado na semana #11

# SEED Labs - Public Key Infrastructures Lab

## Questão 1 - Tasks 1-6

### Configuração do Ambiente

Seguindo as instruções do guia, utilizamos um container para hospedar o servidor web. Inicialmente, usamos o Docker para construir o ambiente com o comando `dcbuild` e iniciamos o container com `dcup`. Em seguida, no terminal, identificamos os IDs dos containers ativos com `dockps` e acessamos uma shell dentro do container desejado usando `docksh <ID do container>`.

### Task 1: Becoming a Certificate Authority (CA)

Primeiramente, copiamos o arquivo de configuração padrão presente em `/usr/lib/ssl/openssl.cnf` para o diretório de trabalho atual. No novo arquivo, realizamos as seguintes modificações:
- Alteramos `dir = ./CA`.
- Descomentamos a linha `unique_subject = no`.

Configuramos o ambiente com os seguintes comandos:

```bash
mkdir CA && cd CA
mkdir certs crl newcerts
mkdir private
touch index.txt
echo "1000" > serial
```

Para criar um certificado self-signed para nossa CA, usamos o comando:

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 \
-keyout ca.key -out ca.crt
```

Preenchemos os campos solicitados com os seguintes valores:
- **PEM pass phrase:** hello
- **Country Name:** Portugal
- **State or Province Name:** Porto
- **Locality Name:** Paranhos
- **Organization Name:** UP
- **Organizational Unit Name:** FEUP
- **Common Name:** l03g03
- **Email Address:** up2022XXXXX@up.pt

Para verificar o conteúdo gerado, utilizamos:

```bash
openssl x509 -in ca.crt -text -noout
openssl rsa -in ca.key -text -noout
```

A análise do certificado confirmou:
- **CA:** O campo `CA: TRUE` indica que o certificado é de uma Autoridade de Certificação.
- **Self-signed:** Os campos `Issuer` e `Subject` possuem valores idênticos.
- Valores de RSA:
  - Expoente público (`e`): Campo `publicExponent` em `ca.key`.
  - Expoente privado (`d`): Campo `privateExponent` em `ca.key`.
  - Modulus (`n`): Campo `modulus` presente em ambos os arquivos.
  - Números primos secretos (`p` e `q`): Campos `prime1` e `prime2` em `ca.key`.

### Task 2: Generating a Certificate Request for Your Web Server

Geramos o CSR para o servidor com o comando:

```bash
openssl req -newkey rsa:2048 -sha256 \
-keyout server.key -out server.csr \
-subj "/CN=www.bank32.com/O=Bank32 Inc./C=US" \
-passout pass:hello \
-addext "subjectAltName = DNS:www.bank32.com, DNS:www.bank32A.com, DNS:www.bank32B.com"
```

Verificamos os arquivos gerados com:

```bash
openssl req -in server.csr -text -noout
openssl rsa -in server.key -text -noout
```

### Task 3: Generating a Certificate for your server

Para gerar o certificado do servidor, ajustamos o arquivo `openssl.cnf`, descomentando a linha `copy_extensions = copy`. Em seguida, utilizamos o comando:

```bash
openssl ca -config openssl.cnf -policy policy_anything \
-md sha256 -days 3650 \
-in server.csr -out server.crt -batch \
-cert ca.crt -keyfile ca.key
```
![1](assets/LOGBOOK11/1.png)

Ao verificar o certificado gerado com `openssl x509 -in server.crt -text -noout`, confirmamos que os nomes alternativos foram incluídos:

```plaintext
X509v3 Subject Alternative Name: 
    DNS:www.bank32.com, DNS:www.bank32A.com, DNS:www.bank32B.com
```

### Task 4: Deploying Certificate in an Apache-Based HTTPS Website

Configuramos o arquivo `example_apache_ssl.conf` no diretório `/etc/apache2/sites-available`:

```plaintext
<VirtualHost *:443>
    DocumentRoot /var/www/bank32
    ServerName www.bank32.com
    ServerAlias www.bank32A.com
    ServerAlias www.bank32B.com
    ServerAlias www.bank32W.com
    DirectoryIndex index.html
    SSLEngine On 
    SSLCertificateFile /certs/bank32.crt       <----
    SSLCertificateKeyFile /certs/bank32.key    <----
</VirtualHost>
```

Transferimos os arquivos `server.crt` e `server.key` para a pasta compartilhada `/certs` no container. Ativamos o módulo SSL do Apache com `a2enmod ssl` e o site configurado com `a2ensite example_apache_ssl`. Finalmente, iniciamos o servidor com:

```bash
service apache2 start
```

![2](assets/LOGBOOK11/2.png)
*Conexão insegura*

Após acessar o site via HTTPS https://www.bank32.com, foi necessário importar o certificado `ca.crt` no navegador, marcando a opção *"Trust this CA to identify websites"* nas *"Preferences"*. A conexão passou a ser reconhecida como segura.

![3](assets/LOGBOOK11/3.png)

![4](assets/LOGBOOK11/4.png)
*Conexão segura*

###  Task 5: Launching a Man-In-The-Middle Attack

Para redirecionar um hostname para o servidor malicioso, adicionamos a entrada `10.9.0.80 www.example.com` ao arquivo `/etc/hosts`. Reiniciamos o Apache com:

```bash
service apache2 restart
```
![5](assets/LOGBOOK11/5.png)

Ao acessar `www.example.com`, o navegador exibiu um alerta de certificado inválido, visto que o certificado utilizado pelo site em questão é válido apenas para os domínios `www.bank32.com`, `www.bank32A.com` e `www.bank32B.com`, ele não é reconhecido como confiável para example.com. Assim, o acesso ao site só pode ser realizado **assumindo o risco de segurança**.

###  Task 6: Launching a Man-In-The-Middle Attack with a Compromised CA

Assumindo que a chave privada da CA foi comprometida, geramos um certificado para `www.example.com`:

```bash
openssl req -newkey rsa:2048 -sha256 \
-keyout example.key -out example.csr \
-subj "/CN=www.example.com/O=Compromised Inc./C=US" \
-passout pass:qwerty \
-addext "subjectAltName = DNS:www.example.com"

openssl ca -config openssl.cnf -policy policy_anything \
-md sha256 -days 3650 \
-in example.csr -out example.crt -batch \
-cert ca.crt -keyfile ca.key
````
Adaptamos também o ficheiro de configuração do servidor:
```plaintext
<VirtualHost *:443> 
    DocumentRoot /var/www/bank32
    ServerName www.bank32.com
    ServerAlias www.bank32A.com
    ServerAlias www.bank32B.com
    ServerAlias www.bank32W.com
    DirectoryIndex index.html
    SSLEngine On 
    SSLCertificateFile /certs/example.crt       <----
    SSLCertificateKeyFile /certs/example.key    <----
</VirtualHost>
```

Corremos novamente o comando `service apache2 restart` e verificamos que o navegador aceitou o certificado como válido, demonstrando o impacto de uma CA comprometida.

![6](assets/LOGBOOK11/6.png)

## Questão 2

Apesar de assumirmos que as autoridades de certificação são resistentes a ataques, é fundamental considerar a possibilidade de compromissão. Nesta resposta, apresentamos um mecanismo para mitigar os riscos associados e exploramos as táticas que adversários podem utilizar para contornar essas defesas.

### Mecanismo para Reagir à Compromissão

Um mecanismo eficaz para lidar com a compromissão de uma CA é a **revogação de certificados**, que pode ser implementada das seguintes formas:

- **Listas de Certificados Revogados (CRL)**: Uma lista contendo certificados emitidos pela CA que foram revogados. Os sistemas verificam esta lista antes de confiar em um certificado.

- **Protocolo OCSP (Online Certificate Status Protocol)**: Permite consultas em tempo real ao status de um certificado, verificando se ele foi revogado.

- **Atualização de Certificados Raiz**: Sistemas operacionais e navegadores podem remover o certificado raiz de uma CA comprometida de suas listas de autoridades confiáveis (trusted roots).

Esses mecanismos garantem que certificados emitidos por uma CA comprometida sejam identificados como inválidos, minimizando o impacto de ataques subsequentes.

### Medidas que Adversários Podem Tomar

Adversários podem adotar estratégias para explorar uma CA comprometida e contornar mecanismos de mitigação, incluindo:

1. **Ataques de Bloqueio ao OCSP**:
   - Adversários podem bloquear consultas ao servidor OCSP para impedir que a revogação seja detectada. Em alguns casos, navegadores tratam certificados como válidos por padrão se não conseguirem acessar o servidor OCSP.
   - **Mitigação**: Uso do **OCSP stapling**, onde o servidor web fornece uma resposta OCSP assinada válida no momento da conexão, eliminando a necessidade de consultas externas.

2. **Certificados de Curto Prazo**:
   - Adversários podem usar certificados com validade de curta duração (e.g., 24 horas), dificultando a revogação antes de expirarem naturalmente.
   - **Mitigação**: Implementação de sistemas para monitorar volumes atípicos de emissão de certificados e comportamentos suspeitos.

3. **Propagação Lenta de Atualizações de Raiz**:
   - Dispositivos que não atualizam frequentemente suas listas de CAs confiáveis podem permanecer vulneráveis a certificados emitidos por uma CA comprometida.
   - **Mitigação**: Implementação de atualizações automáticas e rápidas nos sistemas confiáveis.

4. **Uso de Certificados Emitidos Antes da Revogação**:
   - Adversários podem explorar certificados emitidos antes da detecção da compromissão da CA.
   - **Mitigação**: Monitoramento de tráfego para identificar e bloquear o uso de certificados fora de padrões normais.

---

## Conclusão
Este laboratório destacou a importância das infraestruturas de chave pública (PKI) na proteção de comunicações web, explorando desde a criação de certificados até os impactos de CAs comprometidas. Foi demonstrado como adversários podem explorar vulnerabilidades para emitir certificados fraudulentos, comprometendo a confiança entre servidores e usuários.

As atividades reforçaram a relevância de boas práticas de segurança, como a utilização de OCSP com stapling, configuração adequada de servidores e monitoramento contínuo para mitigar riscos. Assim, o aprendizado consolidou a PKI como um pilar essencial para a segurança digital, exigindo prevenção, detecção e resposta eficaz a ameaças.