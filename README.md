<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" alt="Jelte Homminga: frontend and React Native engineer, accessibility, Claude Code" width="100%">
</picture>

# Hey, I'm Jelte

Frontend and React Native engineer. I build accessible, fast apps for European enterprise from Bali, with AI agents in the loop.

### What I work on

- **Accessibility**: WCAG 2.2 AA and the European Accessibility Act, on web and native. Keyboard, screen reader and focus fixes, from app code down to React Native itself.
- **Design systems**: component libraries, design tokens, Storybook, Figma-to-code fidelity.
- **Mobile**: React Native and Expo, EAS, OTA updates.
- **AI-assisted development**: Claude Code and agent skills across planning, coding, review and release.

### Right now

- Building the redesigned **My Luminus** app (Expo) and web portal for Luminus, a Belgian energy supplier, as a freelancer under [Stellar Web Development](https://stellar-web.dev).
- Sending small, well-tested fixes upstream to the libraries I use every day.

### Merged upstream

| Project | Fix | Ships in |
|---|---|---|
| [React Native](https://github.com/react/react-native/pull/59463) | `role="slider"` is adjustable for VoiceOver on iOS | 0.89 |
| [MUI X](https://github.com/mui/mui-x/pull/23991) | Tab reaches the date picker's day grid again | v9.19.0 |
| [react-native-css](https://github.com/nativewind/react-native-css/pull/609) | `transform-origin` compiles to `transformOrigin` (NativeWind v5) | next RC |
| [MUI codemod](https://github.com/mui/material-ui/pull/49574) | CLI starts again with yargs 18 | 9.6.0 |
| [Storybook for React Native](https://github.com/storybookjs/react-native/pull/953) | Works with react-native-url-polyfill v4 | v11.0.0 |

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./mui-keyboard-fix-still.png">
  <img src="./mui-keyboard-fix.webp" alt="Before and after: pressing Tab from Next month skipped the MUI X date grid, and now lands on the 11th." width="560">
</picture>

How I work on these: [How my fixes got into React Native and MUI](https://stellar-web.dev/blog/my-fixes-in-react-native-and-mui)

### Things I built

| Project | What |
|---|---|
| [figma-design-skills](https://github.com/jeltehomminga/figma-design-skills) | Claude Code skills that pull exact specs from Figma, then check the running web or mobile app matches them |
| [pr-clip](https://github.com/jeltehomminga/pr-clip) | Claude Code skill that renders before/after video clips of a pull request with Remotion |
| [stellar-web.dev](https://github.com/jeltehomminga/stellar-portfolio) | My site and blog. Next.js, Tailwind, dark mode |
| [CourtScout](https://github.com/jeltehomminga/v0-padel-club-availability) | Padel court finder for Bali, from v0 prototype to daily use |

<details>
<summary><b>Writing</b></summary>

- [How my fixes got into React Native and MUI](https://stellar-web.dev/blog/my-fixes-in-react-native-and-mui)
- [I let an AI agent film my pull requests](https://stellar-web.dev/blog/ai-video-studio-pr-clips)
- [Stop screenshotting Figma](https://stellar-web.dev/blog/figma-pixel-perfect-with-ai)
- [You might not need an MCP](https://stellar-web.dev/blog/you-might-not-need-an-mcp)

</details>

<details>
<summary><b>Stack</b></summary>

TypeScript · React · Next.js · React Native · Expo · Tailwind / NativeWind · Storybook · Testing Library · Jest · Cypress · Claude Code

</details>

---

[stellar-web.dev](https://stellar-web.dev) · [LinkedIn](https://www.linkedin.com/in/jeltehomminga) · Remote from Bali, working CET hours
