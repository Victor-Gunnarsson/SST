# Härdning

Det här dokumentet beskriver härdningen av Ubuntu- och Windowsservrarna. Detta innebär att sätta begränsade behörigheter, aktivera och justera brandväggen, sätta lösenordspolicy mm. för att säkra systemen mot attacker både utifrån och innifrån.

CIS Benchmarks (Center for Internet Security) för Window Server 2025 och Ubuntu 26.04 används som grund för mycket av härdningen.

## Innehåll:  
* [Linux](#linux)
    * [Behörigheter](#behörigheter)
    * [Automatiska uppdateringar](#automatiska-uppdateringar)
    * [Portar](#portar)
    * [Brandvägg](#brandvägg)
    * [SSH](#ssh)
    * [Lösenordspolicy](#lösenordspolicy)
    * [Säkerhetsgranskning](#säkerhetsgranskning)
* [Windows](#windows)

## Linux

### Behörigheter

Även om känsliga mappar och filer är säkra av standard kan det vara bra att dubbelkolla viktiga filer och mappar t.ex. /etc/shadow, /etc/sudoers, /root samt /etc/ssh där SSH-nycklar ligger. Dessa ska ha rättigheterna satta till 640 eller 600 då bara root ska ha tillgång till dessa.

Kör nedan kommando för att lista /etc/shadow, /etc/sudoers, /etc/ssh samt /root-katalogerna:  
` sudo ls -l /etc/shadow /etc/sudoers /etc/ssh /root`

Skärmbuld Ubuntu rättigheter:  
![Ubuntu rättigheter](bilder/ubuntu_rattigheter.png)

Kontrollera vilka användare som kan köra sudo-kommandot med `getent group sudo`.

Får svar att användaren jag skapade `ubserver` och ingen annan användare är med vilket är bra. Det ska inte finnas några obehöriga användare i den gruppen så gör en koll då och då så att ingen obehörig har blivit tillagd.

### Automatiska uppdateringar

För att säkerställa att systemet alltid är uppdaterat med de senaste patcherna är det bra att dubbelkolla så att automatiska uppdateringar är igång, kolla med kommandot `cat /etc/apt/apt.conf.d/20auto-upgrades `

Om du vill köra en manuell uppdatering gör du det med `sudo apt update && sudo apt upgrade -y`. Detta beskrivs av *CIS Ubuntu 1.2.2.1*

Resultatet blir
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```
Där 1 betyder att systemet kör `apt update` och `apt upgrade` automatiskt dagligen. Ändra till 0 för att stäng av eller till 2 för att de ska köras varannan dag.

### Portar

Kontrollera vilka portar som är aktiva och lyssnar med kommandot `ss -tulpn`. De portar som förväntas vara öppna är 53 för DNS, 323 för tidsynkronisering, 139 och 445 för Samba, 80 och 443 för HTTP/HTTPS och 22 för SSH.

Portar som inte är nödvändiga för servern eller att tjänsterna som erbjuds ska fungera ska stängas.

### Brandvägg
Jag använder mig av UFW (Uncomplicated Firewall) som kommer förinstallerad, men inte konfigurerad eller påslagen på Ubuntu Server. Många attacker sker utan att man anar det, därför är det viktigt att sätta upp starka regler som skyddar servern. *CIS Ubuntu 4* beskriver brandväggen.

Följande kommandon används för att ställa in brandväggen:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow OpenSSH
sudo ufw allow Samba
sudo ufw allow http
sudo ufw allow https

sudo ufw enable
```

De två första nekar alla inkommande anslutningar men alla utgående går bra. Sedan lägger jag till reglerna att tilåta OpenSSH (port 22), Samba (port 139/445) samt http (port 80) och https (port 443) eftersom vi vill kunna använda SSH till servern för att styra remote, Samba ska tillåtas eftersom vi har ett flertal Samba-utdelningar och även anslutningar till vår webbserver ska tillåtas. *CIS Ubuntu 4* beskriver brandväggen.

Kontrollera så att UFW är igång och att reglerna är applicerade med `ufw status verbose`.

### SSH

För att säkra vår Ubuntu server ännu mer så tar jag en titt på SSH-inställningarna. SSH gör det möjligt att ansluta till servern från en annan dator, detta är värdefullt för att styra en server utan att behöva vara nära den, men kan självklart också används för att bli attackerad. *CIS Ubuntu 5.1* beskriver SSH-härdning.

Ändrade i konfigurationsfilen för OpenSSH `/etc/ssh/sshd_config`:

* `PermitRootLogin` är satt till `no` för att förhindra att man kan logga in som Root.
* `PasswordAuthentication` är också satt till `no` så man inte kan logga in med lösenord, utan ska använda nycklar istället.
* `MaxAuthTries` är satt till `3` så man inte kan göra oändligt antal med försök.
* `DisableForwarding` fanns inte med, skrev in den och satte till yes. Detta görs så att man inte kan skicka med annan trafik, t.ex grafiskt gränssnitt. Denna överskrider de andra forwarding-alternativen.
* `LoginGraceTime` beskriver hur länge inloggingsförsök får ta, den vart avstängd, satte igång och ändrade till 60 sekunder.

Skapade nycklar på Windows Servern samt Windows-klienten (lokala kontot) i terminalen med `ssh-keygen` och tryckte på enter för att spara allt som standard (algoritmen ed25519 används som standard).

För att SSH-nyckeln ska godkännas måste den kopieras över till Ubuntu-servern med följande kommando:  
`type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh ubserver@192.168.50.10 "cat >> ~/.ssh/authorized_keys"`

Var tvungen att sätta `PasswordAuthentication` till `yes` tillfälligt för att autentisera med Ubuntu servern. Efter att nycklarna har blivit överförda sätt tillbaka `PasswordAuthentication` till `no`. Nu funkar det bara att logga in med SSH-nycklar.

Verifera med att köra `ssh ubserver@192.168.50.10` i terminalen, login sker utan att skriva in lösenordet vilket bekräftar att det fungerar korrekt med nyckeln.

### Lösenordspolicy

Ändrade livslängden för lösenord i `/etc/login.defs`:
```
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
```

`PASS_MAX_DAYS` är max antal dagar för ett lösenord är aktivt innan det måste ändras, vilken var inställt på 9999 dagar, nu satt till 90 dagar istället. `PASS_MIN_DAYS` är minst antal dagar innan man kan ändra lösenord och `PASS_WARN_AGE` är antal dagar innan en varning kommer innan ett lösenord går ut.

### Säkerhetsgranskning

#### Lynis

Det finns ett program för Linux som heter *Lynis* som används för att göra en säkerhetsgranskning av ett Linux-system. Installera med `sudo apt install lynis`.

Starta en granskning med kommandot `sudo lynis audit system`.

Lynis går igenom servern grundligt och systematiskt och kollar t.ex. boot, daemons (tjänster), kerneln (kärnan), användare och grupper, filsystemet, packethanteringen (apt), nätverk, brandvägg etc.

Man får under testets gång resultatet på varje del som analyserats. Efteråt får man en sammanfattning och en lista på alla förslag som kan ändras för att ytterligare härda och säkra systemet.

Kör kommandot `sudo grep -E "Warning|Suggestion" /var/log/lynis.log` för att få fram och kontrollera alla varningar och förslag på vad som kan göras för att säkra systemet ytterligare.

#### Audit-skript

Jag frågade även AI om att skapa ett audit-skript åt mig enligt CIS Benchmarks, [se skriptet här](scripts/auditscript.sh). Skriptet läser bara av systemet och ändrar inget.

Efter du laddat ner gör det körbart med `sudo chmod +x auditscript.sh` och kör sedan med `sudo ./auditscript.sh`

Skriptet går igenom ett antal punkter och sätter pass eller fail beroende på inställning. Skriptet är lite enklare, mer lättläst och snabbare än Lynis men  inte så genomgående.

Skärmbild exempel på resultat:  
![Ubuntu audit-skript](bilder/ub_audit_script.png)

## Windows

Mycket av härdningen av Windows-servern är dokumenterad i Windows och AD där gruppolicys beskrivs, där flera lösenord- och kontopolicys är satta [under rubriken Gruppolicys](Windows_och_AD.md/#gruppolicys).

### Brandvägg

Brandväggen på Windows Servern är av standard igång och blockerar alla inkommande anslutningar som inte matchar en regel. Utgående anslutningar är godkännda. Viktiga regler för inkommande är de som är relaterade till Active Directory när AD DS installeras så att användare kan logga in då klienter behöver kommunicera med servern så att dessa anslutningar inte blockeras eller nekas.

Gruppolicy för brandväggen är aktiverad, se mer under [Brandväggspolicy](Windows_och_AD.md/#brandväggspolicy) i Windows och AD.

### Kontrollera tjänster

För att ytterligare säkra Windows Servern är det bra att stänga av och inaktivera föråldrade tjänster och protokoll då dessa kan vara osäkra jämfört med nyare varianter.

För att kontrollera SMBv1 kör följande kommando i terminalen:

`Get-SmbServerConfiguration | Select EnableSMB1Protocol`

Fick `False` vilket innebär att SMBv1 inte är aktiverat.

Kontrollera NTLMv1/NTLMv2:

Gå till **Local Security Policy** i **AD Center** -> **Local Policies** -> **Security Options** och gå in på **Network Security**: LAN Manager authentication level och ändra till `Send NTLMv2 response only: Refuse LM & NTLM`. Detta gör så att NTLMv2 krävs och allt annat blockeras då NTLMv1 är ett äldre och mindre säkert protokoll för autentisering.