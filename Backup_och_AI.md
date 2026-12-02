# Backup och AI-användning

Detta dokument beskriver vår backup-lösning och hur du återställer System State eller enstaka filer. Vi reflekterar också om vårt AI-användande samt en AI-logg.

## Innehåll:  
* [Backup](#backup)
  * [Steg-för-steg skapande av schemalagd backup för System State](#steg-för-steg-skapande-av-schemalagd-backup-för-system-state)
  * [Steg-för-steg återställning av System State](#steg-för-steg-återställning-av-system-state)
  * [Steg-för-steg återställning av enstaka filer/mappar](#steg-för-steg-återställning-av-enstaka-filermappar)
* [AI](#ai)
  * [Lärdomar och begränsningar med AI](#lärdomar-och-begränsningar-med-ai)
* [AI-logg](#ai-logg)

## Backup

En daglig backup tas på vår Windows Server 2025 (SRV-DC01) där backupen innehåller kritiska konfigurationsfiler och data för servern och Active Directory-databasen. Om servern av någon anledning skulle krascha i form av en attack, hårdvaru- eller mjukvarufel eller annan oförutsedd olycka som brand eller översvämning kan denna backup användas för att återställa systemet till vanligt drift. Dock är själva operativsystemet inte säkerhetskopierat så om det är något fel med det så behövs operativsystemet installeras om, men efter det så kan vår backup användas för att återställa servern till den normala driften.

För att vi ska kunna ta en backup måste den externa disken monteras först, disken ligger på vår Ubuntu-server som en Samba-utdelning. En speciell användare är skapad på båda servarna som heter `backupuser` som vi använder för att verifiera anslutningen. Denna användare är också medlem i AD-gruppen `Backup Operators` för att kunna få köra tjänsten Windows Server Backup.

För att skapa användaren `backupuser` på Windows Servern och lägga till den i gruppen `Backup Operators` kör följande två kommandon i terminalen på Windows Servern:  
`net user backupuser Säkertlösenord123! /add`  
`net localgroup "Backup Operators" backupuser /add`

Vi behöver lägga in användarnamnet och lösenordet för backupuser från Ubuntu-servern i Powershell (kör som administrator) som kopplas till Ubuntu-serverns IP-adress:  
`cmdkey /add:192.168.50.10 /user:backupuser /pass:Säkertlösenord123!`

Efter det lägger vi till själva utdelningen och märker den som enhet med namnet/ `B:` med kommandot:  
`New-PSDrive -Name "B" -PSProvider FileSystem -Root "\\192.168.50.10\backups" -Persist`

Nu finns partitionen `B:` under diskarna som pekar på Samba-utdelningen `backups` på Ubuntu-servern.

### Steg-för-steg skapande av schemalagd backup för System State

Följ denna guide för hur du skapar en schemalagd backup av System State, dvs. kritiska konfigurationsfiler som behövs för att Active Directory ska fungera. Denna backup kan användas att återställas till om något sker vid en ändring eller en serverkrasch.

I Tools-menyn i Server Manager startar du **Windows Server Backup**, om den inte är installerad gör du det under "Add Roles and Features" i Server Manager.

1. Välj **Backup Schedule...** i menyn till höger
2. Välj Custom (man väljer vilka filer/delar istället för hela servern), tryck **Add Items** och välj **System State** vilket tar backup på de kritiska konfigurationsfiler och data för servern och Active Directory-databasen. 
3. Efteråt välj tid och dag, vi har valt varje dag kl 02:00.
4. Sedan plats där backupen ska sparas, välj sista alternativet ”Back up to a shared network folder” och specificera hela sökvägen till vår Samba-backup`\\192.168.50.10\backups`.
5. Ange inloggningsuppgifter för `backupuser`.
6. I sista steget får man en sammanfattning, kontrollera så allt stämmer och spara.

Om du istället vill ta backup på enskilda filer och/eller mappar så väljer du dessa i **steg 2** under **Add Items**. Du letar fram till dem i gränssnittet och klickar i lådan för att markera de filer och mappar som ska ingå i backupen.

### Steg-för-steg återställning av System State

För att återställa från en säkerhetskopierad System State följer du denna guiden.

1. För att återställa en backup av System State måste servern startas i **Directory Services Restore Mode (DSRM)**, detta görs vid boot genom att trycka på F8 efter BIOS/UEFI där man kan välja Directory Services Restore Mode. Alternativt om detta inte går (gick inte i VirtualBox) så kör (Win + R) **msconfig.exe**, gå till **Boot**-filken, tryck i **Safe Boot** och **Active Directory Repair**. Starta om servern.
2. Vid inlogg välj **Other user** och skriv in `.\Administrator` och lösenordet satt för DSRM (sattes vid installation, går att återställa).
3. Starta Windows Server Backup, välj Recover i menyn till höger och skriv in vart backupen finns: `\\192.168.50.10\backups`, ange inloggningsuppgifter för `backupuser`.
4. Välj vilken dag backupen är från.
5. Välj System State.
6. Original Location är förvalt, kör på det och bekräfta.
7. Klicka ur att automatiskt starta om servern när processen är klar. När återställningen är klar, kör msconfig.exe igen och ta bort Safe Boot för att starta normalt igen efter omstart.
8. Kontrollera Active Directory så att återställningen lyckades.

### Steg-för-steg återställning av enstaka filer/mappar

Om du har tagit backup av enstaka filer och/eller mappar så följer du denna guiden hur du återställer dem.

1. I samma verktyg (Windows Server Backup) välj **Recover** i menyn till höger.
2. Välj andra alternativet **A backup is stored on another location** eftersom backupen är lagrad på vår Samba-server.
3. Välj **Remote shared folder** och skriv in hela sökvägen `\\192.168.50.10\backups`, verktygen kommer se äldsta och nyaste backupen. Ange inloggningsuppgifter för `backupuser` om det efterfrågas.
4. Välj vilket datum för backupen, här står det också vad som går att återställa.
5. Välj vad som ska återställas.
6. Välj vart filerna ska återställas.
7. Kontrollera sammanfattningen och bekräfta.
8. Efter filerna är återställda kolla så de faktiskt innehåller den data som raderades.

## AI

### Användning av AI

Vi har använt AI vid olika tillfällen när vi har installerat och konfigurerat de olika systemen och tjänsterna. Det är oftast vid felsökning som användning av AI har blivit aktuellt då vi gärna testar själva att felsöka först och om vi stöter på problem, förhinder eller om vi inte förstår hur tjänsten fungerar eller ett koncept så har AI varit ett utmärkt verktyg. Exempel kan vara uppsättning av Samba där vi funderade på exakt hur vi skulle konfigurera de olika utdelningarna eller hur vi skulle lösa det med att ta backup från vår Windows Server till en dedikerad backup-utdelning på vår Ubuntu-server där Windows klagade att användarnamnet eller lösenordet inte stämde. AI kunde då lokalisera problemet och komma med olika lösningar som vi applicerade.

Steg för att använda AI på ett korrekt sätt;
1. Beskriv situationen och vad man vill åstakomma. Skicka med felkoder och all relevant konfiguration för bättre svar. Exempel: `Jag har problem med Samba, jag har testat xyz, vad kan jag testa mer?`. 
2. Skicka inte med konfidentiell information såsom lösenord, API-nycklar, SSH-nycklar, personuppgifter/kunddata, interna loggar som visar IP-adresser/användarnamn, källkod, företagsinformation eller konfidentiella dokument.
3. Gå igenom svaret från AI grundligt och kör inget kommando eller skript utan att förstå vad det gör så att inga olovliga eller farliga ändringar görs. AI kan hallucinera och ge ett dåligt skript eller kommando som kan göra skada snarare än att hjälpa till.
4. Gör en webbsökning på svaret efter primära källor (Microsoft, Canonical etc.) eller kolla man-sidor. Du kan också ställa AI mot AI genom att kopiera kommandot/skriptet och fråga en annan AI vad det gör, be den förklara varje rad.
5. Kör kommandot/skriptet och kontrollera resultatet och dokumentera användningen.

Exempel på en dålig prompt:  
`Det är problem med att komma åt Samba-utdelningen för ledningsgruppen, inlogg är Adam_A, lösenord är Hemligt123! Vad ska jag göra?`

Exempel på en bra prompt:  
```
Det går inte att komma åt Samba-utdelningen för ledningsgruppen. Den ligger på en Ubuntu-server och har rättigheterna 2770 och ledningsgruppen är ägare. Vart ska jag börja felsöka? Här är utdraget från smb.conf:
[Ledning]
   comment = Ledning
   path = samba/ledning
   browsable = no
   writable = yes
   valid users = @gledning
   ```

### Lärdomar och begränsningar med AI

AI kan vara ett otroligt värdefullt verktyg om det används rätt, man kan spara mycket tid då AI oftast hämtar resultat från flera olika källor så att man slipper göra flera webbsökningar och kolla flertal olika sidor som kan vara flera år gamla. AI är utmärkt på att kolla felkoder, konfigurationsfiler samt gå igenom loggar.

Dock är AI som vilken dator eller program som helst, om du inte ger den information eller kontext är det lätt för den att missa något. Den kanske inte ger ett tydligt svar utan att du begär det, eller om du specifikt frågar efter det. Om du t.ex. frågar om en viss rad i en konfiguration så kan den rätta dig, men den kanske missar att en annan rad är fel eftersom du inte frågat om just den raden.

Det kan också bli en vana att använda AI för mycket eftersom det är så enkelt och man oftast får bra och koncisa svar. Risken blir att man slutar lära sig eller söka efter ny information på egen hand och litar på att AI ska hjälpa till. En bra balans måste nås och då är det bäst att tänka att AI är ett verktyg som inte ska missbrukas.

#### Avvikande AI-svar

De gånger vi har använt har AI inte gett något avvikande eller felaktigt förslag i sig, dock som snabbt nämnt i tidigare avsnittet om lärdomar kan AI undvika att ge ett svar på en fråga/fel du inte har nämnt. Ett exempel hände när jag bad AI kolla min `user-data`-fil som innehåller flertal alternativ som måste indenteras korrekt. AI kollade min fil och såg att den var felindenterad, dock fanns det andra problem jag inte visste om i filen, men AI gav inte svar på dem eftersom jag inte specifikt frågade om det, utan jag frågade om just indenteringen.

Det är därför viktigt att förstå problemet först så att du kan formulera en bra och grundlig prompt från början så AI inte missar något, även om det inte är meningen.

## AI-logg

**Problem/Felmeddelande:**  Windows-brandväggens loggning fungerade inte som den skulle. Loggfilen var tom och ingen trafik registrerades. Jag ville ta reda på varför brandväggen inte skrev någon information till loggfilen.
* **Formulerad Prompt:**  Varför loggar inte Windows Defender Firewall någon trafik, trots att loggning är aktiverad och loggfilen finns?
* **AI-verktygets förslag:**  AI föreslog att problemet kunde bero på behörigheter till loggmappen, bland annat att kontot NT SERVICE\mpssvc saknade rättigheter att skriva i mappen. AI föreslog även att det kunde finnas en konflikt mellan domänens grupprinciper (Default Domain Policy) och inställningarna på Domain Controller (DC).
* **Kritisk granskning & Verifiering:** Ja allt ser rimligt ut.
  * Fungerade förslaget? Ja, efter felsökning hittades problemet i brandväggens inställningar för Domain Controller.
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Nej, men AI:ns förslag om behörigheter var inte den slutliga lösningen. Jag verifierade felsökningen mot Microsofts officiella dokumentation för Windows-brandväggens loggning.
* **Slutgiltig åtgärd:**  Jag kontrollerade Microsofts officiella felsökningsdokumentation och upptäckte att loggningen behövde aktiveras för Domain Controller (DC). Efter att jag ändrat inställningen började brandväggen logga som den skulle. 

Jag använde även kommandot `gpupdate /force` för att tvinga fram en uppdatering av grupprinciperna. I vissa fall krävdes även en omstart för att ändringarna skulle börja gälla.

**Problem/Felmeddelande:** Vid konfigurationen av Windows Server Backup (WSB) fick jag en inloggningsruta där jag skulle ange användarnamn och lösenord för att ansluta till Samba på Ubuntu Server. Jag var osäker på vilka uppgifter som skulle användas.
* **Formulerad Prompt:**  Jag skickade en skärmdump på inloggningsrutan och frågade vilka inloggningsuppgifter jag skulle ange.
* **AI-verktygets förslag:**  Jag fick förklarat att jag skulle använda samma användarnamn och lösenord som för Samba-användaren backupuser på Ubuntu Server. Användaren skulle även läggas till i gruppen Backup Operators på Windows Server.
* **Kritisk granskning & Verifiering:** Ja det ser rimligt ut, alla kommadon är korrekta.
  * Fungerade förslaget?  Ja. Efter att jag ändrat lösenordet för `backupuser` på Windows Server så att det matchade Samba-lösenordet på Ubuntu fungerade inloggningen.
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Lösningen testades praktiskt i labbmiljön och fungerade.
* **Slutgiltig åtgärd:**  Jag såg till att `backupuser` fanns på båda servrarna med samma lösenord. På Windows Server lade jag till användaren i gruppen Backup Operators och ändrade lösenordet så att det matchade Samba-kontot på Ubuntu. Därefter kunde Windows Server Backup ansluta till den delade mappen och genomföra säkerhetskopieringen.

**Problem/Felmeddelande:** Jag vill göra en automatiserad installering av Ubuntu men får det ej att funka med user-data via http. Jag klistrade även in yaml-filen för undersökning.
* **Formulerad Prompt:** Jag frågade först hur man gör och följde stegen, dock stötte jag på problem med att den nya maskinen hittar inte filen och går till en manuell installation.
* **AI-verktygets förslag:** Bad mig testa olika inställningar samt om filen går att nås från en annan dator.
* **Kritisk granskning & Verifiering:** Allt ser rimligt ut då jag kollade officiell dokumentation för automatiserad installation. Kommandon att skriva in i GRUB såg korrekta ut med.
  * Fungerade förslaget? Ja
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Nej. Dock så varnade den inte först när jag klistrade in filen att jag måste ha med `Identity` samt `Storage` vilket jag saknade.
* **Slutgiltig åtgärd:** Jag gjorde ändringar i yaml-filen samt brandväggen för att tillåta den specifika porten jag använde.

**Problem/Felmeddelande:** Jag vill justera fstab i Ubuntu-server för att automatiskt montera en ny disk/partition.
* **Formulerad Prompt:** Jag har skapat en ny disk med en enskild partition, /dev/sdb1, och vill montera den på /srv/samba/backups via fstab. Hur kan jag redigera fstab-filen för att åstadkomma detta?
* **AI-verktygets förslag:** Först kolla upp UUID:t för partitionen /dev/sdb1 eftersom den behövs för att fstab ska montera korrekt disk/partition. Sedan hur den nya raden för `/etc/fstab`ska se ut med exempel.
* **Kritisk granskning & Verifiering:** Kollade med man-sidan för fstab och det ser korrekt ut. Gjorde även webbsök på exempelfiler.
  * Fungerade förslaget? Ja
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Nej, alla kommandon och information stämde.
* **Slutgiltig åtgärd:** `sudo blkid /dev/sdb1` för att hitta UUID. Redigera fstab med `sudo nano /etc/fstab`. Kontrollera med `mount -a` samt `df -h /srv/samba/backups`

**Problem/Felmeddelande:** Felsökning av Backup till Samba-utdelning
* **Formulerad Prompt:** Beskrev min uppsätting av system och att en Samba-utdelning ska nås från Windows Server men får felmeddelandet "The user name being used for accessing the remote share folder is not recognized by the local computer"
* **AI-verktygets förslag:** AI:n bad mig dubbelkolla så att användaren jag skriver in faktiskt finns på Windows Servern samt lägga till i korrekt grupp för att köra backups (Backup Operators)
* **Kritisk granskning & Verifiering:** Svaret är rimligt och stämmer överrens men Microsofts egna dokumentation.
  * Fungerade förslaget? Ja
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Nej, alla kommandon var säkra och inte hallucinerade.
* **Slutgiltig åtgärd:** Använde kommandon `net user` för att lägga till användaren med lösenord samt att lägga till i korrekt grupp.

**Problem/Felmeddelande:** Hur jag ska konfigurerar UFW enligt Default Deny men tillåta vissa tjänster/portar.
* **Formulerad Prompt:** Hur konfigurerar jag bäst UFW på en Ubuntu-server enligt principen Default Deny? Jag vill tillåta Samba och SSH.
* **AI-verktygets förslag:** Fick svar med kommandon för att sätta på att neka inkommande av standard och för att tillåta utgående tillsammans med hur man tillåter enstaka tjänster
* **Kritisk granskning & Verifiering:** Det ser rimligt ut och jag kollade på flera uppsättningar av UFW via en webbsök
  * Fungerade förslaget? Ja
  * Innehöll förslaget hallucinationer eller osäkra kommandon? Nej, allt var bra och gav korrekta kommandon att köra.
* **Slutgiltig åtgärd:** Körde flera kommandon för att sätta upp UFW, först att återställa så inga regler är kvar för att sätta nya:
    ```
    sudo ufw reset
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow OpenSSH
    sudo ufw allow Samba
    sudo ufw enable
    sudo ufw status verbose
    ```
----
### AI-mall:

Kopiera och fyll i denna mall varje gång du använder AI:

**Problem/Felmeddelande:** [Beskriv problemet och vad du vill åstakomma. Vad för felmeddelande får du?]
* **Formulerad Prompt:** [Vad du frågade AI:n. Om prompten är lång så skriv en kortare version]
* **AI-verktygets förslag:** [Kort sammanfattning av AI:ns svar]
* **Kritisk granskning & Verifiering:** [Ser det rimligt ut, har du kollat officiell dokumentation/testat kommandon?]
  * Fungerade förslaget? (Ja/Nej)
  * Innehöll förslaget hallucinationer eller osäkra kommandon? (Om ja, beskriv varför)
* **Slutgiltig åtgärd:** [Vad för kommandon/ändringar gjorde du?]