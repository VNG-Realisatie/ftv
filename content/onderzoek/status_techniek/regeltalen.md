---
type: 'chapter'
title: "Regeltalen"
---
{{< chapter/section title="Regeltalen" level="1" >}}
Externalized Authorization Management (EAM) is een methodiek waarbij toegangsbeslissingen buiten de applicatie plaatsvinden. Binnen EAM bestaan verschillende modellen voor toegangscontrole, zoals Attribute-Based Access Control (ABAC), Policy-Based Access Control (PBAC) en Relationship-Based Access Control (ReBAC).
EAM beschrijft dus de manier van werken, maar laat veel ruimte voor eigen invulling. Een van die invullingen is hoe toegangsregels precies worden opgesteld.


Toegangsregels moeten leesbaar en beheersbaar zijn voor mensen en uitvoerbaar voor machines. Daar is een rechtenexpressietaal ([Rights Expression Language](https://en.wikipedia.org/wiki/Rights_Expression_Language) of REL) voor nodig.

De programmatuur die toegangsbeslissingen kan nemen op basis van de regels, wordt een policy engine of ook wel zero trust engine genoemd. Deze moet passen in de architectuur en infrastructuur van de applicatie of dienst.
{{< /chapter/section >}}

{{< chapter/section title="Een voorkeur voor open source" >}}
De Nederlandse overheid schrijft voor dat zowel [standaarden](https://www.digitaleoverheid.nl/overzicht-van-alle-onderwerpen/open-standaarden/) als [programmatuur](https://opensourcewerken.nl/) zoveel mogelijk open moeten zijn. Dit aspect is meegenomen in een vergelijking van regeltalen en standaarden.

Merk op dat open source nog niet wil zeggen dat de software gratis is. Aan hosting, ondersteuning of geavanceerde functies kunnen kosten verbonden zijn.
{{< /chapter/section >}}

{{< chapter/section title="De regeltalen" >}}
Dit zijn de bekendste talen voor het vastleggen van toegangsregels met bijbehorende open implementaties:

- [XACML](https://en.wikipedia.org/wiki/XACML) was de eerste open standaard, onder beheer bij OASIS.
  Het beschrijft de algemeen aanvaarde architectuur van een PBAC-oplossing in Policy Enforcement Point (PEP), Policy Decision Point (PDP), Policy Administration Point (PAP) en Policy Information Point (PIP).

  Daarnaast bevat XACML een op XML-gebaseerde regeltaal; met bijna 300 functies is deze heel compleet.
  Regels in XML kennen ook nadelen: het is niet eenvoudig te schrijven en te lezen en de verwerking presteert vaak niet goed. Als alternatief is er [ALFA](https://en.wikipedia.org/wiki/Abbreviated_Language_for_Authorization), een verkorte notatie van XACML, ontwikkeld door Axiomatics en gedoneerd aan OASIS. ALFA is echter nog niet als standaard geaccepteerd en de enige implementatie is die van Axiomatics zelf.

  XACML wordt actief gebruikt, al verliest het terrein aan nieuwere talen en implementaties.

- [Cedar](https://github.com/cedar-policy) is een open source taal die door Amazon wordt beheerd en intensief gebruikt in AWS.
  Het is een compacte notatie en kan geautomatiseerd worden omgezet in JSON voor machineverwerking.

- [Common Expression Language (CEL)](https://github.com/google/cel-spec/blob/master/doc/intro.md) is door Google ontwikkeld als meer generieke taal om relatief eenvoudige expressies te schrijven.
  Meerdere partijen hebben engines gebouwd die CEL lezen.

- [Rego](https://www.openpolicyagent.org/docs/latest/#rego) is een taal die ontwikkeld is door Styra, een commerciële partij, en daarna gedoneerd aan de [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/).
  Rego is speciaal ontworpen om gebruikt te worden in Styra's [Open Policy Agent (OPA)](https://www.openpolicyagent.org/). Rego ligt dichter bij een programmeertaal dan bij specificatie-achtige talen zoals XACML en Cedar, waardoor het maken van tools voor schrijven, lezen en analyseren moeilijker is. Rego is vooral populair bij programmeurs. Het bedrijf Styra is in de loop van 2026 ten val gekomen, en de engine met een groot deel van de commerciële omgeving is als [OPA Control Plane](https://www.openpolicyagent.org/docs/ocp) publiek beschikbaar gekomen.

- [OpenFGA](https://openfga.dev/docs/configuration-language) is een relatiegedreven taal, specifiek horend bij het product met dezelfde naam. De toegang wordt uitgedrukt in relaties tussen gebruikers en resources, bestanden en mappen, objecten en eigenschappen, etc. OpenFGA leent zich daarom ook het beste voor situaties waar het informatiemodel van het te beveiligen systeem ook met relaties werkt, zowel netwerk als hiërarchie. Denk aan een hiërarchisch bestandssysteem of een grafenmodel. Zie ook ons [advies over het gebruik van ReBAC](/actueel/nieuws/20250917rebac/).

- JavaScript. Als overbekende en generiek inzetbare taal kan JavaScript ook gebruikt worden voor externe policies. [Keycloak](https://www.keycloak.org/) is het eerste product dat hiermee experimenteert.
  
Een aantal talen zoals [EPAL](https://www.w3.org/2003/p3p-ws/pp/ibm3.html) en [Sentinel](https://developer.hashicorp.com/sentinel) zijn niet-open source, en vallen daarom af.

{{< /chapter/section >}} 

{{< chapter/section title="En ODRL dan?" level="4">}}

[Open Digital Rights Language (ODRL)](https://en.wikipedia.org/wiki/ODRL) verdient een aparte bespreking. ODRL is een W3C-beheerde standaard, ooit specifiek ontworpen om rechten vast te leggen op digitale media, zoals muziek en film. ODRL is geschikt als expressiemodel, om uit te drukken wat er mag, niet mag, onder welke voorwaarden en voor wie. Het is minder geschikt als uitvoeringsmodel; het beschrijft niet hoe het een autorisatieverzoek verwerkt en een beslissing genomen moet worden. ODRL is daarmee niet eenduidig genoeg om als policytaal te dienen: er is geen garantie dat een evaluatie van dezelfde policy in ODRL door twee verschillende engines tot dezelfde beslissing zal leiden.

ODRL is wel de juiste basis om conceptuele (ook wel logische) policies uit te drukken, en is daarom de gekozen basis van register toegangsbeleid. 

Daarnaast is het niet uitgesloten dat in de toekomst ODRL wel geschikt wordt. In de voorgestelde ODRL 3.0 scope zijn stappen benoemd om tot een interoperabele policylaag te komen, die aan bovenstaande bezwaren zouden kunnen tegemoetkomen.

{{< /chapter/section >}}

{{< chapter/section title="Vergelijking" >}}

Om een vergelijking te maken is niet alleen gekeken naar de regeltaal maar ook de engine die de taal uitvoert. Want deze zijn in de praktijk een-op-een: de taal is bedacht door de maker van de engine. Van de combinatie kijken we naar een aantal kenmerken:

1. Is er ondersteuning voor AuthZEN? En zo niet, hoe lastig is die alsnog te realiseren?
2. Is het mogelijk in beleidsregels de context te vullen, en zo het antwoord van inhoud bovenop ja/nee te voorzien?
3. Worden AuthZEN Obligations ondersteund, of kan die ondersteuning zelf gerealiseerd worden?

De volgende tabel geeft de resultaten weer:

| Taal      | Engine | Engine met AuthZEN?                                                                                                                                                                                                       | Ondersteunt context                                                                                                                             | Ondersteunt obligations                             |
|-----------| --- |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Rego      | OPA | Niet standaard. Mogelijk met een community-plugin ([opa-authzen-plugin](https://dev.to/kanywst/i-built-an-opa-plugin-that-turns-it-into-an-authzen-compatible-pdp-i81)), niet van het OPA-project en niet door ons getest. | Ja                                                                                                                                              | Ja                                                  |
| CEL | Cerbos  | Ja, sinds v0.48 (zonder search).                                                                                                                                                                                           | Ja, maar onze OpenFTV PDP stuurt die nog niet door.                                                                                             | Ja, maar onze OpenFTV PDP stuurt die nog niet door. |
| Cedar     | cedar-go (library, in onze PDP). Servers: Cedarling, Amazon Verified Permissions, cedar-agent | Niet in Cedar zelf. De Cedarling-sidecar (Janssen) spreekt AuthZEN op een eigen pad, niet door ons getest. Verified Permissions alleen via een AWS-voorbeeld.                                                              | Beperkt (kan alleen simpele tags meesturen, bv. `@reason("leeftijd")`). De OpenFTV PDP zet dat zelf om naar een `context`-object in het response. | Experimenteel en beperkt; ['partial evaluation'](https://www.cedarpolicy.com/blog/partial-evaluation) (filter obligations) wordt verkend. |
| OpenFGA   | OpenFGA-server | Experimenteel (`--experimentals=authzen`).                                                                                                                                                                                 | Nee, geeft alleen `allowed` (ja/nee) terug.                                                                                           | Nee (alleen ja/nee)                              |
| JavaScript | Keycloak | Experimenteel (`--features=authzen`).                                                                                                                                                                                      | Beperkt. Het experimentele AuthZEN-endpoint kan een `context` teruggeven, maar de docs tonen alleen een vaste waarde. Een gewone permission-check geeft geen reason. | Beperkt. Een JavaScript-policy kan claims toevoegen aan een toegekende permission. Dat lijkt op een obligation, maar volgt het AuthZEN-profiel niet. |

{{< /chapter/section >}}

{{< chapter/section title="Uitwisselbaarheid talen onderling" >}}
Alle regeltalen proberen hetzelfde te doen, maar elk op hun eigen manier. De verschillen zijn vaak historisch gegroeid of
ingegeven door andere visies op bestandsformaten. En de verschillen worden in stand gehouden door commerciële belangen.

Voorlopig is er geen convergentie te zien, aangezien de grote technologiewerelden (Google, Amazon, Microsoft en
CNCF) elk hun eigen oplossing stevig gevestigd hebben en er vanuit die hoek weinig belang is bij standaardisatie.

Tegelijk zijn er wel degelijk grote overeenkomsten en is een overkoepelende taal in theorie mogelijk. Voor nu is uitwisselbaarheid nog geen realiteit.

{{< /chapter/section >}}

{{< chapter/section title="Conclusie (november 2026)" >}}

De mogelijkheden die de taal Rego in de engine OPA biedt zijn het breedst. Ook is er een relatief actieve community van ontwikkelaars en gebruikers van OPA. OPA heeft de val van Styra overleefd en daarmee veerkracht laten zien. 

De voordelen van andere talen, zoals evaluatie in microseconden vs milliseconden van CEL en Cedar en het dynamisch repliceren van relaties bij OpenFGA, zijn bij de gebruikspatronen van de overheid zelden relevant of doorslaggevend.

OPA is daarom onze eerste keus. Er kunnen goede redenen zijn om een andere keus te maken. Tegelijk zit er waarde in de facto standaarden: hoe meer overheidsorganisaties kiezen voor OPA, hoe meer ervaring er is met policies schrijven en is er meer hergebruik van policies mogelijk.

{{< /chapter/section >}}