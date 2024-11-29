# Trabalho realizado na semana #9

# SEED Labs - Secret Key Encryption Lab

## Tarefa 1: _Frequency Analysis_

- A cifra de substituição monoalfabética não é considerada segura devido à sua vulnerabilidade à análise de frequência. 
- Neste exercício, o objetivo é decifrar um texto codificado utilizando esta técnica, onde cada letra do texto original foi substituída consistentemente por outra letra. O texto original é um artigo em inglês.

### Passo 1:
- **correr o programa** `freq.py`: obteve-se uma tabela de frequência dos caracteres e de alguns conjuntos de caracteres. 

_Figura 1: output de `freq.py`_


### Passo 2:
- **analisar o output do programa**;
- **consulta das páginas recomendadas no guião**:
    - https://en.wikipedia.org/wiki/Frequency_analysis;
    - https://en.wikipedia.org/wiki/Bigram;
    - https://en.wikipedia.org/wiki/Trigram;


### Passo 3:
- trocar carateres, por tentativas sucessivas, até obter o texto final.
- nota: utilizamos, também, o site https://www.boxentriq.com/code-breaking/cryptogram, que permite apontar as mudanças já feitas e o resultado no texto.


_Figuras 2- : processo de obtenção do texto decifrado_


- aplicação das mudanças feitas ao ficheiro:


_Figuras x-y : obtenção do texto decifrado_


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
THE OSCARS TURN  ON SUNDAY WHICH SEEMS ABOUT RIGHT AFTER THIS LONG STRANGE
AWARDS TRIP THE BAGGER FEELS LIKE A NONAGENARIAN TOO

THE AWARDS RACE WAS BOOKENDED BY THE DEMISE OF HARVEY WEINSTEIN AT ITS OUTSET
AND THE APPARENT IMPLOSION OF HIS FILM COMPANY AT THE END AND IT WAS SHAPED BY
THE EMERGENCE OF METOO TIMES UP BLACKGOWN POLITICS ARMCANDY ACTIVISM AND
A NATIONAL CONVERSATION AS BRIEF AND MAD AS A FEVER DREAM ABOUT WHETHER THERE
OUGHT TO BE A PRESIDENT WINFREY THE SEASON DIDNT JUST SEEM EXTRA LONG IT WAS
EXTRA LONG BECAUSE THE OSCARS WERE MOVED TO THE FIRST WEEKEND IN MARCH TO
AVOID CONFLICTING WITH THE CLOSING CEREMONY OF THE WINTER OLYMPICS THANKS
PYEONGCHANG
```



## Tarefa 2:  _Encryption using Different Ciphers and Modes_
### Cifragem:

**Flags especificadas:**


**Diferença entre os modos:**



### Decifragem:



## Tarefa 5: _Error Propagation – Corrupted Cipher Text_

**Objetivo:** Estudar o impacto de um erro na propagação de informações em diferentes modos de cifra AES-128 ao decifrar um ficheiro cifrado com um byte corrompido.

### Conclusões: 


