### Introduction

This design describes the exchange techniques for the Patient Summary for the Netherlands (NL-PS). The functional scope and division of roles are outlined in the [functional design][fo]. Interoperability requirements for identification, authorization, and addressing are determined by the infrastructure used.

### Relationship with EPS and IPS

The NL-PS is the Dutch implementation of the [European Patient Summary (EPS)][eps], which builds upon the [International Patient Summary (IPS)][ips]. Conformity with the [EPS][eps] is ensured through the [“complies with profile”][complies] extension.

The [EPS][eps] also contains a [Bundle profile][bundle] with [IPS][ips] obligations and [EPS][eps] FHIR profiles. The NL-PS has not yet adopted this profile and adapted it to the Dutch context. We expect the NL-PS to be sent in accordance with the [FHIR document][fhirdoc] paradigm, where all resources appearing in the Composition resource are included in the Bundle.
The [EPS][eps] (and [IPS][ips]) adds the following:

1. The Patient resource is assigned a 1..1 cardinality (MUST be included).
2. The following obligations apply to Bundle.identifier and Bundle.timestamp:
   | **Obligations**                 | **Actor**                        |
   | ------------------------------- | -------------------------------- |
   | **SHALL**: [populate][populate] | [Creator (IPS)][Creator (IPS)]   |
   | **SHALL**: [handle][handle]     | [Consumer (IPS)][Consumer (IPS)] |
3. The following obligations on Bundle.composition:
   | **Obligations**                 | **Actor**                        |
   | ------------------------------- | -------------------------------- |
   | **SHALL**: [populate][populate] | [Creator (IPS)][Creator (IPS)]   |
   | **SHALL**: [handle][handle]     | [Consumer (IPS)][Consumer (IPS)] |
   | **SHOULD**: [display][display]  | [Consumer (IPS)][Consumer (IPS)] |

### Transactions

#### Retrieving and Providing the NL-PS

##### FHIR Operations

Due to its relationship with the IPS, the NL-PS can be retrieved via the FHIR operations [\$summary][summary] or [\$docref][docref]; see the page [IPS Data Generation and Inclusion][inclusion]. The operation supports GET and POST; the examples use GET.
For $summary, the client specifies the NL-PS-Composition profile using the `profile` parameter. This parameter is required within NL-PS, although it is optional in the IPS operation definition. The server must support this profile.
Upon a successful call, the server returns an [FHIR document][fhirdoc]: a `Bundle` with `type = document`, whose first resource is a `Composition` that conforms to the requested profile.

```http
GET [base]/Patient/[id]/$summary?profile=http://ig.nictiz.nl/nlps/StructureDefinition/nl-PatientSummary
Authorization: Bearer [token]
Accept: application/fhir+json or fhir+xml
```

The query does not explicitly specify a patient selection method. For this, we refer to the “Authentication” chapter of the [Generic Functions for Data Exchange][GFauth] standard, which is being developed by the Ministry of Health, Welfare, and Sport (VWS).

[fo]: https://ig.nictiz.nl/nlps/nl/functional-design.html
[eps]: https://build.fhir.org/ig/hl7-eu/eps/en/index.html
[ips]: https://build.fhir.org/ig/HL7/fhir-ips/en/index.html
[complies]: https://build.fhir.org/ig/HL7/fhir-extensions/en/StructureDefinition-structuredefinition-compliesWithProfile.html
[gbb]:https://ig.nictiz.nl/gbb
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
