# Skämt & Sido Transport AB - driftsättning av infrastruktur

## Syfte

Vi har fått i uppgift att arbeta i grupp med att designa, driftsätta, säkra samt dokumentera serverinfrastukturen för en fiktiv kund. Miljön består av en Linux-server och en Windows-server samt en Windows-klient.

Active Directory används för att hantera identitet- och behörigheter. Flera gruppolicys är satta för att säkra domänen och de anställdas konton. På Ubuntu-servern körs Samba som hanterar nätverksfildelning samt lagring av backup.

Vi har arbeta tillsammans i grupp men varje medlem har praktiskt gjort varje moment och dokumenterat enskilt där vi i slutskedet kombinerar våra dokumentationer för inlämning.

## Virtualiserad miljö

Alla maskiner är virtualiserade i VirtualBox och är kopplade till samma NAT Network så att de kan kommunicera med varandra. DNS-server är SRV-DC01 som är domänkontrollant, dock har alla en alternativ DNS-server satt till Googles publika DNS 8.8.8.8. för att kunna göra DNS-uppslag utåt. Default Gateway är satt till 192.168.50.1 på alla maskiner då den IP-adressen pekar mot host-datorn så att de har internettillgång.

|  | Linux-server | Windows Server | Windows 11-klient |
| :--- | :--- | :--- | :--- |
| **Operativsystem** | Ubuntu Server Desktop 26.04 LTS | Windows Server 2025  | Windows 11 Enterprise |
| **Hostnamn** | `SRV-FS01` | `SRV-DC01` | `DESKTOP-BS06SGA` |
| **Roll** | Backup-server, fildelning via Samba och SFTP, Nginx-webbserver | Primär domänkontrollant, DNS-server | Klient |
| **Domän** | Fristående | Domänrot: `sst.local` | Medlem i `sst.local` |
| **IPv4-adress** | `192.168.50.10/24` (Statisk) | `192.168.50.20/24` (Statisk) | `192.168.50.200/24` (Statisk) |
| **DNS-servrar** | Primär: `192.168.50.20`, Sekundär: `8.8.8.8` | `127.0.0.1` (localhost), sekundär: `8.8.8.8` | Primär: `192.168.50.20`, Sekundär: `8.8.8.8` |
| **Default Gateway** | `192.168.50.1` | `192.168.50.1` | `192.168.50.1` |
| **Processor** | 2 kärnor | 2 kärnor | 2 kärnor |
| **Arbetsminne** | 4 GB | 8 GB | 4 GB |
| **Lagring** | 40 GB + 25 GB backup-disk | 60 GB | 60 GB |