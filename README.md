# DIO_desafioKalinux-medusa
# 🛡️ Projeto Medusa — Força Bruta e Password Spraying

> Simulação de ataques de força bruta em serviços FTP, Web e SMB
> utilizando **Kali Linux** + **Medusa** em ambiente controlado.

---

## 📋 Sumário

- [Objetivo](#objetivo)
- [Ambiente](#ambiente)
- [Metodologia](#metodologia)
- [Cenário 1 — FTP](#cenário-1--ftp)
- [Cenário 2 — DVWA (Web Form)](#cenário-2--dvwa-web-form)
- [Cenário 3 — SMB (Password Spraying)](#cenário-3--smb-password-spraying)
- [Resultados](#resultados)
- [Mitigações](#mitigações)
- [Reflexões](#reflexões)
- [Referências](#referências)

---

## Objetivo

Demonstrar, em ambiente isolado e autorizado, como ataques de **força bruta** e **password spraying** funcionam contra serviços comuns (FTP, formulários web, SMB), e propor medidas concretas de mitigação.

---

## Ambiente

| Componente | Especificação |
|---|---|
| **Hipervisor** | Oracle VirtualBox 7.x |
| **VM Atacante** | Kali Linux 2024.3 — `192.168.56.101` |
| **VM Alvo** | Metasploitable 2 — `192.168.56.102` |
| **VM Web** | DVWA (no Metasploitable ou 3ª VM) — `192.168.56.103` |
| **Rede** | Host-Only Adapter (`vboxnet0`, 192.168.56.0/24) |
| **Ferramenta** | Medusa 2.0.2 (pré-instalado no Kali) |

### Configuração da rede no VirtualBox

1. **File → Tools → Network Manager → Host-only Networks** → criar `vboxnet0` (192.168.56.0/24)
2. Em cada VM → **Settings → Network → Adapter 2 → Attached to: Host-only Adapter**
3. Na VM Kali: `sudo ip addr add 192.168.56.101/24 dev eth1 && sudo ip link set eth1 up`
4. Na Metasploitable: `sudo ifconfig eth1 192.168.56.102 netmask 255.255.255.0 up`

> ⚠️ **Nunca aponte estas VMs para uma rede real sem autorização por escrito.**

---

## Metodologia
   
