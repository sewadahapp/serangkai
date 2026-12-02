# Changelog


## v0.9.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.8.0...v0.9.0)

### 🚀 Enhancements

- **rangka:** Live data for interactive HTML rangka ([8a9ab1c](https://github.com/sewadahapp/serangkai/commit/8a9ab1c))
- **preview:** Allow HTML rangka to go full screen ([6bf143c](https://github.com/sewadahapp/serangkai/commit/6bf143c))
- **rangka-data:** Clear, duplicate, and a keyed bridge ([feb035d](https://github.com/sewadahapp/serangkai/commit/feb035d))

### 🔥 Performance

- **db:** Run local SQLite in WAL mode ([de2e3ac](https://github.com/sewadahapp/serangkai/commit/de2e3ac))

### 🩹 Fixes

- **rangka-data:** Enforce limits atomically and quiet missing reads ([43f1d87](https://github.com/sewadahapp/serangkai/commit/43f1d87))

### ✅ Tests

- **cloudflare:** Cover rangka data and its limits on local D1 ([a10e4fe](https://github.com/sewadahapp/serangkai/commit/a10e4fe))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.8.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.7.0...v0.8.0)

### 🚀 Enhancements

- **mcp:** Advertise server icons and website ([ca08036](https://github.com/sewadahapp/serangkai/commit/ca08036))
- **ui:** Quieter rangka top bar ([f6a0f6f](https://github.com/sewadahapp/serangkai/commit/f6a0f6f))
- **ui:** Flatter sidebar storage meter ([c61a933](https://github.com/sewadahapp/serangkai/commit/c61a933))

### 🩹 Fixes

- **rangka:** Let themed canvases use the full board width ([9c7bded](https://github.com/sewadahapp/serangkai/commit/9c7bded))
- **ui:** Keep the rangka back button ([f4049e3](https://github.com/sewadahapp/serangkai/commit/f4049e3))

### 📖 Documentation

- Restructure README and move reference material into docs/ ([a899e15](https://github.com/sewadahapp/serangkai/commit/a899e15))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.7.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.6.0...v0.7.0)

### 🚀 Enhancements

- **oauth:** Let owners and agents name each connection ([1e1e462](https://github.com/sewadahapp/serangkai/commit/1e1e462))
- **mcp:** Tell agents about canvas and app presentation modes ([c7f0c07](https://github.com/sewadahapp/serangkai/commit/c7f0c07))

### 🩹 Fixes

- **tokens:** Keep OAuth grants out of the API token list ([e0a6959](https://github.com/sewadahapp/serangkai/commit/e0a6959))
- **storage:** Stop Workers reporting a full zero-byte disk ([fdb4cda](https://github.com/sewadahapp/serangkai/commit/fdb4cda))
- **ui:** Show dates with month names instead of numbers ([6c5fa41](https://github.com/sewadahapp/serangkai/commit/6c5fa41))

### 📖 Documentation

- **deploy:** Deploy Cloudflare from a fork instead of the button ([1c929cc](https://github.com/sewadahapp/serangkai/commit/1c929cc))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.6.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.5.0...v0.6.0)

### 🚀 Enhancements

- Prototype fixed canvases for HTML rangka and bundles ([0b3e19b](https://github.com/sewadahapp/serangkai/commit/0b3e19b))
- Add direct canvas pan and zoom gestures ([f3d445b](https://github.com/sewadahapp/serangkai/commit/f3d445b))
- Float rangka canvas controls ([d7f4527](https://github.com/sewadahapp/serangkai/commit/d7f4527))

### 🩹 Fixes

- Use a borderless layout for rangka details ([e888fcf](https://github.com/sewadahapp/serangkai/commit/e888fcf))
- Fill the shared canvas reader height ([c7e1f9c](https://github.com/sewadahapp/serangkai/commit/c7e1f9c))
- Reveal canvases after fitting the preview ([437e3d6](https://github.com/sewadahapp/serangkai/commit/437e3d6))
- Resolve canvas preview review findings ([8e6287d](https://github.com/sewadahapp/serangkai/commit/8e6287d))
- Keep unresolved canvas previews hidden ([a06925f](https://github.com/sewadahapp/serangkai/commit/a06925f))

### 📖 Documentation

- **deploy:** Add Render one-click deploy blueprint ([171027d](https://github.com/sewadahapp/serangkai/commit/171027d))
- **deploy:** Clarify manual Render image updates ([f00635e](https://github.com/sewadahapp/serangkai/commit/f00635e))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.5.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.4.0...v0.5.0)

### 🚀 Enhancements

- **mcp:** Typed output schemas and structured content ([2b20f32](https://github.com/sewadahapp/serangkai/commit/2b20f32))
- **versions:** Delete, clear, and auto-prune version history ([46587d9](https://github.com/sewadahapp/serangkai/commit/46587d9))
- **versions:** Polish the history list ([e079085](https://github.com/sewadahapp/serangkai/commit/e079085))
- **brand:** Replace the S badge with the Rangka mark ([8aafd73](https://github.com/sewadahapp/serangkai/commit/8aafd73))
- **theme:** Make porcelain the default palette ([5196902](https://github.com/sewadahapp/serangkai/commit/5196902))

### 📖 Documentation

- Add contributing guide and sharpen README intro ([#10](https://github.com/sewadahapp/serangkai/pull/10))
- Sharpen positioning without product comparisons ([26981e4](https://github.com/sewadahapp/serangkai/commit/26981e4))
- Clarify local and pull request checks ([59f40be](https://github.com/sewadahapp/serangkai/commit/59f40be))
- Link the updated Serangkai walkthrough ([6f3ffc9](https://github.com/sewadahapp/serangkai/commit/6f3ffc9))

### ✅ Tests

- **browser:** Follow the new history rows and cover version delete ([7d2ddae](https://github.com/sewadahapp/serangkai/commit/7d2ddae))
- **browser:** Close the history panel with its Close button ([bd18eac](https://github.com/sewadahapp/serangkai/commit/bd18eac))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.4.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.3.0...v0.4.0)

### 🚀 Enhancements

- **ui:** Redesign workspace, sidebar, and agents page ([395115a](https://github.com/sewadahapp/serangkai/commit/395115a))
- **ui:** Redesign settings as section cards ([38606b3](https://github.com/sewadahapp/serangkai/commit/38606b3))
- **ui:** Add command palette and sidebar edge toggle ([1b882b9](https://github.com/sewadahapp/serangkai/commit/1b882b9))
- **share:** Slimmer header and footer on shared pages ([6a790da](https://github.com/sewadahapp/serangkai/commit/6a790da))
- **storage:** Track usage and enforce storage limits ([9fd9ce5](https://github.com/sewadahapp/serangkai/commit/9fd9ce5))
- **ui:** Storage meter in sidebar and settings ([961adc0](https://github.com/sewadahapp/serangkai/commit/961adc0))
- **rangka:** Folder trail, actions menu and editor properties ([51ffc26](https://github.com/sewadahapp/serangkai/commit/51ffc26))
- **bundles:** Upload rules and working private bundles ([42d4c26](https://github.com/sewadahapp/serangkai/commit/42d4c26))
- **workspace:** Edit text rangka from the list menu ([4f0d2e0](https://github.com/sewadahapp/serangkai/commit/4f0d2e0))
- **palette:** Search all rangka from the command palette ([7d1e6fc](https://github.com/sewadahapp/serangkai/commit/7d1e6fc))

### 🩹 Fixes

- **bundles:** Token read scope and stricter entry names ([e786962](https://github.com/sewadahapp/serangkai/commit/e786962))

### ✅ Tests

- **ci:** Run shell and storage suites, cover Workers ([5daa29b](https://github.com/sewadahapp/serangkai/commit/5daa29b))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.3.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.2.0...v0.3.0)

### 🚀 Enhancements

- **auth:** Drop server credential hint from the login page ([16d6d09](https://github.com/sewadahapp/serangkai/commit/16d6d09))

### 🩹 Fixes

- **preview:** Stop owner HTML preview from scrolling ([f264ace](https://github.com/sewadahapp/serangkai/commit/f264ace))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.2.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.1.0...v0.2.0)

### 🚀 Enhancements

- **db:** Add Turso libSQL compatibility ([d03b60d](https://github.com/sewadahapp/serangkai/commit/d03b60d))
- **deploy:** Add Cloudflare Turso one-click template ([3979db0](https://github.com/sewadahapp/serangkai/commit/3979db0))
- **deploy:** Unify provider selection behind one chooser ([b1aceed](https://github.com/sewadahapp/serangkai/commit/b1aceed))

### 🩹 Fixes

- **markdown:** Restore Selaras block rhythm ([122732f](https://github.com/sewadahapp/serangkai/commit/122732f))
- **share:** Give HTML one scrollbar ([3544568](https://github.com/sewadahapp/serangkai/commit/3544568))

### 📖 Documentation

- Add Serangkai demo video to README ([fd680df](https://github.com/sewadahapp/serangkai/commit/fd680df))

### 🏡 Chore

- **test:** Tidy Turso adapter test formatting ([b338522](https://github.com/sewadahapp/serangkai/commit/b338522))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.1.0

[compare changes](https://github.com/sewadahapp/serangkai/compare/v0.0.1...v0.1.0)

### 🚀 Enhancements

- **workspace:** Improve browsing and creation ([5c43a24](https://github.com/sewadahapp/serangkai/commit/5c43a24))
- Improve agent and artifact pages ([3332488](https://github.com/sewadahapp/serangkai/commit/3332488))
- **ui:** Introduce workspace-first layout ([7cb5d52](https://github.com/sewadahapp/serangkai/commit/7cb5d52))
- Rename artifacts to rangka ([7d3683f](https://github.com/sewadahapp/serangkai/commit/7d3683f))
- **ui:** Integrate rangka editors into workspace ([f26c363](https://github.com/sewadahapp/serangkai/commit/f26c363))
- **ui:** Add persistent folder tree navigation ([1f8883c](https://github.com/sewadahapp/serangkai/commit/1f8883c))
- **ui:** Simplify agent setup and improve theme highlights ([3f5c644](https://github.com/sewadahapp/serangkai/commit/3f5c644))
- **ui:** Redesign settings and theme previews ([45ebccb](https://github.com/sewadahapp/serangkai/commit/45ebccb))
- **ui:** Add subtle Selaras credit ([5c94f31](https://github.com/sewadahapp/serangkai/commit/5c94f31))
- **ui:** Refine shared pages and fix canvas background ([cc9f4ed](https://github.com/sewadahapp/serangkai/commit/cc9f4ed))

### 🩹 Fixes

- **storage:** Block colon and dot-segment paths escaping bundles ([843b84a](https://github.com/sewadahapp/serangkai/commit/843b84a))
- **versions:** Claim version number before writing content ([e5bda23](https://github.com/sewadahapp/serangkai/commit/e5bda23))
- **auth:** Keep known devices out of the shared login rate limit ([9af39c9](https://github.com/sewadahapp/serangkai/commit/9af39c9))
- **artifacts:** Reject binary types sent as text and label SVG images ([a9baf1b](https://github.com/sewadahapp/serangkai/commit/a9baf1b))
- **ui:** Refine account control and code spacing ([4aacbcc](https://github.com/sewadahapp/serangkai/commit/4aacbcc))
- **ui:** Align sidebar folder navigation ([69692cb](https://github.com/sewadahapp/serangkai/commit/69692cb))
- **ci:** Eliminate emulated Nuxt release builds ([d146996](https://github.com/sewadahapp/serangkai/commit/d146996))
- **ci:** Smoke test platform-specific image digests ([4dd1d69](https://github.com/sewadahapp/serangkai/commit/4dd1d69))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

## v0.0.1


### 🚀 Enhancements

- Add db schema, storage adapter, and auth utils ([da63af0](https://github.com/sewadahapp/serangkai/commit/da63af0))
- Add auth middleware and types ([46cacba](https://github.com/sewadahapp/serangkai/commit/46cacba))
- Add auth API routes ([d5d74b2](https://github.com/sewadahapp/serangkai/commit/d5d74b2))
- Add tokens and health APIs ([6014239](https://github.com/sewadahapp/serangkai/commit/6014239))
- Add folders and rangka CRUD APIs ([574b884](https://github.com/sewadahapp/serangkai/commit/574b884))
- Add public share endpoint ([2b82f72](https://github.com/sewadahapp/serangkai/commit/2b82f72))
- Add basic MCP server endpoint ([b1f78ef](https://github.com/sewadahapp/serangkai/commit/b1f78ef))
- Add UI pages and additional APIs ([ce97fda](https://github.com/sewadahapp/serangkai/commit/ce97fda))
- Add deployment files ([fb29e77](https://github.com/sewadahapp/serangkai/commit/fb29e77))
- Add rangka updates, versions, search, and safe markdown ([73d3aa1](https://github.com/sewadahapp/serangkai/commit/73d3aa1))
- Complete human workspace rangka flow ([48b7c0c](https://github.com/sewadahapp/serangkai/commit/48b7c0c))
- Implement standards-based MCP transport ([3f63bbd](https://github.com/sewadahapp/serangkai/commit/3f63bbd))
- Add uploads, downloads, and signed sharing ([db8020a](https://github.com/sewadahapp/serangkai/commit/db8020a))
- Add Mermaid and chart markdown components ([2030787](https://github.com/sewadahapp/serangkai/commit/2030787))
- Add safe static bundle rangka ([6ce337e](https://github.com/sewadahapp/serangkai/commit/6ce337e))
- Verify container deployment and document InstaCloud status ([040f129](https://github.com/sewadahapp/serangkai/commit/040f129))
- Add Cloudflare and Vercel deployment presets ([6a9ddb9](https://github.com/sewadahapp/serangkai/commit/6a9ddb9))
- Add portable object storage adapters ([961b8c8](https://github.com/sewadahapp/serangkai/commit/961b8c8))
- Add portable D1 database adapter ([b6eb732](https://github.com/sewadahapp/serangkai/commit/b6eb732))
- Route database access through provider abstraction ([342ad26](https://github.com/sewadahapp/serangkai/commit/342ad26))
- Split Node and edge runtime adapters ([72228f7](https://github.com/sewadahapp/serangkai/commit/72228f7))
- Wire request-scoped R2 into rangka routes ([c925256](https://github.com/sewadahapp/serangkai/commit/c925256))
- Add rangka sharing settings UI ([14c7d56](https://github.com/sewadahapp/serangkai/commit/14c7d56))
- Add API token settings and harden token scopes ([62f9c7f](https://github.com/sewadahapp/serangkai/commit/62f9c7f))
- Package Serangkai as a published Docker image ([7dd6682](https://github.com/sewadahapp/serangkai/commit/7dd6682))
- Organize rangka in nested folders ([c6f5701](https://github.com/sewadahapp/serangkai/commit/c6f5701))
- Rename and safely delete folders ([8552076](https://github.com/sewadahapp/serangkai/commit/8552076))
- Add rangka download and safe delete controls ([9fbd9e3](https://github.com/sewadahapp/serangkai/commit/9fbd9e3))
- Add workspace upload flow for file rangka ([2810ae5](https://github.com/sewadahapp/serangkai/commit/2810ae5))
- Scope search to the selected folder subtree ([f68eed9](https://github.com/sewadahapp/serangkai/commit/f68eed9))
- Preview images and PDFs on the rangka page ([9d1c95f](https://github.com/sewadahapp/serangkai/commit/9d1c95f))
- Move folders between parents ([53404c6](https://github.com/sewadahapp/serangkai/commit/53404c6))
- View and restore rangka versions ([80cf27b](https://github.com/sewadahapp/serangkai/commit/80cf27b))
- Add in-app agent connection guide ([0ca2059](https://github.com/sewadahapp/serangkai/commit/0ca2059))
- Duplicate rangka as private copies ([3449f4d](https://github.com/sewadahapp/serangkai/commit/3449f4d))
- Add workspace overview dashboard and MCP search tool ([f869c3f](https://github.com/sewadahapp/serangkai/commit/f869c3f))
- Redesign the interface with a generated design system ([72b739f](https://github.com/sewadahapp/serangkai/commit/72b739f))
- Let HTML rangka preview and style themselves ([c2bbcb3](https://github.com/sewadahapp/serangkai/commit/c2bbcb3))
- Use the Selaras catalog instead of hand-rolled markup ([3474c62](https://github.com/sewadahapp/serangkai/commit/3474c62))
- Finish the catalog migration for progress bars and version history ([a9a7004](https://github.com/sewadahapp/serangkai/commit/a9a7004))
- Refuse stale publishes with a baseVersion check ([66fd2d7](https://github.com/sewadahapp/serangkai/commit/66fd2d7))
- Require baseVersion for every rangka content write ([3de7a93](https://github.com/sewadahapp/serangkai/commit/3de7a93))
- Let HTML rangka follow the viewer's color mode ([a3ef740](https://github.com/sewadahapp/serangkai/commit/a3ef740))
- Ticking Full also ticks Read and Write ([b7c14c1](https://github.com/sewadahapp/serangkai/commit/b7c14c1))
- Use button trigger mode for the token expiry picker ([3eafe14](https://github.com/sewadahapp/serangkai/commit/3eafe14))
- Syntax-highlight Markdown code blocks with Shiki ([fb7d8d6](https://github.com/sewadahapp/serangkai/commit/fb7d8d6))
- Highlight app-owned code snippets too, and import the Tailwind entry ([160bbfc](https://github.com/sewadahapp/serangkai/commit/160bbfc))
- Make Markdown charts render and theme Mermaid diagrams ([12b0058](https://github.com/sewadahapp/serangkai/commit/12b0058))
- Add a Markdown table of contents and align diagram borders ([02bc116](https://github.com/sewadahapp/serangkai/commit/02bc116))
- Highlight JSON and JavaScript rangka previews ([925cb50](https://github.com/sewadahapp/serangkai/commit/925cb50))
- Copy buttons for read-only endpoints, share links, and tokens ([5a8b181](https://github.com/sewadahapp/serangkai/commit/5a8b181))
- Give every shared rangka the same reader chrome ([0ffd084](https://github.com/sewadahapp/serangkai/commit/0ffd084))
- Make HTML share links full bleed under a sticky header ([fe8a2a8](https://github.com/sewadahapp/serangkai/commit/fe8a2a8))
- Share the same footer across types and full-page PDFs and source ([24d11fb](https://github.com/sewadahapp/serangkai/commit/24d11fb))
- Edit rangka in a full-screen CodeMirror workspace ([ffa020b](https://github.com/sewadahapp/serangkai/commit/ffa020b))
- Render Mermaid and charts in HTML rangka ([2955e89](https://github.com/sewadahapp/serangkai/commit/2955e89))
- Comark authoring with Selaras components and MCP discovery ([225802e](https://github.com/sewadahapp/serangkai/commit/225802e))
- **auth:** Move sessions to Nuxt Auth Utils with a single owner ([247d606](https://github.com/sewadahapp/serangkai/commit/247d606))
- **docker:** Persist all state under /data by default ([9941f1b](https://github.com/sewadahapp/serangkai/commit/9941f1b))
- **rangka:** Scroll long HTML previews with the page ([b90ef45](https://github.com/sewadahapp/serangkai/commit/b90ef45))
- **seo:** Centralize page titles and brand the tab icon ([fc5e369](https://github.com/sewadahapp/serangkai/commit/fc5e369))
- **mcp:** Authorize agents with OAuth ([c19ce29](https://github.com/sewadahapp/serangkai/commit/c19ce29))
- **oauth:** Rate-limit, prune, and dogfood with a real client ([50f6267](https://github.com/sewadahapp/serangkai/commit/50f6267))
- **oauth:** Sign in a headless client with a device code ([e6e6e2e](https://github.com/sewadahapp/serangkai/commit/e6e6e2e))
- **release:** Publish a versioned image from a manual release ([3907259](https://github.com/sewadahapp/serangkai/commit/3907259))
- **release:** Build and smoke-test the image before anything is published ([a177b54](https://github.com/sewadahapp/serangkai/commit/a177b54))
- **deploy:** Add a Deploy to Cloudflare button ([08786fb](https://github.com/sewadahapp/serangkai/commit/08786fb))
- **storage:** Support S3-compatible storage on Cloudflare Workers ([a27f6ab](https://github.com/sewadahapp/serangkai/commit/a27f6ab))
- **deploy:** Add a Backblaze B2 deployment path ([85cef69](https://github.com/sewadahapp/serangkai/commit/85cef69))
- **ui:** Replace basic loading states with layout skeletons ([f11ead6](https://github.com/sewadahapp/serangkai/commit/f11ead6))
- **workspace:** Add preview actions and richer rangka rows ([420afa4](https://github.com/sewadahapp/serangkai/commit/420afa4))
- **settings:** Add Serangkai and Rosé Pine themes ([ef1abca](https://github.com/sewadahapp/serangkai/commit/ef1abca))
- **mcp:** Advertise Selaras design tokens and theme HTML rangka with them ([9d857d4](https://github.com/sewadahapp/serangkai/commit/9d857d4))
- **themes:** Add Flexoki as a first-class app and rangka theme ([e70b8e8](https://github.com/sewadahapp/serangkai/commit/e70b8e8))
- **themes:** Add Catppuccin (Latte light / Mocha dark) ([ef97602](https://github.com/sewadahapp/serangkai/commit/ef97602))
- **settings:** Lay out the theme picker as a responsive two-column grid ([e9345aa](https://github.com/sewadahapp/serangkai/commit/e9345aa))

### 🩹 Fixes

- Build working ([aef8f5a](https://github.com/sewadahapp/serangkai/commit/aef8f5a))
- Make Cloudflare D1 runtime integration pass ([5194168](https://github.com/sewadahapp/serangkai/commit/5194168))
- Keep layout primitives unlayered so dev and production match ([3984f49](https://github.com/sewadahapp/serangkai/commit/3984f49))
- Remove the doubled focus ring and finish the Selaras form migration ([c79b868](https://github.com/sewadahapp/serangkai/commit/c79b868))
- Do not append a version when rangka content is unchanged ([20da75c](https://github.com/sewadahapp/serangkai/commit/20da75c))
- Make token scope consequences explicit ([012c782](https://github.com/sewadahapp/serangkai/commit/012c782))
- Highlight the landing page's code snippets ([44619a8](https://github.com/sewadahapp/serangkai/commit/44619a8))
- Return currentVersion from get_rangka ([1e80671](https://github.com/sewadahapp/serangkai/commit/1e80671))
- Render shared Markdown on a real reader page ([cac8635](https://github.com/sewadahapp/serangkai/commit/cac8635))
- Keep the contents rail visible while reading ([bb984d8](https://github.com/sewadahapp/serangkai/commit/bb984d8))
- Centre Markdown prose in the rangka preview ([e686aa1](https://github.com/sewadahapp/serangkai/commit/e686aa1))
- Pin only the header; let the footer follow the content ([567395e](https://github.com/sewadahapp/serangkai/commit/567395e))
- Standardize Selaras internal icons on Lucide ([53586a7](https://github.com/sewadahapp/serangkai/commit/53586a7))
- Harden Comark authoring and rangka delivery ([8994853](https://github.com/sewadahapp/serangkai/commit/8994853))
- **ui:** Render folder picker options ([5de6d88](https://github.com/sewadahapp/serangkai/commit/5de6d88))
- **auth:** Make the multi-user owner choice one-time ([b661500](https://github.com/sewadahapp/serangkai/commit/b661500))
- **ui:** Keep native scroll chrome dark in dark mode ([8592afe](https://github.com/sewadahapp/serangkai/commit/8592afe))
- **auth:** Make login work before hydration ([e0b94ab](https://github.com/sewadahapp/serangkai/commit/e0b94ab))
- **ui:** Handle page errors without freezing the app ([000662d](https://github.com/sewadahapp/serangkai/commit/000662d))
- **share:** Reuse the error design and pin the footer ([faa76b3](https://github.com/sewadahapp/serangkai/commit/faa76b3))
- **rangka:** Let previews fill the content column ([51b66ca](https://github.com/sewadahapp/serangkai/commit/51b66ca))
- **oauth:** Read the consumed-code count from every driver shape ([62610d6](https://github.com/sewadahapp/serangkai/commit/62610d6))
- **oauth:** Answer CORS preflight for browser-based clients ([fc5ed1c](https://github.com/sewadahapp/serangkai/commit/fc5ed1c))
- **cloudflare:** Bind static assets so a deploy is not broken ([02865cb](https://github.com/sewadahapp/serangkai/commit/02865cb))
- **db:** Serialize D1 init and add OAuth audience column ([cc58dcf](https://github.com/sewadahapp/serangkai/commit/cc58dcf))
- **auth:** Throttle owner login and stop bearer session fallback ([d204327](https://github.com/sewadahapp/serangkai/commit/d204327))
- **oauth:** Bind grants to resources and rotate refresh atomically ([f17dca6](https://github.com/sewadahapp/serangkai/commit/f17dca6))
- **share:** Require write scope and a capability key for unlisted downloads ([e5e35d0](https://github.com/sewadahapp/serangkai/commit/e5e35d0))
- **oauth:** Harden the device authorization flow ([bf77d4a](https://github.com/sewadahapp/serangkai/commit/bf77d4a))
- **storage:** Fail loudly on a misconfigured S3 endpoint ([e628042](https://github.com/sewadahapp/serangkai/commit/e628042))
- **highlight:** Use a Worker-safe Shiki engine for app snippets ([7e5bf42](https://github.com/sewadahapp/serangkai/commit/7e5bf42))
- **workspace:** Restore list and tree when clearing search ([4b5f3b4](https://github.com/sewadahapp/serangkai/commit/4b5f3b4))
- **markdown:** Theme TanStack chart palette ([1029aa2](https://github.com/sewadahapp/serangkai/commit/1029aa2))
- **share:** Withhold unlisted capability URLs from read-only callers ([6bcfd50](https://github.com/sewadahapp/serangkai/commit/6bcfd50))
- **deploy:** Correct authoring guidance and pin reproducible B2 builds ([570d370](https://github.com/sewadahapp/serangkai/commit/570d370))

### 💅 Refactors

- Keep the contents rail to the share reader ([8b0853c](https://github.com/sewadahapp/serangkai/commit/8b0853c))
- Adopt Bun, MDC rendering, and Nitro storage ([33ab5a1](https://github.com/sewadahapp/serangkai/commit/33ab5a1))

### 📖 Documentation

- Add AGENTS.md, ARCHITECTURE.md, PROGRESS.md ([e7c3697](https://github.com/sewadahapp/serangkai/commit/e7c3697))
- Update progress - build working ([9c8bc50](https://github.com/sewadahapp/serangkai/commit/9c8bc50))
- Record verified MVP progress ([f5730b7](https://github.com/sewadahapp/serangkai/commit/f5730b7))
- Add provider verification matrix ([3f074d9](https://github.com/sewadahapp/serangkai/commit/3f074d9))
- Record Wrangler dry-run verification ([b1cac88](https://github.com/sewadahapp/serangkai/commit/b1cac88))
- Add deployment status index ([468a015](https://github.com/sewadahapp/serangkai/commit/468a015))
- Add remote deployment verification runbook ([83e954b](https://github.com/sewadahapp/serangkai/commit/83e954b))
- Surface credential-free provider verification ([29032c8](https://github.com/sewadahapp/serangkai/commit/29032c8))
- Mark deployment adapter milestones and InstaCloud blocker accurately ([e8cf56c](https://github.com/sewadahapp/serangkai/commit/e8cf56c))
- Mark InstaCloud real-container verification out of MVP scope ([8483dc4](https://github.com/sewadahapp/serangkai/commit/8483dc4))
- Use the verified Bun install command ([d9357c7](https://github.com/sewadahapp/serangkai/commit/d9357c7))
- Record OAuth verification and deployment constraints ([937d193](https://github.com/sewadahapp/serangkai/commit/937d193))
- **readme:** Match the deployment section to reality ([5456d4b](https://github.com/sewadahapp/serangkai/commit/5456d4b))
- Document OAuth, login, D1, and sharing hardening ([516ea84](https://github.com/sewadahapp/serangkai/commit/516ea84))
- Describe only locally exercised deployment paths ([9e8a369](https://github.com/sewadahapp/serangkai/commit/9e8a369))
- Note the local B2 Worker coverage in the deployment status ([057aab3](https://github.com/sewadahapp/serangkai/commit/057aab3))
- **deploy:** Document B2 lifecycle and launcher source ([2c52509](https://github.com/sewadahapp/serangkai/commit/2c52509))

### 🏡 Chore

- Update progress ([c63f850](https://github.com/sewadahapp/serangkai/commit/c63f850))
- Add initial dependencies ([57a0d20](https://github.com/sewadahapp/serangkai/commit/57a0d20))
- Add data layer deps ([9464a11](https://github.com/sewadahapp/serangkai/commit/9464a11))
- Configure nuxt with selaras and content ([b365d0b](https://github.com/sewadahapp/serangkai/commit/b365d0b))
- Update progress ([4ee8968](https://github.com/sewadahapp/serangkai/commit/4ee8968))
- Update progress ([fe95ffd](https://github.com/sewadahapp/serangkai/commit/fe95ffd))
- Update progress ([2d1de8a](https://github.com/sewadahapp/serangkai/commit/2d1de8a))
- Finalize MCP route rename ([9ff4afb](https://github.com/sewadahapp/serangkai/commit/9ff4afb))
- Ignore runtime data ([c3fac8f](https://github.com/sewadahapp/serangkai/commit/c3fac8f))
- Document Cloudflare runtime bundling blocker ([e069e3f](https://github.com/sewadahapp/serangkai/commit/e069e3f))
- Verify disposable server cleanup ([e7f2946](https://github.com/sewadahapp/serangkai/commit/e7f2946))
- Drop unused JWT dependency and stabilize provider test teardown ([64f15dc](https://github.com/sewadahapp/serangkai/commit/64f15dc))
- Ignore project-local agent skill directories ([84f376c](https://github.com/sewadahapp/serangkai/commit/84f376c))
- Exclude local skill directories from the Docker build context ([bc64846](https://github.com/sewadahapp/serangkai/commit/bc64846))
- Pin the dev port and dogfood the app's own MCP server ([d4da6f1](https://github.com/sewadahapp/serangkai/commit/d4da6f1))
- **nix:** Name the dev shell after this project ([b7fc2c2](https://github.com/sewadahapp/serangkai/commit/b7fc2c2))
- Trim internal docs before going public ([588c4ed](https://github.com/sewadahapp/serangkai/commit/588c4ed))
- Add the MIT license text ([121f7e8](https://github.com/sewadahapp/serangkai/commit/121f7e8))
- **release:** Prune superseded staging tags ([8e76a2e](https://github.com/sewadahapp/serangkai/commit/8e76a2e))
- **deploy:** Pin B2 template to the release-candidate commit ([b97e63e](https://github.com/sewadahapp/serangkai/commit/b97e63e))

### ✅ Tests

- Add browser workspace smoke test ([83652c9](https://github.com/sewadahapp/serangkai/commit/83652c9))
- Add Wrangler D1 runtime coverage ([ba16c78](https://github.com/sewadahapp/serangkai/commit/ba16c78))
- Add R2 and Vercel runtime coverage ([3b34fd0](https://github.com/sewadahapp/serangkai/commit/3b34fd0))
- Verify request-scoped R2 storage ([0fe69a8](https://github.com/sewadahapp/serangkai/commit/0fe69a8))
- Document provider runtime coverage boundaries ([2f565bd](https://github.com/sewadahapp/serangkai/commit/2f565bd))
- Consolidate local provider verification ([6b88724](https://github.com/sewadahapp/serangkai/commit/6b88724))
- Verify deployment file invariants ([dd52a3d](https://github.com/sewadahapp/serangkai/commit/dd52a3d))
- Enforce release deployment boundaries ([f66da92](https://github.com/sewadahapp/serangkai/commit/f66da92))
- Validate CI verification workflow ([7033017](https://github.com/sewadahapp/serangkai/commit/7033017))
- Fail fast when the share runtime server never becomes healthy ([9cee771](https://github.com/sewadahapp/serangkai/commit/9cee771))
- **release:** Verify themes, workspace, and upgrade safety; document release paths ([0de76ea](https://github.com/sewadahapp/serangkai/commit/0de76ea))

### 🤖 CI

- Add reproducible local verification workflow ([52016d1](https://github.com/sewadahapp/serangkai/commit/52016d1))
- **verify:** Run browser E2E alone with a larger timeout ([07dd47d](https://github.com/sewadahapp/serangkai/commit/07dd47d))

### ❤️ Contributors

- Wicaksana Pratama <wicaksanapratama@gmail.com>

