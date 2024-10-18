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

![imagem1](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF3_images/1.png)




Seguindo as instruções desta pagina, e usando o programa *mstore-api.py* disponiblizado, obtivemos acesso ao site com a conta de admin.

Encontrámos nos posts da pagina de settings wordpress a chave para o segundo exercicio, *byebye*.