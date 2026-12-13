# Auditoria de Credenciais e Ataques de Força Bruta com Medusa

Projeto prático desenvolvido para o bootcamp de Cibersegurança (Santander / DIO), demonstrando a execução controlada de ataques de força bruta, enumeração de usuários e *password spraying* contra serviços vulneráveis, seguido de recomendações de mitigação.

## Ambiente de Laboratório

* **Virtualizador:** Oracle VirtualBox (Windows Host)
* **Rede:** Host-Only isolada (`192.168.56.0/24`) sem exposição externa
* **Máquina Atacante:** Kali Linux (`192.168.56.102`)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
* **Ferramentas:** Nmap, Enum4linux, Medusa, FTP Client, Smbclient

---

## 1. Reconhecimento Inicial

Mapeamento das portas e serviços ativos no alvo utilizando Nmap:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
