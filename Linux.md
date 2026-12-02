# Linux

Detta dokument ger en översikt för Linux-systemet som kör Ubuntu Server. Dokumentet beskriver installation av operativsystemet, nätverkinställningar, installation och konfigurering av tjänster och en backup-disk som är tillagd efter installationen. Även en automatiserad installation av Ubuntu Server beskrivs i slutet.

## Innehåll:  
* [Installation](#installation)
    * [Partitioner](#partitioner)
* [Nätverk](#nätverk)
* [Backup-disk](#backup-disk)
* [Automatiserad installation](#automatiserad-installation)

## Installation

En Linux server installeras i VirtualBox som kör Ubuntu Desktop 26.04 LTS (Long-Term Support) vilket är ett stabilt och uppdaterat operativsystem. Den virtuella maskinen är tilldelad 2 CPUs, 4 GB minne och 40GB för lagring. I VirtualBox har jag skapat ett NAT Network med nätverksadressen 192.168.50.0/24, detta är nätverket som ska användas och gateway-adressen blir då 192.168.50.1/24, detta simulerar ett internt nätverk så att flera maskiner kan kommunicera med varandra samt har internettillgång via host-datorn. Nätverksadaptern för maskinen är satt till NAT Network och valde det nätverket jag skapat så att maskinen kan kommunicera med de andra på samma nätverk.

Vid installation väljer jag inga extra program för att hålla storleken nere samt att detta hjälper att skydda maskinen med att inte ha onödiga tjänster igång som kan vara sårbara. Jag kommer installera tjänster och program när de behövs. Nätverket ställer jag in efter installationen så den har en statisk IP-adress då en server ska inte få en IP-adress automatiskt via DHCP eftersom andra datorer behöver nå servern via en viss IP-adresss, om denna ändras så bryts kontakten.

### Partitioner

Ubuntu-servern är installerade med olika partioner, detta för att göra systemet lite mer säkert vid lagringsfel t.ex. om bootloadern går sönder behöver man bara formattera om den delen så ingen data går förlorad på andra partioner.

| Monteringspunkt | Filsystem | Storlek | Innehåller |
| :--- | :--- | :--- | :--- |
|  /boot/efi  | FAT32 |Automatiskt satt (1,13GB)  | UEFI bootloader|
|  /boot  | ext4 | 1 GB | Linux Kernel (kärnan) |
|  /var  | ext4 | 10 GB | Systemloggar, webbserver |
|  /tmp  | ext4 | 2 GB  | Temporära filer |
|  /  | ext4 | 28GB  | Innehåller resterande systemfiler, program etc. |

Skärmbild Ubuntu partitioner:  
![Ubuntu partitioner](bilder/ubuntu_partioner.png)
---
### Systeminformation:
**Hostnamn:** SRV-FS01 (Notering: Döpte om servern i efterhand, på screenshots visas gamla namnet.)  
**Användarnamn:** ubserver  
**Lösenord:** (Se extern dokumentation för inloggningsuppgifter).  

Region och tidszon är Stockholm, systemspråket är engelska för att förenkla installation, konfigurering och felsökning då engelska är standardspråk för detta. Tangentbordslayout är svenskt för att spegla de fysiska tangentbord vi använder.

## Nätverk

Efter installationen satte statisk IP-adress genom att ändra i netplan-filen med `sudo nano /etc/netplan/00-installer-config.yaml`. IP-adressen sätts till 192.168.50.10/24 (subnätmask 255.255.255.0) med Gateway 192.168.50.1 (som är Nat Network-hosten), DNS-server är satt till 192.168.50.20 vilken är primära domänkontrollanten SRV-DC01 (se [Windows och AD](Windows_och_AD.md)) och alternativ DNS är 8.8.8.8 vilken är Googles publika DNS-server. Gateway och den publika DNS:en ger servern internettillgång vilket krävs för att installera tjänster och för att uppdatera systemet.

## Uppdatering av system samt installation av Nginx

Kör kommandot `sudo apt update && sudo apt upgrade -y` för att hämta och installera nya uppdateringar för systemet för att säkra och stabilisera systemet. Ett ouppdaterat system är sårbart då säkerhetspatcher behöver appliceras för att stänga sårbarheter för att motbygga attacker.

Jag installerade nginx med kommandot `sudo apt install nginx` som är en snabb, stabil och säker webbserver som ska köras på denna server. Jag verifierade att webbservern är tillgänglig med att testa från lokala servern genom att gå till `localhost` i en webbläsare, bekräftade även med en klient på nätverket genom att gå till 192.168.50.10 i en webbläsare.

## Backup-disk

För att säkert lagra backupen från Windows-servern skapade jag en ny disk i VirtualBox på 25 GB för att montera på `/var/samba/backups`.

För att skapa en partition på disken måste vi först veta vad den är identiferad som i systemet. Kör `lsblk` så dyker en ny disk upp som står som `/dev/sdb`. För att skapa en partition kör kommandot `sudo fdisk /dev/sdb`. Fdisk är ett interaktivt verktyg som hanterar partioner, skriv in `n` för ny och tryck enter. Tryckte enter på restkommande frågor för att köra på default-inställningar (det är en primär partion, använd hela disken). Den nya partionen skapas som `/dev/sdb1`.

Sedan för att formatera och skapa en etikett för den nya partionen så vi kan enkelt identifiera disken kör kommandot `sudo mkfs.ext4 -L BACKUP /dev/sdb1`. Ext4 är filsystemet och ger den etiketten BACKUP.

För att få den att automatiskt monteras vid uppstart så måste man lägga in den i /etc/fstab, dock måste man hitta UUID:t för den så kör kommandot `sudo blkid /dev/sdb1`, UUID för den är `d65d163e-dc32-4ff7-8284-092b315aa90f`.

Jag redigerar `/etc/fstab` och lägger till följande rad längst ner: `UUID=d65d163e-dc32-4ff7-8284-092b315aa90f  /srv/samba/backups  ext4  defaults,nofail  0  2`

Kontrollera så att den monterades korrekt med `df -h /srv/samba/backups`.

Skärmbild Samba montering:  
![Samba mount](bilder/samba_mount.png)

En speciell användare ska skapas för att hantera backups mellan Windows-servern och Ubuntu-servern. Skapa användaren `backupuser` och ett lösenord:  
`sudo adduser backupuser`  
`sudo passwd backupuser`
Skriv in ett säkert lösenord. (Se extern dokumentation för inloggningsuppgifter). Denna användaren ska endast användas för att ta backup från Windows-servern.

Se [Behörighet och fildelning](Behörighet_och_fildelning.md) för fullständig dokumentation kring behörigheter och Samba-konfiguration.

## Automatiserad installation

I scripts-mappen finns filen [user-data](scripts/user-data) som är en simpel version som man kan använda att göra automatiserade installeringar av Ubuntu. Skräddarsy den för ditt ändamål genom att ändra nätverksinställningarna, lägga till eller ta bort olika alternativ etc. Det behövs också en till fil som heter `meta-data` som lämnas tom.

Följande saker har jag tagit med som ska ställas in automatiskt:
* Systemspråk: Engelska
* Tangentbordslayout: Svenska
* Tidszon: Stockholm
* Nätverksadresering med en statisk DNS som pekar på domänkontrollanten samt Googles publika DNS och Gateway som pekar mot host för att få internettillgång.
* SSH-server ska installeras, SSH-nycklar kan föras över senare efter installation

Jag har lämnat ute följande saker:
* Paket som ska installeras, dessa kan installeras efter första installationen eller redigera filen för att lägga till olika paket.

### Steg-för-steg test av automatisk installation
1. Kopiera filerna till en mapp (jag skapade /var/autoinstall) och ändra till den med `cd /var/autoinstall`. Kolla så filen ser okej ut med `sudo cloud-init schema --config-file user-data`. 
2. Starta en enkel http-server med `python3 -m http.server 8000`. Filerna kan då nås via `192.168.50.10:8000`. Se till att UFW tillåter anslutningar med `sudo ufw allow 8000/tcp`.
3. Skapa en ny virtuell maskin, använd NAT Network så den är på samma nätverk eftersom filerna ska delas via http. Montera ISO-filen för installation.
4. Vid GRUB (menyn) tryck `e` och lägg till följande:  
`autoinstall "ds=nocloud-net;s=http://192.168.50.10:8000/" ip=192.168.50.30::192.168.50.1:255.255.255.0:ubuntu-autoinstall::none:8.8.8.8` efter `linux /casper/vmlinuz ---`. Första delen beskriver vart filerna för autoinstall finns, efter det sätts statiska nätverksadresser eftersom den behöver IP för att nå filerna. Tryck F10 för att boota. Om maskinen fastnar använd **Pause** i VirtualBox för att pausa och fortsätta maskinen.
5. Den ska automatiskt hitta och applicera alla inställningar från filen. Du blir ombedd att manuellt fixa partitioner samt skapa användare och döpa servern.
6. Ta bort ISO-filen när du blir ombedd och tryck Enter för att starta om.