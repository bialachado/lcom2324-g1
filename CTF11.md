# Writeup da CTF Semana 11 (Weak Encryption)

## Tarefa 1: Análise do `cipherspec.py`

Foi disponibilizado pelos docentes um ficheiro `cipherspec.py`, usado na criação da cifra e do nonce. Ao analisar o ficheiro, foi identificada uma vulnerabilidade significativa na forma como as chaves são geradas. Essa vulnerabilidade reduz drasticamente o espaço de busca necessário para um ataque de força bruta.

### Problema Identificado

A chave gerada utiliza um **offset** de 3 bytes para substituir os últimos bytes da chave original, que deveria ter 128 bits de entropia (16 bytes completamente aleatórios). Em vez disso, apenas 3 bytes são aleatórios, reduzindo o número de combinações possíveis para \(2^{24}\) (16.777.216). Este processo está representado no código como segue:

```python
# key before = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00')
# key after  = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\???\???\???')
```

Por conta dessa implementação, o espaço de busca necessário para uma força bruta é reduzido de \(2^{128}\) (o total de combinações possíveis para uma chave AES de 128 bits) para \(2^{24}\). Isso torna o ataque viável, mesmo com recursos computacionais limitados.

Além disso, sabemos que o formato da mensagem cifrada é `flag{...}`:
- Os primeiros 5 caracteres da mensagem são "flag{".
- O último carácter da mensagem é "}".

Essas informações permitem criar um ataque de força bruta direcionado para encontrar rapidamente a chave e a mensagem original.

### Como cifrar e decifrar os dados

O ficheiro `cipherspec.py` fornece funções para cifrar e decifrar dados usando AES no modo CTR (Counter Mode). O modo CTR é considerado seguro, desde que as chaves e os nonces sejam gerados corretamente. Aqui está um exemplo simplificado de como estas operações são realizadas:

#### Cifrar
1. Converter a mensagem para bytes usando `message.encode()`.
2. Gerar o nonce e a chave.
3. Utilizar AES-CTR para cifrar a mensagem.

#### Decifrar
1. Utilizar o nonce e a chave para decifrar o criptograma.
2. Recuperar a mensagem original.

Exemplo de código:

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend

def encrypt(key, plaintext, nonce):
    cipher = Cipher(algorithms.AES(key), modes.CTR(nonce), backend=default_backend())
    encryptor = cipher.encryptor()
    return encryptor.update(plaintext) + encryptor.finalize()

def decrypt(key, ciphertext, nonce):
    cipher = Cipher(algorithms.AES(key), modes.CTR(nonce), backend=default_backend())
    decryptor = cipher.decryptor()
    return decryptor.update(ciphertext) + decryptor.finalize()
```

## Tarefa 2: `bruteforce.py`

Com base na vulnerabilidade identificada, foi desenvolvido um programa de força bruta para explorar o espaço de busca reduzido. O programa utiliza multiprocessing para acelerar o processo, dividindo as combinações possíveis entre os núcleos da CPU.

### Detalhes do código

O programa começa por carregar o nonce e o criptograma fornecidos, convertendo-os de hexadecimal para bytes. Em seguida, gera chaves com base no offset de 3 bytes e tenta decifrar o criptograma com cada uma. Se a mensagem decifrada começar com "flag{" e terminar com "}", considera-se que a chave correta foi encontrada.

```python
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from itertools import product
from binascii import unhexlify
from multiprocessing import Pool, cpu_count

KEYLEN = 16
OFFSET = 3

# Dados fornecidos
nonce_hex = "94026741c2fe45846ed5f8f3a146f8a9"
ciphertext_hex = "81c8088a83633d1906767c095ebb1120c964a259b5ba"

nonce = unhexlify(nonce_hex)
ciphertext = unhexlify(ciphertext_hex)

def decrypt_with_key(key, ciphertext, nonce):
    cipher = Cipher(algorithms.AES(key), modes.CTR(nonce), backend=default_backend())
    decryptor = cipher.decryptor()
    return decryptor.update(ciphertext) + decryptor.finalize()

def try_key_range(start, end):
    prefix = b'\x00' * (KEYLEN - OFFSET)
    for suffix in range(start, end):
        key = prefix + suffix.to_bytes(OFFSET, 'big')
        try:
            plaintext = decrypt_with_key(key, ciphertext, nonce)
            if plaintext.startswith(b"flag{") and plaintext.endswith(b"}"):
                return plaintext.decode(), key.hex()
        except Exception:
            pass
    return None, None

def brute_force():
    # Divida o espaço de busca entre os núcleos
    total_keys = 256 ** OFFSET
    num_cpus = cpu_count()
    step = total_keys // num_cpus
    ranges = [(i, min(i + step, total_keys)) for i in range(0, total_keys, step)]

    with Pool(processes=num_cpus) as pool:
        results = pool.starmap(try_key_range, ranges)

    for result in results:
        if result[0]:  # Encontrou a flag
            return result
    return None, None

# Executar força bruta
flag, key = brute_force()
if flag:
    print(f"Flag encontrada: {flag}")
    print(f"Chave utilizada: {key}")
else:
    print("Flag não encontrada.")
```

### Resultado

Após executar o programa, a flag foi encontrada:

```
Flag encontrada: flag{trgewbifarsoygex}
Chave utilizada: 00000000000000000000000000cc36f8
```

## Tarefa 3: Cálculo do Offset Necessário para Tornar o Ataque Inviável

Para determinar o tamanho mínimo do offset que tornaria este ataque inviável em máquinas pessoais, foi realizada uma análise experimental da taxa de testes por segundo. No meu computador:

- Foram testadas aproximadamente **500.000 chaves por segundo**.

Considerando um período de 10 anos:

- **10 anos = 10 \times 365 \times 24 \times 60 \times 60 \approx 315.360.000 segundos**.
- Total de chaves testadas em 10 anos: \(500.000 \times 315.360.000 = 1.5768 \times 10^{14}\).

Para que o espaço de busca exceda este valor, o offset precisaria ser maior:

- \(256^n > 1.5768 \times 10^{14}\), onde \(n\) é o tamanho do offset.
- Resolvendo, \(n > 6\).

Assim, um offset de pelo menos **7 bytes** seria necessário para tornar o ataque inviável em máquinas pessoais.

O autor sugeriu reduzir o tamanho do nonce para 1 byte e não enviá-lo pela rede, obrigando o atacante a testar todas as \(2^8 = 256\) possibilidades para cada chave possível. No entanto, esta **não é uma contra-medida eficaz pelos seguintes motivos**:

1. **Espaço de Busca Insignificante:**
   - Adicionar 256 possibilidades ao espaço de busca total é insignificante quando comparado ao número total de chaves possíveis (\(2^{24}\)).

2. **Previsibilidade do Nonce:**
   - Um nonce de 1 byte é demasiado pequeno, aumentando a probabilidade de reutilização, o que compromete a segurança do AES-CTR.

3. **Boa Prática Violada:**
   - Em criptografia moderna, o nonce deve ser suficientemente grande e único para cada operação de cifra.

Em resumo, esta "otimização" pioraria a segurança do sistema ao invés de fortalecê-la.
