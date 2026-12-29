# AGENTS.md starter kit

A small, free template and two reusable skills for reviewing changes with a coding agent. All three files are plain Markdown. No installer or API key is needed.

[Download the ZIP](https://noninastudios.com/nonina-starter.zip) · [Walkthrough](https://noninastudios.com/agents-md-guide) · [Guía en castellano](https://noninastudios.com/es/guia-agents-md)

## Try it on one change

1. Read [AGENTS.md](starter/AGENTS.md). Merge the relevant lines into your repository instructions, keeping your existing conventions. Add your actual test command.
2. Open a new session. Paste the body of [change-plan](starter/change-plan/SKILL.md) and ask the agent to plan the fix below.
3. After the change, use [review-diff](starter/review-diff/SKILL.md) and check the reported test results against the actual output.

> Searching for "Parlo " misses a product that "Parlo" finds. Plan a regression test for trailing spaces and preserve the current behaviour for empty input. Show the plan before editing.

For [Codex](https://developers.openai.com/codex/skills/), you can also copy the two skill folders into `.agents/skills/` in your project. Check for existing skills with the same names first. Other tools may use different directories. Instructions alone cannot enforce permissions.

## En castellano

Combina las reglas que te sirvan con las de tu proyecto. Indica el comando real de pruebas. Usa **change-plan** antes de editar y **review-diff** para comprobar el resultado. Puedes pegar el contenido de cada habilidad directamente en la conversación.

## More from Noniná Studios

The free kit works independently. The [optional paid packs](https://noninastudios.com/packs?utm_source=github&utm_medium=referral&utm_campaign=starter) include additional templates, workflows and hooks.

[Noniná Studios](https://noninastudios.com/) · [Contact](mailto:hello@noninastudios.com)
