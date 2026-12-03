# Appendix

## 1. Repository and Source Links

- **GitHub Repositories:** 
    - [Design Report Repository (this repo)](https://github.com/Shashank-Sathiya/Team-OMID-Senior-Design/tree/main)
    - [Existing Code Repository](https://github.com/OJ102/chemcrow-orchestrator/tree/shashank/langgraph-orchestration)

## 2. Design Document References

### Test Cases

- [Test Cases](test-cases.md)
- [Test Plan and Criteria](test-plan-and-criteria.md)

### Stories and Requirements

- [User Stories](stories.md)
- [Functional Requirements](requirements.md#Functional%20requirements)
- [Non-functional Requirements](requirements.md#Non-functional%20Requirements)
- [Constraints](constraints.md)
- [Assumptions and Open Questions](assumptions.md)

### Design Diagrams

- [System Architecture Diagram (D0)](03-User-Stories-and-Design-Diagrams.md#System%20Architecture%20Diagram%20(D0))
- [Data Flow & Revision Loop Diagram (D1)](03-User-Stories-and-Design-Diagrams.md#Data%20Flow%20&%20Revision%20Loop%20Diagram%20(D1))
- [Run Lifecycle and Recoverable Failures (D2-F1)](03-User-Stories-and-Design-Diagrams.md#Run%20Lifecycle%20and%20Recoverable%20Failures%20—%20Figure%20D2-F1)
- [Gate Decision Outcomes (D2-F2)](03-User-Stories-and-Design-Diagrams.md#Gate%20Decision%20Outcomes%20(D2-F2))
- [Persistence Dependencies (D2-F3)](03-User-Stories-and-Design-Diagrams.md#Persistence%20Dependencies%20(D2-F3))

### Specifications

- [Technology Stack](tech-stack.md)
- [API Endpoint](api-endpoint.md)
- [API Contract](api-contract.md)

## 3. Meeting Notes

Weekly check-ins started in Week 4 of the Fall 2026 Semester

- [Week 4](meetings/Week%204.pdf)
- [Week 5](meetings/Week%205.pdf)
- [Week 6](meetings/Week%206.pdf)
- [Week 7](meetings/Week%207.pdf)
- [Week 8](meetings/Week%208.pdf)
- [Week 9](meetings/Week%209.pdf)
- [Week 10](meetings/Week%2010.pdf)

## 4. Evidence of 45 Hours of Effort per Member

| Team Member | Target Minimum | Logged Hours (Placeholder) | Supporting Evidence Links / Artifacts |
| :--- | :--- | :--- | :--- |
| Kyle Russell | 45.0 hrs | `> **48.0 hrs**` | [Design Notebook](notebooks/russell_notebook.md) |
| Shashank Sathiyanarayanan | 45.0 hrs | `> **[INSERT HOURS]**` | `> **[INSERT EVIDENCE]**` |
| Jaxon Polo | 45.0 hrs | `> **[INSERT HOURS]**` | `> **[INSERT EVIDENCE]**` |
| Arleen Monteiro | 45.0 hrs | `> **[INSERT HOURS]**` | `> **[INSERT EVIDENCE]**` |
| Nyla Spencer | 45.0 hrs | `> **45.5 hrs**` | [Design Notebook](notebooks/spencer_notebook.md)|

## 5. Attribution

### 5.1 Citation Policy
- All external datasets, papers, tools, figures, and reused text are cited with a unique citation key.
- Each key appears in:
  1. a BibTeX entry in Section 5.2, and
  2. a usage row in Section 5.3.

### 5.2 Bibliography (BibTeX)

All referenced papers are listed as a BibTeX citation. 

```bibtex
@dataset{qiu2026opvdb,
  author    = {Qiu, Jiangjie},
  title     = {OPV-DB: a literature-mined organic photovoltaic device performance database},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.1.0},
  doi       = {10.5281/zenodo.22177960},
  url       = {https://doi.org/10.5281/zenodo.22177960}
}

@article{10.1021/acs.jcim.3c01250,
    author = {Heid, Esther and Greenman, Kevin P. and Chung, Yunsie and Li, Shih-Cheng and Graff, David E. and Vermeire, Florence H. and Wu, Haoyang and Green, William H. and McGill, Charles J.},
    title = {Chemprop: A Machine Learning Package for Chemical
Property Prediction},
    journal = {Journal of Chemical Information and Modeling},
    volume = {64},
    number = {1},
    pages = {9-17},
    year = {2024},
    month = {01},
    issn = {1549-9596},
    doi = {10.1021/acs.jcim.3c01250},
    url = {https://doi.org/10.1021/acs.jcim.3c01250},
    eprint = {https://pubs.acs.org/jcisd8/article-pdf/64/1/9/8910763/ci3c01250.pdf},
}

@article{10.1021/acs.jcim.5c02332,
    author = {Graff, David
E. and Morgan, Nathan K. and Burns, Jackson W. and Doner, Anna C. and Li, Brian and Li, Shih-Cheng and Manu, Joel and Menon, Angiras and Pang, Hao-Wei and Wu, Haoyang and Zalte, Akshat Shirish and Zheng, Jonathan W. and Coley, Connor W. and Green, William H. and Greenman, Kevin P.},
    title = {Chemprop v2: An
Efficient, Modular Machine Learning
Package for Chemical Property Prediction},
    journal = {Journal of Chemical Information and Modeling},
    volume = {66},
    number = {1},
    pages = {28-33},
    year = {2026},
    month = {01},
    issn = {1549-9596},
    doi = {10.1021/acs.jcim.5c02332},
    url = {https://doi.org/10.1021/acs.jcim.5c02332},
    eprint = {https://pubs.acs.org/jcisd8/article-pdf/66/1/28/63290340/ci5c02332.pdf},
}

@article{deng2026physics,
  title   = {Physics-Enhanced Deep Learning Optimized Semitransparent Organic Photovoltaics for Building-Integrated Sustainable Energy},
  author  = {Deng, Baozhong and Zhang, Xiaokai and Lu, Zhouyi and Lin, Zhengnan and Liu, Zixuan and Dai, Ye and L{\'e}v{\^e}que, Ga{\"e}tan and Grandidier, Bruno and Zhu, Furong and Leng, Tuo and Xu, Tao},
  journal = {Advanced Materials},
  year    = {2026},
  pages   = {e73762},
  doi     = {10.1002/adma.73762}
}

@article{forberich2024guidelines,
  title   = {Guidelines for Material Design in Semitransparent Organic Solar Cells},
  author  = {Forberich, Karen and Troisi, Alessandro and Liu, Chao and Wagner, Michael and Brabec, Christoph J. and Egelhaaf, Hans-Joachim},
  journal = {Advanced Functional Materials},
  volume  = {34},
  pages   = {2314116},
  year    = {2024},
  doi     = {10.1002/adfm.202314116}
}

@misc{bran2023chemcrow,
  title         = {ChemCrow: Augmenting large-language models with chemistry tools},
  author        = {Bran, Andres M and Cox, Sam and Schilter, Oliver and Baldassari, Carlo and White, Andrew D and Schwaller, Philippe},
  year          = {2023},
  eprint        = {2304.05376},
  archivePrefix = {arXiv},
  primaryClass  = {physics.chem-ph},
  doi           = {10.48550/arXiv.2304.05376}
}

@misc{lam2025cyclechemist,
  title         = {CycleChemist: A Dual-Pronged Machine Learning Framework for Organic Photovoltaic Discovery},
  author        = {Lam, Hou Hei and Qiu, Jiangjie and Hu, Xiuyuan and Li, Wentao and Zeng, Fankun and Fu, Siwei and Zhang, Hao and Wang, Xiaonan},
  year          = {2025},
  eprint        = {2511.19500},
  archivePrefix = {arXiv},
  primaryClass  = {cond-mat.mtrl-sci},
  doi           = {10.48550/arXiv.2511.19500}
}

@article{zhu2026efficiency,
  author  = {Zhu, Juan and Chen, Haiyang and Zhang, Rui and Zhu, Xiaozhang and Sun, Yanming and Gao, Feng and Li, Yongfang and Li, Yaowen},
  title   = {Efficiency, stability and scalable deployment of organic photovoltaics},
  journal = {Nature Reviews Clean Technology},
  year    = {2026},
  month   = jul,
  doi     = {10.1038/s44359-026-00202-0},
  url     = {https://doi.org/10.1038/s44359-026-00202-0}
}

@article{han2026pathways,
  author  = {Han, Jianhua and Xu, Han and Corzo, Daniel and Sharma, Anirudh and Baran, Derya},
  title   = {Pathways to commercially viable organic photovoltaic materials},
  journal = {Nature Materials},
  volume  = {25},
  pages   = {725--736},
  year    = {2026},
  month   = may,
  doi     = {10.1038/s41563-026-02501-0},
  url     = {https://doi.org/10.1038/s41563-026-02501-0}
}
```

### 5.3 Source-to-Usage Matrix
| Citation Key | Source Type | Used In (Section/File) | Purpose | License/Terms | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| qiu2026opvdb | Dataset | 02-Project-Description.md; planning/build-reuse.md; 05-ABET-Concerns-Essay.md | Baseline OPV training/evidence source and licensing reference | CC BY 4.0 (Zenodo record) | Version 1.1.0 DOI pinned |
| 10.1021/acs.jcim.3c01250 | Journal paper | specs/tech-stack.md; 02-Project-Description.md | Foundational reference for Chemprop framework and method context | ACS publisher terms | Supports C4 predictor rationale |
| 10.1021/acs.jcim.5c02332 | Journal paper | planning/build-reuse.md; specs/tech-stack.md | Current Chemprop v2 reference for modular architecture and expected capabilities | ACS publisher terms | Primary citation for v2-era implementation choice |
| deng2026physics | Journal paper | 02-Project-Description.md; 03-User-Stories-and-Design-Diagrams.md | Domain benchmark and target-property context (AVT/LUE/PCE tradeoffs) | Wiley publisher terms | Advanced Materials 2026 reference |
| forberich2024guidelines | Journal paper | 02-Project-Description.md; 03-User-Stories-and-Design-Diagrams.md | Material-design guidance for semitransparent OPV constraints and decision thresholds | Wiley publisher terms | Used as scientific design guidance |
| bran2023chemcrow | Preprint / tooling paper | planning/build-reuse.md; specs/tech-stack.md; old/Ethics_Statement.md | ChemCrow design-pattern reference for tool-augmented chemistry agents | arXiv terms; project code/license handled separately | Referenced as pattern only, not required runtime dependency |
| lam2025cyclechemist | Preprint / framework paper | 02-Project-Description.md; planning/build-reuse.md; specs/tech-stack.md | Reference for OPV-focused generation framework and comparison baseline | arXiv terms; implementation license tracked in build/reuse notes | CycleChemist/MatGPT comparison and compatibility planning |

### 5.4 Reused Artifacts and Media

There are currently no reused or otherwise repurposed artifacts within this project.

### 5.5 Tool and AI Assistance Disclosure 

> “Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course.”

| **Tool** | **Used by** | **Task** | **Column** | **How verified** |
| --- | --- | --- | --- | --- |
| ChatGPT / Codex | Shashank Sathiyanarayanan | Requested this draft, source inventory, history scan and PDF preparation. | Generally OK for drafting and tooling | Source checks documented. Member and component review pending. |
| ChatGPT / Codex | Shashank Sathiyanarayanan | Draft includes suggested consent/retention settings, access checks and license dispositions. | Not a substitute for assessed analysis | Team supplies independent reasoning and dated evidence before signing. |
| Google Gemini | Kyle Russell | Assistance building canonicalization script for the database | Generally OK for code assistance | Code was validated to see if it runs correctly, and judged by a sample of the database that was done by hand. |
| Pending | Shashank Sathiyanarayanan | Other uses, including earlier deliverables, require individual confirmation | Pending | Member to reconcile prior use and verification. |
| Claude (Anthropic) | Jaxon Polo | Checked the team's assignments against requirements and rubric. Assisted with drafting of revised versions with formatting fixes/suggestions. | Generally OK for drafting and tooling | Compared the revision against the team’s original to confirm nothing relevant changed and checked requirements coverage against the assignment text. The team revised any wording that needed it. The test design, thresholds, and rationale are the team’s own. |
| Claude (Anthropic) | Jaxon Polo | Code assistance for Generate and Validate scripts: boilerplate for functions and debugging. | Generally OK for code assistance | Read and understood all generated code. Confirmed it works as intended by passing unit tests. |
| Pending | Arleen Monteiro | Member response pending | Pending | Awaiting member verification. |
| Pending | Nyla Spencer | Member response pending | Pending | Awaiting member verification. |
