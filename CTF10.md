# Writeup da Semana #10 - CTF (Classical Encryption)

## 1. Substituição por letras mais comuns

Para começar corri o algoritmo python dado no seedlabs crypto que deu como resultado:

```
-------------------------------------
1-gram (top 20):
~: 77
(: 58
]: 57
!: 36
$: 36
.: 33
,: 32
>: 27
/: 25
*: 21
-: 20
=: 19
;: 17
%: 16
_: 9
<: 9
+: 7
@: 5
#: 4
?: 3
-------------------------------------
2-gram (top 20):
~!: 15
!(: 14
~$: 11
!]: 10
!~: 10
,~: 10
~.: 9
$~: 8
*(: 7
(!: 7
($: 7
],: 7
;~: 7
~/: 7
>.: 7
]$: 7
$]: 7
].: 7
.,: 7
$(: 7
-------------------------------------
3-gram (top 20):
~!(: 9
~!]: 5
(!~: 5
!]*: 4
~$~: 4
,~!: 4
!(~: 4
]*(: 3
!~!: 3
],~: 3
;(=: 3
/]~: 3
]~/: 3
(<]: 3
(*]: 3
$].: 3
!(*: 3
*($: 3
,$(: 3
.,~: 3
```

Tratei de substituir segundo as letras mais comuns na lingua portuguesa, e a o r s, testando incrementalmente o que fazia palavras, ou bocados de palavras, que faziam sentido.

## 2. Identificação do tipo de artigo de noticias cifrado

Depois de conseguir identificar certas palavras como taça, Benfica, Sporting, atletismo, defesa e troféu, entendi que o artigo era sobre futebol, o que ajudou a decifrar as restantes palavras.

## 3. Cifra resolvida e chave

```
A cifra, resolvida e com os espaços (acho) devidamente colocados, é:
A de poupa do da jornada de taça voltar a hoje com a habitual segurança leal, depois da experiência pouco feliz com Miguel Marinho, perestem optado por Leal para o centro da defesa, afastando o da asa esquerda. Sem rotina do lugar, Leal tem-se limitado a cumprir os lançadores Fernando Alves, Benfica e Teresa Machado. Sporting foram do troféu Isostar Atleta do Ano, promovido pela revista Atletismo e Yander Portugal, como objetivo de premiar os atletas que, ao longo de mais, se tenham distinguido.
```
A chave foi :
```
!#$%&()*+,-./;<=>?@]^_|~
dbruyoxphtnslcfmijveqgza
```

O excerto do jornal não contém 'Z' ou 'Y'.

## 4. Flag
A flag original era {-,+$$](.;~./*%,+} que, usando a cifra, resulta em {nthrreoscaslputh}, que submeteu corretamente no site ctf-fsi.fe.up.pt
