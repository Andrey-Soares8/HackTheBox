# HackTheBox Writeups

![HTB](https://img.shields.io/badge/HackTheBox-Machines%20%7C%20Starting%20Point%20%7C%20Sherlocks-9fef00?style=for-the-badge&logo=hackthebox&logoColor=white)
![Writeups](https://img.shields.io/badge/writeups-28-blue?style=for-the-badge)

Repositório com **writeups detalhados** de todas as máquinas resolvidas no **Hack The Box**.

**Foco principal:** Enumeração completa, exploração realista, privilege escalation e documentação técnica de qualidade.

---

## Repositórios Complementares

- **[Blue Team Labs](https://github.com/Andrey-Soares8/blue-team-labs)**: índice de DFIR e SOC (Sherlocks, CyberDefenders)
- **[Web Security Labs](https://github.com/Andrey-Soares8/web-security-labs)**: PortSwigger Academy e vulnerabilidades web

---

## Máquinas Resolvidas

### Machines
| Máquina   | Dificuldade | SO      | Tema principal                                   | Writeup |
|-----------|-------------|---------|--------------------------------------------------|--------|
| Cap       | Easy        | Linux   | IDOR em PCAP / credencial FTP / Linux capabilities | [📄 Ver writeup](Machines/1.Cap.md) |
| Reactor   | Easy        | Linux   | CVE em React Server Components / Node Inspector  | [📄 Ver writeup](Machines/2.Reactor.md) |
| Silentium | Easy        | Linux   | Flowise / RCE via API                            | [📄 Ver writeup](Machines/3.Silentium.md) |
| Nexus     | Easy        | Linux   | Vhost fuzzing / Git history leak / Krayin CRM    | [📄 Ver writeup](Machines/4.Nexus.md) |
| Orion     | Easy        | Linux   | Craft CMS RCE (CVE-2025-32432) / telnetd bypass  | [📄 Ver writeup](Machines/5.Orion.md) |
| Support   | Easy        | Windows | SMB anônimo / AD / RBCD até Domain Admin         | [📄 Ver writeup](Machines/6.Support.md) |
| Fireflow  | Medium      | Linux   | JWT bypass / CVE / Kubernetes                    | [📄 Ver writeup](Machines/7.Fireflow.md) |

### Starting Point — Tier 0
| Máquina     | Serviço              | Writeup |
|-------------|----------------------|--------|
| Meow        | HTTP                 | [📄 Ver writeup](Starting-Point/Tier-0/1.Meow.md) |
| Fawn        | LDAP                 | [📄 Ver writeup](Starting-Point/Tier-0/2.Fawn.md) |
| Dancing     | FTP                  | [📄 Ver writeup](Starting-Point/Tier-0/3.Dancing.md) |
| Redeemer    | Redis                | [📄 Ver writeup](Starting-Point/Tier-0/4.Redeemer.md) |

### Starting Point — Tier 1
| Máquina      | Serviço                    | Writeup |
|--------------|----------------------------|--------|
| Appointment  | HTTP / SQLi                | [📄 Ver writeup](Starting-Point/Tier-1/1.Appointment.md) |
| Sequel       | MSSQL                      | [📄 Ver writeup](Starting-Point/Tier-1/2.Sequel.md) |
| Crocodile    | Web / File Upload          | [📄 Ver writeup](Starting-Point/Tier-1/3.Crocodile.md) |
| Responder    | LLMNR / NTLM               | [📄 Ver writeup](Starting-Point/Tier-1/4.responder.md) |
| Three        | HTTP / AWS S3              | [📄 Ver writeup](Starting-Point/Tier-1/5.Three.md) |

### Starting Point — Tier 2
| Máquina     | Serviço                       | Writeup |
|-------------|-------------------------------|--------|
| Vaccine     | PostgreSQL SQLi + sudo vi     | [📄 Ver writeup](Starting-Point/Tier-2/1.Vaccine.md) |
| Oopsie      | Web / File Upload             | [📄 Ver writeup](Starting-Point/Tier-2/2.Oopsie.md) |
| Archetype   | SMB / MSSQL (Windows)         | [📄 Ver writeup](Starting-Point/Tier-2/3.Archetype.md) |
| Unified     | Log4Shell (UniFi)             | [📄 Ver writeup](Starting-Point/Tier-2/4.unified.md) |

### Sherlocks (DFIR / Blue Team)
| Sherlock    | Tema                          | Writeup |
|-------------|-------------------------------|--------|
| Baggage     | Shellbags / Registry Forensics | [📄 Ver writeup](Sherlocks/1.Baggage.md) |
| PCAP_Analysis | Network Forensics / Wireshark | [📄 Ver writeup](Sherlocks/2.PCAP_Analysis.md) |
| Remote_Access_Regret | Chrome History / AnyDesk Forensics | [📄 Ver writeup](Sherlocks/3.Remote_Access_Regret.md) |
| Shellshock_Attack | Network Forensics / CVE-2014-6271 | [📄 Ver writeup](Sherlocks/4.Shellshock_Attack.md) |
| Learn_Sigma | Detection Engineering / Sigma | [📄 Ver writeup](Sherlocks/5.Learn_Sigma.md) |
| Noxious     | LLMNR Poisoning / NTLMv2 crack | [📄 Ver writeup](Sherlocks/6.Noxious.md) |
| Campfire-1  | Kerberoasting / AD | [📄 Ver writeup](Sherlocks/7.Campfire-1.md) |
| Unit42      | Sysmon / Malware DFIR | [📄 Ver writeup](Sherlocks/8.Unit42.md) |

## Metodologia Padrão

Todas as writeups seguem esta estrutura:

1. **Reconhecimento** (`nmap`, `whatweb`, `gobuster`, `ffuf`)
2. **Enumeração** detalhada
3. **Exploração / Foothold** (ganho de shell)
4. **Privilege Escalation** (user → root)
5. **Post-Exploitation** + Flags
6. **Aprendizados & Dificuldades**

---

## Skills Demonstradas

- SQL Injection avançada (PostgreSQL + `sqlmap`)
- Reverse Shell + estabilização de TTY
- Privilege Escalation via `sudo vi` (GTFOBins)
- Exploração de serviços mal configurados (Redis, SMB, FTP, AWS S3)
- Uso de Impacket (`mssqlclient`, `psexec`)
- Quebra de hashes (John the Ripper)
- Documentação técnica clara e organizada

---

## Ferramentas Utilizadas

`nmap` • `sqlmap` • `ffuf` • `gobuster` • `redis-cli` • `smbclient` • `ftp` • `Impacket` • `John` • `netcat` • Kali Linux

---

## Próximos Objetivos

- Mais Sherlocks de DFIR (foco atual: SOC / Blue Team)
- Mais máquinas Medium
- Aprofundar Active Directory e Windows Privilege Escalation

---

**Quer contribuir ou dar feedback?**  
Abra uma **[Issue](https://github.com/Andrey-Soares8/HackTheBox/issues)** ou me envie mensagem!

---

**Feito com ☕ e muita persistência.**
