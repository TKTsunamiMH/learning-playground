---
title: Mermaid Flowchart Styling and Themes
topic: Markdown & Mermaid
tags: [mermaid, flowcharts, styling, themes, accessibility]
date: 2026-12-21
---

# Mermaid Flowchart Styling and Themes

Use classes for reusable visual roles, not a large block of node-specific `style` statements. This site also switches Mermaid themes with the application light/dark mode, so hard-coded colors should be chosen carefully.

See [Mermaid Flowcharts](/content/notes/mermaid-flowcharts.md) for basic styling.

## Single nodes and links

Style one node with `style`:

```mermaid
flowchart LR
    A[Start] --> B[Process] --> C{Success?}
    C -->|Yes| D[Done]
    C -->|No| E[Error]
    style A fill:#d97706,stroke:#7c2d12,color:#111827
    style E fill:#7f1d1d,stroke:#450a0a,color:#ffffff
```

Useful properties include `fill`, `stroke`, `stroke-width`, `color`, and `stroke-dasharray`.

Style a link with `linkStyle` using its zero-based position in declaration order:

```text
linkStyle 2 stroke:#991b1b,stroke-width:3px,stroke-dasharray:5 5
```

Link indexes are fragile because inserting or reordering links changes the target. Give each link a class only through the installed Mermaid syntax is not a stable flowchart alternative, so prefer only a few short diagrams or add the style after reviewing the rendered result.

## Reusable classes

Define a class and apply it with `class` or `:::`:

```mermaid
flowchart TD
    A([Start]):::start --> B[Validate input]:::process
    B --> C{Valid?}:::decision
    C -->|Yes| D[Save order]:::process
    C -->|No| E[Show error]:::error

    classDef start fill:#7c2d12,stroke:#451a03,color:#ffffff
    classDef process fill:#b45309,stroke:#7c2d12,color:#111827
    classDef decision fill:#d97706,stroke:#92400e,color:#111827
    classDef error fill:#991b1b,stroke:#7f1d1d,color:#ffffff
```

`class A,B start` can apply a class to several IDs:

```text
class Start,Finish start
```

A `default` class styles nodes that have no explicit class:

```text
classDef default fill:#ffffff,stroke:#7c2d12,color:#2e0a0d
```

## Subgraphs and init directives

This site supports Mermaid init directives:

```text
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 35, "rankSpacing": 45}}}%%
```

Curves include `basis`, `linear`, `step`, and several other D3 curve names. Mermaid 12.2.0 exposes `nodeSpacing` and `rankSpacing` in flowchart configuration. Use spacing only after the default layout becomes crowded.

Subgraphs can be styled with `style SubgraphId` in some configurations, but class-based subgraph support varies. Keep subgraph styling simple and test it on both themes.

## Themes

| Theme | Visual character | Use |
|---|---|---|
| `default` | Brand-neutral light colors | Default light rendering |
| `neutral` | Low-saturation colors | Prints and presentations |
| `dark` | Dark surfaces and bright labels | Dark interfaces |
| `forest` | Green tones | Nature or environment examples |
| `base` | Configurable base colors | Custom `themeVariables` |

Set a theme with an init directive:

```text
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A --> B
```

With the `base` theme, these widely used variables are reliable starting points:

```text
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#fef3c7",
  "primaryTextColor": "#111827",
  "primaryBorderColor": "#92400e",
  "lineColor": "#7c2d12"
}}}%%
```

This site chooses the Mermaid `default` theme in light mode and `dark` theme in dark mode, then applies site-specific variables. See [Mermaid Introduction](/content/notes/mermaid-introduction.md).

Mid-tone fills such as amber or dark burgundy should use explicit text colors. White text on a pale fill or dark text on a dark fill can become unreadable. The safest approach is to rely on the site theme or test both modes.

## Before and after

Before:

```mermaid
flowchart LR
    A[Start] --> B[Validate] --> C{Valid?}
    C -->|Yes| D[Save]
    C -->|No| E[Error]
```

After:

```mermaid
flowchart LR
    A([Start]):::start --> B[Validate]:::process --> C{Valid?}:::decision
    C -->|Yes| D[Save]:::process
    C -->|No| E[Error]:::error

    classDef start fill:#7c2d12,stroke:#451a03,color:#ffffff
    classDef process fill:#b45309,stroke:#7c2d12,color:#111827
    classDef decision fill:#d97706,stroke:#92400e,color:#111827
    classDef error fill:#991b1b,stroke:#7f1d1d,color:#ffffff
```

## Accessibility

Do not use color alone. Use text labels and consistent shapes as well. Keep a short prose caption below important diagrams and place extra detail in the surrounding note.

Mermaid 12.2.0 supports `accTitle` and `accDescr` in some diagram types. For a flowchart, test this syntax first:

```text
accTitle: Order validation flow
accDescr: The order is validated, saved if valid, or returned as an error.
flowchart TD
    ...
```

Support and metadata placement can vary across Mermaid versions, so [Mermaid accessibility documentation](https://mermaid.js.org/config/accessibility.html) should be checked for the exact release.

## Common mistakes

- Replacing a meaning with color alone.
- Styling an ID that does not exist or an off-by-one link index.
- Using a pale fill with dark text in one mode and an unreadable fill in the other.
- Decorating every node instead of highlighting the few important states.

## Quick recap

- Prefer `classDef` and `:::` over repeated `style` lines.
- Count `linkStyle` links from zero, and expect indexes to be fragile.
- Use init directives only for well-supported options.
- The site switches Mermaid themes automatically.
- Test styled diagrams in both light and dark mode.
