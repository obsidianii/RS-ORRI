<p align="center">
  <img src="assets/rs-orri.png" width="100" height="100" alt="RS-ORRI project logo, two open blue links">
</p>

<h1 align="center">Responsible Security ORRI Toolkit</h1>

**RS-ORRI 3.0.0** helps teams decide what they can share safely, with whom and under which conditions. It applies Open and Responsible Research and Innovation (ORRI) to papers, software documentation, data, models and demonstrations.

A volunteer may need a clear explanation of a research result. A reviewer may need more detail. A small organisation described in the material could be recognisable even without names. RS-ORRI helps a team hear those perspectives and justify different decisions for different copies.

[Quick start](docs/quick-start/RS-ORRI-Quick-Start.pdf) · [Playbook](toolkit/playbook/RS-ORRI-Playbook.pdf) · [Scoring workbook](toolkit/scoring/RS-ORRI-Scoring.xlsx) · [Worked example](examples/worked-example/Harbour.pdf) · [Licences](LICENSE)

## Download and start in five minutes

Download **RS-ORRI-Toolkit-v3.0.0.zip** from [Releases](https://github.com/obsidianii/RS-ORRI/releases) and extract it. On Windows, choose **Extract All**. You can also use the individual files linked below.

1. **Define the output.** Choose the exact copy, audience and benefit. Separate any sensitive appendix.
2. **Listen safely.** Identify who could be affected. Ask a question that can be answered without revealing sensitive details.
3. **Check a safeguard.** Rate impact and likelihood before and after the change. Verify the revised copy.
4. **Compare options.** Record all flags, the highest residual score, evidence, uncertainty and reasons.
5. **Arrange review.** Two different people, the ORRI Lead and Security Lead, must approve the same revision. Set a date and a trigger for reopening it.

Use the PDF copies on paper or edit the DOCX, XLSX and PPTX files in a compatible office suite. Keep completed records and working files in approved storage. The governance method requires no account, application or external service.

## Six records for a release decision

```mermaid
flowchart LR
  A[T01 Screen] --> B[T02 Map]
  B --> C[T03 Engage]
  C --> D[T05 Verify safeguards]
  D --> E[T04 Joint decision]
  E --> F[T06 Monitor or hold]
  F -->|Change or incident| A
```

| Record | Editable form | Reading copy |
| --- | --- | --- |
| T01 | [Pre-screen](templates/pre-screening/T01.docx) | [PDF](templates/pre-screening/T01.pdf) |
| T02 | [Stakeholder map](templates/stakeholder-mapping/T02.docx) | [PDF](templates/stakeholder-mapping/T02.pdf) |
| T03 | [Safe engagement plan](templates/safe-engagement/T03.docx) | [PDF](templates/safe-engagement/T03.pdf) |
| T04 | [Openness decision](templates/openness-decision/T04.docx) | [PDF](templates/openness-decision/T04.pdf) |
| T05 | [Mitigation checklist](templates/mitigation/T05.docx) | [PDF](templates/mitigation/T05.pdf) |
| T06 | [Monitoring log](templates/monitoring/T06.docx) | [PDF](templates/monitoring/T06.pdf) |

T05 precedes the final T04 decision because reviewers need evidence that safeguards work.

## Risk and human judgement

Multiply impact by likelihood, each a whole number from 1 to 5. Use the highest score after verified safeguards across harms affecting the same copy. Evaluate separate audiences separately. Keep every flag visible. A recommendation alone never permits distribution.

```mermaid
flowchart TD
  A[Record all risks and flags] --> B{Complete and verified?}
  B -->|No| C[Defer and retain any flags]
  B -->|Yes| D{Any red flag?}
  D -->|Yes| E[Restricted or Defer]
  D -->|No| F{Highest residual score}
  F -->|1 to 4| G[Open eligible]
  F -->|5 to 8| H[Controlled]
  F -->|9 to 25| E
  G --> J[Check rights and obtain joint review]
  H --> J
  E --> J
  C --> J
  J --> K[Record decision or continue hold]
```

| Decision | Required action |
| --- | --- |
| **Open** | Confirm rights and the exact files before releasing the approved copy. |
| **Controlled** | Limit recipients, purpose, duration and onward sharing. Confirm revocation. |
| **Restricted** | Retain access only for authorised people with a justified need. |
| **Defer** | Pause. Name the missing prerequisite, owner and next review. |

A red flag can include an unresolved vulnerability, sensitive operating information or material that could enable misuse. A change to the copy or audience invalidates prior approvals.

### Try the Harbour example

The fictional defensive module has two outputs. The general evaluation method scores **2 × 2 = 4** and is eligible for Open. Removing the internal appendix and using synthetic results reduces the technical notes from **4 × 3 = 12** to **3 × 2 = 6**. The notes warrant Controlled access for seven days. Introduce a flag and the reviewers must choose Restricted or Defer. No real pilot, signature or institutional adoption is represented.

[Editable example](examples/worked-example/Harbour.docx) · [Printable scoring guide](toolkit/scoring/RS-ORRI-Scoring-Workbook.pdf) · [Editable playbook](toolkit/playbook/RS-ORRI-Playbook.docx)

## Run a workshop or adopt the method

| Purpose | Material |
| --- | --- |
| Brief colleagues | [Factsheet](dissemination/factsheet/RS-ORRI-Factsheet.pdf) · [PowerPoint](dissemination/presentation/RS-ORRI-Briefing.pptx) · [Slides as PDF](dissemination/presentation/RS-ORRI-Briefing.pdf) |
| Facilitate a 120-minute session | [Agenda, exercises and feedback form](facilitator-kit/Facilitator-Kit.docx) · [Printable kit](facilitator-kit/Facilitator-Kit.pdf) |
| Set responsibilities | [Adoption checklist](toolkit/adoption/Adoption-Checklist.docx) |
| Keep the method current | [Changes](CHANGELOG.md) · [Suggest an improvement](CONTRIBUTING.md) |

Small businesses can add the decision to a release checklist. Researchers can separate a method from supporting data. Civil society organisations can invite confidential input through an intermediary. Public bodies can document how consultation changed a decision.

## Maintenance

For a local adoption, appoint a custodian and a deputy. Review the forms every six months and after any incident or material change. The project lead records feedback, the reason for each change and the version affected. Rehearse the example again before adopting a revision. Use the contribution and security routes below to reach OBSI.

## Verify a download

Obtain the expected digest through a separate trusted channel when possible. Compare the SHA-256 value in `SHA256SUMS` with the downloaded file. For example, in Windows PowerShell use the command below. On Linux use `sha256sum` and on macOS use `shasum -a 256` followed by the filename. A matching checksum detects changes relative to the list. It does not authenticate the publisher.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\RS-ORRI-Toolkit-v3.0.0.zip"
```

## Reuse, credit and support

OBSI dedicates its original toolkit content under [CC0 1.0 Universal](LICENSES/CC0-1.0.txt). You can copy, translate, adapt and redistribute it. Credit is appreciated and optional. Logos, emblems and third-party rights are excluded. See the [scope](LICENSE) and [acknowledgements](NOTICE).

Suggested citation

Obsidian Innovation Institute - Associação (2026). *Responsible Security ORRI Toolkit (RS-ORRI)*, version 3.0.0. See [CITATION.cff](CITATION.cff).

Read [CONTRIBUTING.md](CONTRIBUTING.md) to suggest improvements. Report sensitive concerns privately following [SECURITY.md](SECURITY.md). Keep real data, signed decisions and private evidence out of issues and contributions.

## Project and funding

<p><img src="assets/eu.png" width="300" alt="Funded by the European Union"> &nbsp; &nbsp; <img src="assets/grantee.png" width="144" alt="REINFORCING Grantee"> &nbsp; &nbsp; <img src="assets/obsidian.png" width="150" alt="Obsidian Innovation Institute"></p>

Obsidian Innovation Institute - Associação · REINFORCING 7th Open Call, 3rd Booster, Responsible Security · 1 May to 31 December 2026

[Project announcement](https://reinforcing.eu/news/meet-the-projects-funded-in-reinforcings-seventh-responsible-security-grant-round) · [REINFORCING One Stop Source](https://reinforcing.eu/oss-platform)

This project has received funding from the European Research Executive Agency (REA), under grant agreement number 101094435.

Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the REA. Neither the European Union nor the granting authority can be held responsible for them. The European Commission is not responsible for any use of this information.
