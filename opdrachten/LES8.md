# Les 8 – Best Practices, Security & Reliability

Tijdens de les over Cloud Deployment met Microsoft Azure heb je dotNOVI gedeployed naar Azure Container Apps en een CI/CD-pipeline ingericht. De applicatie is bereikbaar, maar beschikt nog niet over een werkende database in Azure. Daardoor kun je bijvoorbeeld nog geen notities opslaan.

In deze opdracht richt je een PostgreSQL-database in Azure in en verbind je deze op een veilige manier met je bestaande dotNOVI-deployment. Vervolgens onderzoek je wat er gebeurt met de gegevens na een nieuwe deployment en hoe de applicatie reageert wanneer de databaseverbinding wegvalt.

Je werkt verder in je eigen dotNOVI-repository. Je hoeft geen nieuwe repository te clonen, geen software lokaal te installeren en geen nieuwe databasefunctionaliteit te programmeren. Gebruik voor de Azure CLI-commando's de **PowerShell-omgeving in Azure Cloud Shell**.

## Praktijk A – PostgreSQL deployen en verbinden met dotNOVI (50 minuten)

### A1 – Controleer je huidige deployment

Controleer of:

- Je bestaande Container App in Azure beschikbaar is.
- Het endpoint `/health/live` een succesvolle response (HTTP 200) geeft.

Noteer de naam van je Resource Group, de naam van je Container App en de Application URL. Je vindt deze in de Azure Portal bij je Container App onder **Overview**.

Je hebt nog geen werkende databaseverbinding. Het is daarom normaal dat `/health/ready` op dit moment HTTP 503 retourneert.

### A2 – Maak een PostgreSQL Flexible Server aan

Zoek in de Azure Portal naar **Azure Database for PostgreSQL flexible servers** en kies **Create**. Azure beheert bij deze dienst onder andere de databaseserver, automatische back-ups en onderhoud. Jij bepaalt hoe de server wordt ingericht, wie toegang krijgt en hoe je applicatie er verbinding mee maakt.

> **Let op:** PostgreSQL Flexible Server werkt anders dan Azure Container Apps. Waar een Container App automatisch kan terugschalen naar nul wanneer deze niet wordt gebruikt, blijft een PostgreSQL-server draaien. Hierdoor ontstaan ook kosten wanneer niemand de applicatie gebruikt.
>
> Met de configuratie uit deze opdracht bedragen de geschatte kosten ongeveer €0,016 per draaiuur en €0,12 per dag voor de opslag. Wanneer je de databaseserver stopt, vervallen de kosten voor de rekenkracht, maar blijven de gegevens opgeslagen.
>
> Om onnodige kosten te voorkomen:
>
> - Maak maximaal één PostgreSQL-server aan voor deze opdracht.
> - [Stop de databaseserver](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/how-to-stop-server) wanneer je deze tijdelijk niet gebruikt.
> - Houd er rekening mee dat Azure een gestopte PostgreSQL-server na zeven dagen automatisch opnieuw start.
> - [Verwijder de databaseserver](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/how-to-delete-server) wanneer je deze definitief niet meer nodig hebt. Hiermee verwijder je ook de databases op die server.

#### Basics

| Instelling | Waarde | Toelichting |
| --- | --- | --- |
| Subscription | Je eigen of toegewezen Azure-subscription | Hier worden de resources en het verbruik geregistreerd. |
| Resource group | De Resource Group van je dotNOVI-deployment | Houd de resources van dezelfde applicatie bij elkaar. Gebruik binnen NOVI Azure Labs je toegewezen Resource Group. |
| Server name | Een unieke naam, bijvoorbeeld `psql-dotnovi-jouwnaam` | Deze naam wordt onderdeel van het adres waarmee je verbinding maakt. |
| Region | North Europe | Houd de database in dezelfde regio als de applicatie wanneer die daar draait. |
| PostgreSQL version | 16 | De versie van het databasesysteem. |
| Workload type | Development | Een uitgangspunt voor een kleine ontwikkelomgeving. |

#### Compute + storage

Open **Configure server** bij Compute + storage en controleer de volgende instellingen. Let op: een voorgestelde Development-configuratie is niet automatisch de goedkoopste configuratie.

| Instelling | Waarde | Toelichting |
| --- | --- | --- |
| Compute tier | Burstable | Geschikt voor lichte workloads die af en toe meer rekenkracht nodig hebben. |
| Compute size | Standard_B1ms (1 vCore, 2 GiB RAM) | Bepaalt hoeveel CPU en geheugen de server tot zijn beschikking heeft. |
| Storage type | Premium SSD | Het type opslag waarop onder andere de databasebestanden staan. |
| Storage size | 32 GiB | De gereserveerde opslagcapaciteit waarvoor Azure kosten in rekening brengt. |
| Performance tier | P4 | Bepaalt de opslagprestaties (onder andere het aantal lees- en schrijfbewerkingen per seconde). |
| Storage autogrow | Disabled | De opslag wordt niet automatisch vergroot wanneer deze bijna vol is; zo voorkomen we onverwachte extra opslagkosten. |
| High availability | Disabled | Met high availability zorgt een extra server voor overname bij uitval. Dat verhoogt de beschikbaarheid, maar ook de kosten. Voor deze oefenomgeving is dit niet nodig. |
| Backup retention period | 7 days | Bepaalt hoelang Azure automatische back-ups bewaart en herstel naar een eerder tijdstip ondersteunt. |
| Geo-redundant backup | Disabled | Met deze optie worden back-ups ook in een andere regio opgeslagen. Dat helpt bij regionale uitval, maar brengt extra kosten met zich mee. |

Laat de Availability zone op de standaardwaarde staan (geen voorkeur, indien beschikbaar). Controleer dat de extra opties voor high availability en back-upopslag niet zijn ingeschakeld.

#### Authentication

| Instelling | Waarde | Toelichting |
| --- | --- | --- |
| Authentication method | PostgreSQL authentication only | Je logt in met een PostgreSQL-gebruikersnaam en wachtwoord. Microsoft Entra-authenticatie is een alternatief waarbij je identiteiten uit Entra ID gebruikt. |
| Administrator login | `noviadmin` | De databasebeheerder waarmee je de database en gebruikers inricht. Dit is niet je Azure-account. |
| Password | Een zelfgekozen sterk, uniek wachtwoord | Bewaar dit op een veilige plek. Je hebt het straks nodig bij het inloggen op de database. |

Je hoeft met PostgreSQL authentication only geen Microsoft Entra administrator in te stellen.

#### Networking

- Kies **Public access (allowed IP addresses)**. Hiermee krijgt de server een publiek netwerkadres, maar bepaalt de firewall welke IP-adressen verbinding mogen maken.
- Voeg nog geen firewallregels toe en laat **Allow public access from any Azure service within Azure to this server** uitgevinkt.

#### Security

Kies **Service-managed key**. Hiermee beheert Azure de sleutel waarmee de gegevens op de server worden versleuteld. Met een customer-managed key beheer je die sleutel zelf, wat meer controle geeft maar ook extra beheer vraagt.

#### Review + create

Controleer de configuratie en de geschatte maandelijkse kosten. Kies **Create**. Als Azure vraagt of je de server zonder firewallregels wilt aanmaken, kies je **Create server without firewall rules**.

Het aanmaken van de databaseserver kan enkele minuten duren. Wacht tot de deployment is voltooid en de server de status **Ready** heeft.

> Als je een melding krijgt dat een instelling door Azure Policy is geblokkeerd, controleer dan eerst de waarden uit de tabel. Gebruik binnen NOVI Azure Labs geen andere (duurdere) configuratie om de beperking te omzeilen. Vraag je docent om hulp als de juiste configuratie niet beschikbaar is.

**Denkvraag:** Welke instellingen zou je heroverwegen als dit de database van een bedrijfskritische productieapplicatie was? Leg uit waarom.

### A3 – Richt de database en toegangsrechten in

Je hebt nu een PostgreSQL-server, maar nog geen database met de tabellen die dotNOVI nodig heeft. Je gaat de database inrichten met een beheerdersaccount en vervolgens een apart account maken voor de applicatie.

#### Stap 1 – Bereid Cloud Shell voor

Open Azure Cloud Shell in PowerShell. Vul in de volgende variabelen je eigen namen in. Hiermee hoef je de namen niet bij ieder commando opnieuw te typen.

```powershell
$rg = 'JOUW-RESOURCE-GROUP'
$server = 'JOUW-POSTGRESQL-SERVER'
$app = 'JOUW-CONTAINER-APP'
```

Vraag het publieke IP-adres op waarmee Cloud Shell op internet bereikbaar is:

```powershell
$cloudShellIp = curl -4 -fsS https://api.ipify.org
$cloudShellIp
```

`-4` vraagt een IPv4-adres op. De opties `-f`, `-s` en `-S` zorgen ervoor dat de uitvoer beperkt blijft tot het resultaat of een foutmelding.

Voeg dit IP-adres als tijdelijke firewallregel toe:

```powershell
az postgres flexible-server firewall-rule create --resource-group $rg --server-name $server --name AllowCloudShell --start-ip-address $cloudShellIp --end-ip-address $cloudShellIp
```

De start- en eindadressen zijn gelijk. Daarmee sta je alleen verbindingen vanaf dit ene IP-adres toe, in plaats van een hele reeks IP-adressen.

Vraag nu het volledige netwerkadres (Fully Qualified Domain Name, of FQDN) van je server op:

```powershell
$dbHost = az postgres flexible-server show --resource-group $rg --name $server --query fullyQualifiedDomainName --output tsv
$dbHost
```

`--query` selecteert een veld uit het resultaat. `--output tsv` geeft de waarde als tekst terug, zodat je deze in een volgend commando kunt gebruiken.

> Als je Cloud Shell-sessie wordt verbroken, kunnen de variabelen verloren gaan en kan het uitgaande IP-adres veranderen. Stel de variabelen dan opnieuw in en controleer de tijdelijke firewallregel.

#### Stap 2 – Maak verbinding met PostgreSQL

Maak vanuit Cloud Shell verbinding met de server met behulp van de PostgreSQL-client `psql`:

```powershell
psql "host=$dbHost port=5432 dbname=postgres user=noviadmin sslmode=verify-full sslrootcert=system connect_timeout=10" -W
```

| Onderdeel | Betekenis |
| --- | --- |
| `host` | Het netwerkadres van de databaseserver. |
| `port=5432` | De standaardpoort voor PostgreSQL. |
| `dbname=postgres` | De bestaande standaarddatabase die je gebruikt om te beginnen. |
| `user=noviadmin` | Het databasebeheerdersaccount dat je zojuist hebt aangemaakt. |
| `sslmode=verify-full` | Vereist een versleutelde verbinding en controleert het certificaat en de hostnaam van de server. |
| `sslrootcert=system` | Gebruikt de vertrouwde certificaten van het systeem. |
| `connect_timeout=10` | Wacht maximaal tien seconden op het maken van de verbinding. |
| `-W` | Vraagt interactief om je wachtwoord. |

Voer het wachtwoord van `noviadmin` in wanneer daarom wordt gevraagd. Het wachtwoord is tijdens het typen niet zichtbaar. Als de verbinding direct na het aanmaken van de firewallregel nog niet werkt, wacht dan even voordat je het opnieuw probeert.

Voer in `psql` de volgende commando's uit:

```sql
SELECT version();
\conninfo
```

Met `SELECT version()` vraag je de PostgreSQL-versie van de server op. Met `\conninfo` controleer je met welke database je verbonden bent, onder welke gebruiker en of de verbinding via TLS is versleuteld.

#### Stap 3 – Maak een database en applicatiegebruiker aan

Voer in dezelfde `psql`-sessie uit:

```sql
CREATE DATABASE dotnovi;
CREATE ROLE dotnovi_app LOGIN;
\password dotnovi_app
```

`CREATE DATABASE` maakt een nieuwe database aan. `CREATE ROLE ... LOGIN` maakt een apart account aan dat in PostgreSQL kan inloggen. Met `\password` geef je dit account een wachtwoord zonder het als SQL-tekst in de terminal te typen. Kies opnieuw een sterk, uniek wachtwoord en bewaar dit veilig.

Schakel over naar de nieuwe database:

```sql
\connect dotnovi
```

Je bent nog steeds ingelogd als `noviadmin`, maar voert de volgende commando's uit binnen de database `dotnovi`.

#### Stap 4 – Maak de tabellen voor dotNOVI aan

Open `src/db/init.sql` in je eigen dotNOVI-repository. Hierin staan de SQL-statements waarmee het databaseschema van de applicatie wordt aangemaakt.

Bekijk de definitie van de tabel `notes` en de index `idx_notes_created_at`. Kopieer de `CREATE TABLE`- en `CREATE INDEX`-statements naar je `psql`-sessie en voer deze uit. Je hoeft de voorbeeldnotities uit de `INSERT`-statements niet toe te voegen.

Controleer of de tabel is aangemaakt:

```sql
\dt
```

#### Stap 5 – Geef de applicatiegebruiker de benodigde rechten

De applicatiegebruiker heeft toegang tot de notities nodig, maar mag geen databaseschema aanpassen. Dit is een toepassing van het least privilege-principe: geef een account alleen de rechten die nodig zijn om zijn taak uit te voeren.

Voer als `noviadmin` uit:

```sql
REVOKE ALL ON DATABASE dotnovi FROM PUBLIC;
GRANT CONNECT ON DATABASE dotnovi TO dotnovi_app;
GRANT USAGE ON SCHEMA public TO dotnovi_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE public.notes TO dotnovi_app;
GRANT USAGE ON SEQUENCE public.notes_id_seq TO dotnovi_app;
```

| Statement | Betekenis |
| --- | --- |
| `REVOKE ALL ... FROM PUBLIC` | Trekt de standaardrechten op de database voor alle gebruikers in. |
| `GRANT CONNECT` | Geeft de applicatiegebruiker toestemming om met deze database te verbinden. |
| `GRANT USAGE ON SCHEMA` | Geeft toegang tot objectnamen binnen het schema `public`. |
| `GRANT SELECT, INSERT, UPDATE, DELETE` | Staat het lezen, toevoegen, aanpassen en verwijderen van notities toe. |
| `GRANT USAGE ON SEQUENCE` | Maakt het mogelijk om bij een nieuwe notitie automatisch een uniek ID te genereren. |

Controleer de rechten op de tabel:

```sql
\dp public.notes
```

Je ziet dat `dotnovi_app` de rechten `arwd` heeft (INSERT, SELECT, UPDATE en DELETE). De tabel blijft eigendom van `noviadmin`.

**Denkvraag:** Waarom zou je de applicatiegebruiker geen rechten geven om tabellen aan te maken of te verwijderen?

Sluit de `psql`-sessie af met `\q`.

### A4 – Geef de Container App toegang tot PostgreSQL

Cloud Shell heeft nu toegang tot de database. De Container App draait echter vanaf andere IP-adressen. Om de applicatie verbinding te laten maken, moeten ook deze verbindingen door de firewall worden toegestaan.

Ga in de Azure Portal naar je PostgreSQL-server en open **Networking**. De uitgaande IP-adressen van Azure Container Apps kunnen wijzigen. Daarom gebruiken we voor deze tijdelijke oefenomgeving de optie **Allow public access from any Azure service within Azure to this server**.

1. Vink deze optie aan.
2. Verwijder de tijdelijke firewallregel `AllowCloudShell`.
3. Sla de wijzigingen op.

> **Let op:** met deze optie kunnen ook Azure-resources van andere klanten de databaseserver bereiken. Een geldige gebruikersnaam, wachtwoord en versleutelde verbinding blijven noodzakelijk. Dit is een vereenvoudiging voor deze onderwijsopdracht, geen aanbevolen configuratie voor een productieomgeving. Gebruik uitsluitend fictieve gegevens. In productie zou je bijvoorbeeld kiezen voor private netwerkverbindingen of een firewallregel met een vast uitgaand IP-adres.

### A5 – Verbind dotNOVI met de database

Open `src/db.js` in je eigen dotNOVI-repository. Zoek waar de applicatie de environment variable `DATABASE_URL` gebruikt. Deze variabele bevat alle gegevens waarmee dotNOVI verbinding maakt met PostgreSQL.

Een PostgreSQL connection string heeft de volgende structuur:

```text
postgresql://gebruikersnaam:wachtwoord@serveradres:5432/databasenaam?sslmode=verify-full
```

Je gaat deze connection string als secret in Azure Container Apps opslaan. Daardoor hoef je de inloggegevens niet in je broncode of in je CI/CD-workflow op te nemen.

#### Stap 1 – Maak de connection string

Voer de volgende commando's uit in dezelfde PowerShell Cloud Shell-sessie waarin je `$rg`, `$server`, `$app` en `$dbHost` hebt ingesteld:

```powershell
$password = Read-Host 'Wachtwoord dotnovi_app' -MaskInput
$encodedPassword = [uri]::EscapeDataString($password)
$databaseUrl = "postgresql://dotnovi_app:${encodedPassword}@${dbHost}:5432/dotnovi?sslmode=verify-full"
```

Gebruik het wachtwoord van `dotnovi_app`, niet dat van `noviadmin`.

- `Read-Host -MaskInput` vraagt je om het wachtwoord zonder het zichtbaar te maken tijdens het typen.
- `EscapeDataString` codeert speciale tekens in het wachtwoord, zodat bijvoorbeeld een `@` of `#` niet verkeerd wordt geïnterpreteerd als onderdeel van de URL. Dit is geen versleuteling.
- `$databaseUrl` bevat de samengestelde connection string.

Toon de variabele `$databaseUrl` niet in de terminal en sla de waarde niet op in GitHub of in je broncode.

#### Stap 2 – Sla de connection string op als secret

```powershell
az containerapp secret set --name $app --resource-group $rg --secrets "database-url=$databaseUrl" --output none
Remove-Variable password, encodedPassword, databaseUrl
```

Met `az containerapp secret set` sla je de connection string op onder de naam `database-url` binnen je Container App. Met `--output none` voorkom je onnodige uitvoer. Met `Remove-Variable` verwijder je daarna de tijdelijke variabelen met het wachtwoord en de connection string uit je PowerShell-sessie.

Azure kan melden dat de applicatie opnieuw gestart moet worden om secretwijzigingen te gebruiken. In de volgende stap maak je een nieuwe revision waarin de secret wordt gebruikt.

#### Stap 3 – Verwijs vanuit een environment variable naar de secret

```powershell
az containerapp update --name $app --resource-group $rg --set-env-vars "DATABASE_URL=secretref:database-url" --min-replicas 0 --max-replicas 1 --output none
```

Met `--set-env-vars` stel je de environment variable `DATABASE_URL` in die dotNOVI verwacht. `secretref:database-url` betekent dat Azure de waarde uit de eerder aangemaakte secret haalt. De waarde zelf staat dus niet rechtstreeks in de configuratie van de environment variable.

Met `--min-replicas 0` en `--max-replicas 1` houden we de eerder gebruikte schaalinstellingen voor deze onderwijsomgeving aan. De wijziging maakt een nieuwe revision van de Container App aan, zonder een nieuwe image te bouwen.

Meer informatie: [Manage secrets in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets).

**Denkvraag:** Waarom hoef je voor deze database-integratie geen broncode of CI/CD-pipeline aan te passen?

### A6 – Controleer of dotNOVI volledig functioneert

Open de Application URL van je Container App in de browser. Controleer vervolgens de volgende endpoints (voeg het pad toe aan jouw Application URL):

| Endpoint | Verwacht resultaat |
| --- | --- |
| `/health/live` | HTTP 200, `status: alive`. De applicatie kan HTTP-verzoeken verwerken. |
| `/health/ready` | HTTP 200, `status: healthy`, `database: connected`. De applicatie kan ook verbinding maken met PostgreSQL. |
| `/api/notes` | HTTP 200 met een JSON-array van notities (een lege array `[]` als je geen voorbeelddata hebt ingevoerd). |

Geef de nieuwe revision even de tijd om actief te worden als je nog het oude resultaat ziet. Als de databaseverbinding niet werkt, controleer dan eerst of de databaseserver de status Ready heeft, of de firewall de verbinding toestaat en of `DATABASE_URL` verwijst naar de juiste secret. Bekijk zo nodig de logs onder **Log stream** van je Container App.

#### Definition of Done – Praktijk A

- [ ] Je hebt één PostgreSQL Flexible Server ingericht met de gevraagde instellingen.
- [ ] De database `dotnovi` en de tabel `notes` zijn aangemaakt.
- [ ] dotNOVI gebruikt een aparte databasegebruiker met beperkte rechten.
- [ ] De tijdelijke firewallregel voor Cloud Shell is verwijderd.
- [ ] De connection string staat als secret in Azure, niet in je broncode of GitHub.
- [ ] `/health/live`, `/health/ready` en `/api/notes` geven een succesvolle response.

Laat de databaseserver draaien wanneer je direct verdergaat met praktijk B. Als je tussentijds voor langere tijd stopt, stop dan ook de databaseserver via de Azure Portal.

