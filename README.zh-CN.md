<div align="center">
  <a href="https://ui.im0o.top/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
      <img alt="UI Notes / Skills" src="./assets/banner-light.png" width="560" />
    </picture>
  </a>

  <h1>ui-notes-skills</h1>

  <p><a href="https://ui.im0o.top/">UI Notes</a> 的 Agent 技能集，按需从线上文档拉取案例</p>

  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong>
  </p>
</div>

## 安装

```bash
npx skills add jz0ojiang/ui-notes-skills
```

## 技能列表

- **[ui-notes](./skills/ui-notes/SKILL.md)** — 轻量主入口与路由指引（`references/skill-guide.md`），写界面或查细节时从 [ui.im0o.top/llms.txt](https://ui.im0o.top/llms.txt) 按需检索案例
- **[ui-init](./skills/ui-init/SKILL.md)** — 新项目开工前定一套最小语义变量、尺度阶梯和可检查的 UI 规范
- **[ui-review](./skills/ui-review/SKILL.md)** — 按指定范围对照 UI Notes 的 bad case 审查：先查基础规范，再可选看细节打磨与组件用法，最后做去 AI 味终检
- **[ui-audit](./skills/ui-audit/SKILL.md)** — 在真实浏览器对整页套用骨架透视与眯眼模糊滤镜截图，排查留白、对齐、套壳与视觉重心
- **[make-ui-obvious](./skills/make-ui-obvious/SKILL.md)** — 独立于视觉风格的 UI/UX 底层可用性原则，围绕看得懂、说到做到与合身三道判据

## License

[MIT](./LICENSE)
