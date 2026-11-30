# GPOS v0.1
## Global Public Obligation Standard
## Estándar Global de Obligaciones Públicas

**Status / Estado:** Initial working specification / Especificación inicial de trabajo  
**Version / Versión:** 0.1  
**Date / Fecha:** 2026-11-30  
**Normative status:** Draft; not an adopted international standard  
**Estado normativo:** Borrador; no es un estándar internacional aprobado

> GPOS is a data and documentation standard. It does not replace national law, determine legal enforceability or establish that a breach has occurred.
>
> GPOS es un estándar de datos y documentación. No sustituye el derecho nacional, determina por sí mismo la exigibilidad jurídica ni establece que se haya producido un incumplimiento.

---

## 1. Purpose / Propósito

GPOS defines a common, jurisdiction-aware structure to identify, describe, classify, relate, version and document public obligations across countries, institutions and sectors.

GPOS define una estructura común y sensible a cada jurisdicción para identificar, describir, clasificar, relacionar, versionar y documentar obligaciones públicas en distintos países, instituciones y sectores.

The standard must be adaptable to different legal systems without assuming that legal categories or remedies are identical worldwide.

El estándar debe adaptarse a distintos sistemas jurídicos sin suponer que las categorías legales o los mecanismos de exigibilidad son idénticos en todo el mundo.

## 2. Core concept / Concepto central

A **Public Obligation** is a duty, responsibility or formal commitment attributable to a public institution or public authority, evidenced by an identifiable source and describable in terms of its subject, scope, conditions and required conduct or expected result.

Una **obligación pública** es un deber, responsabilidad o compromiso formal atribuible a una institución o autoridad pública, respaldado por una fuente identificable y describible en cuanto a su sujeto, alcance, condiciones y conducta requerida o resultado esperado.

This is an operational data definition, not a universal legal definition. Each record must identify the source and jurisdiction that give the obligation its character.

Esta es una definición operativa de datos, no una definición jurídica universal. Cada registro debe identificar la fuente y jurisdicción que determinan la naturaleza de la obligación.

## 3. Classification / Clasificación

The following categories are proposed as a cross-jurisdictional indexing vocabulary. They are not claims that every legal system recognizes identical categories.

| Code | English | Español | Classification note |
|---|---|---|---|
| CON | Constitutional | Constitucional | Duties or responsibilities grounded in constitutional provisions |
| LEG | Legislative / statutory | Legal o legislativa | Duties established by legislation |
| REG | Regulatory | Reglamentaria | Duties established by valid regulations or subordinate norms |
| CTR | Contractual | Contractual | Duties arising from public contracts or agreements; identify parties and terms |
| BUD | Budgetary | Presupuestaria | Budget authorizations, allocations or execution duties; do not assume an allocation guarantees a service outcome |
| JUD | Judicial | Judicial | Duties arising from court orders or judgments; identify addressee, scope and status |
| INT | International | Internacional | Treaty or other international commitments; distinguish binding treaties from non-binding instruments |
| ADM | Administrative | Administrativa | Duties arising from administrative acts, delegations or official procedures |
| POL | Policy / programmatic | De política pública o programática | Formal policy or program commitments; legal force must be separately assessed |

A single obligation may be linked to more than one source or category, but the record must preserve each source relationship and avoid collapsing different legal effects.

Una obligación puede vincularse con más de una fuente o categoría, pero el registro debe preservar cada relación y evitar confundir efectos jurídicos diferentes.

## 4. Minimum record / Registro mínimo

The following fields are proposed for the first data model. Requiredness should be finalized after test cases.

| Field | Meaning / Significado | Initial requirement |
|---|---|---|
| obligation_id | Persistent unique identifier / Identificador único persistente | Required |
| country_code | Country identifier, preferably ISO 3166-1 alpha-2 or alpha-3 | Required where applicable |
| jurisdiction_id | Jurisdiction in which the source applies | Required |
| title | Short descriptive title / Título descriptivo | Required |
| description | Plain-language summary, not a substitute for source text | Required |
| original_text | Exact relevant source text, with quotation boundaries | If available |
| obligation_category | Controlled category from section 3 | Required |
| source_id | Link to one or more source records | Required |
| source_locator | Article, section, clause, paragraph, page or dataset locator | Required where available |
| issuing_authority | Authority that issued or published the source | Required where identifiable |
| addressee_or_duty_bearer | Institution or actor to whom the duty is attributed | Pending verification allowed |
| beneficiaries_or_subjects | Persons, groups or entities protected or affected | If specified |
| required_conduct | Required action, service, omission or prohibition | Required |
| expected_outcome | Expected result, if the source specifies one | Optional |
| conditions | Conditions, eligibility rules or triggering events | If specified |
| temporal_scope | Effective date, deadline, periodicity, expiry or duration | If specified |
| territorial_scope | Geographic reach | Required where determinable |
| legal_status | Status of source and obligation, separately recorded | Required review field |
| enforceability_note | Jurisdiction-specific assessment; never inferred from category alone | Review required |
| indicators | Source-defined or proposed indicators, clearly distinguished | Optional |
| evidence_requirements | Evidence relevant to assessing implementation | To be defined |
| created_at | Record creation timestamp | Required |
| last_source_check | Date source was last checked | Required after validation |
| record_status | Lifecycle state from section 6 | Required |
| version | Record version | Required |

Unknown values must be explicitly represented as unknown, not yet researched or not applicable. They must not be fabricated or silently omitted where their absence affects interpretation.

Los valores desconocidos deben representarse expresamente como desconocidos, pendientes de investigación o no aplicables. No deben inventarse ni omitirse silenciosamente cuando su ausencia afecte la interpretación.

## 5. Separate concepts that must not be conflated / Conceptos que no deben confundirse

A GPOS record must distinguish:

1. **Source validity / Vigencia de la fuente:** whether the legal or documentary instrument remains in force.
2. **Provision status / Estado de la disposición:** whether the relevant article, clause or provision has been amended, repealed, suspended or interpreted.
3. **Obligation applicability / Aplicabilidad:** whether the obligation applies to the facts, persons, territory and period under examination.
4. **Duty-bearer competence / Competencia del obligado:** whether the institution has the legal authority or assigned responsibility.
5. **Enforceability / Exigibilidad:** whether a procedure or remedy exists to compel or review performance, under the applicable law.
6. **Implementation / Ejecución:** what actions or services were actually performed.
7. **Outcome / Resultado:** what changed for the intended population or public purpose.
8. **Evidence sufficiency / Suficiencia probatoria:** whether the available evidence supports a particular assessment.

A law can be in force while a provision has changed; a valid duty may not apply to every person or situation; a budget allocation does not itself prove service delivery; and an observed social need does not by itself prove which institution breached a duty.

Una ley puede estar vigente mientras una disposición ha cambiado; un deber válido no necesariamente se aplica a todas las personas o situaciones; una asignación presupuestaria no demuestra por sí misma la prestación de un servicio; y una necesidad social observada no demuestra por sí sola qué institución incumplió un deber.

## 6. Lifecycle / Ciclo de vida

Proposed record lifecycle:

| Code | State | Meaning |
|---|---|---|
| IDN | Identified / Identificada | Potential obligation located; not yet validated |
| INT | Interpreted / Interpretada | Source text and preliminary meaning extracted |
| VAL | Validated / Validada | Source, scope and classification reviewed |
| REG | Registered / Registrada | Structured record accepted into the registry |
| MON | Monitored / Monitoreada | New sources, evidence or changes tracked |
| REV | Under review / En revisión | Material change, dispute or correction being examined |
| ARC | Archived / Archivada | No longer current, retained for historical traceability |

Amended, repealed, expired, suspended or replaced obligations must retain their historical records and links to successor versions.

Las obligaciones modificadas, derogadas, vencidas, suspendidas o sustituidas deben conservar sus registros históricos y vínculos con las versiones sucesoras.

## 7. Assessment is separate from the obligation / La evaluación es independiente de la obligación

The existence and registration of an obligation must not be confused with an assessment of compliance.

La existencia y registro de una obligación no deben confundirse con la evaluación de su cumplimiento.

Proposed assessment labels:

| Code | English | Español | Meaning |
|---|---|---|---|
| NAS | Not assessed | No evaluada | No assessment has been made |
| ESI | Evidence insufficient | Evidencia insuficiente | Available evidence does not support a reliable conclusion |
| CSP | Compliance supported | Cumplimiento respaldado por evidencia | Evidence supports the specified aspect of compliance |
| NCD | Non-compliance documented | Incumplimiento documentado | Evidence supports a defined finding of non-compliance, subject to scope and review |
| DSP | Disputed | Controvertida | Material facts, source interpretation or assessment are disputed |

These labels are not criminal findings, declarations of guilt or substitutes for official determinations. The assessment must specify the exact obligation element examined, period, evidence, limitations and reviewer.

Estas etiquetas no son determinaciones penales, declaraciones de culpabilidad ni sustitutos de decisiones oficiales. La evaluación debe especificar el elemento exacto examinado, período, evidencia, limitaciones y revisor.

## 8. Responsibility relationships / Relaciones de responsabilidad

A public obligation may involve:
- A single duty-bearer.
- Multiple joint or concurrent duty-bearers.
- A lead institution and supporting institutions.
- Delegated or transferred functions.
- Different institutions at different stages or levels of government.

Each relationship must record:
- Institution identifier.
- Relationship type.
- Source or legal basis.
- Applicable period.
- Verification status.
- Reviewer and date.

Where competence is unclear or disputed, record it as unresolved. Do not infer exclusive responsibility from the fact that an institution is visible, politically prominent or geographically closest.

Cuando la competencia sea incierta o controvertida, debe registrarse como no resuelta. No se debe inferir responsabilidad exclusiva porque una institución sea visible, políticamente relevante o geográficamente cercana.

## 9. Source and evidence provenance / Procedencia de fuentes y evidencia

A source or evidence record should preserve, where available and lawful:
- Stable source identifier.
- Issuing or publishing body.
- Title and document type.
- Original URL or archival location.
- Publication, issuance and retrieval dates.
- Language and jurisdiction.
- Version, amendment or consolidation status.
- Relevant page, provision, paragraph, table or dataset locator.
- Original file or preserved copy, where lawful.
- Cryptographic hash for integrity checking where appropriate.
- Extraction method and any OCR or translation steps.
- Known limitations, contradictions and subsequent corrections.

A hash can help demonstrate that a stored file has not changed since hashing; it does not prove that the source was authentic, accurate or legally valid.

Un hash puede ayudar a demostrar que un archivo almacenado no ha cambiado desde su cálculo; no demuestra que la fuente fuera auténtica, exacta o jurídicamente válida.

## 10. AI assistance and human review / Asistencia de IA y revisión humana

AI may support discovery, OCR, extraction, translation, classification suggestions, entity matching, change detection and evidence search.

La IA puede apoyar el descubrimiento, OCR, extracción, traducción, sugerencias de clasificación, identificación de entidades, detección de cambios y búsqueda de evidencia.

For each AI-assisted operation, preserve where practicable:
- Input source and version.
- Operation performed.
- Model or tool identifier and version, if available.
- Output and timestamp.
- Human reviewer and decision.
- Corrections or rejected suggestions.

AI output is a research aid, not an authoritative legal interpretation. High-impact classifications and contested public assessments require qualified human review. Uncertainty must be visible.

La salida de IA es una ayuda de investigación, no una interpretación jurídica autorizada. Las clasificaciones de alto impacto y evaluaciones públicas controvertidas requieren revisión humana cualificada. La incertidumbre debe ser visible.

## 11. Demonstration case / Caso demostrativo

**Case ID:** GPA-CASE-001  
**Subject:** Rural access to safe water  
**Country:** Argentina  
**Initial reference area:** Santiago del Estero  
**Status:** Research pending; no finding of non-compliance

### Research question / Pregunta de investigación

Which public obligations concerning access to safe water apply to the selected rural communities, which institutions have relevant duties or competence, and what reliable evidence exists about implementation?

¿Qué obligaciones públicas relativas al acceso al agua segura se aplican a las comunidades rurales seleccionadas, qué instituciones tienen deberes o competencias pertinentes y qué evidencia fiable existe sobre su ejecución?

### Research tasks / Tareas de investigación

1. Identify applicable constitutional, statutory, regulatory, administrative and international sources.
2. Verify current text, amendments, jurisdiction and temporal applicability.
3. Identify competent institutions and the documentary basis for each role.
4. Determine the precise conduct, service or result required.
5. Identify relevant programs, budgets and contracts without treating them as proof of delivery.
6. Locate official statistics, service records, inspection reports and other relevant evidence.
7. Record evidence gaps and contradictory information.
8. Only then assess the specific obligation elements supported by evidence.

The existence of inadequate water access does not, by itself, establish a legal breach or identify the responsible institution. The case remains a research exercise until the legal and evidentiary requirements are met.

La existencia de carencias de acceso al agua no demuestra, por sí sola, un incumplimiento jurídico ni identifica a la institución responsable. El caso seguirá siendo una investigación hasta satisfacer los requisitos jurídicos y probatorios.

## 12. Validation criteria / Criterios de validación

Before GPOS advances beyond v0.1, it should be tested for:
- Accurate representation of different source types.
- Clear separation of obligation, commitment, competence, implementation and outcome.
- Ability to represent multiple institutions and shared responsibilities.
- Temporal changes and historical versions.
- Explicit unknown and disputed states.
- Bilingual equivalence without loss of legal nuance.
- Reproducible source and evidence references.
- Usability by non-specialists without concealing legal complexity.

## 13. Revision policy / Política de revisión

GPOS v0.1 is a draft specification. Changes must be versioned, justified and documented. The project should maintain a public change history and invite technical, legal, academic and civil-society review before claiming broader standardization.

GPOS v0.1 es una especificación preliminar. Las modificaciones deben versionarse, justificarse y documentarse. El proyecto debe mantener un historial público de cambios y solicitar revisión técnica, jurídica, académica y de sociedad civil antes de afirmar que existe una estandarización amplia.
