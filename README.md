# Business Documentation Skills

Claude skills by Rohith Surya for writing down how a business works, so anyone on the team can follow it and understand **why** each step is there. They work for any business, of any size.

## Skills

| Skill | What it does |
| --- | --- |
| [business-process-builder](skills/business-process-builder/SKILL.md) | Define, write down, change, measure, fix or review a business process, SOP, checklist, workflow or handover notes. Every process comes out in the same plain template, with anything it can't fill marked `<to confirm>` instead of guessed. Based on the booklet *Building Processes Your Team Can Follow*. |

## How to add them to Claude

### Option 1: add the whole collection (recommended)

In the Claude app, go to **Plugins > Add marketplace** and paste this repository's link:

```
https://github.com/finance-fundamentals/business-documentation-skills
```

Then install **business-documentation-skills** from it. Every skill in this repository comes with it, and new skills arrive when you update.

In Claude Code, run:

```
/plugin marketplace add finance-fundamentals/business-documentation-skills
/plugin install business-documentation-skills@business-documentation-skills
```

### Option 2: upload a single skill

1. Make a zip whose top-level folder holds the skill's `SKILL.md`, for example a `business-process-builder` folder with `SKILL.md` directly inside it. You can also use the plain `SKILL.md` file on its own.
2. In the Claude app, go to **Plugins > Add > Upload plugin** and pick the zip or the `SKILL.md`.
3. Switch it on, then ask Claude something like *"Help me write down our process for onboarding a new customer."*

## Adding a new skill

Make a new folder under `skills/`, named after the skill, with a `SKILL.md` inside it. The `name` in its frontmatter must match the folder name. Add a row to the table above. The plugin picks up every folder under `skills/` on its own, so the marketplace files don't need changing; raise the `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` so people get the update.

## Feedback

Ideas, questions or problems: feedback@financefundamentals.app, or open an issue in this repository.

## License

[MIT](LICENSE)
