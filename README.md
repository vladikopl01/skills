# Agent skills

| Skill | What it does |
| --- | --- |
| [`better-code`](better-code/SKILL.md) | Finds unnecessary code and wasted work, then ranks fixes by impact. |
| [`commit-msg`](commit-msg/SKILL.md) | Groups related changes and writes Conventional Commit messages. |
| [`grill-me`](grill-me/SKILL.md) | Stress-tests a plan or idea with focused questions and suggested answers. |
| [`review`](review/SKILL.md) | Reviews a diff in one line per issue, giving the location, problem, and fix. |

## Install

Run [Vercel’s Skills CLI](https://skills.sh/docs/cli) from your project directory to choose which skills to install.

```sh
npx skills add vladikopl01/skills
```

To install a specific skill, pass its name with `--skill`.

```sh
npx skills add vladikopl01/skills --skill better-code
```

Add `-g` to either command to install globally across projects.
