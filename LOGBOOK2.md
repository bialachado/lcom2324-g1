
# Trabalho realizado nas Semanas #2 e #3

# CVE-2024-34102 | CosmicSting

## Identificação

- **Descrição:** Falha XXE crítica em Adobe Commerce/Magento, permite execução remota de código e extração de dados sensíveis via XML malicioso. 
**Exemplos de Aplicações/Sistemas Operativos Relevantes:**
    - 1. **Adobe Commerce 2.4.6 e anteriores** — vulnerável a ataques de XXE.
    - 2. **Magento Open Source 2.4.6 e anteriores** — suscetível a exploração XXE.
    - 3. **Servidores Web Linux/Windows** — plataformas comuns para hospedagem.

## Catalogação

- **Reportação:** foi reportada em junho de 2024 pela Adobe, com uma pontuação CVSS de 9.8, considerada crítica.  
- **Descoberta:** descoberta pelo pesquisador “spacewasp”, sem bug bounty público reportado - foi tratada no bug bounty privado da Adobe. 
- **Correção:** A falha foi abordada pela Adobe com um patch de segurança emergencial, após o aumento de explorações documentadas. 
- **Gravidade:** A falha foi considerada como crítica, permitindo a execução remota de código sem necessidade de autenticação.

## Exploit

- **Exploit em Python:** Exploit baseado em Python para CVE-2024-34102, que permite a leitura de arquivos sensíveis através de XXE.
- **Automação no Metasploit:** Não existem módulos oficiais no Metasploit até o momento. Scripts personalizados podem ser usados para automação.
- **Ferramentas de SSRF:** Algumas ferramentas utilizam SSRF para explorar XXE e alcançar a execução remota de código.
- **Ataques em Plataformas Magento:** Exploits especializados que afetam deserialização de XML no Magento, possibilitando ataques automatizados.

## Ataques

Sete grupos conhecidos aproveitaram-se desta exploit, atacando empresas como Ray Ban, National Geographic, Cisco, Whirlpool, e Segway, entre outras.
- **Group Bobry**, que usou a codificação de espaços em branco para ocultar o código que executa um skimmer de pagamento alojado num servidor remoto
- **Group Belki**, que usou o CosmicSting com o CNEXT para plantar backdoors e malware skimmer
- **Group Ondatry**, que utilizou malware de loader JavaScript personalizado para injetar forms de pagamento falsos que imitam os legítimos utilizados pelos sites comerciais
- **Group Surki**, que utiliza a codificação XOR para ocultar código JavaScript
