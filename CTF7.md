
# Writeup da Semana #7 - CTF (XSS)

## Introdução
Este desafio é centrado em explorar ataques de **Cross-Site Scripting (XSS)**. O objetivo principal foi identificar vulnerabilidades no servidor e utilizá-las para obter uma flag protegida, aplicando técnicas de injeção de código.

Este desafio tem como base os conceitos abordados nos **SEED Labs sobre XSS**, onde se explora a execução de código no contexto de uma aplicação web.

---

## 1. **Exploração da Página**
A página do desafio encontra-se alojada no endereço `http://ctf-fsi.fe.up.pt:5007`. Durante a navegação inicial, foi possível identificar uma interface simples, com opções básicas de navegação, login e configuração.

### Ferramentas Utilizadas:
- **Developer Tools**: Para inspecionar o código da página e os pedidos HTTP.
- **Burp Suite**: Para análise mais detalhada e manipulação de requisições.
- **Google Chrome**: O enunciado alertava que o exploit não funcionava corretamente no Firefox.

![Página](assets/CTF7_images/CTF7_1.png)

Ao analisar a página, foram observadas as seguintes características:
- Estrutura HTML básica.
- Vários parâmetros na URL que pareciam ser manipuláveis (`/?h`, `/?k304=n`).
- Um formulário de login aparentemente funcional, mas sem fornecer credenciais.

---

## 2. **Identificação da Vulnerabilidade**
### Análise dos Parâmetros
Explorámos os parâmetros da URL, começando por `/?k304=n`. Testámos a inclusão de entradas maliciosas, como `<script>alert(1)</script>`. O resultado foi a execução direta do script, confirmando a presença de uma vulnerabilidade **Reflected XSS**.

### Tipo de XSS Identificado
A vulnerabilidade identificada foi classificada como **Reflected XSS**, uma vez que a entrada maliciosa é refletida diretamente na página e executada no navegador sem validação.

---

## 3. **Criação do Exploit**
O objetivo era aceder ao ficheiro protegido `flag.txt`. Para tal, foi desenvolvido o seguinte payload em JavaScript, incorporado numa tag `<img>`:

```html
<img src=copyparty onerror="fetch('/flag.txt').then(response => response.text()).then(data => alert(data))">
```

### Explicação do Exploit
1. Utilizámos o atributo `onerror` da tag `<img>` para executar JavaScript quando o carregamento da imagem falhasse.
2. O método `fetch('/flag.txt')` foi usado para obter o conteúdo do ficheiro `flag.txt`.
3. Após receber o conteúdo, este foi processado com `.then(response => response.text())` e exibido com `alert(data)`.

---

## 4. **Execução do Exploit**
O payload foi adicionado ao parâmetro `k304`, criando o seguinte URL:

```html
https://ctf-fsi.fe.up.pt:5007/?k304=y%0D%0A%0D%0A<img+src%3Dcopyparty+onerror%3D"fetch('%2Fflag.txt').then(response%20%3D>%20response.text()).then(data%20%3D>%20alert(data))">>
```

Ao abrir este link no navegador:
1. O código foi injetado e executado.
2. A flag protegida foi exibida num alerta.

![Pop-up](assets/CTF7_images/CTF7_2.png)

Flag encontrada:
```
flag{youGotMeReallyGood}
```

---

## 5. **Perguntas do Guião**
### **5.1 Porque não é possível aceder diretamente à flag secreta?**
O ficheiro `flag.txt` está protegido no backend do servidor, impedindo o acesso direto. Contudo, a vulnerabilidade XSS permitiu executar código malicioso no contexto do servidor, contornando a restrição.

### **5.2 Como a vulnerabilidade foi explorada?**
A vulnerabilidade foi explorada através de um ataque **Reflected XSS**. O servidor refletiu uma entrada fornecida pelo utilizador sem validá-la ou sanitizá-la, permitindo a execução do exploit diretamente no navegador.

### **5.3 Que tipo de XSS foi utilizado?**
O ataque aproveitou uma vulnerabilidade **Reflected XSS**, onde o payload é incluído na URL e executado no contexto do utilizador.

---

## 6. **Conclusão**
Este desafio demonstrou como uma falha de validação pode ser explorada para comprometer a segurança de uma aplicação web. Com um exploit relativamente simples, foi possível obter acesso a informações confidenciais armazenadas no servidor.