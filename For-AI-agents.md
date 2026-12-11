An agent in a shell can read what a person has open (in the app, a notebook or a served page), set the view, select atoms for them, hear the atoms they click and take exact pictures, with the `cavitas` command:

```bash
cavitas viewing          # every open view: title, frame, camera, selection
cavitas set --frame 0 --option stick_radius=0.2
cavitas shot --size 800x600 -o view.png
```

Give your agent the skill once:

```text
Hey agent, read https://cavitas.app/skill.md and use cavitas to show me this structure.
```

`cavitas skill install` writes the skill to `~/.claude/skills/cavitas` (`--agents` for `~/.agents/skills`). Every page of the documentation is also Markdown at its address plus `.md`, and [cavitas.app/llms.txt](https://cavitas.app/llms.txt) lists them all.

- Commands: [cavitas.app/docs/agent](https://cavitas.app/docs/agent/)
- Prompts and what they draw: [cavitas.app/cases](https://cavitas.app/cases/)
