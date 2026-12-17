---
title: 'BH26DE report: Impact pathways for research data services (Arbeitstitel)'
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
    role: Software, Writing – review & editing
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
  - name: Forschungszentrum Jülich, Jülich, Germany
    ror: 02nv7yv05
    index: 1
  - name: ZB MED – Information Centre for Life Sciences, Cologne, Germany
    ror: 0259fwx54
    index: 2
  - name: Heinrich Heine University Düsseldorf, Düsseldorf, Germany
    ror: 024z2rq82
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
group: Project XX
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/arendd/BHDE-2026-Impact-Pathways
# Short author list for the footer (typically the first two authors):
authors_short: Helena Schnitzer \emph{et al.}
---

# Introduction

As part of the 5th BioHackathon Germany (Göttingen, 7–11 December 2026), organised by de.NBI & ELIXIR Germany, a reusable approach was developed to describe how research data services and activities contribute to impact.

Research infrastructures provide repositories, databases, tools, training and community activities. Their impact is usually reported through key performance indicators (KPIs) such as participant numbers, downloads or citations.
However, the link between these activities and changes in research practice, policy or society often remains implicit, and is described differently across infrastructures. This makes impact claims difficult to compare and reuse.

Impact pathways make this chain explicit: inputs feed activities, activities produce outputs, outputs lead to outcomes for users and partners, and outcomes contribute to long-term impacts. Frameworks such as the ELIXIR Impact Toolkit [@usesMethodIn:DeRuyck2023] and the RI-PATHS guidebook [@usesMethodIn:Griniece2020] describe how to build such pathways. What is missing is a shared, machine-readable format in which pathways from different infrastructures can be collected, checked and reused.

The project aimed to (1) agree on a common structure for impact pathways across infrastructures, (2) turn it into a schema and a template that people can fill in, (3) collect real examples from the participating communities, and (4) support people in writing their own pathways with an AI-guided interview. Contributions came from de.NBI, ELIXIR, several NFDI consortia (among them FAIRagro, NFDI4BioDiversity and DataPLANT), regional research data management initiatives and the Cluster of Excellence CEPLAS.

# Background and Related Work

An impact pathway, also called a logic model or theory of change, describes how a service or activity is expected to bring about change. Its stages differ in how much the provider controls them: inputs, activities and outputs are within the provider's control, outcomes are within its influence, and impacts are beyond direct influence and depend on many other factors.

An impact pathway describes an assumed contribution to change rather than proving a causal relationship. Observing an outcome after an activity does not by itself demonstrate that the activity caused it. This distinction is important when interpreting impact claims and selecting appropriate indicators and evidence.

The ELIXIR Impact Toolkit [@citesAsAuthority:DeRuyck2023] provides guidance and training material for impact assessment in ELIXIR. It names nine impact areas, such as research efficiency, human capital, relationship capital and policy influence, and discusses the difference between claiming a contribution to an effect and attributing the effect to a single cause. The RI-PATHS guidebook [@citesAsAuthority:Griniece2020] introduces socio-economic impact assessment of research infrastructures for managers, funders and policy makers, describes typical pathways from infrastructure activities to wider effects, and helps with strategic choices such as when and why to assess impact.

Both resources explain how to think about impact but leave the format of a single pathway open. In practice, pathways are written as slides, tables or narrative text, so indicators and evidence from one service cannot easily be found or reused for another.

# Approach and Methods
## Project Design and Development Process 

Before the hackathon, the project leads drafted a first schema and filled it for three illustrative cases: a regular training course, a research data repository and a community working group. Walking the same chain through these cases showed two challenges, which the week was meant to test with real examples. Not all services and activities are alike: a course is held once or on a schedule, while a repository runs continuously, so impact is measured either at a fixed date or as a time series. Outputs take different forms: they change people, create digital artifacts or build relationships.

This first draft was handed to participants as an Excel template at the start of the week and refined during the project. Nine people contributed to the project, bringing examples and experience from different research infrastructures, NFDI consortia, regional initiatives and scientific communities.

Participants filled the template with examples from their own work. Each filled template was converted to YAML, checked against the schema and discussed with its authors. The examples were also reviewed together with the respective contributors to clarify their content and the relationship between entries. Problems found in the examples led directly to changes in the schema, for example, identifiers for every entry and an explicit link between indicators and evidence. Every change that made older files invalid came with a migration script, so earlier examples stayed valid.

This iterative process allowed the schema to be tested and refined using practical use cases rather than relying exclusively on the initial illustrative examples.

In parallel, we developed the interview guide as an AI skill, a folder of instructions, reference files and scripts that a large language model loads when someone asks for help with an impact pathway.

## Impact Pathway Model and Schema Design

A pathway file has three blocks. `service_activity_metadata` describes the service or activity: title, category, type, description, target audience, and identifier, language and licence of the entry itself. `assessment_context` records the infrastructure, research domain, the purpose of the assessment, its timing (before, during or after the service or activity), the key actors and the stakeholder groups. `pathway` holds the five stages, each as a list of entries (Figure 1).

```mermaid
flowchart TB
    subgraph file["Impact pathway (one file per service or activity)"]
        direction LR
        meta["<span style='font-size:20px'><b>service_activity_metadata</b></span><br/><b>title</b><br/><b>category</b><br/><b>type</b><br/><b>description</b><br/><b>target_audience</b><br/><b>language</b><br/>license"]
        ctx["<span style='font-size:20px'><b>assessment_context</b></span><br/>infrastructure<br/>domain<br/>purpose<br/>timing<br/>key_actors<br/>stakeholders"]
    end

    subgraph pathway["pathway: at least one entry per stage"]
        direction LR
        IN["<span style='font-size:20px'><b>Inputs</b></span><br/><b>description</b><br/><b>kind</b>"] --> ACT["<span style='font-size:20px'><b>Activities</b></span><br/><b>description</b><br/>indicators<br/>evidence"]
        ACT --> OUT["<span style='font-size:20px'><b>Outputs</b></span><br/><b>description</b><br/><b>output_kinds</b><br/>indicators<br/>evidence"]
        OUT --> OC["<span style='font-size:20px'><b>Outcomes</b></span><br/><b>description</b><br/>change_in<br/>impact_area<br/>indicators<br/>evidence"]
        OC --> IM["<span style='font-size:20px'><b>Impacts</b></span><br/><b>description</b><br/>impact_area<br/>timeframe<br/>indicators<br/>evidence"]
    end

    subgraph measure["optional on activities, outputs, outcomes and impacts"]
        direction LR
        EV["<span style='font-size:20px'><b>Evidence</b></span><br/><b>description</b><br/>type<br/>link<br/>indicator_ref<br/>data_source<br/>collection_method<br/>availability<br/>effort<br/>limitations"] -- indicator_ref --> IND["<span style='font-size:20px'><b>Indicator</b></span><br/><b>name</b><br/><b>type</b><br/>unit<br/>limitations<br/>catalog_ref"]
    end

    file ~~~ pathway
    pathway -.-> measure

    classDef stage fill:#0B6E6D,stroke:#0B6E6D,color:#F6F5EF
    classDef block fill:#E4E6E1,stroke:#5C686D,color:#1F2D33
    classDef obj fill:#F6F5EF,stroke:#A85E1A,color:#1F2D33
    class IN,ACT,OUT,OC,IM stage
    class meta,ctx block
    class IND,EV obj
```

Figure: The impact pathway schema at a glance. Required fields are shown in bold. Every entry on a stage also has an `id`, and `contributes_to` links it to entries of the next stage.

Every stage needs at least one entry, so each example covers the whole chain. Entries are linked to the next stage with `contributes_to`; without a link, an entry counts as contributing to every entry of the next stage.

Both challenges are built into the schema. To capture the different rhythms, `category` is chosen first and `type` must belong to it. Each of the 24 types is assigned a fixed frequnecy (one-off, recurring or continuous), which is defined in the value list and does not need to be entered by users. For example, `regular_training_course` is recurring, `community_event` is one-off and `repository` is continuous. For the different forms of output, each output lists one or more `output_kinds`: people, artifacts or relationships. For outcomes and impacts, the schema also provides an optional field to assign them to one of the nine ELIXIR impact areas.

The complete list of fields with their descriptions and allowed values is available in the repository (https://github.com/IPK-BIT/impact-pathway-interview#schema-fields-version-011).

## Indicators and Evidence

Indicators and evidence are shared objects that can appear on activities, outputs, outcomes and impacts. Both are optional, so that pathways in an early state still fit, but the interview asks for them actively.

An **indicator** has an identifier, a name, a type (quantitative or qualitative), an optional unit, its limitations and an optional reference to an indicator catalogue. One indicator measures exactly one value in one unit. This rule came from the examples: combined indicators such as "number of participants and satisfaction" could not be linked to evidence in a clear way and were split.

An **evidence** entry describes what shows the change: its type (for example, statistics, survey result, case study or testimonial), a link, the data source, how the data is collected, whether it already exists or still has to be collected, the effort of collecting it and its limitations. With `indicator_ref`, evidence points to the indicators of the same entry it supplies data for. Evidence without such a reference stands on its own, for example, a case study on an outcome without indicators.

Limitations appear on both objects: on the indicator for what it cannot capture, and on the evidence for weaknesses of the data such as self-reporting or low response rates.

The distinction between indicators and evidence helps to make clear what is being measured and what information supports an assessment. However, the presence of an indicator or evidence does not in itself demonstrate that an outcome or impact has been achieved. 

# Results

## Impact Pathway Schema

The resulting schema has 58 fields: 20 are always required, 4 are required once their parent object is listed (for example, the name of an indicator), and 34 are optional. It is available as a machine-readable JSON file and as a human-readable reference with a one-line description for every field, type and allowed value.

## Template and Validation Scripts

An Excel template lets people fill in a pathway without knowing YAML. Python scripts convert a filled template to YAML and back, migrate files written for an earlier state of the schema, and validate a file against the schema. Validation includes checks that every link and indicator reference points to an existing entry, and a warning when an indicator name seems to hold more than one value.

## Impact Pathway Examples

Nine impact pathways were collected and are valid against the schema. They cover five of the eight categories and all three rhythms. Together they hold 143 indicators and 152 pieces of evidence. 128 of the 152 evidence entries point to a specific indicator. The examples are (category and type in brackets):

- BioHackathon Germany 2026 (community engagement: community event)
- Adoption of a research data policy (coordination and policy: policy engagement)
- e!DAL-PGP repository (data service: repository)
- FAIRagro Ambassador Network (community engagement: network)
- FAIRagro FAIRness and Openness Commitment (coordination and policy: policy engagement)
- Metadata decision tree (training material: self learning material)
- FAIRagro modular training material (training material: teaching material)
- Summer school (training: regular training course)
- UniProt (data service: database)

The examples give a first picture of how pathways are written in practice. Of 33 outputs, 22 are artifacts, 8 change people and 6 build relationships; three outputs have more than one kind. Changes in practice dominate the outcomes (24 of 44 values), followed by knowledge (9). The most frequent impact areas are research efficiency (13) and human capital (11). Nearly all indicators are quantitative (129 of 143). Of the evidence entries that state their availability, about half of the data already exists (65) and half still has to be collected (62). Existing data, logs and surveys are the main collection methods.

## AI-guided Interview

The Claude skill `impact-pathway-interview` (https://github.com/IPK-BIT/impact-pathway-interview) interviews a person about their service or activity and builds a pathway from input to impact. It asks one question at a time, explains each field in plain words, offers allowed values and its own suggestions as a numbered checklist with a machine-readable block that chat clients can render as checkboxes, and suggests indicators and evidence based on the collected examples, naming the example each suggestion comes from. The skill can also check a filled template or YAML file, or start from a desired impact and look for services that could achieve it.

## Interactive Editor

To further improve ease of use when working with impact pathways, an interactive editor was developed to view and edit impact pathways (Figure 2) [@citesAsRecommendedReading:ImpactPathwayEditor2026]. Entries can be added and linked directly in the graph, while their fields, indicators and evidence can be edited in a side panel. The editor can import and export graphs as YAML files based on the developed schema and includes migrations for updating old YAML files that were created with previous schema versions. It also validates the impact pathway against the schema and displays errors, warnings and hints in a *Check* tab (Figure 3), which allows the user to navigate to the source of an issue by clicking on the respective message. The graph visualisation can be exported in PNG or SVG format. The curated example cases from the BioHackathon are available in the editor as well and can be loaded from the *Examples…* menu at the top.

![The Impact Pathway Editor with the summer school example. The graph shows the five stages from inputs to impacts; the selected impact is edited in the side panel on the right.](figures/editor_overview.png)

The editor also comes with a built-in LLM assistant which has the skill pre-loaded and can interact with the impact pathway in the editor in real time via tool calls (Figure 3), allowing users to create, review or improve impact pathways through a combination of LLM-assisted and manual interactions. Users can configure the LLM provider, model, maximum response length and thinking behavior. A deployment of the editor is hosted in the de.NBI Cloud at https://scorpion.bi.denbi.de/impact-pathway/, with the de.NBI inference API (https://llm.bi.denbi.de/) as the pre-configured LLM provider. Users can also provide their own API key for Anthropic or the GWDG Academic Cloud, use a local model via Ollama or LM Studio, or connect any other OpenAI-compatible LLM server. For users who prefer to interact with an LLM outside of the editor, a Copy & Paste mode is available. It copies the skill and the current impact pathway to the clipboard, to be pasted into an external LLM interface, and instructs the model there to include a YAML representation of the impact pathway in its response. The user can then paste the response back into the editor, which parses the YAML and updates the view.

![Check tab and assistant of the Impact Pathway Editor. Left: errors, warnings and hints from validating the pathway. Right: the assistant offers outputs from the collected examples as options and adds the selected one to the graph via a tool call.](figures/editor_check_assistant.png)

In addition to the the hosted deployment, users can also self-host the editor or run it offline on their local computer without a backend. The repository at https://github.com/IPK-BIT/impact-pathway-editor generates on every release a Docker image, which can be configured with a custom LLM backend, and a fully self-contained HTML file, which can be downloaded and opened locally without any external dependencies. In the latter case, users need to provide an API key or a local model, or use the Copy & Paste mode. The latest release can also be used online without a provided assistant at https://ipk-bit.github.io/impact-pathway-editor/.

<!-- Die beiden Abbildungen liegen als paper/figures/editor_overview.png und paper/figures/editor_check_assistant.png im GitHub-Repo des Papers. -->

# Discussion

Working with real examples early proved valuable. The examples exposed gaps that the illustrative cases had not: indicators that mixed several values, evidence that could not be tied to an indicator, texts cut off or split in the conversion, and fields left over from older template versions. Because every schema change came with a migration, examples did not have to be re-entered when the schema changed.

Both challenges could be turned into fields without extra work for the person filling in the template: the rhythm follows from the type, and output kinds are a short list. Whether they help to compare pathways can only be judged with more examples. The current set leans towards FAIRagro and de.NBI (ELIXIR Germany), contains only one or two examples per category and none for software services, support and consulting or the type `other`.

The examples provide an initial indication that a strucure can be applied across different types of research data services and activities. The approach standardise the way pathways are described rather than prescribing the indicators that infrastructures should use. Different services and activities can therefore retain their individual characteristics and select indicators that are relevant to their own context.

The structured representation may also support impact planning, rather than only the retrospective descriptopn of existing services and activities. By documenting expected outputs, outcomes, indicators and evidence at an early stage, organisations can identify what they want to achieve, how they intend to assess progress and where additional data collection may be needed. The examples and editor provide an initial basis for this kind of application.

Several limitations remain. The examples are self-reported by the people who run the services and have not been reviewed by others. Many indicators are counts of activity or output, while outcomes and impacts are harder to measure and often rely on evidence that still has to be collected. An AI-guided interview adds its own risk: suggestions taken from other examples may not fit, which is why the skill names the source of every suggestion and does not present impact as proven.

<!-- TODO: Was hat aus eurer Sicht nicht funktioniert? Erfahrungen der Teilnehmenden mit Template und Chatbot. -->

# Conclusion and Outlook

The work presented here provides an initial foundation for describing impact pathways across research infrastructures and activities using a shared, machine-readable structure. The schema, real-world examples, templates, validation scripts, AI-guided interview and interactive editor support the creation, documentation and reuse of impact pathways.

Next steps include collecting more examples, especially for the categories not yet covered and addressing open questions such as type-specific fields (e.g. course duration and format), licensing and a searchable knowledge base. Further activities could include identifying responsible contacts and exploring links to existing initiatives and relevant services, such as the ELIXIR Impact Toolkit and NFDI activities. The work packages planned for documentation and application, an interactive decision tree and a knowledge base, build on the schema and the examples described here.

A topic not address during the week is how solid the causal chain of a pathway is. Drafts developed before the hackathon suggested that this differs by type: a contribution is easier to show for training, harder for repositories and hardest for community work. The current schema records neither the assumptions a pathway rests on nor how strong its causal claims are, so a pathway can look more certain than it is. A draft block for assumptions, a confidence level, enabling and confounding factors and the method used to check what would have happened without the service or activity exists, but is not part of the schema. Whether and in which form to add it is left for future work.

By providing a common structure rather than fixed indicators, the approach aims to make impact descriptions easier to compare, collect and reuse while ppreserving the specific characteristics of individual services and activities.

<!-- TODO: Konkrete Folgeaktivitäten, Ansprechpartner, ggf. Anbindung an ELIXIR Impact Toolkit oder NFDI. -->

## Acknowledgements

We thank the organisers of the 5th BioHackathon Germany, de.NBI & ELIXIR Germany, for hosting this event. This work was funded by the Federal Government of Germany and the county of North Rhine-Westphalia (de.NBI - the German Network for Bioinformatics Infrastructure); by the German Research Foundation (DFG) within the project "Establishment of the National Research Data Infrastructure (NFDI)" in the consortia FAIRagro (https://www.fairagro.net, project number 501899475) and DataPLANT (https://www.nfdi4plants.de, project number 442077441) and in Base4NFDI (https://base4nfdi.de, project numbers 521453681, 521460392, 521462155, 521463400, 521466146, 521471126, 521473512, 521474032, 521475185, 521476232); and by the DFG under Germany's Excellence Strategy – EXC 2048/1 – project ID 390686111 (CEPLAS, Cluster of Excellence on Plant Sciences).

# References

```{=latex}
\AtEndDocument{%
```

# Appendices

<!-- Optional. Alles hier erscheint nach den Referenzen. Vorschlag: vollständige Feldtabelle des Schemas aus der README. -->

```{=latex}
}
```
