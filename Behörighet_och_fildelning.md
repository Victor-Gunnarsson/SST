# Behörighet och fildelning

Detta dokument beskriver behörigheter och fildelningsinställningar på Ubuntu-servern. För Active Directory-uppsättningen vänligen kolla dokumentet [Windows och AD](Windows_och_AD.md).

Företaget är uppdelat i olika avdelningar beroende på deras anställning och ansvarsområde. Dessa avdelningar består av ledning, ekonomi, logistik och IT. Varje avdelning har en tilldelad mapp som de jobbar med där viktiga filer kan laddas upp och alla i gruppen har åtkomst till. De kan enkelt lägga till och ändra filer men inte ta bort varandras filer. Det finns också en gemensam mapp för hela företaget som alla avdelningar har åtkomst till.

## Innehåll:  
* [Grupper och användare](#grupper-och-användare)
* [Mappstruktur och rättigheter](#mappstruktur-och-rättigheter)
* [Fildelning med Samba](#fildelning-med-samba)

## Grupper och användare

På Linux-servern skapar jag alla grupper för de olika avdelningarna, detta möjliggör enklare hantering av användare, rättigheter och fildelning.

Följade grupper är skapade med användare i varje grupp:
* Ledning: g_ledning
* Ekonomi: g_ekonomi
* Logistik: g_logistik
* IT: g_it

Skapa grupp med kommandot `groupadd <gruppnamn>`.  
Exempel: `sudo groupadd g_ledning` skapar gruppen `g_ledning`.

Skapa användare med kommandot `useradd <alternativ> <användarnamn>`.  
Exempel: `sudo useradd -G g_ledning led_alice` för att skapa användaren `led_alice` som blir medlem i gruppen `g_ledning`.

Om du inte specifierar med -G och ett gruppnamn kommer användaren du skapar också skapa och vara med i en grupp med samma namn som användaren. Det går att ändra grupp för en användare efteråt med kommandot `sudo usermod -G <nygrupp> <användarnamn>`. Detta byter gruppen för användaren, om du istället vill lägga till en grupp och inte byta grupp så använd `-aG` för append. En användare kan vara medlem i flera grupper samtidigt.

Exempel:  
`sudo usermod -aG g_it led_alice` för att lägga till användaren `led_alice` till gruppen `g_it`.

Skärmbild grupper och medlemskap Ubuntu:  
![Ubuntu-grupper](bilder/ubuntu_grupper.png)

För OUs, grupper och användare i Active Directory, se dokumentationen för Windows och AD [under rubriken Active Directory](Windows_och_AD.md/#active-directory).

## Mappstruktur och rättigheter

Varje avdelning ska ha en tilldelad nätverksmapp som varje användare i respektive avdelning har åtkomst till. Varje medlem i avdelningen får lägga upp och redigera filer som de gemensamt jobbar med. Det finns också en gemensam mapp som alla anställda på företaget kan komma åt. Även en backup-mapp har skapats för att lagra backups från Windows Servern.

Mappstruktur:
* Ledning - /srv/samba/ledning
* Ekonomi - /srv/samba/ekonomi
* Logistik - /srv/samba/logistik
* IT - /srv/samba/it
* Gemensam - /srv/samba/gemensam
* Backups - /srv/samba/backups

Ägare av mapparna kommer vara root:avdelning, eftersom bara de anställda som är medlemmar i den avdelningen ska ha tillgång.

För att skapa en mapp:  
`sudo mkdir <namn>`

För att ändra ägare på en mapp:  
`sudo chown root:<avdelning> /srv/samba/<mapp>`
 
På varje mapp har jag satt 3770, detta för att använda Sticky Bit vilket betyder att andra inte kan ta bort dina filer och även SetGID används för att nya filer/mappar ärver ägandeskap från gruppen istället från skaparen. Ägaren och gruppen har fulla rättigheter medan övriga har inga rättigheter alls. Den som skiljer sig är Gemensam där jag satte 1777 så alla har fulla rättigheter men bara filägaren eller root kan ta bort filer.

För att ändra rättigheter på mapparna:  
`sudo chmod 3770 /srv/samba/<avdelning>`  
`sudo chmod 1777 /srv/samba/gemensam`

Backups-utdelningen är lite speciell där en användare `backupuser` är skapad för att vara ägare som också finns på Window-servern, detta för att kunna koppla utdelningen för att ta backups hit.

Ändare ägare samt rättigheter på `backups`:  
`sudo chown backupuser:backupuser /srv/samba/backups`  
`sudo chmod 770 /srv/samba/backups`

Kontrollera ägandeskap samt rättigheter med `ls -l /srv/samba`.

Skärmbild rättigheter för Samba-utdelningar:  
![Sambarättigheter](bilder/samba_rights.png)

## Fildelning med Samba

För att erbjuda fildelning via nätverket körs Samba på Ubuntu-servern som hanterar att dela ut mapparna samt vilka som har åtkomst till dem. Samba gör det möjligt att dela filer mellan Linux och Windows.

Installera Samba med:  
`sudo apt install samba`

Konfigurationen för Samba finns i filen `/etc/samba/smb.conf` där alla utdelningar ställs in längst ner i filen:

``` bash
[Gemensam]
   comment = Gemensam delning
   path = /srv/samba/gemensam
   browsable = yes
   writable = yes
   read only = no
   valid users = @g_ledning @g_ekonomi g_logistik @g_it

[Ledning]
   comment = Ledning delning
   path = /srv/samba/ledning
   browsable = yes
   writable = yes
   read only = no
   valid users = @g_ledning

[Ekonomi]
   comment = Ekonomi delning
   path = /srv/samba/ekonomi
   browsable = yes
   writable = yes
   read only = no
   valid users = @g_ekonomi

[Logistik]
   comment = Logistik delning
   path = /srv/samba/logistik
   browsable = yes
   writable = yes
   read only = no
   valid users = @g_logistik

 [IT]
   comment = IT delning
   path = /srv/samba/it
   browsable = yes
   writable = yes
   read only = no
   valid users = @g_it

[Backups]
   comment = Backup delning
   path = /srv/samba/backups
   browsable = yes
   writable = yes
   read only = no
   valid users = backupuser
```

Där **path** är vägen till mappen på servern, **browseable** gör så att man kan gå in och titta, **writable** för att man ska kunna skriva (ladda upp), **read only** är satt till no eftersom man ska kunna skriva och **valid users** är satta till gruppen för just den delningen, detta för att kontrollera åtkomsten så bara användare som tillhör den gruppen får gå in på delningen. Den som skiljer sig åt är gemensam-mappen där alla grupper är tillagda så att alla har tillgång till gemensam, samt Backups där bara `backupuser` ska ha tillgång.