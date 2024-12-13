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

Tratei de substituir primeiro o ~ por 'e',  o ( por 'a', o ] por 'o', etc., consultando também várias listas das palavras mais comuns na lingua portuguesa, particularmente conjunções e preposições com tamanho <=3, 'de', 'mas', 'e', 'ou', 'se', 'com' etc., comparando outra vez com as frequências encontradas com o algoritmo python.

Lista de palavras:
![Lista_de_palavras](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/CTF10_images/palavrascomuns.png)

Para fazer substituições mais fáceis escrevi um script python simples:

```
cypher = "~!]*(%*~!(!~?($-~!~!],~;~@(/,~$~+(?];(=~+~#>,%~/.]_%$~-;~/]~/!]*(>.!~])*]$>]-;>~*(%;(<]/>|;(==>_%]/=~$>-+(*]$].,]=(*,~!(*($/]~/*~$~(;]-,$(!~!]<].~~<~.,~-!((!~~.~].^%]$!~.]=$(,>-~!(/%_~$/]~/,]=.]/>=>,~!(~;%=*$>$(./~-;~!($].<]$-~-!(~/@].#]-<>;~],]$].~=~;+~!(.*($,>-_<($~=!(,$(<]%>.(.,~$~,/],~!(~-(*$(=(@>!(*]/~$]@>.,~~,/],>.=(]&~-!]$*($,%_~/;(=((#?];,>@(!]*$]=>~$(.~,/],~.^%]~(/(-_(!]=~>..],]-+~=!>.,>-_%>!(*]/~$]_%/~$>!~!]*~$~].,],$(<]%!>.*%,~!(~(/(-_(!~]*(;~!]<($~=;(-.>!]$~!(.,(!~.~.=~$;~.(#,>!~.*]/{-,+$$](.;~./*%,+}"
map = {
    '~': 'e',
    '(': 'a',
    ']': 'o',
    '!': 'r',
    '$': 's'
}
res = ''.join(map.get(c, c) for c in cypher)
print(res)
```

O resultado final dessas três letras, 'e' 'a' e 'o' foi '[', '~' e '(', os três simbolos inicialmente substituidos, mas por letras diferentes.

Pouco a pouco, por tentativa e erro, palavras e bocados de texto legivel foram encontrados, até que as letras substituidas foram suficientes para formar palavras grandes inteiras.

Essas palavras foram então analisadas para encontrar o assunto/genero do artigo, pois isso seria também uma dica do tipo de palavras que faltam.

## 2. Identificação do tipo de artigo de noticias cifrado

Depois de conseguir identificar certas palavras como taça, atleta, defesa e troféu, entendi que o artigo era sobre futebol, o que ajudou a decifrar as restantes palavras menos obvias por substituição, como Sporting e Benfica e os nomes dos jogadores.

Cheguei a pesquisar excertos da cifra, a tentar encontrar o artigo de onde foram retirados, mas sem sucesso.

## 3. Cifra resolvida e chave
A cifra, resolvida e com os espaços (acho) devidamente colocados, é:

```
A de poupa do da jornada de taça voltar a hoje com a habitual segurança leal, depois da experiência pouco feliz com Miguel Marinho, perestem optado por Leal para o centro da defesa, afastando o da asa esquerda. Sem rotina do lugar, Leal tem-se limitado a cumprir os lançadores Fernando Alves, Benfica e Teresa Machado. Sporting foram do troféu Isostar Atleta do Ano, promovido pela revista Atletismo e Yander Portugal, como objetivo de premiar os atletas que, ao longo de mais, se tenham distinguido.
```
A chave foi :

```
!#$%&()*+,-./;<=>?@]^_|~
dbruyoxphtnslcfmijveqgza
```

O excerto do jornal não contém 'K' ou 'Z'.

## 4. Flag
A flag original era {-,+$$](.;~./*%,+} que, usando a cifra, resulta em {nthrreoscaslputh}, que submeteu corretamente no site ctf-fsi.fe.up.pt
