# Projeto – Laboratório de Força Bruta e Enumeração com Kali Linux

Este repositório documenta um projeto prático de segurança ofensiva utilizando Kali Linux e ferramentas de auditoria (principalmente Medusa, além de John the Ripper, Hydra e enum4linux) em conjunto com ambientes vulneráveis como Metasploitable 2 e DVWA.​
O objetivo é simular cenários de ataques de força bruta e enumeração para compreender técnicas ofensivas e, principalmente, propor medidas de prevenção e mitigação.

## Cenários trabalhados

Ataques de força bruta em serviços web (DVWA) e estudo das limitações do módulo HTTP do Medusa.​​

Cracking de hashes offline com John the Ripper (MD5).​

Enumeração de usuários e grupos em serviço SMB utilizando enum4linux.

## Ambiente de Laboratório

**Máquina de ataque:**

Kali Linux (VM em VirtualBox, rede interna / host-only)​

Máquinas alvo:

Metasploitable 2 (serviços FTP/SMB, etc.).​

DVWA (Damn Vulnerable Web Application) hospedada em http://192.168.56.101/dvwa.​

Topologia de rede:

Todas as máquinas em rede isolada do ambiente de produção, destinada exclusivamente a estudos.

## Objetivos de Aprendizagem

Ao concluir este projeto, os objetivos foram:

Compreender ataques de força bruta em diferentes serviços (principalmente Web e SMB).​

Utilizar Kali Linux e ferramentas como Medusa, John e enum4linux em ambiente controlado, respeitando boas práticas de ética em segurança.​

Documentar processos técnicos de forma clara e estruturada, utilizando Markdown e GitHub como portfólio.​

Reconhecer vulnerabilidades comuns e discutir possíveis medidas de mitigação.

## Execução dos Testes

### 1. Cracking de hash com John the Ripper

**Objetivo**: quebrar um hash MD5 simples para entender fluxo de ataque offline.

Passos principais:

**Criação do arquivo de hash**

echo -n "e7df7cd2ca07f4f1ab415d457a6e1c13" > senhateste1

**Verificação de formatos disponíveis**

john --list=formats | grep -i md5

**Tentativa com wordlist padrão do John**

john --format=raw-md5 --wordlist=/usr/share/john/password.lst senhateste1
john --show --format=raw-md5 senhateste1

**Se necessário, brute force incremental**

john --format=raw-md5 --incremental=ASCII senhateste1

![john](https://github.com/user-attachments/assets/1905a187-1b9b-4a59-a7ca-9cae00384125)


## Aprendizados:

A importância de escolher o formato correto (raw-md5) para que o hash seja carregado.​

Diferença entre ataque com wordlist (mais rápido, mas limitado às senhas do dicionário) e brute force incremental, muito mais demorado porém mais abrangente.

### 2. Força bruta em formulário web (DVWA) com Medusa

**Objetivo: testar força bruta contra o login da DVWA usando Medusa e analisar limitações do módulo HTTP.**

Arquivos utilizados:

users.txt – lista de usuários: admin, user, root, msfadmin etc.​

pass.txt – lista de senhas: password, 123456, qwerty, entre outras comuns

### Tentativa de ataque (sintaxe da versão do módulo HTTP disponível):

medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http

### Resultados e problemas identificados:

O módulo HTTP presente nesta versão do Medusa não suporta parâmetros como FORM, DENY ou FAIL para inspecionar o conteúdo da resposta HTTP.​

Na prática, diversas combinações usuário/senha foram marcadas como [SUCCESS], indicando apenas retorno HTTP bem-sucedido, e não autenticação correta, o que torna o módulo inadequado para validação de credenciais no DVWA.​

Conclusão técnica:

O Medusa, nesse contexto específico, mostrou-se mais adequado para outros protocolos (como FTP) do que para formulários web modernos.

Foi decidido complementar o estudo usando Hydra para ataques http-post-form, que permitem definir claramente o texto de falha/sucesso (por exemplo, "Login failed" na DVWA).​​


![DVWA Failed](https://github.com/user-attachments/assets/dfcbf22d-982c-4ec6-9e8f-bfa4b31aba3d)


![DVWA](https://github.com/user-attachments/assets/52f0b7b9-cae6-4a39-b547-bf323ace62a4)


### 3. Enum4linux – Enumeração de SMB

**Objetivo:**
Enumerar usuários, grupos e outras informações de um host Windows/Linux com SMB habilitado utilizando enum4linux, simulando a fase de reconhecimento inicial de um pentest.

**Execução**

 **Comando principal:**

enum4linux -a 192.168.56.101 | tee enum4linux_output.txt

-a ativa um conjunto de testes padrão (usuários, grupos, compartilhamentos, políticas, RID cycling)

tee grava a saída em arquivo para análise posterior.

Para análise posterior do arquivo:

less -f enum4linux_output.txt

**ou apenas as partes legíveis:**

strings enum4linux_output.txt | less

### Resultados observados

Enumeração de diversos usuários locais e de domínio (por exemplo, contas padrão como Administrator, guest, daemon, bin, etc.)

Confirmação de que permissões SMB pouco restritivas facilitam coleta de metadados sensíveis (nomes de contas, grupos e possíveis alvos para ataques de senha).

![ENUM](https://github.com/user-attachments/assets/23c24e3b-2874-4069-b8d7-988cac01610c)


### Principais aprendizados técnicos

Diferença entre ataques de wordlist e brute force em cracking de senhas, e o impacto direto do tamanho e complexidade da senha no tempo de ataque.​

Importância de entender como cada ferramenta interpreta “sucesso” e “falha” (caso do Medusa) para não tirar conclusões erradas a partir da saída.​

Valor da enumeração inicial (com enum4linux e ferramentas similares) para mapear superfície de ataque e priorizar vetores com maior probabilidade de sucesso.

| Ferramenta      | Função principal           | Uso neste módulo                                     |
| --------------- | -------------------------- | ---------------------------------------------------- |
| John the Ripper | Cracking offline de senhas | Quebra de hash MD5 com wordlist e incremental        |
| Medusa e Hydra  | Força bruta em serviços    | Tentativa de brute force em login DVWA (HTTP)        |
| enum4linux      | Enumeração SMB             | Enumeração de usuários/grupos em host 192.168.56.101 |

### Mitigações e Boas Práticas

Utilizar políticas de senha forte e bloqueio de conta após tentativas malsucedidas para reduzir eficácia de força bruta e password spraying.​

Restringir acesso a serviços como SMB e interfaces web administrativas a redes confiáveis ou utilizando VPN, reduzindo a superfície de ataque.​

Monitorar logs de autenticação e implementar alertas para detecção de tentativas de força bruta.

## Sobre o autor

Profissional em transição para a área de segurança da informação, com experiência em ambiente militar e estudos focados em segurança ofensiva, análise de vulnerabilidades e hardening de sistemas. Este laboratório faz parte de um plano contínuo de formação prática em cibersegurança.


