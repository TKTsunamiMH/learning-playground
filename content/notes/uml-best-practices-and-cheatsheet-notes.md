---
title: UML Best Practices and Cheatsheet
topic: Software Design
tags: [uml, best-practices, cheatsheet, agile]
date: 2026-12-15
---

# UML Best Practices

Good UML is selective, consistent, and tied to a question or audience. The notation should help communication, not become documentation for documentation's sake.

## Choose the right diagram

| Question | Diagram |
|---|---|
| What are the parts and how are they related? | Class or component |
| What happens in what order? | Sequence |
| How does this process flow? | Activity |
| What states does this object go through? | State machine |
| What goals can users achieve? | Use case |
| How is the system deployed? | Deployment |
| What does the data look like? | ER |

```mermaid
flowchart TD
    Question{What question?}
    Question -->|Parts| Class[Class or component]
    Question -->|Order| Sequence[Sequence]
    Question -->|Process| Activity[Activity]
    Question -->|States| State[State machine]
    Question -->|User goals| UseCase[Use case]
    Question -->|Runtime| Deployment[Deployment]
    Question -->|Data| ER[ER]
```

## Good practices

- Give one diagram one purpose and a short title/caption.
- Use names that match code and domain language.
- Show only what matters to the audience.
- Keep diagrams next to code, such as a Markdown file in the repository.
- Store diagrams as text for version control where practical.
- Use Mermaid when GitHub or Markdown rendering is the requirement.
- Update diagrams together with code.
- Use notation consistently and add a legend when deviating.

## Team and career context

Agile teams often need fast sketches, architecture decision records, and focused C4 or sequence diagrams rather than complete specifications. A job or course may expect you to recognize UML notation, explain relationships, draw a class or sequence diagram, and convert it to C# or discuss lifecycle behavior. Interviews and exams usually reward clarity more than perfect UML edge cases.

## UML smells

- **Too big:** split into several focused views.
- **Too detailed:** hide private fields and framework callbacks.
- **Outdated:** update or remove it.
- **Audience-less:** name who should understand the diagram and why.
- **Mixed levels:** keep domain, design, and implementation details separate.

## Practice

1. **Library:** draw a class diagram for `Member`, `Book`, `Loan`, and `Reservation`.
2. **Login:** draw a sequence diagram for browser, API, auth service, and database.
3. **Order:** draw a state diagram for Created, Paid, Shipped, Delivered, and Cancelled.
4. **Registration:** draw an activity diagram with validation and email confirmation.
5. **Blog:** draw an ER diagram for `User`, `Post`, `Comment`, and `Tag`.

Start on paper, then create the smallest Mermaid version that communicates the idea.

### Library solution

```mermaid
classDiagram
    Member "1" --> "0..*" Loan : borrows
    Loan "1" --> "1" Book : refers to
    Member "1" --> "0..*" Reservation : makes
    Reservation "1" --> "1" Book : targets
    class Member {
        +string Name
    }
    class Book {
        +string Title
    }
    class Loan {
        +DateTime DueAt
    }
    class Reservation {
        +DateTime RequestedAt
    }
```

### Blog solution

```mermaid
erDiagram
    USER ||--o{ POST : writes
    POST ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    POST ||--o{ POST_TAG : tagged
    TAG ||--o{ POST_TAG : tags
```

## Learn more

- UML specification: Object Management Group (OMG) UML.
- Mermaid documentation.
- PlantUML documentation.
- C4 model: https://c4model.com/

## Common mistakes

- Building a complete design on a whiteboard and never maintaining it.
- Copying database columns into every class diagram.
- Choosing diagram notation because it looks impressive rather than because it answers a question.

## Quick recap

- One diagram should answer one question.
- Keep names consistent and diagrams close to code.
- Use text diagrams for review and version control.
- Replace outdated diagrams or remove them.
- Use UML as a communication tool, not as an end in itself.
