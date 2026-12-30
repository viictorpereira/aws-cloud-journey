# Lab: Introdução ao Amazon EC2

> Laboratório prático do curso **AWS re/Start** (Escola da Nuvem), feito em 29/12/2026 numa conta de testes da AWS.
> **Resultado:** lab concluído (1/1) ✅

## 🎯 Objetivo

Criar e gerenciar um servidor web na nuvem usando o **Amazon EC2**: colocar o servidor no ar, monitorar, liberar o acesso pela internet, aumentar a capacidade e, no fim, excluir com segurança.

## 🧰 Serviços e conceitos usados

| Serviço / conceito | Para que usei |
|---|---|
| **Amazon EC2** | Criar o servidor virtual (instância) |
| **AMI** (Amazon Linux 2023) | Imagem com o sistema operacional |
| **Tipos de instância** (t3.micro → t3.small) | Escolher e depois aumentar CPU/memória |
| **Amazon VPC** e sub-rede pública | Rede onde o servidor ficou |
| **Security group** | Firewall da instância: liberar só a porta 80 (HTTP) |
| **Amazon EBS** | Disco do servidor, aumentado de 8 para 10 GiB |
| **User data** | Script que instalou o servidor web Apache automaticamente |
| **Proteção contra encerramento** | Evitar que o servidor seja apagado por engano |
| **Amazon CloudWatch** | Monitoramento da instância |

## 🛠️ O que eu fiz

### 1. Criei a instância com um servidor web
Configurei uma instância **t3.micro** com Amazon Linux 2023 na **Lab VPC** (sub-rede pública), criei um security group **sem nenhuma regra de entrada** e ativei a **proteção contra encerramento**. No campo *User data*, coloquei um script que instala o Apache e cria uma página simples.

![Resumo da configuração](prints/01-resumo-configuracao.png)
![Instância iniciada](prints/01c-instancia-iniciada.png)

### 2. Monitorei a instância
A instância passou nas **3 verificações de status** (sistema, instância e disco EBS). Usei a página de diagnóstico para ver a "tela" do servidor ligando.

![Instância executando](prints/02-instancia-executando.png)
![Captura de tela da instância](prints/03c-captura-tela-instancia.png)

### 3. Liberei o acesso web no security group
Ao abrir o IP público no navegador, o site **não abriu**: o security group bloqueia toda entrada por padrão. Adicionei uma regra **HTTP (porta 80)** e a página apareceu.

| Antes da regra | Depois da regra |
|---|---|
| ![Bloqueado](prints/04a-site-bloqueado.png) | ![Funcionando](prints/04b-site-funcionando.png) |

![Regra HTTP](prints/05-regra-http.png)

### 4. Aumentei a capacidade
Interrompi a instância, mudei o tipo de **t3.micro para t3.small** (o dobro de memória) e aumentei o disco EBS de **8 para 10 GiB**, sem perder dados.

![Volume com 10 GiB](prints/06a-volume-10gib.png)
![t3.small executando](prints/06b-t3small-executando.png)

### 5. Testei a proteção e encerrei a instância
Tentei excluir a instância e recebi um **erro**, porque a proteção estava ativa. Desativei a proteção e encerrei a instância, sem deixar recursos ligados.

![Erro da proteção](prints/07-protecao-encerramento.png)
![Instância encerrada](prints/07b-instancia-encerrada.png)

## 💡 O que aprendi

- **Security group bloqueia toda a entrada por padrão** e só aceita regras de permitir. Sem a regra HTTP, o site não abre.
- **Interromper ≠ encerrar.** Interromper é desligar (os dados do EBS ficam); encerrar é excluir.
- **O IP público muda** quando a instância é interrompida e ligada de novo. O IP privado continua o mesmo.
- **Elasticidade na prática:** mudei CPU, memória e disco em minutos.
- **User data** automatiza a configuração do servidor logo na criação.
- **Proteção contra encerramento** é uma camada simples contra erros humanos.
- Encerrar recursos ao final evita custos com algo esquecido ligado.
- Detalhe prático: o Chrome tenta abrir sites por HTTPS; para um servidor só com HTTP, foi preciso digitar `http://` antes do IP.

## 📚 Ligação com a certificação AWS Cloud Practitioner (CLF-C02)

- EC2 é **IaaS**: o cliente cuida do sistema operacional, das regras de firewall e dos dados (Modelo de Responsabilidade Compartilhada).
- VPC existe no nível da **Região**; sub-rede, no nível da **Zona de Disponibilidade**.
- EBS é armazenamento **em blocos** e persistente.

![Lab concluído](prints/08-nota.png)
