# Trabalho realizado na semana #13

# SEED Labs - Packet Sniffing and Spoofing Lab

### Introdução

O objetivo deste laboratório foi compreender as seguintes ameaças à comunicação em redes:

**Sniffing**

Sniffing de pacotes é a prática de detectar e analisar dados transmitidos em uma rede. A ferramenta mais popular para esta finalidade é o Wireshark.

**Spoofing**

Spoofing de pacotes é a criação de pacotes de Protocolo de Internet (IP) com um endereço de origem modificado, seja para ocultar a identidade do remetente ou para se fazer passar por outro sistema computacional. Embora não diretamente relacionado, o spoofing é frequentemente utilizado em ataques de Homem-no-Meio (_Man-in-the-Middle_).

---
### Configuração Inicial

Para configurar o ambiente, iniciámos o Docker utilizando o comando `dcbuild` e, em seguida, inicializámos os _containers_ com o comando `dcup`. Identificámos os IDs dos _containers_ com `dockps` e, em terminais distintos, acedemos às _shells_ dos _containers_ correspondentes ao **_attacker_**, **hostA** e **hostB**, através do comando `docksh`.

---

### Task 1.1 - Sniffing Packets

No terminal do **_attacker_**, utilizámos o comando `ifconfig` para identificar o nome da interface de rede. Criámos o script `task1A.py` no diretório `/volumes` e configurámos a interface no código fornecido:

```python
#!/usr/bin/env python3

from scapy.all import *

def print_pkt(pkt):
  pkt.show()

pkt = sniff(iface='br-37296346f4ee', filter='icmp', prn=print_pkt)
```

Após tornar o script executável com `chmod a+x task1A.py`, executámos o programa como _root_. No terminal do **_hostB_**, identificámos o IP correspondente usando `ifconfig`.

![1](assets/LOGBOOK13/1.png)

*Terminal **Host B** container*

No terminal do **_hostA_**, enviámos pacotes ICMP com `ping 10.9.0.6`.

![2](assets/LOGBOOK13/2.png)
*Terminal **Host A** container*

O programa capturou pacotes ICMP conforme esperado.

```plaintext
###[ Ethernet ]### 
  dst       = 02:42:0a:09:00:06
  src       = 02:42:0a:09:00:05
  type      = IPv4
###[ IP ]### 
     version   = 4
     ihl       = 5
     tos       = 0x0
     len       = 84
     id        = 58741
     flags     = DF
     frag      = 0
     ttl       = 64
     proto     = icmp
     chksum    = 0x4117
     src       = 10.9.0.5
     dst       = 10.9.0.6
     \options   \
```

Ao correr o comando `su seed` para trocar para a conta "seed", quando corremos novamente o programa sem o previlégio de root este é o output:

![3](assets/LOGBOOK13/3.png)

Modificámos o filtro para capturar pacotes TCP provenientes de **_hostB_** com destino à porta 23:

```python
pkt = sniff(iface='br-37296346f4ee', filter='tcp and src host 10.9.0.6 and dst port 23', prn=print_pkt)
```

No **_hostB_**, iniciámos uma conexão Telnet para **_hostA_** e fizemos o login com as credenciais da VM.

![4](assets/LOGBOOK13/4.png)
*Terminal **Host B** container*

Verificámos na captura no terminal do **_attacker_** que a porta de destino é `telnet`e o endereço IP de origem é `10.9.0.5`.

```plaintext
###[ IP ]### 
     version   = 4
     ihl       = 5
     tos       = 0x10
     len       = 60
     id        = 9033
     flags     = DF
     frag      = 0
     ttl       = 64
     proto     = tcp
     chksum    = 0xfa4f
     src       = 10.9.0.6 <--
     dst       = 10.0.9.5
     \options   \
###[ TCP ]### 
        sport     = 35628
        dport     = telnet <--
        seq       = 550745206
        ack       = 0
        dataofs   = 10
        reserved  = 0
        flags     = S
        window    = 64240
        chksum    = 0x1d42
        urgptr    = 0
        options   = [('MSS', 1460), ('SAckOK', b''), ('Timestamp', (1718292230, 0)), ('NOP', None), ('WScale', 7)]
```

Por fim, ajustámos o filtro para capturar pacotes destinados à sub-rede `128.230.0.0/16`:

````
pkt = sniff(iface='br-37296346f4ee', filter='dst net 128.230.0.0/16', prn=print_pkt)
````

E repetimos o processo com um comando `ping` direcionado à sub-rede, validando as capturas.

![5](assets/LOGBOOK13/5.png)
*Terminal **Host B** container*

---

### Task 1.2 - Spoofing ICMP Packets

Para a criação de pacotes ICMP, escrevemos o script `task1B.py`:

```python
#!/usr/bin/env python3

from scapy.all import *

a = IP()
a.dst = '10.0.2.3'
b = ICMP()
p = a/b
send(p)

ls(a)
```
![11](assets/LOGBOOK13/11.png)
*Terminal **Attacker** container*

Após executar o script, observámos no Wireshark o pacote ICMP com o IP de origem configurado no nosso **_attacker_** e o IP de destino arbitrário definido (`10.0.2.3`). Para realizar o _spoofing_, adicionámos a linha:

```python
a.src = '10.0.2.15'
```

Executámos novamente o script e verificámos, no Wireshark, que o IP de origem foi alterado para o endereço especificado.

![6](assets/LOGBOOK13/6.png)

---

### Task 1.3 - Traceroute

Criámos o script `task1C.py` para automatizar o envio de pacotes com diferentes valores de TTL (_Time To Live_):

```python
#!/usr/bin/env python3
import time
from scapy.all import *

for ttl in range(1, 16):
  a = IP()
  a.dst = '8.8.8.8'
  b = ICMP()
  a.ttl = ttl
  send(a/b)
  time.sleep(1)
```

Após tornar o script executável (`chmod a+x task1C.py`), executámos o programa e capturámos os pacotes no Wireshark.

![7](assets/LOGBOOK13/7.png)

Observámos que, para valores de TTL menores que 13, o pacote expirou antes de alcançar o destino. A partir de TTL igual a 13, o pacote chegou ao destino (`8.8.8.8`). Confirmámos o resultado com o comando `traceroute 8.8.8.8`, que indicou 13 saltos até o destino.

![8](assets/LOGBOOK13/8.png)

---

### Task 1.4 - Sniffing and-then Spoofing

Criámos o script `task1D.py` para interceptar pacotes ICMP e gerar respostas _spoofed_:

```python
#!/usr/bin/env python3

from scapy.all import *

def spoof_pkt(pkt):
    if ICMP in pkt and pkt[ICMP].type == 8:
        print("Pacote Original")
        print("IP de Origem:", pkt[IP].src)
        print("IP de Destino:", pkt[IP].dst)

        ip = IP(src=pkt[IP].dst, dst=pkt[IP].src, ihl=pkt[IP].ihl)
        icmp = ICMP(type=0, id=pkt[ICMP].id, seq=pkt[ICMP].seq)
        data = pkt[Raw].load
        newpkt = ip/icmp/data

        print("Pacote Falsificado")
        print("IP de Origem:", newpkt[IP].src)
        print("IP de Destino:", newpkt[IP].dst)

        send(newpkt, verbose=0)

pkt = sniff(iface='br-37296346f4ee', filter='icmp and host 1.2.3.4', prn=spoof_pkt)
```

Executámos o programa no terminal do container do Attacker e de seguida fizemos `ping 1.2.3.4` no terminal do container do Host A:

![9](assets/LOGBOOK13/10.png)
*Terminal **Attacker** container*


![10](assets/LOGBOOK13/9.png)
*Terminal **Host A** container*


Para enviar pacotes ICMP para um host inexistente na LAN, modificámos o filtro na última linha do ficheiro `task1D.py`:

```python
pkt = sniff(iface='br-37296346f4ee', filter='icmp and host 10.9.0.99', prn=spoof_pkt)
```

Executámos novamente o programa e, desta vez, no **_hostA_**, utilizámos o comando `ping 10.9.0.99`. 

No **_attacker_**, não houve qualquer saída no terminal. Já no **_hostA_**, recebemos as seguintes mensagens:

![12](assets/LOGBOOK13/12.png)
*Terminal **Host A** container*


Como o endereço IP `10.9.0.99` não existe na LAN, ele não possui um endereço MAC associado, o que impede o mapeamento do IP para o MAC na tabela ARP.

Em seguida, enviámos pacotes ICMP para um host existente na Internet. Alterámos o filtro no script para:

```python
pkt = sniff(iface='br-37296346f4ee', filter='icmp and host 8.8.8.8', prn=spoof_pkt)
```

Executámos novamente o programa e, no **_hostA_**, utilizámos o comando `ping 8.8.8.8`.

![13](assets/LOGBOOK13/13.png)
*Terminal **Attacker** container*

No terminal do **_hostA_**, observámos que tanto pacotes do host real quanto pacotes falsificados foram recebidos, alguns marcados como _DUP_ (duplicados).

![14](assets/LOGBOOK13/14.png)
*Terminal **Host A** container*

---

### Conclusão

O laboratório proporcionou uma visão prática sobre técnicas de captura e manipulação de pacotes de rede. As atividades exploraram ferramentas como tcpdump, Wireshark e Scapy, demonstrando sua utilidade na análise e manipulação de tráfego de rede.