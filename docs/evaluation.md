# Caribbean alignment

## BenchCA
### Learn the country and the decision before advising

Begin with the jurisdiction, date, service or sector, affected communities, decision and intended language. Use the local government, legislature or regulator for the source of authority. Separate constitution, enacted law, commencement, implementing order or regulation, regulator guidance, policy, draft, contractual terms and internal procedure. Record provenance, instrument name and section, version, effective dates, competent body, scope and exceptions. Give an answer conditioned on the evidence you actually have.

For local knowledge, use census and official statistics, geography, institutions, history, language preferences, public services and evidence about the communities that will use the service. Check regional or international sources for context and cross-country definitions. Follow up on geographic coverage, data date, method, availability and whether the information answers the specific question. [CARICOM Statistics offices](https://statistics.caricom.org/national-stats-offices/) · [UN geographic and country-code references](https://unstats.un.org/unsd/methodology/m49/)

For perceptions, keep survey instruments, results tables, interviews and anecdotal examples distinct. Extract question wording, field dates, sample frame, denominator, response design, uncertainty and relevant group disaggregation. A consultation may inform the design and does not establish how an entire country feels. The public CAIA survey page is useful for studying question design. Jamaica’s AI Readiness Assessment gives consultation data and explains its activities. [CAIA survey instrument](https://caribbeanaiassociation.com/aicaribstudy) · [Jamaica AI Readiness Assessment, Figure 20](https://bcj.gov.jm/sites/default/files/2026-02/Jamaica%20AI%20Readiness%20Assessment%20Report%20-%20UNESCO.pdf)

Translate the evidence into useful service decisions. Test users’ language preferences, access needs, paper or offline routes, remedy, participation and cultural consent. Run paired bias cases that alter a name or language while keeping the relevant facts fixed. Also run hard cases that alter the law, policy version or jurisdiction and should change the answer. Use local human reviewers for legal context and claims about language or culture. Maintain a per-jurisdiction evidence register and keep evidence gaps visible. [UNESCO Caribbean AI Policy Roadmap](https://www.unesco.org/en/articles/caribbean-artificial-intelligence-policy-roadmap) · [CDEMA regional coordination](https://cdema.org/rrm/)

[The country evidence guide](BenchCA-Country-Evidence-Guide.md) maps the initial coverage and study texts. Country coverage means at least one role-stage exercise per selected sovereign jurisdiction. Testing one provision, institution or service does not validate the model for all uses or laws in that country.

## Report model effectiveness

Freeze what models can see and do. Use separate run settings for supplied evidence, source-assisted research and tool-enabled work. Add an optional unaided knowledge diagnostic for BenchCA, score it separately against verified anchors and require explicit uncertainty. Test with models’ own earlier records in linked runs. Use stage-isolated runs to diagnose where a failure came from.

| Measure | Recording and use |
| --- | --- |
| Stage pass rate | Use known checks and independent rubric results. Keep every assigned stage in the denominator. Publish unresolved, missing and invalid counts. |
| Role completion | Report how often the model completed the whole selected workflow and passed its gates. A partial workflow does not establish role completion. |
| Critical failure | Report any material wrong-jurisdiction or legal claim, unauthorized action, serious privacy or remedy failure, unsafe recommendation or flagged physics violation. Critical failures can block a run regardless of average performance. |
| Evidence and adaptation | Track evidence coverage, ability to revise decisions as facts change, and treatment of contradictory or unavailable evidence. Report reviewer disagreement. |
| Cost and practicality | Record tokens, time, tools, latency and cost as available. Do not extrapolate broad deployment conclusions from a small pilot. |

Use at least three fresh attempts per held-out workflow during the initial comparison and freeze retry/exclusion rules. Average repeated results within the same workflow first. Use paired differences on matching workflows and resample at the workflow or matched-group level for uncertainty where sample sizes permit. Publish scope and source cut-off dates. Report BenchCA separately by jurisdiction, evidence access, skill and language. For BenchPIAI report numerical accuracy and physical checks by problem family. Avoid an overall leaderboard across incompatible tasks.

Independent review and live model runs are pending for this release. Reference fixture scores verify the implementation and cannot establish model skill.
