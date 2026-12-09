# B03 — MVC and Layered Architecture

Vistula University · Team Project – IT · Lecturer Jakub Sitek  
Basic Track · English

## Authors and contributions

| Student | ID | GitHub username | Actual individual contribution and evidence |
|---|---|---|---|
| Maksym Romanovskyi | 71614 | vistula-team-project-71614 | Prepared half of the slides and co-produced the video. |
| Mykola Kuts | 71521 | vistula-team-project-71521 | Prepared half of the slides and co-produced the video. |

## Submission links

- Individual GitHub repository URL: https://github.com/vistula-team-project-71521/B03-MVC-Layered-Architecture
- Shared YouTube recording URL: https://youtu.be/nFw99xCRjQE
- Editable PowerPoint: [presentation.pptx](presentation.pptx)
- Shareable URL for the editable PowerPoint: https://github.com/vistula-team-project-71521/B03-MVC-Layered-Architecture/blob/main/presentation.pptx

## Learning objectives

- Describe the Model, View and Controller roles and distinguish classic GUI MVC from server-rendered web MVC.
- Trace a Java CRUD request from HTTP and controller binding through the service and repository to the response.
- Distinguish application layers from deployment tiers and explain open and closed layering.
- Identify where to place task rules and describe how HTML and JSON can share them.
- Use an example refactoring to explain the benefits and costs of an additional boundary.

## Video overview

The presentation covers:

- MVC: the roles of the Model, View, and Controller, with a web MVC example.
- Layered architecture: presentation, business logic, and data access.
- A Java CRUD walkthrough showing how a request moves through the controller, service, and repository.
- Design trade-offs and references.

## Supporting material

- [Narration script](narration/Narration_Script.docx) and [slide timing](narration/Slide_Timing.csv).
- [Architecture diagrams](doc/Architecture.md) for a request, the layering, and two presentation entry points.
- [Java CRUD walkthrough](examples/Java_Walkthrough.md) with annotated excerpts for controllers, DTOs, service, repository and a refactoring.
- [Sources and course documents](references/Sources.md).
- [Submission checklist](doc/Submission_Checklist.md).

The slides use a task manager as a theoretical example. Source excerpts describe behavior for the walkthrough. The repository includes no runnable application.

## Basic Track submission

The course requires a team recording of at least 40 minutes. Each student publishes a complete copy of the shared materials under their own course GitHub account, then submits that repository URL alongside the shared YouTube and editable PPTX URLs in Platon. All three links must be accessible to the lecturer. The submission deadline is **9 December 2026 at 23:59 Warsaw time**. [Presentation Repository Guide](https://vistula.devlabs.pl/grading/?doc=presentation-repository-guide)
