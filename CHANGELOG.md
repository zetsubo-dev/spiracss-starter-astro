# Changelog

## 2026-12-26

- Update the SpiraCSS HTML CLI, Stylelint plugin and both AI guides to 0.7.1.
- Pin Node.js 24.24.0 and npm 11.21.3. Update Stylelint to 18.3.0, stylelint-config-standard-scss to 18.0.0 and Sass to 1.109.0.
- Update to Astro 7.5.3. Pin css-select and css-what under SVGO.
- Refresh the lockfile. The full npm audit reported zero known vulnerabilities and registry signature verification passed.
- Set the page language to `en` to match the content.
- Add the Solid starter to the shared sample set and verify whole-page PNG parity across all seven runnable samples.
- Point to `@spiracss/image-pipeline` for projects that add images.

## 2026-10-29

- Replace framework-specific scoping with the same 33 native CSS scope SCSS files across all samples.
- Use explicit `@scope` / `:scope` component roots, class-based meta-loaded child Blocks, and literal kebab-case classes.
- Update Node/npm, framework/tool dependencies, and lockfiles; disable install-time lifecycle scripts.
- Synchronize both SpiraCSS 0.5.0 AI guides and make lint non-mutating by default.
- Add a reproducible shared-SCSS integrity check and dependency security notes.
- Align rendered wrappers, sample copy and inline markup; verify whole-page desktop/mobile PNG parity across all runnable samples.
