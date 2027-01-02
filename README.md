# Mermaid and LaTeX examples

Mermaid diagrams and LaTeX equations to copy into Markdown files. GitHub draws both, so you can preview them here.

- [Mermaid examples in one page](mermaid-examples.md)
- [12 flowchart examples](mermaid-flowchart-examples.md)
- [10 pie chart examples](mermaid-pie-chart-examples.md)
- [15 timeline examples](mermaid-timeline-examples.md)
- [LaTeX math examples](latex-examples.md)

## Mermaid diagrams

| Diagram | Type | Use it to | File |
|---|---|---|---|
| [Customer onboarding flow](mermaid-examples.md#1-customer-onboarding-flow) | Flowchart | Map the steps a new customer completes before using a product. | [.mmd](mermaid/01-customer-onboarding.mmd) |
| [Purchase approval workflow](mermaid-examples.md#2-purchase-approval-workflow) | Flowchart | Show how a purchase request moves through review and approval. | [.mmd](mermaid/02-purchase-approval.mmd) |
| [Bug triage decision tree](mermaid-examples.md#3-bug-triage-decision-tree) | Flowchart | Make the first response to a reported bug consistent. | [.mmd](mermaid/03-bug-triage.mmd) |
| [Content review and publishing process](mermaid-examples.md#4-content-review-and-publishing-process) | Flowchart | Document an editorial workflow with separate writing, review and publishing roles. | [.mmd](mermaid/04-content-publication.mmd) |
| [Continuous integration and release gates](mermaid-examples.md#5-continuous-integration-and-release-gates) | Flowchart | Show what must pass before a software change reaches production. | [.mmd](mermaid/05-ci-release.mmd) |
| [Data processing pipeline](mermaid-examples.md#6-data-processing-pipeline) | Flowchart | Explain how raw records become a reviewed dataset. | [.mmd](mermaid/06-data-processing.mmd) |
| [Small web application architecture](mermaid-examples.md#7-small-web-application-architecture) | Flowchart | Introduce the main components of a simple web app. | [.mmd](mermaid/07-web-architecture.mmd) |
| [Login request sequence](mermaid-examples.md#8-login-request-sequence) | Sequence | Explain successful and failed login responses. | [.mmd](mermaid/08-login-sequence.mmd) |
| [Checkout and payment confirmation](mermaid-examples.md#9-checkout-and-payment-confirmation) | Sequence | Show the order of checkout messages, including a declined payment. | [.mmd](mermaid/09-checkout-sequence.mmd) |
| [Document edit, save and preview](mermaid-examples.md#10-document-edit-save-and-preview) | Sequence | Explain how editing, saving and previewing a document relate. | [.mmd](mermaid/10-document-save.mmd) |
| [Webhook delivery attempts](mermaid-examples.md#11-webhook-delivery-attempts) | Sequence | Show an acknowledgement and a limited retry loop. | [.mmd](mermaid/11-webhook-delivery.mmd) |
| [Support request and engineering handoff](mermaid-examples.md#12-support-request-and-engineering-handoff) | Sequence | Show how a customer question becomes an engineering investigation. | [.mmd](mermaid/12-support-handoff.mmd) |
| [Document review states](mermaid-examples.md#13-document-review-states) | State | Track the allowed transitions between draft, review and published states. | [.mmd](mermaid/13-document-state.mmd) |
| [Subscription lifecycle](mermaid-examples.md#14-subscription-lifecycle) | State | Explain a simple trial and paid subscription model. | [.mmd](mermaid/14-subscription-state.mmd) |
| [File upload states](mermaid-examples.md#15-file-upload-states) | State | Separate uploading, processing, success and failure. | [.mmd](mermaid/15-upload-state.mmd) |
| [Projects and tasks data model](mermaid-examples.md#16-projects-and-tasks-data-model) | ER | Document how users, projects and tasks relate. | [.mmd](mermaid/16-project-data-model.mmd) |
| [Orders, products and line items](mermaid-examples.md#17-orders-products-and-line-items) | ER | Show why orders use separate line items instead of one product field. | [.mmd](mermaid/17-order-data-model.mmd) |
| [Research studies and interviews](mermaid-examples.md#18-research-studies-and-interviews) | ER | Organize studies, participants and interview records. | [.mmd](mermaid/18-research-data-model.mmd) |
| [Document and exporter classes](mermaid-examples.md#19-document-and-exporter-classes) | Class | Discuss one interface with several export implementations. | [.mmd](mermaid/19-document-classes.mmd) |
| [Notification service interfaces](mermaid-examples.md#20-notification-service-interfaces) | Class | Separate notification logic from delivery channels. | [.mmd](mermaid/20-notification-classes.mmd) |
| [Product pilot schedule](mermaid-examples.md#21-product-pilot-schedule) | Gantt | Show preparation, pilot sessions and a dated review milestone. | [.mmd](mermaid/21-product-pilot-schedule.mmd) |
| [Editorial production schedule](mermaid-examples.md#22-editorial-production-schedule) | Gantt | Plan research, writing and review before a publish date. | [.mmd](mermaid/22-content-calendar.mmd) |
| [Website migration plan](mermaid-examples.md#23-website-migration-plan) | Gantt | Show parallel preparation, a cutover and monitoring. | [.mmd](mermaid/23-website-migration.mmd) |
| [Product discovery mind map](mermaid-examples.md#24-product-discovery-mind-map) | Mind map | Organize questions before product research begins. | [.mmd](mermaid/24-product-discovery.mmd) |
| [Research report outline](mermaid-examples.md#25-research-report-outline) | Mind map | Plan a report before writing its sections. | [.mmd](mermaid/25-research-outline.mmd) |
| [Support request categories](mermaid-examples.md#26-support-request-categories) | Pie | Show how a sample of support requests splits by category. | [.mmd](mermaid/26-support-categories.mmd) |
| [Project budget allocation](mermaid-examples.md#27-project-budget-allocation) | Pie | Summarize how a fixed budget is allocated. | [.mmd](mermaid/27-project-budget.mmd) |
| [Customer onboarding journey](mermaid-examples.md#28-customer-onboarding-journey) | Journey | Show how a customer's experience changes across setup steps. | [.mmd](mermaid/28-customer-journey.mmd) |
| [Feature branch and release merge](mermaid-examples.md#29-feature-branch-and-release-merge) | Git graph | Explain a feature branch merged into main with a tagged release. | [.mmd](mermaid/29-feature-branch.mmd) |
| [Product roadmap timeline](mermaid-examples.md#30-product-roadmap-timeline) | Timeline | Communicate planned phases at a high level. | [.mmd](mermaid/30-product-roadmap.mmd) |

Example:

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Auth
    User->>App: Submit credentials
    App->>Auth: Validate credentials
    alt Valid credentials
        Auth-->>App: Session created
        App-->>User: Show dashboard
    else Invalid credentials
        Auth-->>App: Reject request
        App-->>User: Show error
    end
```

## LaTeX math

Inline math goes between single dollar signs, such as `$E = mc^2$`. A block goes between double dollar signs on their own lines. See the [LaTeX examples](latex-examples.md) for fractions, sums, matrices and aligned equations.

## Reuse

You can copy, change and reuse the examples, including for commercial work, without attribution. The names, dates and numbers are fictional.

## More

- [Mermaid diagrams in Markdown](https://markdific.com/docs/markdown/mermaid-diagrams/)
- [LaTeX math in Markdown](https://markdific.com/docs/markdown/latex-math/)
- [Flowchart](https://markdific.com/guides/mermaid-flowchart-examples/), [pie chart](https://markdific.com/guides/mermaid-pie-chart-examples/) and [timeline](https://markdific.com/guides/mermaid-timeline-examples/) guides
- [30 Mermaid diagram examples with previews](https://markdific.com/guides/mermaid-diagram-examples/)

Maintained by [Markdific](https://markdific.com/), a Markdown viewer and editor for Mac, Windows and Linux that draws Mermaid diagrams and LaTeX math.
