# Auditoria de Credenciais e Ataques de Força Bruta com Medusa

Projeto prático desenvolvido para o bootcamp de Cibersegurança (Santander / DIO), demonstrando a execução controlada de ataques de força bruta, enumeração de usuários e *password spraying* contra serviços vulneráveis, seguido de recomendações de mitigação.

## Ambiente de Laboratório

* **Virtualizador:** Oracle VirtualBox (Windows Host)
* **Rede:** Host-Only isolada (`192.168.56.0/24`) sem exposição externa
* **Máquina Atacante:** Kali Linux (`192.168.56.101`)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.102`)
* **Ferramentas:** Nmap, Enum4linux, Medusa, FTP Client, Smbclient

---

## 1. Reconhecimento Inicial

Mapeamento das portas e serviços ativos no alvo utilizando Nmap:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
<img width="648" height="513" alt="nmap_recon png" src="https://github.com/user-attachments/assets/2302bb0d-4a05-4712-a858-72bef1c9f724" />
<img width="643" height="516" alt="medusa_smb png" src="https://github.com/user-attachments/assets/aadab5ab-40a8-485d-b189-3e34f888631f" />
<img width="648" height="511" alt="medusa_ftp png" src="https://github.com/user-attachments/assets/b9eccfec-682e-49ea-ba5d-30f0af78e38a" />
<img width="638" height="507" alt="medusa_dvwa png" src="https://github.com/user-attachments/assets/e15f740b-1651-420d-8cb7-5274e3b7e2de" />
