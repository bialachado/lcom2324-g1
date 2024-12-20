# Writeup da CTF Semana 11 (Weak Encryption)

## 1. Análise do cypherspec.py

Foi disponiblizado pelos docentes um ficheiro cypherspec.py, usado na criação da cifra e do nonce. Ao analisar o ficheiro encontrei uma fraqueza na encriptação, a utilização de um Offset que fazia o nº de cifras possiveis passar de 2^128 a 2^8*offset.
Esse offset tratava-se de uma random string de 3 bytes, fazendo o número de respostas 2^24, posto após a chave:

```python
#key before = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00')
#key after  = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\???\???\???')
```

Sendo que sabemos que os primeiros 5 bits são "flag{" e o ultimo bit é "}", foi possível desenvolver um programa brute force que percorre todas as possiveis soluções e isola as que correspondem.

## 2. bruteforce.py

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

Para acelerar correr o programa foi usado multiprocessing.

Ao correr este programa, a flag foi encontrada:

```
Flag encontrada: flag{trgewbifarsoygex}
Chave utilizada: 00000000000000000000000000cc36f8
```
