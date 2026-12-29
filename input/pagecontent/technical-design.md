### Inleiding

Dit ontwerp beschrijft de uitwisselingstechnieken van de Patient Summary voor Nederland (NL-PS). De functionele scope en rolverdeling staan in het [functionele ontwerp][fo]. Aansluitvoorwaarden voor identificatie, autorisatie en adressering volgen uit de gebruikte infrastructuur.

### Relatie met EPS en IPS

De NL-PS is een Nederlandse invulling van de [European Patient Summary (EPS)][eps], die voortbouwt op de [International Patient Summary (IPS)][ips]. Conformiteit aan de [EPS][eps] wordt gewaarborgd door middel van de ["complies with profile"][complies]-extensie. De NL-PS verwacht dat de gerefereerde FHIR-profielen allemaal [nl-core-profielen][gbb] zijn, zover beschikbaar. Als ze niet beschikbaar zijn, dan zal teruggevallen worden op de [EPS-profielen][eps].

De [EPS][eps] bevat ook een [Bundle-profiel][bundle] met [IPS][ips] obligations en [EPS][eps] FHIR-profielen. De NL-PS heeft dit profiel nog niet overgenomen en aangevuld met de Nederlandse context. We verwachten dat de NL-PS wordt verstuurd volgens de [FHIR-document][fhirdoc] paradigma, waarbij alle resources die voorkomen in de Composition-resource worden meegestuurd in de Bundle.

De [EPS][eps] (en [IPS][ips]) voegt hieraan toe:

1. Dat de Patient-resource een 1..1 kardinaliteit krijgt (het MOET worden meegestuurd).
2. De volgende obligations op Bundle.identifier, Bundle.timestamp:| **Obligations**                 | **Actor**                  |
   | ------------------------------------- | -------------------------------- |
   | **SHALL**: [populate][populate] | [Creator (IPS)][Creator (IPS)]   |
   | **SHALL**: [handle][handle]     | [Consumer (IPS)][Consumer (IPS)] |
3. De volgende obligations op Bundle.composition:| **Obligations**                 | **Actor**                  |
   | ------------------------------------- | -------------------------------- |
   | **SHALL**: [populate][populate] | [Creator (IPS)][Creator (IPS)]   |
   | **SHALL**: [handle][handle]     | [Consumer (IPS)][Consumer (IPS)] |
   | **SHOULD**: [display][display]  | [Consumer (IPS)][Consumer (IPS)] |

### Transacties

#### NL-PS raadplegen en beschikbaarstellen

##### FHIR-operaties

Door de relatie met de IPS kan de NL-PS via de FHIR-operaties [summary][summary] of [docref][docref] worden opgevraagd, zie de pagina [IPS Data Generation and Inclusion][inclusion]. De operatie ondersteunt GET en POST; de voorbeelden gebruiken GET.

Voor $summary specificeert de client het NL-PS-Composition-profiel met de parameter `profile`. Deze parameter is binnen NL-PS verplicht, hoewel deze in de IPS-operatiedefinitie optioneel is. De server moet dit profiel ondersteunen.

Bij een succesvolle aanroep retourneert de server een [FHIR-document][fhirdoc]: een `Bundle` met `type = document`, met als eerste resource een `Composition` die aan het aangevraagde profiel voldoet.

##### Voorbeeldquery met $summary

```http
GET [base]/Patient/[id]/$summary?profile=http://ig.nictiz.nl/nlps/StructureDefinition/nl-PatientSummary
Accept: application/fhir+json or fhir+xml
```

In de query is expliciet geen methode van patiëntselectie gekozen. Hiervoor verwijzen wij naar het hoofdstuk Authenticatie van de standaard [Generieke Functies voor data-uitwisseling][GFauth] die ontwikkeld wordt door het Ministerie van Volksgezondheid, Welzijn en Sport (VWS).

[fo]: https://ig.nictiz.nl/nlps/nl/functional-design.html
[eps]: https://build.fhir.org/ig/hl7-eu/eps/en/index.html
[ips]: https://build.fhir.org/ig/HL7/fhir-ips/en/index.html
[complies]: https://build.fhir.org/ig/HL7/fhir-extensions/en/StructureDefinition-structuredefinition-compliesWithProfile.html
[gbb]: https://ig.nictiz.nl/gbb
[bundle]: https://hl7.eu/fhir/eps/1.0.0-ballot/StructureDefinition-bundle-eu-eps.html
[fhirdoc]: https://hl7.org/fhir/R4/documents.html
[Creator (IPS)]: http://hl7.org/fhir/uv/ips/STU2/ActorDefinition-Creator.html
[Consumer (IPS)]: http://hl7.org/fhir/uv/ips/STU2/ActorDefinition-Consumer.html
[populate]: http://hl7.org/fhir/extensions/5.3.0/CodeSystem-obligation.html#obligation-populate
[handle]: http://hl7.org/fhir/extensions/5.3.0/CodeSystem-obligation.html#obligation-handle
[display]: http://hl7.org/fhir/extensions/5.3.0/CodeSystem-obligation.html#obligation-display
[summary]: https://build.fhir.org/ig/HL7/fhir-ips/en/OperationDefinition-summary.html
[docref]: http://hl7.org/fhir/uv/ipa/OperationDefinition-docref.html
[inclusion]: https://build.fhir.org/ig/HL7/fhir-ips/en/Generation-and-Data-Inclusion.html
[GFauth]: https://minvws.github.io/generiekefuncties-docs/en/authentication.html
