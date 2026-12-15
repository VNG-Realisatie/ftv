---
Title: Conclusie
type: 'chapter'
---
{{< chapter/header title="Onderzoek" link="/ftv/onderzoek" bg="blue">}}

<div class="sub-navigation-wrapper">
<div class="utrecht-paragraph pt-1 sub-navigation-tab bg-rhc-color-blauw-25">
   <p>
      <a href="../status_techniek">Status techniek</a> 
   </p>
</div>
<div class="utrecht-paragraph pt-1 sub-navigation-tab bg-rhc-color-blauw-25">
   <p>
      <a href="../status_nl_overheid">Status overheid</a>
   </p>
</div>
<div class="utrecht-paragraph pt-1 sub-navigation-tab bg-rhc-color-blauw-25">
   <p>
      <a href="../eisen_aan_de_oplossing">Eisen</a>
   </p>
</div><div class="sub-navigation-tab-selected utrecht-paragraph pt-1 sub-navigation-tab">
   <p>
      <a href="../conclusie">Conclusie</a>
   </p>
</div> 
</div>

{{< /chapter/header >}}

{{< chapter/section title="Conclusie" >}}

Toegangsverlening wordt volwassen. Schaalvergroting, gedistribueerde architectuur en federatief werken hebben de noodzaak van betere oplossingen duidelijk gemaakt. Er is een serieuze markt van producten ontstaan, die samenhangt met IAM in bredere zin.

{{< /chapter/section >}}    

{{< chapter/section title="1. Status van de techniek" level="3">}}

{{< /chapter/section >}}

{{< chapter/section title="Methodieken" level="4">}}

Van de [methodieken](../status_techniek/methodieken) is de architectuur van **[Externalized Authorization Management (EAM)](/ftv/methodiek/principes/)** de meest geschikte keus voor Federatieve Toegangsverlening (FTV).
EAM voldoet aan de eisen van flexibiliteit en schaalbaarheid. 

Policy-Based Access Control (PBAC), Attribute-Based Access Control (ABAC) en Relationship-Based Access Control (ReBAC) zijn verschillende vormen van Externalized Authorization Management (EAM).
Er hoeft geen keus gemaakt te worden hiertussen, omdat de meeste systemen meerdere varianten ondersteunen en ze elkaar kunnen aanvullen.

{{< /chapter/section >}}

{{< chapter/section title="Standaarden" level="4">}}

Vanuit [GDI-principes](https://www.digitaleoverheid.nl/overzicht-van-alle-onderwerpen/mido/generieke-digitale-infrastructuur-gdi/) gaan afspraken boven standaarden, en standaarden boven voorzieningen. Afspraken zijn niet voldoende om de [doelstellingen](/ftv/waarom) van FTV te halen, standaarden wel. En voorzieningen worden vooralsnog niet gezien als nodig.

Qua [standaarden](../status_techniek/standaarden) is het volgende besloten:
1. Voor ontkoppeling van applicatie en toegangsverlening is gekozen voor [AuthZEN](/ftv/methodiek/standaarden#authzen) van de OpenID Foundation. Daarbovenop specificeert FTV een profiel en extensies voor de Nederlandse overheid, **[NLGov AuthZEN](/ftv/methodiek/authzen-nlgov)**.
2. Voor logging is een eigen standaard geschreven, **[ADL](/ftv/methodiek/adl)**.
3. Voor register toegangsbeleid is gekozen voor ODRL. Ook hier heeft FTV een profiel voor de Nederlandse overheid gemaakt: **[ODRL-AP-NL](/ftv/methodiek/odrl-ap-nl)**.

{{< /chapter/section >}}

{{< chapter/section title="Regeltalen" level="4">}}

Er is een aantal [regeltalen getest](/ftv/onderzoek/status_techniek/regeltalen), waarvan er niet één intrinsiek beter is. Ze willen allen grotendeels hetzelfde en ontlenen hun bestaansrecht voornamelijk aan het product waaraan ze gekoppeld zijn. 

Voor nu kiest FTV voor de taal **Rego**, vanwege de relatief goede adoptie en flexibiliteit.

{{< /chapter/section >}}

{{< chapter/section title="Autorisatiesoftware" level="4">}}

Autorisatie kunnen we functioneel splitsen in een deel handhaving, en een deel beheer. 

Handhaving gaat over het operationeel toepassen van regels en het loggen van beslissingen, door een beslispunt (of Policy Decision Point, PDP of ook wel Engine). Er zijn meerdere open source beslispunten beschikbaar, waarvan een aantal belangrijke [beslispunten zijn getest](/ftv/onderzoek/status_techniek/producten#beslispunten) en in principe geschikt zijn bevonden. Project FTV heeft gekozen voor het beslispunt **OPA**, passend bij de regeltaal Rego.

Voor een totaaloplossing zit de uitdaging in het beheer, in schaalbaar en gedistribueerd kunnen schrijven, testen en uitrollen van regels en monitoren van de operatie. Hiervoor zijn commerciële producten beschikbaar. Vaak zijn deze om een open source PDP gebouwd, als het ware een freemium model. Ook hier zijn de belangrijkste [totaaloplossingen getest](/ftv/onderzoek/status_techniek/producten#beheer). FTV kiest geen commerciële oplossing maar heeft een eigen product **OpenFTV** gemaakt.

{{< /chapter/section >}}

{{< chapter/section title="API-gateways" level="4">}}

Een PDP beslist, maar de beslissing moet ook worden afgedwongen door een Policy Enforcement Point (PEP). Bij API's ligt die meestal in de API-gateway. Van de veertien [onderzochte gateways](/ftv/onderzoek/status_techniek/producten/gateways) hebben er drie AuthZEN ingebouwd: OpenFSC, Zuplo (Enterprise) en Traefik Hub. Voor Tyk en APISIX bestaan plug-ins, en de meeste andere gateways bieden een mechanisme waarmee AuthZEN toe te voegen is.

**Geen enkele gateway voert verplichtingen (obligations) uit of beoordeelt het antwoord van de dienst**. Bestaande AuthZEN-koppelingen controleren alleen het verzoek. Voor bijvoorbeeld het weglaten van velden is altijd een eigen uitbreiding nodig. Bij open source gateways zoals Envoy, Istio, Tyk en APISIX kan daarvoor de code van OpenFTV hergebruikt worden.

{{< /chapter/section >}}

{{< chapter/section title="2. Status bij de Nederlandse overheid" level="3">}}

{{< /chapter/section >}}

{{< chapter/section title="Koppelvlakstandaarden" level="4">}}

De bestaande [koppelvlakstandaarden](/ftv/onderzoek/status_nl_overheid/koppelvlakken/) bieden **geen van alle** invulling aan toegangsverlening, maar vormen ook geen belemmering. Een nieuwe standaard zou prima aan de bestaande koppelvlakken kunnen worden toegevoegd. Dit is dan ook het streven van FTV.

{{< /chapter/section >}}

{{< chapter/section title="Aanbieders" level="4">}}

Van de [aanbieders](/ftv/onderzoek/status_nl_overheid/aanbieders/) heeft alleen de BRP een serieuze vorm van toegangsverlening. Dit is een zelfgebouwde oplossing die gelijkenissen met PBAC heeft. Het is op zich niet vreemd dat er weinig gedaan is, omdat aanbieders vaak weinig complexe regels hebben. Deze liggen eerder bij de afnemers.
{{< /chapter/section >}}

{{< chapter/section title="Afnemers" level="4">}}

De meeste systemen van [afnemers](/ftv/onderzoek/status_nl_overheid/afnemers/) hebben toegangsverlening erkend als belangrijk en lastig. De oplossingen zijn heel divers maar over het algemeen RBAC of ad hoc maatwerk. Bij leveranciers van zaaksystemen zoals Ritense en Dimpact zijn wel stappen gezet richting PBAC. 

Het succes daarvan staat of valt met de beheersbaarheid op schaal. Tot nu toe zijn traagheid en de complexiteit van de policies nog struikelblokken.
{{< /chapter/section >}}

{{< chapter/section title="Datastelsels" level="4">}}

Er is een aantal [sectorspecifieke en ketenintegratievoorzieningen](/ftv/onderzoek/status_nl_overheid/datastelsels/) die goed functioneren. Toegangsverlening is daarin vaak goed meegenomen, ook met EAM. Deze stelsels hebben ook de grootste noodzaak gezien de schaal van uitwisseling en diversiteit van deelnemers.

Deze stelsels zijn een kansrijke plek voor FTV om de eerste adoptie te verkrijgen.
{{< /chapter/section >}}

{{< chapter/section title="Eindconclusie" level="3">}}
De tijd is rijp voor FTV. Er zijn goede oplossingen beschikbaar, maar nog geen standaarden, waardoor AuthZEN op het juiste moment komt.

Bij de Nederlandse overheid worden de eerste serieuze stappen naar EAM gezet door vernieuwende datastelsels. Doordat dit naar verhouding nog in de kinderschoenen staat, is er nog veel ruimte om te sturen.
{{< /chapter/section >}}
