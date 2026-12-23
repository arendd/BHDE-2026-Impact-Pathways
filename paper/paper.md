---
title: 'Impact pathways for research data services & activities'
title_short: 'BH26DE: Impact Pathways'
tags:
  - impact assessment
  - research data management
  - impact pathways
  - de.NBI
  - ELIXIR Germany
authors:
  - name: Helena Schnitzer
    orcid: 0000-0002-6382-9452
    affiliation: "1, *"
    role: Conceptualization, Methodology, Data curation, Project administration, Writing – original draft, Writing – review & editing
  - name: Sophie Boße
    orcid: 0009-0002-6461-8291
    affiliation: 2
    role: Data curation, Writing – review & editing
  - name: Dominik Brilhaus
    orcid: 0000-0001-9021-3197
    affiliation: 3
    role: Data curation, Writing – review & editing
  - name: Dennis Psaroudakis
    orcid: 0000-0002-7521-798X
    affiliation: 4
    role: Software, Writing – original draft, Writing – review & editing
  - name: Elena Rey-Mazón
    orcid: 0000-0003-4813-5927
    affiliation: 5
    role: Data curation, Writing – review & editing
  - name: Anne Sennhenn
    orcid: 0009-0006-3814-8774
    affiliation: 6
    role: Data curation, Writing – review & editing
  - name: Daniel Wibberg
    orcid: 0000-0002-1331-4311
    affiliation: 1
    role: Data curation, Writing – review & editing
  - name: Sandra Zänkert
    orcid: 0000-0001-5386-0555
    affiliation: 2
    role: Data curation, Writing – review & editing
  - name: Daniel Arend
    orcid: 0000-0002-2455-5938
    affiliation: "7, *"
    role: Conceptualization, Methodology, Software, Data curation, Project administration, Writing – original draft, Writing – review & editing
affiliations:
  - name: Forschungszentrum Jülich GmbH, Jülich, Germany
    ror: 02nv7yv05
    index: 1
  - name: ZB MED – Information Centre for Life Sciences, Cologne, Germany
    ror: 0259fwx54
    index: 2
  - name: Cluster of Excellence on Plant Sciences (CEPLAS), Heinrich Heine University Düsseldorf, Düsseldorf, Germany
    ror: 034waa237
    index: 3
  - name: Martin Luther University Halle-Wittenberg, Halle (Saale), Germany
    ror: 05gqaka33
    index: 4
  - name: University of Kaiserslautern-Landau (RPTU), Germany
    ror: 01qrts582
    index: 5
  - name: Leibniz Institute for Agricultural Engineering and Bioeconomy (ATB), Potsdam, Germany
    ror: 04d62a771
    index: 6
  - name: Leibniz Institute of Plant Genetics and Crop Plant Research (IPK), Gatersleben, Germany
    ror: 02skbsp27
    index: 7
  - name: "Corresponding authors: Helena Schnitzer (h.schnitzer@fz-juelich.de), Daniel Arend (arendd@ipk-gatersleben.de)"
    index: "*"
date: 12 December 2026
cito-bibliography: paper.bib
event: BH26DE
biohackathon_name: "5th BioHackathon Germany"
biohackathon_url: "https://www.denbi.de/"
biohackathon_location: "Göttingen, Germany, 2026"
group: Project 09
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/arendd/BHDE-2026-Impact-Pathways
# Short author list for the footer (typically the first two authors):
authors_short: Helena Schnitzer \emph{et al.}
colorlinks: true
citecolor: linky
linkcolor: linky
urlcolor: linky
---

# Introduction

As part of the 5th BioHackathon Germany (Göttingen, 7–11 December 2026), organised by de.NBI & ELIXIR Germany, a reusable approach was developed to describe the impact of research data services and activities.

Research infrastructures provide repositories, databases, tools, training and community activities. Their impact is usually reported to stakeholders (e.g., funders, PIs, service providers, etc.) through key performance indicators (KPIs) such as participant numbers, downloads or citations.
However, the link between these activities and changes in research practice, policy or society often remains implicit, and is described differently across infrastructures. This makes impact claims difficult to compare and reuse.

The concept of impact pathways is to make this chain explicit: inputs enable activities, activities produce outputs, outputs lead to outcomes for users and partners, and outcomes contribute to long-term impacts. An impact pathway describes a contribution to change, either prospectively by outlining expected outcomes or retrospectively by assessing contributions to observed changes. Observing an outcome after an activity does not by itself demonstrate that the activity caused it. This distinction is important when interpreting impact claims and selecting appropriate indicators and evidence. Existing frameworks such as the ELIXIR Impact Toolkit [@usesMethodIn:DeRuyck2023] and the RI-PATHS guidebook [@usesMethodIn:Griniece2020] provide guidance on developing and interpreting such pathways. What is missing is a shared, machine-readable format in which pathways from different infrastructures can be collected, checked and reused.

The project aimed to (1) agree on a common structure for impact pathways across infrastructures, (2) turn it into a schema and a template that people can fill in, (3) collect real examples from the participating communities, and (4) support people in writing their own pathways with an AI-guided interview. Contributions came from de.NBI, ELIXIR, several NFDI consortia (among them FAIRagro, NFDI4BioDiversity, DataPLANT and Base4NFDI), regional research data management initiatives and the Cluster of Excellence CEPLAS.

# Background and Related Work

An impact pathway, also called a logic model or theory of change, describes how a service or activity is expected to bring about change. Its stages differ in how much the provider controls them: inputs, activities and outputs are within the provider's control, outcomes are within its influence, and impacts are beyond direct influence and depend on many other factors.

The ELIXIR Impact Toolkit [@citesAsAuthority:DeRuyck2023] provides guidance and training material for impact assessment in ELIXIR. It names nine impact areas, such as research efficiency, human capital, relationship capital and policy influence, and discusses the difference between claiming a contribution to an effect and attributing the effect to a single cause. The RI-PATHS guidebook [@citesAsAuthority:Griniece2020] introduces socio-economic impact assessment of research infrastructures for managers, funders and policy makers, describes typical pathways from infrastructure activities to wider effects, and helps with strategic choices such as when and why to assess impact.

Both resources explain how to think about impact, but leave the format of a single pathway open. In practice, pathways are written as slides, tables or narrative text, so indicators and evidence from one service cannot easily be found or reused for another.

# Project Design and Development Process 

Before the hackathon, the project leads drafted a first schema and filled it for three illustrative cases: a regular training course, a research data repository and a community working group. Walking the same chain through these cases showed two challenges, which were addressed during the hackathon project with real examples. Not all services and activities are alike: while a course may be assessed at specific points in time (e.g. before, during and after its delivery), a continuously operating repository may require ongoing monitoring and assessment over time, allowing impact to be observed as a time series. Outputs take different forms: they change people, create digital artifacts or build relationships.

This first schema draft was handed to the hackathon team as an Excel template at the start of the project and refined during the project. Every team member contributed to the project, bringing examples and experience from different research infrastructures, NFDI consortia, regional initiatives and scientific communities. Each team member filled in the template. The filled templates were then converted to YAML, checked against the schema and discussed with their authors. The examples were also reviewed together with the respective contributors to clarify their content and the relationship between entries. Problems found in the examples led directly to changes in the schema, for example, identifiers for every entry and an explicit link between indicators and evidence. Every change that made older files invalid came with a migration script, so earlier examples stayed valid. This iterative process allowed the schema to be tested and refined using practical use cases rather than relying exclusively on the initial illustrative examples.

In parallel, we developed the interview guide as an AI skill, a folder of instructions, reference files and scripts that a large language model loads when someone asks for help with an impact pathway. As an initial test of the AI skill, the project leads used it with Claude (Opus 5.5, Anthropic, 10th December 2026) to create two additional examples. Unlike the other examples, these were not written by people involved in the service but derived from published reports: Galaxy Europe from the Galaxy Sustainability Report [@citesAsDataSource:Jain2025] and UniProt from a case study and factsheet [@citesAsDataSource:Catalano2025]. The project leads then reviewed and corrected the AI-generated drafts. During the hackathon, we decided to work on an additional task, which was not initially intended. We decided to draft a graphical editor, which allows an even more user-friendly way to create impact pathways following the drafted schema.

# Results

## Impact Pathway Model and Schema Design

A pathway file based on the drafted schema has three main blocks, shown in grey in Figure 1. The `service_activity_metadata` block describes the service or activity, for example its title, type and target audience. The `assessment_context` block describes the purpose and context of the assessment, including the stakeholders involved or addressed. The `pathway` block contains the five stages: inputs, activities, outputs, outcomes and impacts. Indicators and evidence, shown in orange, can be added to every stage except inputs and are described in the next section.

Every stage needs at least one entry, so each example covers the whole chain. Entries are linked to the next stage with `contributes_to`; without a link, an entry counts as contributing to every entry of the next stage.

Services and activities also differ in how often they take place. The schema captures this through their classification. Users first select a broad `category`, such as training or data service, and then a more specific `type` within it, such as `regular_training_course` or `repository`. Each type, except `other`, has a predefined frequency (one-off, recurring or continuous), so users do not need to enter it: a `community_event` is one-off, a `regular_training_course` is recurring and a `repository` is continuous. All categories and types are described in the schema reference (`references/schema.md`) of the skill repository.

Outputs can also take different forms: each output lists one or more `output_kinds` (people, artifacts or relationships). Outcomes and impacts can optionally be assigned to one of the nine ELIXIR impact areas (`impact_area`).

![The impact pathway schema at a glance. Required fields are shown in bold. Every entry on a stage also has an `id`, and `contributes_to` links it to entries of the next stage. Conceptual illustration drafted using Claude Opus 5.5 on 10th December 2026 and subsequently modified and verified by the authors.](figures/schema_overview.png)

## Indicators and Evidence

An indicator states what is measured, for example the number of course participants. Evidence is the information that supports this measurement or shows the change in another way, for example a registration list or a case study. Both can be added to activities, outputs, outcomes and impacts (see Figure 1). They are optional because a pathway can already be drafted before it is decided how its effects will be measured; the interview nevertheless asks for them. However, the presence of an indicator or evidence does not in itself demonstrate that an outcome or impact has been achieved.

An **indicator** can be quantitative or qualitative and measures exactly one value in one unit. This rule came from the examples: combined indicators such as "number of participants and satisfaction" could not be linked to evidence in a clear way and were split.

An **evidence** entry describes what shows the change, where the data comes from and how it is collected. With `indicator_ref`, it can point to the indicators of the same entry for which it supplies data. This link is optional: we discussed whether evidence always needs an indicator and decided against it, because some effects are better shown by a description, such as a case study, than by a measured value. In the collected examples, 33 of the 186 evidence entries stand on their own.

Limitations appear on both objects: indicators are limited in what they can capture, evidences are limited due to weaknesses of the data source such as self-reporting or low response rates.

The complete list of fields is given in Appendix 1; the schema reference in the skill repository [@citesAsRecommendedReading:ImpactPathwayInterview2026] also describes the allowed values. The resulting schema has 58 fields: 20 are always required, 4 are required once their parent object is listed (for example, the name of an indicator), and 34 are optional. It is available as a machine-readable JSON file and as a human-readable reference with a one-line description for every field, type and allowed value.

## Template and Validation Scripts

The provided Excel template enables a user-friendly option to describe a pathway without prior technical knowledge (e.g. the schema and YAML file format). Python scripts convert a filled Excel template to YAML and back, migrate files written for an earlier state of the schema, and validate a file against the schema. Validation includes checks that every link and indicator reference point to an existing entry, and a warning when an indicator name seems to hold more than one value.

## Impact Pathway Examples

Ten impact pathways were collected and are valid against the schema. They cover six of the eight categories and all three frequencies. Together they hold 172 indicators and 186 pieces of evidence. 153 of the 186 evidence entries point to a specific indicator. The examples are (category and type in brackets):

## TODO FÜR ALLE : BITTE NUTZT DEN PATHWAY EDITOR UND PRÜFT NOCHMAL ALLE EURE PATHWAYS AUF FEHLER ODER FEHLENDE ATTRIBUTE ODER WAS AUCH IMMER. AM ENDE AKTUALISIERTE ICH DANN NOCHMAL DEN EDITOR UND DIE ZAHLEN HIER:

- BioHackathon Germany 2026 (community engagement: community event)
- CEPLAS adoption of a research data policy (coordination and policy: policy engagement)
- e!DAL-PGP repository (data service: repository)
- FAIRagro Ambassador Network (community engagement: network)
- FAIRagro FAIRness and Openness Commitment (coordination and policy: policy engagement)
- Metadata decision tree (training material: self learning material)
- FAIRagro modular training material (training material: teaching material)
- Summer school (training: regular training course)
- UniProt (data service: database)
- Galaxy Europe (software service: workflow platform)

The examples give a first picture of how pathways are written in practice. Most outputs are artifacts (27 of 39), and most outcomes describe a change in practice. Nearly all indicators are quantitative (158 of 172). The availability of data differs along the pathway: where it is stated, the data already exists for 59 of 84 evidence entries on activities and outputs, but only for 32 of 77 on outcomes and impacts. This suggests that infrastructures can already document what they do and produce, while evidence for the resulting changes still has to be collected.

## AI-guided Interview

The developed `impact-pathway-interview` [@citesAsRecommendedReading:ImpactPathwayInterview2026] skill for AI agents can interview a person about their service or activity and build a pathway from input to impact. It provides several flows, such as finding dedicated indicators for a service or suggesting concrete activities for a specific impact that should be reached. It asks one question at a time, explains each field in plain words, offers allowed values and its own suggestions as a numbered checklist with a machine-readable block that chat clients can render as checkboxes. It suggests indicators and evidence based on the collected examples, naming the example each suggestion comes from. The skill can also check a filled template or YAML file, or start from a desired impact and look for services that could achieve it.

## Interactive Editor

To further improve ease of use when working with impact pathways, an interactive editor was developed using Claude (Opus 5.5, Anthropic, 10th December 2026) to view and edit impact pathways (Figure 2) [@citesAsRecommendedReading:ImpactPathwayEditor2026]. Entries can be added and linked directly in the graph, while their fields, indicators and evidence can be edited in a side panel. The editor can import and export graphs as YAML files based on the developed schema and includes migrations for updating old YAML files that were created with previous schema versions. It also validates the impact pathway against the schema and displays errors, warnings and hints in a *Check* tab (Figure 3), which allows the user to navigate to the source of an issue by clicking on the respective message. The graph can be exported as a PNG or SVG image, for example for presentations. The image is an overview: it shows the entries, their links and the number of indicators and evidence entries, while the full details and the metadata are kept in the YAML file. The curated example cases from the BioHackathon are available in the editor as well and can be loaded from the *Examples…* menu at the top. A built-in user guide, opened with the *Help* button in the toolbar, gives a quick start, explains what an impact pathway is and how to avoid common mix-ups (for example, between outputs and outcomes or between indicators and evidence), and describes every field with its allowed values. Its field reference is generated from the schema, so it stays in line with the skill, and the guide also works offline. In addition, a *?* next to each field shows its description and the meaning of its allowed values.

![The Impact Pathway Editor with the summer school example. The graph shows the five stages from inputs to impacts; on the right, the *Overview* tab holds the basic information of the service or activity, with a *?* next to each field for its description.](figures/editor_overview.png)

![The *Check* tab of the Impact Pathway Editor lists errors, warnings and hints from validating a pathway. Clicking on a message leads to its source.](figures/editor_check.png){width=55%}

The editor also comes with a built-in LLM assistant which has the skill pre-loaded and can interact with the impact pathway in the editor in real time via tool calls, allowing users to create, review or improve impact pathways through a combination of LLM-assisted and manual interactions. Users can configure the LLM provider, model, maximum response length and thinking behavior. A deployment of the editor is hosted in the de.NBI Cloud [@linksTo:ImpactPathwayEditorDeNBI], with the de.NBI inference API [@linksTo:DeNBILLM] as the pre-configured LLM provider. Users can also provide their own API key for Anthropic or the GWDG Academic Cloud, use a local model via Ollama or LM Studio, or connect any other OpenAI-compatible LLM server. For users who prefer to interact with an LLM outside of the editor, a Copy & Paste mode is available (Figure 4). It copies the skill and the current impact pathway to the clipboard, to be pasted into an external LLM interface, and instructs the model there to include a YAML representation of the impact pathway in its response. The user can then paste the response back into the editor, which parses the YAML and updates the view.

![The Copy & Paste mode of the assistant works with any chat interface and needs no API key.](figures/editor_assistant.png){width=60%}

In addition to the hosted deployment, users can also self-host the editor or run it offline on their local computer without a backend. The repository of the editor [@citesAsRecommendedReading:ImpactPathwayEditor2026] generates on every release a Docker image, which can be configured with a custom LLM backend, and a fully self-contained HTML file, which can be downloaded and opened locally without any external dependencies. In the latter case, users need to provide an API key or a local model, or use the Copy & Paste mode. The latest release can also be used online without a provided assistant on GitHub Pages [@linksTo:ImpactPathwayEditorPages].

<!-- Die Abbildungen liegen als paper/figures/editor_overview.png, paper/figures/editor_check.png und paper/figures/editor_assistant.png im GitHub-Repo des Papers. -->

# Discussion

Here we report the iterative, hackathon-enabled collaboration on and conceptualization of impact pathways. For this, working with real examples early proved valuable. The examples exposed gaps that the illustrative cases had not: indicators that mixed several values, evidence that could not be tied to an indicator, texts cut off or split in the conversion, and fields left over from older template versions. Because every schema change came with a migration, examples did not have to be re-entered when the schema changed.

Both challenges could be turned into fields without extra work for the person filling in the template: the frequency follows from the type, and output kinds are a short list. Whether they help to compare pathways can only be judged with more examples. The current set leans towards FAIRagro and de.NBI (ELIXIR Germany), contains only one or two examples per category and none for support and consulting or the category `other`.

The examples provide an initial indication that a structure can be applied across different types of research data services and activities. The approach standardised the way pathways are described rather than prescribing the indicators that infrastructures should use. Different services and activities can therefore retain their individual characteristics and select indicators that are relevant to their own context.

The structured representation may also support impact planning, rather than only the retrospective description of existing services and activities. By documenting expected outputs, outcomes, indicators and evidences at an early stage, organisations can identify what they want to achieve, how they intend to assess progress and where additional data collection may be needed. The examples and editor provide an initial basis for this kind of application.

Several limitations remain. The examples are self-reported by the people who run the services and have not been reviewed by others. Many indicators are counts of activity or output, while outcomes and impacts are harder to measure and often rely on evidence that still has to be collected. An AI-guided interview adds its own risk: suggestions taken from other examples may not fit, which is why the skill names the source of every suggestion and does not present impact as proven.

<!-- TODO: Was hat aus eurer Sicht nicht funktioniert? Erfahrungen der Teilnehmenden mit Template und Chatbot. -->

# Conclusion and Outlook

The work presented here provides an initial foundation for describing impact pathways across research infrastructures and activities using a shared, machine-readable structure. The schema, real-world examples, templates, validation scripts, AI-guided interview and interactive editor support the creation, documentation and reuse of impact pathways.

Next steps include collecting more examples, especially for the categories not yet covered. One way to do this could be to invite research infrastructures, NFDI consortia and other research communities to contribute examples of their services and activities, for example as an issue or pull request in the skill repository [@citesAsRecommendedReading:ImpactPathwayInterview2026]. Such a call could be shared through existing networks, mailing lists and community events. Open questions include type-specific fields (e.g. course duration and format), as well as licensing conditions that clarify how submitted examples can be shared, published and reused, including how contributors should be acknowledged. A searchable knowledge base could provide a central collection of these examples, allowing users to search and filter impact pathways by infrastructure, service or activity type and use existing examples as a reference for developing their own pathways.

In addition, the approach could be further developed through documentation of its application and the development of an interactive decision tree to guide users through the creation of impact pathways. Identifying responsible contacts and exploring links to existing initiatives and relevant services, such as the ELIXIR Impact Toolkit and NFDI activities, could also support these efforts. These activities would build on the schema and the examples described here.

A topic not addressed during the week is how solid the causal chain of an impact pathway is. Drafts developed before the hackathon suggested that this differs by type: a contribution is easier to show for training, harder for repositories and hardest for community work. The current schema records neither the assumptions a pathway rests on nor how strong its causal claims are, so a pathway can look more certain than it is. A draft block for assumptions, a confidence level, enabling and confounding factors and the method used to check what would have happened without the service or activity exists, but is not part of the schema. Whether and in which form to add it is left for future work.

By providing a common structure rather than fixed indicators, the approach aims to make impact descriptions easier to compare, collect and reuse while preserving the specific characteristics of individual services and activities.

<!-- TODO: Konkrete Folgeaktivitäten, Ansprechpartner, ggf. Anbindung an ELIXIR Impact Toolkit oder NFDI. -->

## Use of generative AI

Claude (Opus 5.5, Anthropic, December 2026) was used to support this work: to refine the schema and the Excel template, to develop the AI skill, the accompanying scripts and the interactive editor, to check and format the collected examples and draft two of them, to create Figure 1, and to draft and edit parts of this manuscript. The initial schema draft was conceived by the project leads without AI, which was only used to prepare the material for it. All AI-generated content was reviewed and, where necessary, corrected by the authors, who take full responsibility for the final content.

## Acknowledgements

We thank the organisers of the 5th BioHackathon Germany, de.NBI & ELIXIR Germany, for hosting this event. We also thank all BioHackathon participants outside the author team who contributed their experience, examples and feedback to the project.

This work was funded by the Federal Government of Germany and the state of North Rhine-Westphalia (de.NBI - the German Network for Bioinformatics Infrastructure); by the German Research Foundation (DFG) within the project "Establishment of the National Research Data Infrastructure (NFDI)" in the consortia FAIRagro [@credits:FAIRagro] (project number 501899475), DataPLANT [@credits:DataPLANT] (project number 442077441) and Base4NFDI [@credits:Base4NFDI] (project numbers 521453681, 521460392, 521462155, 521463400, 521466146, 521471126, 521473512, 521474032, 521475185, 521476232); by the DFG within the Collaborative Research Centre SFB 1664 "Plant Proteoform Diversity – SNP2Prot" [@credits:SNP2Prot] (project number 514901783); and by the DFG under Germany's Excellence Strategy – EXC 2048/1 – project ID 390686111 (CEPLAS, Cluster of Excellence on Plant Sciences).

# References

```{=latex}
\AtEndDocument{%
```

# Appendices

## Appendix 1: Fields of the impact pathway schema

The tables list the fields of schema version 0.11 by block; fields shared by several stages are listed once. In addition, every file contains the required field `schema_version`. Fields marked "if used" are required once an evidence or indicator entry is listed.

Table: Fields of `service_activity_metadata`

| Field | Required | Description |
|:-----------------------|:---------|:----------------------------------------------------------|
| `title` | yes | Name of the service or activity, used as pathway title |
| `category` | yes | Broad category of the service or activity |
| `type` | yes | Specific type within the selected category |
| `description` | yes | What the service or activity provides or does |
| `target_audience` | yes | Who uses the service or takes part in the activity |
| `id` | yes | Unique identifier of the pathway |
| `language` | yes | Language the pathway is written in |
| `license` | no | Reuse licence of the pathway description |

Table: Fields of `assessment_context`

| Field | Required | Description |
|:-----------------------|:---------|:----------------------------------------------------------|
| `infrastructure` | no | Infrastructure or initiative it belongs to |
| `domain` | no | Research field in which it is used |
| `purpose` | no | Reasons for developing the pathway, main purpose first |
| `timing` | no | Before (`ex_ante`), during (`ongoing`) or after (`ex_post`) |
| `key_actors` | no | Who provides the service or carries out the activity |
| `stakeholders` | no | Groups interested in or affected by the impact |

Table: Fields of the stages in `pathway`

| Field | Used in | Required | Description |
|:--------------------|:--------------------|:---------|:-----------------------------------------|
| `id` | all stages | yes | Identifier of the entry |
| `description` | all stages | yes | Content of the entry |
| `contributes_to` | all except impacts | no | Linked entries of the next stage |
| `indicators` | all except inputs | no | Indicators that measure the entry |
| `evidence` | all except inputs | no | Evidence that supports the entry |
| `kind` | inputs | yes | Kind of resource, e.g. staff or funding |
| `output_kinds` | outputs | yes | People, artifacts or relationships |
| `change_in` | outcomes | no | Where the change shows, e.g. practice |
| `impact_area` | outcomes, impacts | no | One of the nine ELIXIR impact areas |
| `timeframe` | impacts | no | Short (< 1 year), mid (1–3 years), long (> 3 years) |

Table: Fields of each entry in `evidence`

| Field | Required | Description |
|:-----------------------|:---------|:----------------------------------------------------------|
| `indicator_ref` | no | Indicators that the evidence supplies data for |
| `description` | if used | What the evidence is and what it shows |
| `type` | no | Kind of evidence, e.g. statistics or case study |
| `link` | no | Where the evidence can be accessed |
| `data_source` | no | Source of the data |
| `collection_method` | no | How the data is collected |
| `availability` | no | Whether the data exists or still has to be collected |
| `limitations` | no | Limitations or possible biases of the data |
| `effort` | no | Effort needed to collect the data |

Table: Fields of each entry in `indicators`

| Field | Required | Description |
|:-----------------------|:---------|:----------------------------------------------------------|
| `id` | if used | Identifier that evidence refers to |
| `name` | if used | Name of the indicator, exactly one value with one unit |
| `type` | if used | Quantitative or qualitative |
| `unit` | no | Unit of a quantitative indicator |
| `limitations` | no | What the indicator does not capture |
| `catalog_ref` | no | Reference to an existing indicator catalogue |

```{=latex}
}
```
