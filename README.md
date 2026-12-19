# 🔐 Auditoria de Força Bruta com Medusa e Kali Linux

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![Ambiente](https://img.shields.io/badge/ambiente-laborat%C3%B3rio%20isolado-blue)
![Licença](https://img.shields.io/badge/licença-MIT-lightgrey)

> Projeto prático de segurança ofensiva desenvolvido como desafio da trilha de Cybersecurity da **[DIO — Digital Innovation One](https://www.dio.me/)**, com simulação de ataques de força bruta contra serviços de rede (FTP, SMB e aplicação Web) em ambiente de laboratório totalmente isolado, seguido de análise de causa raiz, mitigação e boas práticas.

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Aviso legal e escopo](#️-aviso-legal-e-escopo)
- [Ambiente de testes](#-ambiente-de-testes)
- [Metodologia](#-metodologia)
- [1. Reconhecimento (Nmap)](#1-reconhecimento-nmap)
- [2. Wordlists](#2-wordlists)
- [3. Força bruta em FTP](#3-força-bruta-em-ftp)
- [4. Força bruta em formulário Web (DVWA)](#4-força-bruta-em-formulário-web-dvwa)
- [5. Enumeração e Password Spraying em SMB](#5-enumeração-de-usuários-e-password-spraying-em-smb)
- [Resumo dos achados](#-resumo-dos-achados)
- [Recomendações de mitigação](#️-recomendações-de-mitigação)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Ferramentas utilizadas](#-ferramentas-utilizadas)
- [Conclusão](#-conclusão)
- [Autor](#-autor)
- [Licença](#-licença)

---

## 📌 Sobre o projeto

Este repositório documenta a implementação prática de um **teste de penetração focado em ataques de credenciais** (brute-force, dictionary attack e password spraying) contra três superfícies de ataque distintas: um serviço **FTP**, uma aplicação **Web** vulnerável (DVWA) e o serviço **SMB**, todos hospedados na máquina intencionalmente vulnerável **Metasploitable 2**.

O objetivo não foi apenas executar comandos, mas **compreender o funcionamento interno das ferramentas**, diagnosticar falhas reais encontradas durante o processo (incluindo uma limitação técnica do Medusa contra respostas HTTP com redirecionamento) e transformar os resultados em recomendações de mitigação aplicáveis a ambientes reais.

### Objetivos de aprendizagem

- Compreender ataques de força bruta em diferentes protocolos (FTP, HTTP, SMB)
- Utilizar Kali Linux, Medusa e Hydra para auditoria de segurança em ambiente controlado
- Praticar diagnóstico técnico (troubleshooting) de ferramentas ofensivas
- Reconhecer vulnerabilidades comuns de configuração e propor mitigações
- Documentar um processo técnico de forma clara, reprodutível e profissional

---

## ⚠️ Aviso legal e escopo

> Todos os testes descritos neste repositório foram executados **exclusivamente em um laboratório virtual isolado** (rede host-only, sem acesso à internet), contra máquinas virtuais criadas especificamente para fins educacionais — **Metasploitable 2** e **DVWA** — softwares distribuídos publicamente pela comunidade de segurança com o propósito explícito de servirem como alvo de treinamento.
>
> Nenhum sistema, rede ou serviço de terceiros foi acessado, testado ou impactado. As técnicas aqui descritas **não devem ser aplicadas contra qualquer sistema sem autorização expressa e por escrito do responsável**. Este material tem finalidade exclusivamente didática.

---

## 🧪 Ambiente de testes

| Item | Detalhe |
|---|---|
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable 2 (inclui DVWA) |
| Virtualização | Oracle VirtualBox |
| Topologia de rede | Host-only / Rede Interna (sem saída à internet) |
| IP do alvo | `192.168.56.102` |

### Nota técnica sobre a rede

Durante a configuração inicial, as duas VMs foram criadas em máquinas físicas diferentes — o que não é compatível com redes **Host-only**, já que esse tipo de rede virtual é local a um único hospedador físico e não é roteável entre máquinas distintas. A correção aplicada foi consolidar as duas VMs na mesma máquina física, com o adaptador Host-only provisionado via **Gerenciador de Redes do Host** do VirtualBox, garantindo isolamento completo em relação à rede externa.

---

## 🧭 Metodologia

O teste seguiu uma progressão padrão de um engajamento de segurança ofensiva: **reconhecimento → identificação de serviços → ataque direcionado por serviço → validação → documentação**.

```mermaid
flowchart LR
    A[Reconhecimento<br/>Nmap] --> B[Wordlists]
    B --> C[FTP<br/>Medusa]
    B --> D[Web / DVWA<br/>Medusa → Hydra]
    B --> E[SMB<br/>enum4linux → Medusa]
    C --> F[Achados e Mitigação]
    D --> F
    E --> F
```

---

## 1. Reconhecimento (Nmap)

Antes de qualquer tentativa de força bruta, foi realizado o mapeamento dos serviços ativos no alvo:

```bash
ping 192.168.56.102
nmap -sV 192.168.56.102
```

![Teste de conectividade](images/01-teste-conectividade-ping.png)
![Scan Nmap](images/02-nmap-scan.png)

O scan revelou, entre outros, os três serviços escolhidos como alvo deste exercício:

| Porta | Serviço | Versão |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 139/445-tcp | SMB | Samba smbd 3.X (workgroup: WORKGROUP) |
| 80/tcp | HTTP (DVWA) | Apache httpd 2.2.8 (Ubuntu) |

---

## 2. Wordlists

Para fins didáticos, foram criadas wordlists pequenas e controladas — suficientes para demonstrar o conceito sem a sobrecarga de um ataque de força bruta real (em uma auditoria de produção, listas como `rockyou.txt` ou dicionários customizados por OSINT seriam utilizadas).

![users.txt](images/03-wordlist-users.png)
![passwords.txt](images/04-wordlist-passwords.png)

Arquivos completos disponíveis em [`wordlists/`](wordlists/).

---

## 3. Força bruta em FTP

```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M ftp
```

![Medusa FTP sucesso](images/05-medusa-ftp-sucesso.png)

**Resultado:** credencial válida identificada — `msfadmin:msfadmin`.

---

## 4. Força bruta em formulário Web (DVWA)

Esta etapa exigiu uma investigação mais aprofundada. Optei por documentar o processo de diagnóstico completo — incluindo os erros encontrados — porque a capacidade de identificar a causa raiz de uma falha é tão relevante quanto o resultado final em um exercício de segurança ofensiva.

### 4.1 Validação do endpoint e do formulário

```bash
curl -v http://192.168.56.102/dvwa/login.php
```

![Verificação do path com curl](images/06-dvwa-curl-verificacao-path.png)

O endpoint respondeu `200 OK`. Em seguida, o HTML do formulário foi inspecionado (`view-source`) para confirmar os nomes exatos dos campos esperados pela aplicação:

![View-source do formulário](images/07-dvwa-view-source-formulario.png)

```html
<form action="login.php" method="post">
  <input name="username">
  <input name="password">
  <input type="submit" value="Login" name="Login">
```

### 4.2 Primeira tentativa: erro de sintaxe (HTTP 404)

```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

![Erro 404 no Medusa](images/08-dvwa-medusa-erro-404.png)

**Diagnóstico:** a sintaxe utilizada pertence ao Hydra, não ao Medusa. O módulo `web-form` do Medusa exige os parâmetros `FORM`, `FORM-DATA` e `DENY-SIGNAL` como argumentos **independentes**, em vez de concatenados por `:`. Ao enviar tudo dentro de um único `FORM:`, o Medusa interpretou a string inteira como caminho de URL, resultando em `404 Not Found`.

### 4.3 Segunda tentativa: sintaxe corrigida, novo obstáculo (HTTP 302)

```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M web-form \
  -m FORM:"/dvwa/login.php" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Login failed"
```

![Sintaxe corrigida ainda com erro 302](images/10-dvwa-medusa-sintaxe-corrigida-302.png)

Para isolar a causa, a requisição foi reproduzida manualmente:

```bash
curl -v -b "security=high" -d "username=admin&password=errada&Login=Login" http://192.168.56.102/dvwa/login.php
```

![curl -v mostrando redirect 302](images/09-dvwa-curl-v-redirect-302.png)

**Causa raiz identificada:** o DVWA não retorna o texto de erro no corpo da resposta — ele responde sempre com um redirecionamento HTTP `302` (de volta para `login.php` em caso de falha, ou para `index.php` em caso de sucesso), com `Content-Length: 0`. O módulo `web-form` do Medusa **não segue redirecionamentos HTTP** e depende de uma resposta `200` contendo o texto definido em `DENY-SIGNAL` para avaliar sucesso ou falha. Como a resposta é sempre `302`, o Medusa falha antes de conseguir validar qualquer tentativa — uma limitação conhecida da ferramenta contra esse padrão específico de formulário baseado em redirect.

### 4.4 Solução: migração para Hydra

O THC-Hydra segue redirecionamentos HTTP automaticamente, o que permite avaliar corretamente o destino final da requisição:

```bash
hydra -L users.txt -P passwords.txt 192.168.56.102 http-post-form \
  "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -c "security=high"
```

![Hydra encontrando credencial válida](images/11-dvwa-hydra-sucesso.png)

**Resultado:** credencial válida identificada — `admin:password` (credencial padrão de instalação do próprio DVWA, publicamente documentada).

---

## 5. Enumeração de usuários e Password Spraying em SMB

### 5.1 Enumeração com enum4linux

```bash
enum4linux -U 192.168.56.102
```

![Execução do enum4linux](images/12-enum4linux-execucao.png)
![Lista de usuários enumerados - parte 1](images/13-enum4linux-usuarios-parte1.png)
![Lista de usuários enumerados - parte 2](images/14-enum4linux-usuarios-parte2.png)

A enumeração via sessão nula (anônima, sem credenciais) retornou a lista completa de contas do sistema operacional — incluindo `msfadmin`, `root`, `sys`, `admin`, `backup` e `service` — evidenciando uma configuração insegura do serviço SMB (sessões nulas habilitadas).

### 5.2 Password spraying

Primeiro, uma senha isolada e comum foi testada contra o conjunto de usuários enumerados — técnica preferível ao brute-force tradicional nesse contexto, por reduzir o risco de bloqueio de conta:

```bash
medusa -h 192.168.56.102 -U usuarios_enumerados.txt -p "123456" -M smbnt
```

![Tentativa sem sucesso com 123456](images/15-medusa-smb-teste-sem-sucesso.png)

Nenhuma conta aceitou a senha `123456` — um resultado negativo, porém igualmente válido do ponto de vista metodológico: confirma que nem toda credencial fraca está presente no ambiente e reforça a importância de testar múltiplas hipóteses plausíveis.

Em seguida, o teste foi ampliado para a wordlist completa:

```bash
medusa -h 192.168.56.102 -U usuarios_enumerados.txt -P passwords.txt -M smbnt
```

![Sucesso no SMB](images/16-medusa-smb-sucesso.png)

**Resultado:** credencial válida identificada — `msfadmin:msfadmin`, com acesso administrativo confirmado (`ADMIN$ - Access Allowed`).

---

## 📊 Resumo dos achados

| # | Serviço | Credencial | Severidade | Observação |
|---|---|---|---|---|
| 1 | FTP | `msfadmin:msfadmin` | 🔴 Alta | Credencial fraca e previsível |
| 2 | SMB | `msfadmin:msfadmin` | 🔴 Alta | Reuso da mesma credencial do FTP em outro serviço |
| 3 | Web (DVWA) | `admin:password` | 🟠 Média | Credencial padrão de instalação, nunca alterada |
| 4 | SMB | Enumeração de usuários via sessão nula | 🟠 Média | Facilita diretamente ataques de password spraying subsequentes |

O achado mais relevante deste exercício não é uma vulnerabilidade isolada, mas sim o **padrão de reuso da credencial `msfadmin:msfadmin` em dois serviços distintos** (FTP e SMB). Esse comportamento ilustra, na prática, por que o reuso de senhas é considerado um dos riscos mais críticos em segurança de identidade: comprometer um único serviço pode conceder, por tabela, acesso administrativo a vários outros.

---

## 🛡️ Recomendações de mitigação

- **Política de senhas fortes** — exigir senhas complexas, com rotação periódica, eliminando credenciais fracas/previsíveis como `msfadmin`, `admin` ou `123456`
- **Autenticação multifator (MFA)** — especialmente para serviços administrativos (SSH, SMB, painéis web)
- **Rate limiting e account lockout** — bloquear temporariamente conta/IP após N tentativas falhas consecutivas (ex.: `fail2ban` para FTP/SSH/Web)
- **Desabilitar sessões nulas no SMB** — sessões anônimas permitiram enumerar todos os usuários do sistema sem qualquer autenticação, viabilizando diretamente o password spraying
- **Eliminar reuso de credenciais entre serviços** — cada serviço deve possuir uma credencial própria e independente
- **Trocar credenciais padrão imediatamente após a instalação** — o caso do DVWA (`admin:password`) é um exemplo clássico de credencial de fábrica nunca substituída
- **Monitoramento ativo de logs de autenticação** — múltiplas tentativas de login em curto intervalo de tempo são um indicador forte de ataque de força bruta em andamento, e deveriam gerar alertas automatizados (SIEM, fail2ban, ou pipeline próprio de detecção)

---

## 📁 Estrutura do repositório

```
.
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── passwords.txt
│   └── usuarios_enumerados.txt
└── images/
    ├── 01-teste-conectividade-ping.png
    ├── 02-nmap-scan.png
    ├── ...
    └── 16-medusa-smb-sucesso.png
```

---

## 🧰 Ferramentas utilizadas

| Ferramenta | Função no projeto |
|---|---|
| [Kali Linux](https://www.kali.org/) | Sistema operacional da máquina atacante |
| [Medusa](http://www.foofus.net/jmk/medusa/medusa.html) | Força bruta em FTP, SMB e tentativa inicial no DVWA |
| [Hydra](https://github.com/vanhauser-thc/thc-hydra) | Força bruta no formulário web do DVWA (lida com redirect HTTP) |
| [Nmap](https://nmap.org/book/) | Reconhecimento e identificação de serviços/versões |
| [enum4linux](http://labs.portcullis.co.uk/application/enum4linux/) | Enumeração de usuários via SMB |
| [Metasploitable 2](https://sourceforge.net/projects/metasploitable/) | Máquina alvo intencionalmente vulnerável |
| [DVWA](http://www.dvwa.co.uk/) | Aplicação web intencionalmente vulnerável |

---

## ✅ Conclusão

Este projeto reforçou, na prática, um princípio central da segurança ofensiva: **a maior parte dos comprometimentos bem-sucedidos não depende de exploits sofisticados, mas de falhas básicas de higiene de credenciais** — senhas fracas, credenciais padrão nunca alteradas e reuso de senhas entre serviços. Além do resultado técnico, o exercício evidenciou a importância do diagnóstico metódico diante de uma ferramenta que falha (o caso do Medusa contra o DVWA), em vez de simplesmente trocar de ferramenta sem entender a causa — uma habilidade tão valiosa em segurança ofensiva quanto o próprio ataque bem-sucedido.

---

## 👤 Autor

**Matheus Henrique** (TakumyAkita)
Estudante de Engenharia de Software, com foco em back-end, automação e cibersegurança.
*(adicione aqui o link do seu GitHub, LinkedIn ou portfólio)*

---

## 📄 Licença

Este projeto é disponibilizado sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

*Projeto desenvolvido como parte do desafio de prática da [DIO — Digital Innovation One](https://www.dio.me/), trilha de Cybersecurity.*
