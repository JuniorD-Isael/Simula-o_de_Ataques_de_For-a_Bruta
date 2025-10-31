# Desafio DIO: Simulação de Ataques de Força Bruta

Este repositório documenta a execução de testes de força bruta em um ambiente de laboratório controlado, utilizando Kali Linux contra a máquina vulnerável Metasploitable 2. O objetivo é demonstrar o uso da ferramenta **Medusa** em diferentes serviços e propor medidas de mitigação.

## 🛠️ Ferramentas e Ambiente

*   **Sistema Atacante:** Kali Linux
*   **Sistema Alvo:** Metasploitable 2 (`IP: 10.1.1.10`)
*   **Ferramentas:** `nmap`, `medusa`, `enum4linux`, `smbclient`

## 🚀 Execução do Laboratório

### 1. Reconhecimento

O primeiro passo foi realizar um scan com o `nmap` para identificar os serviços e versões em execução no alvo, focando nas portas principais (FTP, SSH, HTTP, SMB).

```bash
nmap -sV -p 21,22,80,445,139 10.1.1.10
```

### 2. Ataque de Força Bruta ao Serviço FTP (Porta 21)

Com o serviço FTP (vsftpd 2.3.4) identificado, foi realizado um ataque de força bruta utilizando o Medusa e wordlists customizadas (`users.txt` e `pass.txt`).

**a. Criação das Wordlists:**

**b. Execução do Ataque:**
O Medusa foi executado e obteve sucesso ao encontrar as credenciais `msfadmin:msfadmin`.

```bash
medusa -h 10.1.1.10 -U users.txt -P pass.txt -M ftp -t 6
```

**c. Validação do Acesso:**
O acesso foi validado conectando-se ao serviço FTP com as credenciais descobertas.

### 3. Ataque de Força Bruta à Aplicação Web (DVWA)

O alvo seguinte foi a página de login da aplicação web DVWA. O Medusa foi configurado para interagir com o formulário web.

**a. Execução do Ataque:**
O ataque testou combinações de usuários e senhas, obtendo sucesso para múltiplos usuários, incluindo `admin:password`.

```bash
medusa -h 10.1.1.10 -U users.txt -P pass.txt -M http -m PAGE:"/dvwa/login.php" -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m "FAIL=Login failed" -t 6
```

**b. Validação do Acesso:**
O acesso foi validado realizando o login na aplicação com as credenciais `admin:password`.

### 4. Ataque de Password Spraying ao Serviço SMB (Porta 445)

Para o serviço SMB, a estratégia foi diferente: primeiro, enumerar usuários válidos e, depois, realizar um ataque de *password spraying*, testando poucas senhas contra muitos usuários.

**a. Enumeração de Usuários com `enum4linux`:**
A ferramenta identificou uma lista de usuários válidos no sistema.

```bash
enum4linux -a 10.1.1.10
```

**b. Execução do Ataque de Password Spraying:**
Com uma lista de usuários e senhas fracas, o Medusa foi lançado contra o serviço SMB, encontrando as credenciais `msfadmin:msfadmin`.

```bash
medusa -h 10.1.1.10 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**c. Validação do Acesso:**
O acesso foi confirmado listando os compartilhamentos do serviço SMB com a ferramenta `smbclient`.

## 🛡️ Medidas de Mitigação

Para se proteger contra os ataques demonstrados, recomenda-se:

1.  **Política de Senhas Fortes:** Forçar o uso de senhas longas e complexas.
2.  **Bloqueio de Contas:** Implementar um bloqueio automático de contas após um número limitado de tentativas de login falhas.
3.  **Autenticação de Múltiplos Fatores (MFA):** Adicionar uma segunda camada de verificação no login.
4.  **Monitoramento e Alertas:** Manter logs de acesso e configurar alertas para atividades suspeitas.
5.  **Utilizar Captchas:** Em aplicações web, para prevenir ataques automatizados.

## 📸 Prints e Logs

Todos os prints e logs do laboratório podem ser encontrados aqui:

- **Prints (Capturas de tela):** [`./prints/`](./prints/)
- **Wordlists e Logs:** [`./wordlists/`](./wordlists/)

## 🧠 Conclusão

Este laboratório prático permitiu solidificar o conhecimento sobre a execução de ataques de força bruta em diferentes protocolos, evidenciando como senhas fracas podem comprometer a segurança de múltiplos serviços. A documentação do processo reforça a importância de uma abordagem metódica para testes de segurança e relatórios.