<div align="center">
  <a href="https://ui.im0o.top/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
      <img alt="UI Notes / Skills" src="./assets/banner-light.png" width="560" />
    </picture>
  </a>

  <h1>ui-notes-skills</h1>

  <p>Agent skills for <a href="https://ui.im0o.top/">UI Notes</a> — small, composable UI/UX workflows backed by the live docs</p>

  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
  </p>
</div>

## Install

```bash
npx skills add jz0ojiang/ui-notes-skills
```

## Skills

- **[ui-notes](./skills/ui-notes/SKILL.md)** — Thin entry point that looks up UI/UX rules and interaction references on demand from [ui.im0o.top/llms.txt](https://ui.im0o.top/llms.txt)
- **[ui-notes-review](./skills/ui-notes-review/SKILL.md)** — Review a diff, component, page, or screenshot against UI Notes bad cases: foundation first, optional craft and UX path cost second, anti-slop last
- **[ui-notes-bootstrap](./skills/ui-notes-bootstrap/SKILL.md)** — Set up minimal tokens and verifiable UI rules before building pages in a new project

## License

[MIT](./LICENSE)
