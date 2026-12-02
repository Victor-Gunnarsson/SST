# Windows och AD

Detta dokument beskriver den maskin som kör Windows Server 2025 med rollen Active Directory Domain Services (AD DS) som en primär domänkontrollant. AD DS är en katalogtjänst som innehåller alla anställdas användarinformation, login, rättigheter och policys för domänen. Dokumentet ger en överblick kring installation och konfiguration av systemet, AD DS, OU:s, grupper, användare samt gruppolicys och även en klient.

## Innehåll:

* [Installation](#installation)
* [Active Directory](#active-directory)
    * [OUs, användare & grupper](#ous-användare-och-grupper)
    * [Gruppolicys](#gruppolicys)
    * [Lösenordspolicy](#password-policy)
    * [Utlåsningspolicy](#account-lockout-policy)
    * [Brandväggspolicy](#brandväggspolicy)
* [Windows-klient](#windows-klient)

## Installation

Den virtuella maskinen är tilldelad 2 virtuella CPU:er, 8 GB RAM för en smidig prestanda och 60GB lagring för att ha tillräckligt med utrymme för operativsystemet samt tjänster. Operativsystemet är Windows Server 2025 som är den senaste versionen av Windows Server. Systemspråket är engelska av standard som hjälper vid felsökning och inställningar. Tangentbordslayouten är svenska för att spegla fysiska tangentbord då specialtecken kan komma att användas. Valde att installera Datacenter Evaluation (Desktop Experience) så att ett grafiskt gränssnitt installeras, detta hjälper när man hanterar Active Directory och policys, dock tar det mer resurser.

**Hostnamn:** SRV-DC01  
Vid installation skapas användaren **Administrator** av default med valt lösenord (Se extern dokumentation för inloggningsuppgifter).

Efter installationen är klar så ställer in följande adresser i *Settings* -> *Network & internet* -> *Ethernet* -> *Edit* till höger om IPv4:  
**IP-adress:** 192.168.50.20/24  
**Gateway:** 192.168.50.1/24  
**DNS-server:** 127.0.0.1 - DNS måste peka på sig själv eftersom den ska hantera DNS-förfrågningar. Om en annan skrivs in kommer medlemar i domänen inte kunna logga in.  
**Alternativ DNS:** 8.8.8.8 (Googles publika DNS-server)

### Koppling till extern backup-disk

Vår Ubuntu-server ska agera filserver för backups från Windows Servern. På Linux är Samba-utdelningen redan skapad och konfigurerad. Först måste jag dock skapa en användare på Windows-Servern som speglar användaren i Ubuntu, användaren heter `backupuser` och används bara för backup.

Dokumentation om detta finns i Backup & DR samt AI-logg [under rubriken Backup](Backup_och_AI.md/#backup).

## Active Directory

För att skapa domänen och göra servern till domänkontrollant behövs **Active Directory Domain Services (AD DS)** installeras som är en katalogtjänst som förenklar användar- och resurshantering på företaget. AD DS läggs till genom att trycka på **Manage** i **Server Manager** och välj **Add Roles and Features**.

Följ guiden med att välja korrekt server och sedan trycka i att installera Active Directory Domain Services samt DNS-server. När installationen är klar kommer en notifiering i Server Manager att befordra servern till en Domänkontrollant, välj att befordra. Nu ska själva domänen skapas, välj **Add a new forest** och namge domänen, jag gav namnet **sst.local**, som är förkortning av Skämt & Sido Transport. Detta namnet är bara adminstrativt.

Bekräfta att Forest och Domain functional level är på senaste versionen, samt att DNS server och Global Catalog är ikryssade. Välj ett starkt lösenord för DSRM-återställningen. (Se extern dokumentation för inloggningsuppgifter). I nästa två steg kolla så att NETBIOS-namnet stämmer överrens med datornamnet på servern samt att domännamnet stämmer. Behåll sökvägen för databasfilerna.

Kolla igenom sammanfattningen och bekräfta. Det görs en förutsättningskontroll, installera efter den är klar. Installationen kan ta ett tag och servern startas om automatiskt när den är klar.

### OUs, användare och grupper

De anställda har blivit uppdelade i olika grupper för att ha en bättre och enklare översikt när det kommer till rättigheter och åtkomst. Istället för att sätta rättigheter per anställd så sätts det på gruppnivå. Alla anställda är indelade i grupper samt Organizational Units. För användare och grupper på Ubuntu-servern se dokumentet [Behörighet och fildelning](Behörighet_och_fildelning.md).

Organizational Units och grupper:
* Ledning
* Ekonomi
* Logistik
* IT

Varför skapa både en Organizational Unit och en grupp med samma namn? OU:s och grupper har olika syften. För att dela ut rättigheter till resurser såsom filer/mappar och skrivare måste grupper användas. Med Organizational Units kan man skapa något som heter Group Policy Objects (GPO) och länka dem samman. Med en GPO kan man styra vad användarna får och inte får göra på datorn, t.ex. inte byta bakgrundsbild eller ha tillgång till kontrollpanelen. Se [Gruppolicys](#gruppolicys) nedan för inställningar på denna domänen.

Organizational Units (OU), grupper och användare skapas i **Active Directory Users and Computers** som öppnas i **Server Manager** under **Tools**. Högst upp syns domänen och det finns ett par standardgrupper som skapas med domänen. Högerklicka och gå till **New**, här finns alla de olika objekt man kan skapa. Det bästa är att skapa en tydlig struktur för att enkelt kunna administrera grupper och användare. Skapa OU:s (Organizational Unit) för varje avdelning och skapa användarna och grupperna i OU:n.

Exempel:
1. Skapa en OU som heter Ekonomi.
2. I OU:t skapa en säkerhetsgrupp som heter Ekonomi, detta för att användarna ska vara medlemmar i gruppen och dela ut rättigheter till gruppen och inte till varje enskild användare. Det förenklar administrationen helt enkelt.
3. Skapa användarna i OU:t och gör dem medlemmar i gruppen.

Färdig struktur sst.local:
```  
sst.local (domän)
├── Ledning (OU)
|   ├── Ledning (grupp)
|   └── Användare
├── Ekonomi (OU)
|   ├── Ekonomi (grupp)
|   └── Användare
├── Logistik (OU)
|   ├── Logistik (grupp)
|   └── Användare
└── IT (OU)
    ├── IT (grupp)
    └── Användare
```
Skärmbild Active Directory OU- och gruppstruktur:  
![AD struktur](bilder/AD_struktur.png)

### Gruppolicys

Med GPO:er kan man göra sätta omfattande inställningar och policyes t.ex. ställa in så användare inte får tillgång till kommandotolken, kontrollpanelen eller att kunna ändra bakgrund. Detta för att öka säkerheten både för domänen/företaget men även för själva datorn.

För att sätta en övergripande standard för alla användare på domänen använder jag mig utav standard GPO:n som heter Default Domain Policy eftersom denna är redan skapad och applicerad på hela i domänen så att alla användare täcks utav den.

Jag följer CIS Benchmark för Windows Server 2025 som rekommenderar ett flertal policys för lösenord- och kontohantering för att säkra servern.

I *Server Manager* tryck på *Tools* och välj *Group Policy Management*, högerlicka på *Default Domain Policy* och välj **Edit...** Gå till **Computer Configuration** → **Policies** → **Windows Settings** -> **Security Settings** -> **Account Policies**.

#### Password Policy

* *Enforce password history (CIS Recommendation 1.1.1)*  
Har jag kvar som standard, att den kommer ihåg de senaste 24 lösenorden så inte samma lösenord används om och om igen.

* *Maximum password age (CIS Recommendation 1.1.2)*  
Ändrad från 42 till 90 dagar. Om användare byter lösenord för ofta kan det vara svårt att komma ihåg dem, samt att de kanske väljer enklare lösenord.

* *Minium password age (CIS Recommendation 1.1.3)*  
Lämnar kvar det på 1 så man inte kan byta lösenord direkt efter man redan bytt, utan måste vänta minst en dag.

* *Minimum password length (CIS Recommendation 1.1.4)*  
Standard är 7 dagar, jag ändrar till 14 efter CIS Benchmark så att vi kräver längre lösenord.

Resten lämnar jag default, t.ex. Password Complexity då vi ska kräva att lösenorden ska innehålla stora och små bokstäver, siffror och/eller karaktärer som hjälper till att göra lösenordet starkare

#### Account Lockout Policy

* *Account lockout duration (CIS Recommendation 1.2.1)*  
Satt till Enabled och 15 minuter så att konton blir låsta i 15 minuter om antalet inloggningsförsök överskrids.

* *Account lockout threshold (CIS Recommendation 1.2.2)*  
Satt till 5 försök innan kontot blir låst.

* *Allow Administrator account lockout (CIS Recommendation 1.2.3)*  
Satt till Enabled, gör så att det inbyggda Admin-kontot också kan bli låst, ger starkare skydd mot attacker mot den lokala datorn.

* *Reset account lockout counter after (CIS Recommendation 1.2.4)*  
Satt till samma som Account lockout duration, 15 minuter enligt CIS Benchmark. Tiden efter att konto-låsningen återställs.

Med dessa policies satta uppnås flera mål i IG1 och även i IG2 för att säkra domänen. IG1 är en grupp av rekommenderade säkerhetshärdningar varje företag för ha implementerat för att skydda sig mot attacker.

#### Brandväggspolicy

Jag har även aktiverat en gruppolicy som styr brandväggsregler son appliceras på alla datorer när en anställd loggar in.

Inställningen finns under **Default Domain Policy** -> **Computer Configuration** -> **Policies** -> **Windows Settings** -> **Security Settings** -> **Windows Defender Firewall with Advanced Security** -> **Windows Defender Firewall Properties**.

Där finns tre profiler: **Domain**, **Private** och **Public**. I vårt fall används **Domain** eftersom servern är domänkontrollant i `sst.local`.

Se till att brandväggen är aktiverad och välj Block (default) för inkommande och Allow (default) för utgående. Nu blockeras all inkommande trafik som inte matchar en regel men alla utgående är godkända. Detta ger ytterliggare skydd mot hot som kommer utifrån.

## Windows-klient

En klientdator med Windows 11 Enterprise är installerad för att säkerställa att Active Directory och användarna fungerar korrekt. Enterprise valdes då detta behövs för att ansluta datorn till en domän, detta går inte med t.ex. Home-versionen. Denna VM är tilldelad 2 virtuella CPU:er, 4 GB RAM och 60GB lagring.

**Hostnamn:**  DESKTOP-BS06SGA  
**Användarnamn:** Chaswin (Se extern dokumentation för inloggningsuppgifter)  
**IP-adress:**  192.168.50.200/24  
**Gateway:** 192.168.50.1  
**DNS-server:** 192.168.50.20 (SRV-DC01)

Vid första installation skapas kontot Chaswin, detta kontot är lokalt och kommer inte används mycket eftersom datorn ska vara med i en domän. En statisk IP-adress sätts i *Settings* -> *Network & internet* -> *Ethernet* -> *Edit* till höger om IPv4 och skriv in **IP-adress** (192.168.50.200), **Subnätmasken** (255.255.255.0), **Gateway** (192.168.50.1) och **Preferred DNS** (192.168.50.20) samt **Alternate DNS** (8.8.8.8).

För att datorn ska gå med i domänen:  
1. Öppna Settings
2. Välj System i menyn till vänster
3. About längst ner
4. Domain or workgroup
5. Change..
6. Ändra från Workgroup till Domain och skriv in domännamnet (sst.local)
7. Du blir ombedd att ange användarnamn och lösenord, kontot måste vara behörig att kunna ansluta datorer till domänen, t.ex. Adminstrator
8. Datorn är nu med i domänen och du kan logga in med vilken användare som helst som finns inlagd i domänen.

För att logga in till domänen skriver du in `användarnamn@sst.local` alternativt `sst.local\användarnamn`. För att logga in med ett lokalt konto väljer du först **Other user** vid inloggningsskärmen och skriver in `.\lokalanvändare`.