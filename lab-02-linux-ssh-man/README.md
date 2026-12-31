# Lab 02: Acessando o Amazon Linux por SSH e usando o `man`

**Resultado:** lab concluído (1/1) ✅ · **Data:** 31/12/2026 · **Duração:** ~15 min

## 🎯 Objetivo

Acessar remotamente um servidor **Amazon Linux 2** na AWS usando **SSH** com par de chaves, e aprender a usar a documentação integrada do Linux (as *man pages*).

## 🧰 Serviços e ferramentas

- **Amazon EC2**: a instância Linux (Command Host) numa sub-rede pública da **Amazon VPC**
- **Amazon Linux 2 (AMI)**: o sistema operacional da instância
- **SSH** com chave privada `.pem`, pelo **PowerShell** do Windows (cliente OpenSSH nativo, sem PuTTY)
- **bash** e o comando `man`

## 🛠️ O que eu fiz

### 1. Conexão por SSH

Baixei a chave privada do lab, peguei o IP público da instância e conectei com:

```bash
ssh -i labsuser.pem ec2-user@<ip-publico>
```

Na primeira conexão, o SSH pede para confirmar a identidade do servidor (*fingerprint*). Depois disso entrei direto, sem senha, porque a autenticação é feita pela chave.

![Terminal conectado ao Amazon Linux 2](prints/01-ssh-conectado.png)

O prompt `[ec2-user@ip-10-0-10-35 ~]$` mostra o usuário, o IP privado da máquina dentro da VPC e a pasta atual (`~`, a pasta pessoal).

### 2. Explorando o manual do `man`

Com `man man` abri o manual do próprio comando e identifiquei as seções principais: **NAME**, **SYNOPSIS** e **DESCRIPTION** (com a tabela de seções do manual; `MAN(1)` = seção 1, comandos do usuário).

![Página de manual do man](prints/02-man-man.png)

### 3. Buscando dentro do manual

Usei `g` para voltar ao topo e `/EXAMPLES` para pular direto à seção de exemplos. `n` vai para a próxima ocorrência e `q` sai.

![Busca pela seção EXAMPLES](prints/03-busca-examples.png)

### 4. Encerramento

Saí do servidor com `exit`, enviei o lab (**Submit**) e encerrei o ambiente (**End Lab**).

![Lab enviado com nota 1/1](prints/04-submit-nota.png)

## 💡 O que aprendi

- **SSH** (*Secure Shell*) é o jeito padrão de acessar servidores Linux remotamente, com conexão criptografada. Do lado do servidor, quem atende é o daemon `sshd`.
- **Par de chaves:** a chave pública fica no servidor, e a privada (`.pem`) fica comigo e funciona como senha. **Chave privada nunca vai para print, chat ou GitHub.**
- O Windows 10/11 já tem cliente SSH no PowerShell. O `chmod 400` das instruções é só para Mac/Linux.
- `man <comando>` é a primeira fonte de ajuda no Linux. **SYNOPSIS** mostra a sintaxe (o que está entre `[ ]` é opcional), e **EXAMPLES** costuma ser a parte mais prática.
- O Amazon Linux 2 já passou do fim do suporte (30/06/2026). O sucessor é o **Amazon Linux 2023**.

## 📝 Ligação com a CLF-C02

- A **AMI** define o sistema operacional da instância EC2.
- Acesso a instâncias: **SSH com par de chaves** (*key pair*), **EC2 Instance Connect** ou **Session Manager** (do Systems Manager, sem abrir a porta 22).
- **Modelo de responsabilidade compartilhada:** em EC2, atualizar o sistema operacional e proteger as chaves é responsabilidade do **cliente**.
- **Security group:** para o SSH funcionar, a regra de entrada precisa liberar a **porta 22**.
