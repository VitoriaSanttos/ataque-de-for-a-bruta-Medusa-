# Estudo de Caso: Análise de Vulnerabilidades e Ataques de Força Bruta no Metasploitable 2

* **Autora:** Vitoria Santos
* **Data de Execução:** Outubro de 2025
* **GitHub:** [Vitoria Santos](https://github.com/VitoriaSanttos)
* **LinkedIn:** [Vitoria Santos](https://www.linkedin.com/in/vitoria-santos01)

---

### ⚠️ Aviso Ético

Este projeto foi conduzido em um ambiente de laboratório virtual, isolado e controlado, utilizando as máquinas Kali Linux e Metasploitable 2. Todas as técnicas demonstradas foram aplicadas para fins estritamente educacionais, como parte do desafio de projeto da DIO. **Nunca realize testes de invasão ou ataques em sistemas para os quais você não possua autorização explícita e por escrito.**

---

### 1. Resumo do Projeto

Este repositório documenta a execução de um teste de invasão simulado contra a máquina vulnerável Metasploitable 2. O objetivo foi identificar serviços expostos, enumerar usuários e realizar ataques de força bruta contra diferentes protocolos (FTP, HTTP e SMB) para demonstrar a fragilidade de credenciais fracas e a eficácia de ferramentas como **Nmap**, **Medusa**, **Hydra** e **enum4linux**.

### 2. Ambiente do Laboratório

* **Máquina Atacante:** Kali Linux (`IP: 192.168.56.102`)
* **Máquina Alvo:** Metasploitable 2 (`IP: 192.168.56.104`)
* **Software de Virtualização:** VirtualBox
* **Configuração de Rede:** Rede Interna (Host-Only) para garantir o isolamento completo do laboratório.

---

### 3. Metodologia e Execução

O teste seguiu uma metodologia simplificada de pentest, focando nas fases de Reconhecimento e Ganho de Acesso.

#### Fase 1: Reconhecimento (Reconnaissance)

O primeiro passo foi realizar uma varredura completa de portas para identificar todos os serviços ativos na máquina alvo. Utilizei a ferramenta **Nmap**.

**Comando:**
```bash
nmap -sV -p 21,22,80,139,445 192.168.
```
* `-sV`: Tenta identificar a versão do serviço em execução.
* `-p 21,22,80,139,445`: Realiza o scan em todas as portas digitadas (são portas que frequentemente oferecem vários vetores de acesso). 

**Resultados Principais:**
O scan revelou diversos serviços vulneráveis, dos quais os alvos para este projeto foram:
* `21/tcp`: FTP (vsftpd 2.3.4)
* `22/tcp`: SSH (OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0))
* `80/tcp`: HTTP (Apache httpd 2.2.8) - Hospedando o DVWA
* `139/tcp`: NETBIOS-SSN (Samba smbd 3.X - 4.X) - workgroup: WORKGROUP
* `445/tcp`: NETBIOS-SSN (Samba smbd 3.X - 4.X) - workgroup: WORKGROUP

![Resultado do Nmap](images/nmap_scan.png)

#### Fase 2: Ganho de Acesso (Gaining Access)

Com os serviços identificados, executei ataques de força bruta direcionados ao FTP, HTTP e SMB.

**Cenário 1: Força Bruta no Servidor FTP**

Primeiro confirmei se o serviço FTP realmente estava ativo.

**Comando:**
```bash
ftp 192.168.56.104
```
![Resultado da conexão FTP](images/ftp_open.png)

O serviço FTP é um alvo clássico. Utilizei a ferramenta **Medusa** para automatizar a descoberta de credenciais.

**Comando:**
```bash
# Wordlist de usuários: users.txt (contendo 'msfadmin', 'user', 'admin', 'root')
# Wordlist de senhas: pass.txt (contendo 'msfadmin', 'password', '123456', 'qwerty')


medusa -h 192.168.56.104 -U users.txt -P pass.txt -M ftp -t 6
``` 

**Resultado:**
O Medusa identificou com sucesso as credenciais para o serviço FTP.
* **Usuário:** `msfadmin`
* **Senha:** `msfadmin`

**Validação:**
O acesso foi validado conectando-se diretamente ao servidor FTP.

![Sucesso no ataque FTP](images/ftp_success.png)

---

**Cenário 2: Força Bruta no Formulário Web (DVWA)**

O próximo alvo foi o formulário de login da aplicação web DVWA (Damn Vulnerable Web Application), que estava com a segurança configurada no nível "Low".

**Análise da Requisição de Login:**

Antes de automatizar o ataque, é fundamental entender como o formulário de login se comunica com o servidor. Para isso, utilizei as Ferramentas de Desenvolvedor do navegador (F12) para inspecionar o tráfego de rede.


Ao realizar uma tentativa de login manual com credenciais inválidas (ex: teste:teste), pude analisar a requisição POST enviada para a aplicação e extrair as seguintes informações cruciais:

1. **Endpoint da Ação:** A requisição é enviada para a página /dvwa/login.php.

2. **Parâmetros do Formulário (Form Data):** Os dados são enviados com os nomes username, password, e Login.

3. **Mensagem de Falha:** Quando as credenciais estão incorretas, a página de resposta contém a string exata Login failed.

Com essas três informações em mãos (página, parâmetros e mensagem de falha), foi possível construir o payload preciso para as ferramentas de força bruta.




**Tentativa com Medusa (Falha):**
Inicialmente, tentei usar o Medusa. Mesmo após várias tentativas de ajuste no comando, não foi eficaz, provavelmente devido a dificuldades da ferramenta em lidar com respostas HTTP, cookies e redirecionamentos do formulário web, resultando em falsos positivos ("SUCCESS").

**Comando:**

```bash
medusa -h 192.168.56.104 -U users.txt -P pass.txt -M http \     
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL:'Login failed' -t 6
```


**Solução com Hydra (Sucesso):**
A ferramenta **Hydra** é mais robusta para ataques a formulários web. Utilizei o módulo `http-post-form` para simular o envio do formulário.

**Comando:**
```bash
hydra -L users.txt -P pass.txt 192.168.56.104 http-post-form \
"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" -t 6 -V -f
```
* A string `F=Login failed` informa ao Hydra qual texto na página de resposta indica um login malsucedido, tornando a verificação muito mais precisa.



**Resultado:**
O Hydra encontrou as credenciais padrão do DVWA.
* **Usuário:** `admin`
* **Senha:** `password`

**Validação:**
O acesso foi validado realizando o login na interface web e acessando o painel principal.
![Login bem-sucedido no DVWA](images/dvwa_login.jpg)

---

**Cenário 3: Enumeração e Força Bruta no SMB**

Para o serviço SMB, a abordagem foi dividida em duas etapas: enumerar usuários válidos e, em seguida, usar essa lista para um ataque de força bruta mais direcionado.

**Passo 3.1: Enumeração de Usuários com enum4linux**
Em sistemas mal configurados, o protocolo SMB pode permitir a enumeração de usuários por meio de uma sessão anônima. Utilizei a ferramenta enum4linux com a flag -a para realizar todas as checagens possíveis e direcionei a saída para um arquivo com o comando tee para análise posterior.

**Comando:**
```bash
enum4linux -a 192.168.56.104 |  tee enum4_outpout.txt 
```
* `-a`: Realiza todas as verificações simples de enumeração (lista de usuários, de compartilhamentos, política de senhas, etc.).

* `| tee enum4_output.txt`: Envia a saída para o terminal e, simultaneamente, a salva no arquivo enum4_output.txt.

A partir de uma análise do arquivo de saída, foi possível filtrar os resultados e criar uma wordlist (smb_users.txt) contendo apenas nomes de usuários válidos. Isso torna o ataque de força bruta subsequente muito mais rápido e eficiente.

**Passo 3.2: Ataque de Força Bruta Direcionado com Medusa**

Com uma lista de usuários confirmados e uma wordlist de senhas comuns, executei um ataque de força bruta direcionado com o Medusa contra o serviço SMB.

**Comando:**
```bash
# Wordlist de usuários: smb.users.txt (contendo 'msfadmin', 'service', 'user')
# Wordlist de senhas: senhas_spray.txt (contendo 'msfadmin', 'password', '123456', 'Welcome123')
medusa -h 192.168.56.104 -U smb.users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```



**Resultado:**
O Medusa identificou com sucesso as credenciais para o serviço SMB.
* **Usuário:** `msfadmin`
* **Senha:** `msfadmin`

**Validação:**
Para validar as credenciais e enumerar os recursos acessíveis, utilizei o smbclient com a flag -L para listar todos os compartilhamentos disponíveis no servidor.

**Comando:**

```bash
smbclient -L //192.168.56.104  -U msfadmin 
```

![Smb sucess](images/smb_success.jpg)

---

---

### 4. Recomendações de Mitigação

Com base nas vulnerabilidades exploradas, as seguintes medidas de segurança são essenciais para proteger um ambiente contra ataques de força bruta:

1.  **Políticas de Senhas Fortes:** Implementar uma política que exija senhas com alta complexidade (letras maiúsculas, minúsculas, números e símbolos).
2.  **Bloqueio de Contas (Account Lockout):** Configurar o sistema para bloquear temporariamente uma conta após um número baixo de tentativas de login malsucedidas.
3.  **Desativar Serviços Obsoletos:** Serviços como FTP não são seguros (trafegam credenciais em texto claro). Devem ser substituídos por alternativas seguras como SFTP (que usa o protocolo SSH).
4.  **Autenticação Multifator (MFA):** Habilitar uma segunda forma de verificação para todos os acessos críticos, especialmente em serviços expostos à internet.
5.  **Segurança em Aplicações Web:** Utilizar mecanismos de defesa como tokens anti-CSRF e CAPTCHAs para prevenir ataques de força bruta em massa.

### 5. Conclusão

Este projeto prático deixou uma coisa bem clara: senhas fracas e configurações padrão são um risco real e presente em múltiplos serviços (FTP, HTTP e SMB). Vimos como um ataque pode ser sistemático e eficaz quando seguimos os passos de reconhecimento, enumeração e exploração direcionada.

O principal aprendizado é a necessidade de uma "defesa em profundidade". A segurança de verdade depende de um conjunto de ações: senhas fortes, configurações seguras e monitoramento contínuo. Além disso, a diferença de resultado entre o Medusa e o Hydra no formulário web foi uma lição valiosa sobre a importância de entender as limitações de cada ferramenta e escolher a mais adequada para o trabalho.

### 6. Ferramentas e Tecnologias Utilizadas

* **Nmap:** Mapeamento de rede e descoberta de serviços e versões.
* **Medusa:** Ferramenta para ataques de força bruta paralelos em serviços de rede.
* **Hydra:** Ferramenta robusta para ataques de força bruta, com excelente suporte a protocolos web.
* **enum4linux:** Utilitário para enumeração de informações em sistemas Samba/SMB.
* **VirtualBox:** Software de virtualização para criação do ambiente de laboratório.