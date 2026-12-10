<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" alt="Nelcota logo" width="96" height="96">
  </picture>
  <h1>Nelcota</h1>
  <p>Reusable skills for coding agents that review web interfaces and work with TypeScript.</p>
  <p><a href="https://github.com/Nelcota/NelcotaSkills">Nelcota Skills</a> · <a href="https://github.com/orgs/Nelcota/repositories?type=public">Public repositories</a> · <a href="https://github.com/Nelcota/.github/blob/main/CONTRIBUTING.md">Contributing guide</a></p>
</div>

## Nelcota Skills

Give your coding agent a playbook for a specific task. The collection covers browser-based UI audits, responsive screen capture, and TypeScript implementation and review.

| Skill | Use it to |
| --- | --- |
| [Modern TypeScript](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-modern-typescript/SKILL.md) | Model types, validate input at runtime, and choose module and tooling settings. |
| [Gridlines](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-gridlines/SKILL.md) | Measure spacing and alignment in the browser and capture visual evidence. |
| [Design System Audit](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-design-system-audit/SKILL.md) | Trace spacing and component variants back to shared tokens and defaults. |
| [Cursor Audit](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-cursor-audit/SKILL.md) | Check cursor feedback on clickable controls, drag regions, and resize handles. |
| [Keyboard Audit](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-keyboard-audit/SKILL.md) | Check tab order, focus containment, Escape dismissal, and focus return in dialogs. |
| [Form Audit](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-form-audit/SKILL.md) | Check validation, preservation of entered data, and duplicate submissions. |
| [Screen Sheet](https://github.com/Nelcota/NelcotaSkills/blob/main/nelcota-screen-sheet/SKILL.md) | Capture screens at phone, tablet, and desktop sizes and assemble them into contact sheets. |

### Get started

Install the collection in your current project with the Skills CLI.

```sh
npx skills add Nelcota/NelcotaSkills
```

Choose your coding agent when prompted. In your next prompt, name the skill and point it at the screen or code you want to review.

> Use `nelcota-keyboard-audit` to check Tab order, Escape dismissal, and where focus returns when this dialog closes.

See the [installation guide](https://github.com/Nelcota/NelcotaSkills#quick-start) for single-skill, global, and manual installation.

## Contribute

Open an issue in the relevant repository to report a bug or propose an improvement. If you have a fix, send a pull request and describe how you verified it. The [contributing guide](https://github.com/Nelcota/.github/blob/main/CONTRIBUTING.md) covers the review process, and the [code of conduct](https://github.com/Nelcota/.github/blob/main/CODE_OF_CONDUCT.md) describes how we work together.

For questions, see the [support guide](https://github.com/Nelcota/.github/blob/main/SUPPORT.md). Report vulnerabilities privately through the channel in the [security policy](https://github.com/Nelcota/.github/blob/main/SECURITY.md).
