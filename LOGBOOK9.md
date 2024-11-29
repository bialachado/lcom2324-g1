# Trabalho realizado na semana #9

# SEED Labs - Secret Key Encryption Lab

## Tarefa 1: _Frequency Analysis_

- A cifra de substituição monoalfabética não é considerada segura devido à sua vulnerabilidade à análise de frequência. 
- Neste exercício, o objetivo é decifrar um texto codificado utilizando esta técnica, onde cada letra do texto original foi substituída consistentemente por outra letra. O texto original é um artigo em inglês.

### Passo 1:
- **correr o programa** `freq.py`: obteve-se uma tabela de frequência dos caracteres e de alguns conjuntos de caracteres. 

```
$ ./freq.py
-------------------------------------
1-gram (top 20):
n: 488
y: 373
v: 348
x: 291
u: 280
q: 276
m: 264
h: 235
t: 183
i: 166
p: 156
a: 116
c: 104
z: 95
l: 90
g: 83
b: 83
r: 82
e: 76
d: 59
-------------------------------------
2-gram (top 20):
yt: 115
tn: 89
mu: 74
nh: 58
vh: 57
hn: 57
vu: 56
nq: 53
xu: 52
up: 46
xh: 45
yn: 44
np: 44
vy: 44
nu: 42
qy: 39
vq: 33
vi: 32
gn: 32
av: 31
-------------------------------------
3-gram (top 20):
ytn: 78
vup: 30
mur: 20
ynh: 18
xzy: 16
mxu: 14
gnq: 14
ytv: 13
nqy: 13
vii: 13
bxh: 13
lvq: 12
nuy: 12
vyn: 12
uvy: 11
lmu: 11
nvh: 11
cmu: 11
tmq: 10
vhp: 10
```


### Passo 2:
- **analisar o output do programa**;
- **consulta das páginas recomendadas no guião**:
    - https://en.wikipedia.org/wiki/Frequency_analysis;
    - https://en.wikipedia.org/wiki/Bigram;
    - https://en.wikipedia.org/wiki/Trigram;


### Passo 3:
- trocar carateres, por tentativas sucessivas, até obter o texto final.
- nota: utilizamos, também, o site https://www.boxentriq.com/code-breaking/cryptogram, que permite apontar as mudanças já feitas e o resultado no texto.

![1](assets/LOGBOOK9/i6.jpeg)
![2](assets/LOGBOOK9/i2.jpeg)
![3](assets/LOGBOOK9/i1.jpeg)

_Figuras 1-3 : processo de obtenção do texto decifrado_


- aplicação das mudanças feitas ao ficheiro:
![4](assets/LOGBOOK9/i8.jpeg)

_Figura 4: obtenção do texto decifrado_


### Resultado final:

Excerto do Texto Original (por decifrar):
`ciphertext.txt`

```
ytn xqavhq yzhu  xu qzupvd ltmat qnncq vgxzy hmrty vbynh ytmq ixur qyhvurn
vlvhpq yhme ytn gvrrnh bnniq imsn v uxuvrnuvhmvu yxx

ytn vlvhpq hvan lvq gxxsnupnp gd ytn pncmqn xb tvhfnd lnmuqynmu vy myq xzyqny
vup ytn veevhnuy mceixqmxu xb tmq bmic axcevud vy ytn nup vup my lvq qtvenp gd
ytn ncnhrnuan xb cnyxx ymcnq ze givasrxlu eximymaq vhcavupd vaymfmqc vup
v uvymxuvi axufnhqvymxu vq ghmnb vup cvp vq v bnfnh phnvc vgxzy ltnytnh ytnhn
xzrty yx gn v ehnqmpnuy lmubhnd ytn qnvqxu pmpuy ozqy qnnc nkyhv ixur my lvq
nkyhv ixur gnavzqn ytn xqavhq lnhn cxfnp yx ytn bmhqy lnnsnup mu cvhat yx
vfxmp axubimaymur lmyt ytn aixqmur anhncxud xb ytn lmuynh xidcemaq ytvusq
ednxuratvur
```

Excerto do Resultado Obtido :  `out.txt`
```
the oscars turn on sunday which seems about right after this long strange
awards trip the bagger feels like a nonagenarian too

the awards race was bookended by the demise of harvey weinstein at its outset
and the apparent implosion of his film company at the end and it was shaped by
the emergence of metoo times up blackgown politics armcandy activism and
a national conversation as brief and mad as a fever dream about whether there
ought to be a president winfrey the season didnt just seem extra long it was
extra long because the oscars were moved to the first weekend in march to
avoid conflicting with the closing ceremony of the winter olympics thanks
pyeongchang
```



## Tarefa 2:  _Encryption using Different Ciphers and Modes_
### Cifragem:


![5](assets/LOGBOOK9/i9.jpeg)


**Flags especificadas:**

- `aes-128-ecb`, `aes-128-cbc`, ou `aes-128-ctr`: para escolher o modo de cifra.
- `e`: para especificar a cifragem.
- `K`: para definir a chave de encriptação (em hexadecimal).
- `iv`: apenas para os modos `CBC` e `CTR`, para fornecer o vetor de inicialização (em hexadecimal).

**Diferença entre os modos:**

- `AES-128-ECB`: Encripta cada bloco de texto de forma independente. Repetições no texto produzem padrões no texto cifrado.
- `AES-128-CBC`: Cada bloco é cifrado com base no bloco anterior e no IV, eliminando padrões repetidos.
- `AES-128-CTR`: Transforma o texto em fluxo contínuo, cifrando blocos de forma independente, mas com base num contador incrementado.


### Decifragem:
**Flags especificadas:**

- As mesmas que na cifragem, exceto por substituir `-e` por `-d` para indicar decifragem.

- Diferença principal entre AES-128-CTR e os restantes modos:
    - `AES-128-CTR` opera como uma cifra de fluxo, utilizando um contador para gerar os blocos cifrados, permitindo decifração bloco a bloco sem dependência dos anteriores.
    - `AES-128-CBC` requer o bloco anterior para decifrar o atual, tornando a operação sequencial.
    - `AES-128-ECB` decifra cada bloco de forma independente, mas é vulnerável a padrões repetidos.




## Tarefa 5: _Error Propagation – Corrupted Cipher Text_

**Objetivo:** Estudar o impacto de um erro na propagação de informações em diferentes modos de cifra AES-128 ao decifrar um ficheiro cifrado com um byte corrompido.

### Conclusões: 


