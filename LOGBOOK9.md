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

Nesta tarefa, exploramos a encriptação e a desencriptação de texto utilizando o algoritmo AES-128 em diferentes modos de operação: ECB, CBC e CTR. Cada modo possui características distintas que influenciam a segurança e o comportamento da encriptação, especialmente na forma como lidam com padrões repetitivos no texto.

O objetivo desta tarefa é compreender como cada modo afeta a integridade e a confidencialidade dos dados, analisando também as diferenças entre os processos de encriptação e desencriptação.


### Cifragem

**Criação do Arquivo de Texto:**

Foi criado um arquivo `plaintext.txt` com mais de 1000 bytes:
```bash
$ python3 -c "print('1234567890' * 100)" > plaintext.txt
```

A figura seguinte apresenta a execução de comandos para encriptar o ficheiro plaintext.txt utilizando o algoritmo AES-128 nos diferentes modos de operação. Foram especificados os parâmetros da chave de encriptação `(-K)` e o vetor de inicialização `(-iv)`, quando necessário. No entanto, são exibidos alguns erros, como a ausência de um IV no modo CBC e mensagens que indicam que o tamanho da chave hexadecimal foi automaticamente ajustado com bytes de preenchimento.

![5](assets/LOGBOOK9/i9.jpeg)
_Figura 5 : Tentativa de encriptação do ficheiro plaintext.txt utilizando os modos AES-128-ECB, AES-128-CBC e AES-128-CTR_

**Flags especificadas:**

- `aes-128-ecb`, `aes-128-cbc`, ou `aes-128-ctr`: para escolher o modo de cifra.
- `e`: para especificar a cifragem.
- `K`: para definir a chave de encriptação (em hexadecimal).
- `iv`: apenas para os modos `CBC` e `CTR`, para fornecer o vetor de inicialização (em hexadecimal).

**Diferença entre os modos:**

- `AES-128-ECB`: Encripta cada bloco de texto de forma independente. Repetições no texto produzem padrões no texto cifrado.
- `AES-128-CBC`: Cada bloco é cifrado com base no bloco anterior e no IV, eliminando padrões repetidos.
- `AES-128-CTR`: Transforma o texto em fluxo contínuo, cifrando blocos de forma independente, mas com base num contador incrementado.


### Decifragem
**Flags especificadas:**

- As mesmas que na cifragem, exceto por substituir `-e` por `-d` para indicar decifragem.

- Diferença principal entre AES-128-CTR e os restantes modos:
    - `AES-128-CTR` opera como uma cifra de fluxo, utilizando um contador para gerar os blocos cifrados, permitindo decifração bloco a bloco sem dependência dos anteriores.
    - `AES-128-CBC` requer o bloco anterior para decifrar o atual, tornando a operação sequencial.
    - `AES-128-ECB` decifra cada bloco de forma independente, mas é vulnerável a padrões repetidos.


## Tarefa 5: _Error Propagation – Corrupted Cipher Text_

**Objetivo:** Estudar o impacto de um erro na propagação de informações em diferentes modos de cifra AES-128 ao decifrar um ficheiro cifrado com um byte corrompido.

### Criptografia
O ficheiro `plaintext.txt` anteriormente criado, foi criptografado nos modos **ECB**, **CBC**, **CFB** e **OFB**, usando a chave e o vetor de inicialização (IV) definidos. 
Para o modo ECB, que não usa IV, o comando é mais simples.

```bash
# Modo ECB
$ openssl enc -aes-128-ecb -e -in plaintext.txt -out ecb_output.bin   -K 00112233445566778889aabbccddeeff

# Modo CBC
$ openssl enc -aes-128-cbc -e -in plaintext.txt -out cbc_output.bin   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000

# Modo CFB
$ openssl enc -aes-128-cfb -e -in plaintext.txt -out cfb_output.bin   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000

# Modo OFB
$ openssl enc -aes-128-ofb -e -in plaintext.txt -out ofb_output.bin   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000
```

![6](assets/LOGBOOK9/i10.png)
_Figura 6 : plaintext.txt criptografado no modo ECB_

### Corrupção do Byte
O **150º byte** calculado como `50 * G`, com \(sendo `G` o número do nosso grupo: `3`\) foi alterado para `0x00` usando o editor hexadecimal `bless`:

1. Abrimos o arquivo criptografado no editor hexadecimal:
   ```bash
   $ bless cbc_output.bin
   ```

![7](assets/LOGBOOK9/i11.png)
_Figura 7 : plaintext.txt criptografado no modo ECB no editor Bless_

2. Localizámos o **150º byte** (índice 149 no editor) e alterámos o valor para `0x00`:

![8](assets/LOGBOOK9/i12.png)
_Figura 8 : Alteração do 150º byte_

![9](assets/LOGBOOK9/i13.png)
_Figura 9 : Verificação da alteração no terminal_

### Decifragem
Os arquivos corrompidos foram decifrados para verificar a propagação do erro:

```bash
# Decifragem em modo ECB
$ openssl enc -aes-128-ecb -d -in ecb_output_corrupted.bin -out decrypted_ecb.txt   -K 00112233445566778889aabbccddeeff

# Decifragem em modo CBC
$ openssl enc -aes-128-cbc -d -in cbc_output_corrupted.bin -out decrypted_cbc.txt   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000

# Decifragem em modo CFB
$ openssl enc -aes-128-cfb -d -in cfb_output_corrupted.bin -out decrypted_cfb.txt   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000

# Decifragem em modo OFB
$ openssl enc -aes-128-ofb -d -in ofb_output_corrupted.bin -out decrypted_ofb.txt   -K 00112233445566778889aabbccddeeff   -iv 01020304050607080000000000000000
```

### Análise das Diferenças
As diferenças entre o arquivo original e os arquivos decifrados foram avaliadas utilizando o seguinte script Python:

```python
# diff.py
with open('plaintext.txt', 'rb') as f1, open('decrypted.txt', 'rb') as f2:
    original = f1.read()
    decrypted = f2.read()

diff_bytes = sum(1 for i in range(min(len(original), len(decrypted))) 
                 if original[i] != decrypted[i])
print("Bytes diferentes:", diff_bytes + abs(len(original) - len(decrypted)))
```

### Resultados Obtidos

| **Modo** | **Bytes Corrompidos** | **Observação**                              |
|----------|-----------------------|--------------------------------------------|
| **ECB**  | 16                    | Apenas o bloco de 16 bytes afetado.         |
| **CBC**  | 17                    | Propagação do erro ao próximo bloco.        |
| **CFB**  | 17                    | Semelhante ao CBC.                          |
| **OFB**  | 1                     | Apenas o byte corrompido é afetado.         |

### Análise

- **ECB**: Como o erro ocorre em um bloco isolado, a corrupção afeta apenas os 16 bytes do bloco em que o byte alterado está localizado.
- **CBC**: O erro propaga para o bloco seguinte devido à dependência do IV gerado dinamicamente.
- **CFB**: Similar ao CBC, o erro afeta um bloco adicional.
- **OFB**: Devido à independência de blocos no modo OFB, apenas o byte modificado é alterado na saída.

## Conclusões 

**Impacto de um Byte Corrompido nos Modos de Cifra:**
- *AES-128-ECB (Electronic Codebook):*
    - Um erro num bloco afeta apenas o bloco correspondente, pois cada bloco é cifrado/decifrado de forma independente.
    - Recuperação: Apenas o bloco corrompido é ilegível; o resto do ficheiro pode ser recuperado.

- *AES-128-CBC (Cipher Block Chaining):*
    - O erro num bloco afeta não só o bloco atual, mas também o próximo, pois o bloco seguinte depende do anterior.
    - Recuperação: Dois blocos consecutivos são afetados; o restante é recuperável.

- *AES-128-CFB (Cipher Feedback)*:
    - Funciona como uma cifra de fluxo; um erro afeta apenas os bytes subsequentes até o próximo sincronismo.
    - Recuperação: Uma pequena porção subsequente ao erro será ilegível, mas o restante será recuperável.

- *AES-128-OFB (Output Feedback)*:
    - Semelhante ao CFB, mas o erro não se propaga, pois o fluxo de bits gerado é independente do texto cifrado.
    - Recuperação: Apenas o byte corrompido é ilegível; o resto é recuperado corretamente.


