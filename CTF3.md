# Trabalho realizado na Semana #3

# Wordpress CVE

## Analise

Foi encontrada, na pagina de loja wordpress, um pacote wordpress à venda com as seguintes especificações:
- *wordpress 5.8.1* 
- *MStore API 3.9.0*
- *WooCommerce plugin 5.7.1*
- *Booster for WooCommerce plugin 5.4.4*

Utilizamos um motor de pesquisa para encontrar vulnerabilidades presentes nestes elementos, e foi encontrada uma no *MStore API 3.9.0*.

## CVE-2023-2732

Com o CVE identificado corretamente, falta realizar a exploit e obter a chave do segundo exercicio.

Encontramos uma pagina github (*https://github.com/RandomRobbieBF/CVE-2023-2732*) que detalhou como utilizar esta exploit.

### Passo 1 - Aceder ao URL do site Wordpress
Após clonar o repositório, seguimos as instruções apresentadas.

![imagem1](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/1.png)

![imagem2](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/2.png)

Abrimos ambos os links aqui dados e acedemos ao site com o user **admin**.

![imagem3](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/3.png)

Na pagina de **admin**, nas configurações do wordpress, havia uma pagina de **posts**.

![imagem4](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/4.png)

Dentro do post **Message to our employees** estava a solução do exercicio, **flag{byebye}**.

![imagem5](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/5.png)

Como medidade de segurança provisoria deveria-se sempre manter a versão do Wordpress **atualizada**.