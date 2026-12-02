---
type: 'chapter'
Title: Privacy Cockpit & vervolg ODRL-AP-NL
---
{{< chapter/section title="" >}}
# Privacy Cockpit & vervolg ODRL-AP-NL (24 november 2026)

{{< /chapter/section >}}

{{< chapter/section title="Aanwezigen" >}}
- Michiel Trimpe (FTV)
- Marcel Molenaar (UWV)
- Rens Kievit (MinBZK)
- Axel van der Minne (DUO)
- Stas Mironov (Logius)
- Marc de Boer (FTV)
- Gideon Zegwaard (FDS)
- Hans Hendrikman (RvIG)
{{< /chapter/section >}}

{{< chapter/section title="Bijlages" >}}

- [Opname](https://github.com/VNG-Realisatie/ftv/raw/refs/heads/main/static/videos/20261124-privacy-cockpit-odrl-ap-nl.mp4)
- [Presentatie](/ftv/documents/20261124-privacy-cockpit-odrl-ap-nl.pdf)

{{< /chapter/section >}}

{{< chapter/section title="Agenda" >}}
- Welkom & kennismaking
- Terugkoppeling subwerkgroep informatiemodel
- Terugkoppeling subwerkgroep Linked Data
- ODRL-AP-NL en de rijdende treinen: ODRL 3, visualisation note, DCAT en informatiemodellen
- Planning vervolg

{{< /chapter/section >}}

{{< chapter/section title="Welkom en projectcontext" >}}
*Michiel Trimpe* opent de sessie vanaf het fieldlab. Er zijn geen nieuwe deelnemers. Dit is de laatste brede werkgroep die geheel aan ODRL-AP-NL is gewijd. De agenda wijkt af van de aankondiging en heeft drie punten: het concept Privacy Cockpit, een update van ODRL-AP-NL en het vervolg.

*Michiel* licht de projectcontext toe. FTV werkt vanuit een subsidie van BZK voor het inrichten van de standaarden. Die loopt aan het einde van het kalenderjaar af. De drie standaarden zijn overgedragen aan Logius. Twee daarvan zijn vastgesteld binnen de GDI; ODRL-AP-NL is nog niet af. Logius heeft ruimte om de standaarden te beheren, niet om ze verder te ontwikkelen. Er lopen gesprekken over voortzetting in een andere vorm, maar daarvan is niets zeker.
{{< /chapter/section >}}

{{< chapter/section title="Concept Privacy Cockpit" >}}
*Michiel* toont de proef die FTV deed ter voorbereiding van een workshop met privacy officers uit de migratieketen. Met LLM's zijn wetten, convenanten en andere regelingen geanalyseerd en omgezet naar ODRL. De site staat bewust achter een login. Het is een LLM-analyse van juridisch beleid, niet getoetst door de bronhouders, en mag niet de indruk wekken een wettelijke basis te hebben. Zie de presentatie en de opname vanaf 05:30 voor de demo.

De viewer biedt twee kijkrichtingen op dezelfde regels: per bron (wet, besluit, convenant, protocol) en per dataset. Daarvoor zijn de individuele regels gedeeld, dus permissions, prohibitions en duties, en niet de hele policies. Een view per gegevenselement is in de maak en was niet op tijd af voor de sessie.

**Terminologie: beleidsset, set en policy**

*Marcel Molenaar* (UWV) vraagt hoe de termen samenhangen: de dia zegt 'we delen regels, geen policies', terwijl de viewer over beleidssets spreekt. *Michiel* licht toe dat een set in ODRL de algemene soort policy is: een bundel van toestemmingen, verboden en verplichtingen die zelf niemand rechten geeft. Wie vanuit een wet modelleert, maakt van de wet de set; wie vanuit een dataset modelleert, maakt van de dataset de set. De regels zijn de kleinste eenheid en zijn in twee richtingen te bundelen. In de eerste versie van de viewer lag 'beleidsset' voor de hand, omdat een set daar vrijwel altijd met één stuk beleid samenviel. Technisch zijn het regelsets.

*Marcel* vindt het concept sterk en wil het binnen UWV uitleggen. Hij merkt op dat 'policy' daar direct als 'beleid' wordt gelezen en vraagt om ondersteuning, bijvoorbeeld een schema dat laat zien hoe de begrippen samenhangen. Vanuit de zaal wordt opgemerkt dat ODRL-AP-NL het middel kan zijn om die begrippen te duiden: hoe heten de dingen in onze wet- en regelgeving ten opzichte van ODRL.

**Detailniveau en relatie met andere registraties**

*Michiel* wijst erop dat de proef op een hoog detailniveau zit. Regels verwijzen vaak naar een heel register en niet naar afzonderlijke elementen. De gegevensleveringsovereenkomsten in de migratieketen zijn niet publiek en zijn daarom niet geanalyseerd. In een ideale situatie hangen daaronder de overeenkomsten en daaronder het applicatieniveau. Vanuit de zaal wordt aangevuld dat ook een verplichting uit de AVG, zoals dataminimalisatie, een uniek identificeerbare regel kan zijn die in meerdere sets terugkomt.

Het gesprek komt op het register van verwerkingsactiviteiten en het logboek dataverwerkingen. *Axel van der Minne* (DUO) verwacht een verschil in niveau: het register beschrijft activiteiten, de proef zit hoger. De twee hebben wel een relatie, en hij vraagt of ze met elkaar in lijn zijn. *Michiel* antwoordt dat de analyse begrippen oplevert die op elkaar lijken zonder gelijk te zijn. Zulke verbanden zijn met `skos`-relaties vast te leggen. Ze zijn minder goed in de interface te tonen, maar wel te analyseren. Het inzicht uit de proef is dat het leggen en delen van deze verbindingen waarde heeft voor een breed overzicht van toegangsbeleid. De privacy officers reageerden positief. Vanuit de zaal wordt opgemerkt dat de relatie tot wat er technisch gebeurt het uiteindelijke doel is.
{{< /chapter/section >}}

{{< chapter/section title="Update ODRL-AP-NL" >}}
*Michiel* meldt dat de schrijversgroep is uitgebreid, onder meer met de beheerder van DCAT-AP-NL bij Geonovum, en dat de samenwerking productief is. Hij loopt de werktekst langs. Zie de presentatie voor de inhoud.

**Scope: overheidstaken of publieke taken**

De scope is toegangsbeleid voor gegevensverwerkingen bij het uitvoeren van overheidstaken en het werken aan maatschappelijke opgaven, met gegevensverwerking in de brede betekenis van de AVG. *Gideon Zegwaard* (FDS) brengt in dat FDS met dezelfde afbakening worstelt. Wettelijke taken zijn toebedeeld aan overheden; private organisaties, zoals het onderwijsveld, hebben wettelijke plichten. FDS spreekt daarom van publieke taken. Die term is minder hard omlijnd en laat ruimte voor maatschappelijke opgaven. De grens is daarmee bewust vloeiend, en dat is een afweging. *Rens Kievit* (MinBZK) vindt het prima om de terminologie van FDS over te nemen, omdat het profiel daar voornamelijk onder valt. *Axel* kan met de formulering leven, maar merkt op dat hij juist over deze woorden discussie heeft met juristen en dat de vraag aan hen gesteld moet worden. De werkgroep heeft geen bezwaar tegen de scope.

**Buiten scope**

Buiten scope zijn de domeinprofielen zelf, de inhoud van het beleid en beleid met een ander onderwerp dan gegevensverwerking: aanspraak op overheidsvoorzieningen, toegang tot fysieke objecten en normen voor datakwaliteit. *Marcel* vraagt naar de reden achter de keuzes. Een toegangspas voor een gebouw laat zich ook uitdrukken; ligt het eraan dat het te veel wordt? Vanuit de zaal wordt geantwoord dat het profiel daar best toepasbaar kan zijn, maar dat de werkgroep geen tijd besteedt aan de vraag of het goed past. DCAT kent dezelfde situatie bij de datadienst, die ook andere API's kan beschrijven. Voor datakwaliteit ligt een eigen profiel op DQV meer voor de hand. *Marcel* kan daarmee leven. Wie het later wil toevoegen, breidt de scope uit of belegt het bij een andere groep.

**Niveaus van toegangsbeleid**

Het detailniveau van beleid hangt samen met het object waartoe toegang wordt verleend: een dataset, het informatiemodel of een applicatie. Het niveau stelsel is uit de tabel gehaald, omdat toetreden tot een stelsel geen gegevensverwerking is. *Gideon* merkt op dat het doel van een stelsel wel gegevensverwerking is, en dat het goed is het niveau te herkennen. FDS voorziet een policy die bepaalt dat beide partijen bij een uitwisseling deelnemer zijn. Die zit op het niveau van de uitwisseling. De criteria om deelnemer te worden zijn een ander soort policy. Het voorstel is het stelselniveau te benoemen en te beschrijven als een set van verplichtingen die een dataset kan overnemen, zonder er verder op in te gaan. Daar wordt mee ingestemd.

**Aanbod, verzoek en overeenkomst**

*Michiel* licht toe dat de schrijversgroep aanbod, verzoek en overeenkomst niet als niveaus ziet, maar als een eigen as: de levensloop van beleid. Of een autorisatieverzoek binnen de ODRL-definitie van een Request past, wordt nagezocht. Vanuit de zaal wordt opgemerkt dat ook bij de BRP het maatschappelijk belang terugkomt, met autorisaties voor private organisaties zoals zorgverzekeraars. Over `prov:wasDerivedFrom` voor de relaties is de terugkoppeling dat de term niet helemaal zuiver is. Vanuit de zaal wordt het criterium genoemd: een bredere term kan, een term die deels iets anders betekent past niet.

**Visualisatie en ontologie**

Het is niet zeker dat de Visualisation Note internationaal landt. *Michiel* stelt voor de conventies daaruit in ODRL-AP-NL op te nemen. Dit voorstel is nog niet in de schrijversgroep besproken. Vanuit de zaal wordt opgemerkt dat eigen definities een ontologie vragen. *Michiel* bevestigt dat die er komt, ook voor de termen van de koppeling met AuthZEN.
{{< /chapter/section >}}

{{< chapter/section title="Hoe nu verder" >}}
*Michiel* legt twee routes voor. De eerste is de kern van de FTV-boodschap snel afhechten: de koppeling van AuthZEN met toegangsbeleid in ODRL binnen de huidige scope. De tweede is de werkgroep volgend jaar ergens laten doorlopen, nu er een bredere behoefte en een goed werkende schrijversgroep is. Hij zou de eerste route zonde vinden en merkt zelf op dat de vraag daarmee enigszins leidend is gesteld.

*Gideon* stelt dat FDS dit vroeg of laat nodig heeft. FDS vraagt om verantwoorde toegangsverlening, en die is zonder dit inzicht niet rond te krijgen. De eenvoudige variant is daarvoor te beperkt: voor de verantwoording is juist de relatie met wet- en regelgeving nodig. Het probleem is dat er nu mogelijk een gat valt. Het is dan zinvol om achter te laten wat nu is geleerd, zodat het werk later weer is op te pakken.

*Rens* meldt dat hij gekleurd is, omdat hij aan de schrijversgroep deelneemt en er ook in zijn promotieonderzoek mee werkt. De groep is nu twee weken goed bezig en krijgt het profiel niet voor het einde van het jaar af. Hij vindt dat de werkgroep moet doorgaan met uitwerken. *Axel* hoort naast 'wat willen we' ook de vraag 'wat kunnen we'. *Michiel* antwoordt dat de deelnemers hier hun belang aangeven en dat de vraag wat mogelijk is terugkomt bij *Marc de Boer* (FTV) als product owner.

*Axel* licht toe dat DUO begint met centrale datatoegang en dat hij daarvoor bruikbare ontwikkelingen ziet. DUO heeft nog veel stappen te zetten. Hij merkt in zijn organisatie de neiging om snel naar techniek te gaan en probeert de vraag terug te brengen naar de businesskant. Zo heeft hij een marktconsultatie op de businessvraag laten richten in plaats van op techniek. Dit helpt bij dat standpunt. *Michiel* ziet als voordeel van ODRL dat de juridische basis centraal staat en dat het toepasbaar is op bestaande applicaties, zonder nieuwbouw.

*Marcel* neemt deel vanuit security en ziet ODRL als aanvulling op AuthZEN. Binnen UWV is het onderwerp volgens hem interessanter voor de collega's van business rules management. Hij wil het pitchen bij een collega enterprise architect en mogelijk via de Nederlandse Digitaliseringsstrategie, en vraagt om korte, onderbouwende tekst. *Axel* heeft dezelfde behoefte: hoe vertel je dit verhaal op de tafel waar het hoort. *Michiel* zegt toe te kijken of FTV een pitchdeck of vergelijkbaar stuk kan maken.

In de zaal wordt de waarde benoemd. Organisaties hebben voor elke wet eigen middelen voor gegevensdeling ingericht en missen het overzicht over wat daaroverheen gebeurt. Het koppelen van technische implementaties aan de bepaling die ze uitvoeren, maakt zichtbaar waar dezelfde bepaling per dataset of applicatie anders wordt uitgelegd, of waar twee verantwoordingen iets anders beweren.

*Rens* vraagt of samenwerking met initiatieven voor rules as code, zoals RegelRecht, dan voor de hand ligt. Vanuit de zaal is de reactie dat RegelRecht over de uitvoering van de regeling zelf gaat en dat het beleid daar vrijwel uit af te leiden is. Zolang niet overal met zulke code wordt gewerkt, geeft ODRL inzicht in het bestaande landschap. *Axel* bevestigt dat RegelRecht bij DUO de hele beschrijving van de gegevenshuishouding zou omgooien. *Marcel* ziet ook een toepassing in het afsprakenstelsel voor Rijksbreed IAM: een aanbieder van een dienst wil vastleggen welke attributen een afnemer moet meeleveren, en dat wordt waardevol als het naar een policytaal is om te zetten.

**Conclusie**

De deelnemers zien de meerwaarde. De werkgroep stuurt aan op ruimte om het werk volgend jaar af te maken, en zorgt dat de kennis is vastgelegd en achterblijft voor het geval er een gat valt.
{{< /chapter/section >}}

{{< chapter/section title="Vervolgstappen" >}}
- *Michiel* kijkt of FTV een pitchdeck of korte onderbouwing kan maken waarmee deelnemers het verhaal in hun eigen organisatie kunnen vertellen.
- *Marcel* legt het onderwerp voor aan zijn collega enterprise architect bij UWV.
- De schrijversgroep werkt ODRL-AP-NL verder uit.
- *Michiel* werkt een opzet uit voor het vervolg na afloop van het project.
{{< /chapter/section >}}

{{< chapter/section title="" >}}
*Dit verslag is met een LLM gegenereerd op basis van de opname en door mensen gereviewd.*
{{< /chapter/section >}}
