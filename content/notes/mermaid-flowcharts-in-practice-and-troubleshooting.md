---
title: Mermaid Flowcharts in Practice and Troubleshooting
topic: Markdown & Mermaid
tags: [mermaid, flowcharts, troubleshooting, live-editor, export]
date: 2026-12-21
---

# Mermaid Flowcharts in Practice and Troubleshooting

Mermaid flowcharts render in fenced `mermaid` blocks wherever the host enables Mermaid or a compatible extension. Keep the source next to the code or documentation so diagrams remain reviewable and editable.

Use [Mermaid Flowcharts](/content/notes/mermaid-flowcharts.md) as the starting reference.

## Where Mermaid renders

- **GitHub Markdown**: README files, issues, and pull requests support Mermaid blocks on current GitHub.
- **VS Code**: Built-in preview support varies by extension and environment; use a Mermaid preview extension when needed.
- **JetBrains Rider and other IDEs**: Support depends on the Markdown plugin or Mermaid extension.
- **Mermaid Live Editor**: `mermaid.live` is useful for drafting and sharing.
- **Documentation tools**: Support depends on the renderer and Mermaid version.
- **This site**: The package uses Mermaid 12.2.0 and switches themes with the site theme.

Where Mermaid is unsupported, export the diagram as SVG or PNG and preserve the Mermaid source alongside it.

## Recommended workflow

1. Draft the diagram in [Mermaid Live Editor](https://mermaid.live).
2. Copy it into a ```mermaid block.
3. Run `npm run build`.
4. Open the site and test both light and dark mode.
5. Commit the source; do not treat an exported image as the only source.

See [UML best practices](/content/notes/uml-best-practices-and-cheatsheet-notes.md) for source-control and diagram-review habits.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Syntax error in text` box | Unsupported keyword, quote, or bracket | Check the exact line, quotes, and shape syntax |
| Diagram appears as plain code | Host lacks Mermaid support or wrong fence language | Use ```mermaid and enable a Mermaid renderer |
| Unclosed bracket or quote | Missing `]`, `}`, `)`, or quote | Close the node label and test incrementally |
| Special character appears incorrectly | Label needs quoting or entity escaping | Wrap the label in quotes |
| Missing space or newline | Statements were joined incorrectly | Place each link on its own line |
| Reserved word or ID problem | ID is `end`, or starts with `o`/`x` near an arrow | Use a short descriptive ID |
| Unsupported shape or feature | Live Editor uses a newer Mermaid version | Remove it or use classic syntax and official docs |
| Subgraph direction ignored | External links override inner layout | Set overall direction or split the subgraph |
| Huge or tiny diagram | Too many nodes or site scaling | Split it and use scrolling/container controls |
| Text clipped in nodes | Label too long or HTML wrapping | Shorten text or use `<br/>` |
| Theme issue in dark mode | Hard-coded fill or low-contrast text | Use mid-tone fills or rely on the theme |

Read Mermaid's error location, then check the nearest declaration. In `Syntax error in text`, the parser may point a few lines before or after the real problem.

## Large diagrams

Keep ordinary diagrams at roughly 5 to 12 nodes. Split a large process by boundary or responsibility. Very large diagrams can hit Mermaid limits or become unreadable at default zoom.

The site container allows horizontal overflow and a maximum diagram height. It does not make a 30-node diagram easier to understand. Use subgraphs or separate linked pages instead.

## Interactivity

Mermaid supports links and callbacks, but hosts may disable JavaScript or security-sensitive features. Do not rely on interactive links for this site. Keep navigation in normal Markdown links.

## Exporting

Use SVG or PNG export from Mermaid Live Editor for presentations or tools that cannot render Mermaid. The `.mmd` or Mermaid block remains the source of truth, especially if labels or layout change.

A Mermaid CLI can generate SVG or PNG from text in a build or documentation workflow. Check [Mermaid CLI documentation](https://mermaid.js.org/config/mermaid-cli.html) rather than assuming one command works across versions.

## Mermaid versions

This project declares Mermaid `^12.2.0` in `package.json`, and the installed package is 12.2.0. A newer syntax in Mermaid Live Editor may not work on this site.

Check the installed version:

```text
npm ls mermaid
```

Before using a newer shape or directive, verify it against the official [Mermaid documentation](https://mermaid.js.org/) and test it in the real site.

## Practice

1. **Login flow**: add success, invalid password, and account locked branches.
2. **Loop algorithm**: draw a `while` loop that counts to 10.
3. **Which loop**: make a guide for `for`, `foreach`, `while`, and `do-while`.
4. **CI/CD pipeline**: show commit, build, test, approval, deploy, and rollback.
5. **Support ticket swimlanes**: separate customer, support agent, and system responsibilities.

Tip: start with the names and outcomes, then add shapes and arrows.

### Login solution

```mermaid
flowchart TD
    Start([Login]) --> Submit[Submit credentials]
    Submit --> Valid{Credentials valid?}
    Valid -->|No| Error[Show error]
    Error --> Submit
    Valid -->|Yes| Locked{Account locked?}
    Locked -->|Yes| Lock[Show locked message]
    Locked -->|No| Session[Create session]
    Session --> End([Dashboard])
    Lock --> End
```

### CI/CD solution

```mermaid
flowchart LR
    Commit[Commit] --> Build[Build]
    Build --> Test[Test]
    Test --> Passed{Tests pass?}
    Passed -->|No| Fix[Fix and commit]
    Fix --> Commit
    Passed -->|Yes| Approve{Approved?}
    Approve -->|No| Waiting[Wait for approval]
    Waiting --> Approve
    Approve -->|Yes| Deploy[Deploy]
    Deploy --> Monitor{Healthy?}
    Monitor -->|Yes| Live([Live])
    Monitor -->|No| Rollback[Rollback]
    Rollback --> Live
```

## Common mistakes

- Testing only in Mermaid Live Editor, not in the site.
- Treating an SVG as editable source.
- Leaving special characters unquoted.
- Making one diagram cover an entire system.

## Quick recap

- Use the Live Editor for drafting, then test in the site.
- Keep `.mmd` or Mermaid blocks beside the documentation.
- Read Mermaid errors from the nearest invalid line.
- Split large diagrams and avoid low-contrast styling.
- Export as SVG or PNG only as a secondary deliverable.
