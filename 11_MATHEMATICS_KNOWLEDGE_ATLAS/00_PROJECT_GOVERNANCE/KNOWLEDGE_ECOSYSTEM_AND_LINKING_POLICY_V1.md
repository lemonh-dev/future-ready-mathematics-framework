# Mathematics Knowledge Atlas — Knowledge Ecosystem and Linking Policy V1

**Project:** Mathematics Knowledge Atlas (MKA)  
**Parent Framework:** FUTURE-READY MATHEMATICS FRAMEWORK (FRMF)  
**Document ID:** MKA-GOV-04  
**Version:** V1  
**Status:** Proposed — pending project-owner approval  
**Document Type:** Knowledge Ecosystem Governance

---

## 1. Purpose

This policy defines how Mathematics Knowledge Atlas connects with external mathematical, educational, scientific and research resources. It governs external-resource records and ecosystem relationships only. Internal mathematical knowledge nodes, taxonomy, prerequisite relationships and their lifecycle are governed by Project Architecture V1. User-facing placement of external links is described in User Journey & Navigation Model V1.

MKA is designed to complement the existing knowledge ecosystem. It does not seek to replace, compete with or duplicate the core services of established educational platforms, universities, research organisations, publishers or knowledge projects.

The purpose of external linking is to help users discover relevant knowledge and continue their exploration through appropriate sources.

## 2. Core Principle

**Complement, Connect and Contribute.**

MKA should:
- Complement existing knowledge resources.
- Connect users to relevant external expertise and materials.
- Attribute sources and intellectual contributions.
- Support interoperability where practical.
- Contribute useful knowledge structures and connections to the wider ecosystem.

MKA should focus on navigation, relationships and discovery rather than attempting to own every resource it references.

## 3. Non-Competition Policy

MKA must not position itself as a replacement for:
- Universities and academic institutions.
- Schools and educational organisations.
- Mathematics teaching and learning platforms.
- Academic publishers and journals.
- Research repositories.
- Professional mathematical societies.
- Open knowledge initiatives.
- Existing mathematical knowledge maps and classification systems.

MKA may independently develop its own knowledge taxonomy, prerequisite model and navigation experience. However, it should avoid unnecessary duplication of existing resources when a reliable external source already fulfils that function.

Where useful, MKA should reference, contextualise and connect to those resources.

## 4. Types of External Connections

| Connection type | Purpose | Examples |
|---|---|---|
| Knowledge reference | Support definitions, classifications and explanations | Mathematical reference works |
| Learning resource | Help users study a topic | Open courses, lectures and textbooks |
| Research resource | Provide access to research papers and publications | Research repositories and journals |
| Institutional resource | Connect users to academic or professional organisations | Universities and mathematical societies |
| Tool and software | Enable mathematical exploration and computation | Computer algebra and visualisation tools |
| Data resource | Provide datasets for mathematical and scientific investigation | Open scientific datasets |
| Community resource | Support discussion and knowledge exchange | Mathematical communities and forums |
| Career and specialisation resource | Help users understand professional applications | Academic programme and professional information |

These categories describe link purposes, not endorsements.

## 5. External Resource Selection Criteria

Before adding an external resource, assess:

1. **Relevance:** Does it directly support the mathematical topic or navigation objective?
2. **Authority:** Is the publisher, institution, author or maintainer identifiable?
3. **Reliability:** Is the content sufficiently accurate and trustworthy for its intended use?
4. **Accessibility:** Can the intended audience access it?
5. **Currency:** Is the information maintained where currency matters?
6. **Transparency:** Are authorship, publication date and source information available?
7. **Rights:** Does linking, embedding or reusing the material comply with applicable permissions?
8. **Stability:** Is the resource likely to remain accessible?
9. **Audience suitability:** Is the content appropriate for the intended user and level?

A resource does not need to satisfy every criterion equally. Its limitations should be recorded when they materially affect its use.

## 6. External Resource Metadata

Each important external resource should have a structured record.

| Field | Description |
|---|---|
| Resource ID | Unique internal identifier |
| Resource title | Official title of the resource |
| Provider | Author, organisation or publisher |
| Resource type | Learning, research, institutional, tool, data or other category |
| URL | Canonical external link |
| Related knowledge nodes | MKA topics supported by the resource |
| Intended audience | Relevant user group or level |
| Language | Main language or languages |
| Access model | Open, registration required, subscription or restricted |
| Source date | Publication or update date, where available |
| Date checked | Most recent link and metadata review |
| Resource status | Proposed, In Review, Active, Needs Review, Unavailable or Archived |
| Relationship type | Reference, learning resource, research source, tool, etc. |
| Notes | Limitations, conditions or contextual information |

Only record information that has been verified or supplied by a reliable source.

## 7. Attribution and Intellectual Property

MKA must respect intellectual property rights.

- Identify the original author, institution or publisher where possible.
- Preserve source titles and original links.
- Do not imply that external content is owned by MKA.
- Do not reproduce copyrighted material without an appropriate legal basis or permission.
- Respect open licences and their attribution requirements.
- Distinguish original MKA descriptions from quoted or adapted external content.
- Do not remove attribution when linking to external work.
- Do not imply that a link constitutes endorsement by the external provider.

Linking to a resource does not automatically grant permission to copy, redistribute or modify its contents.

## 8. Relationship and Partnership Transparency

MKA must distinguish between the following:

### 8.1 External Reference
A resource is listed or linked for informational purposes. This does not imply a formal relationship.

### 8.2 Resource Recommendation
A resource is highlighted because it is relevant to a particular topic or user objective. This does not imply endorsement or partnership.

### 8.3 Community Contribution
An individual or organisation has contributed information, feedback or other material under clearly stated contribution conditions. The nature and scope of the contribution should be recorded.

### 8.4 Formal Collaboration
A collaboration exists only when the relevant parties have explicitly agreed to it.

MKA must not describe an organisation as a partner, collaborator or official supporter without appropriate confirmation.

## 9. Link Placement and User Experience

External links should appear where they are useful within the knowledge navigation experience.

Possible locations include:
- Topic and concept pages.
- Mathematical domain pages.
- Learning pathway pages.
- Specialisation pages.
- Research frontier pages.
- Related resources sections.
- Tool and dataset directories.

Each link should explain why it is relevant.

Avoid adding large collections of unrelated links merely to increase the apparent size of the resource directory.

Users should understand whether a link provides a definition, a learning experience, research evidence, a practical tool or institutional information.

## 10. Integration Principles

MKA should prefer linking and interoperability over unnecessary content duplication.

Where technically and legally feasible, consider:
- Stable identifiers.
- Standard metadata.
- Persistent URLs.
- Open data formats.
- Machine-readable knowledge structures.
- Citation and attribution metadata.
- Compatible classification systems.
- Documented APIs or export formats where available.

MKA may map external classifications to its own taxonomy. Such mappings must document the relationship and must not silently claim that two classification systems are identical.

## 11. External Link Review and Maintenance

External links require ongoing maintenance.

Recommended checks:
- Verify that the destination is accessible.
- Confirm that the resource remains relevant.
- Check whether the content has moved or been superseded.
- Review provider and publication metadata.
- Update the resource status.
- Remove or replace broken links when justified.
- Preserve historical references where they remain academically relevant.

A broken link should not automatically result in deletion of its associated knowledge node.

## 12. External Resource Status and Quality Assessment

Keep the operational status of an external resource separate from its quality assessment.

### 12.1 Resource status

Use the following status values in the resource record:

- **Proposed:** identified but not yet checked for inclusion.
- **In Review:** relevance, metadata, access and reliability are being checked.
- **Active:** approved for use and currently considered accessible and relevant.
- **Needs Review:** a material change, uncertainty or maintenance issue requires reassessment.
- **Unavailable:** the destination cannot currently be accessed or verified.
- **Archived:** no longer actively recommended, but retained for historical or reference value.

### 12.2 Quality assessment

Quality assessments may include:

- **Reviewed:** basic metadata and relevance have been checked and the review is recorded.
- **Trusted Source:** the provider and resource have been assessed as suitable for the stated purpose and context.

A resource may be Active without being labelled Trusted Source. `Reviewed` and `Trusted Source` are assessment labels, not resource lifecycle statuses. `Needs Review`, `Unavailable` and `Archived` describe resource status, not source quality.

These labels describe MKA's own process. They must not be presented as external accreditation or official institutional approval.

## 13. Conflicts of Interest and Commercial Transparency

If a resource has commercial, sponsorship or affiliate relationships relevant to its placement, these should be disclosed.

Recommendations should be based on relevance, quality and user value rather than undisclosed commercial incentives.

MKA should not give preferential visibility to a provider solely because of payment.

## 14. Contribution to the Wider Ecosystem

MKA may contribute value to the wider knowledge ecosystem through:
- Openly documented mathematical taxonomies.
- Clearly defined knowledge relationships.
- Prerequisite dependency records.
- Interdisciplinary knowledge maps.
- Curated discovery pathways.
- Corrections and improvements to its own published knowledge structures.
- Properly licensed data and metadata exports.

Contributions should be made under explicit licensing and governance conditions.

## 15. Scope and Limitations

MKA cannot guarantee that every external resource is permanently available, complete or universally suitable.

The responsibility for original content remains with its respective authors and providers.

MKA is responsible for accurately representing the resources it links to, maintaining its own metadata and communicating relevant limitations.

## 16. Governance

This policy is the authoritative MKA document for external resource discovery, linking, attribution, licensing considerations and ecosystem relationships. It does not govern the mathematical validity of internal knowledge nodes or prerequisite edges; those remain under Project Architecture V1 and the relevant content review process.

Changes require review by the MKA project owner.

Any proposed formal partnership, data-sharing arrangement, content reproduction agreement or commercial relationship must receive separate approval.

---

**End of Document**
