# empryo

## Purpose

Native Empryo support. Empryo has no extension API, so pstack installs into the folders Empryo already scans, the way SoulStack does.

## Ownership

- `poteto.md`: the `poteto` profile (an Empryo agent file). It is Empryo's only form of sticky poteto-mode and is per tab by design.
- Installer: `pstack empryo <install|check|remove>` in `scripts/pstack.mjs`.

## Local Contracts

- Skills: each `skills/ps-*` is symlinked into `~/.agents/skills/`. A symlink that already points at this checkout from `~/.empryo/skills` or `~/.agents/skills` counts as installed.
- Agents: `agents/*.md` are translated into `~/.empryo/agents/pstack/`. Translation:

  | omp | Empryo |
  | --- | --- |
  | `model: "@default"` / `"@slow"` | dropped (Empryo picks) |
  | `model: "@smol"` | `model: fast` |
  | `thinking-level: X` | `effort: X` |
  | `autoload-skills: [name]` | `skills: [ps-name]` |

- `poteto.md` is copied to `~/.empryo/agents/pstack/poteto.md`.
- `pstack.morph.json` is the PStack morph (global scope). It is copied to `~/.empryo/morphs/pstack.json` through `empryoFiles`, so install, reconcile, check and remove cover it. It has a `workspace.tab` page (id `pstack`: live `ps-*` skills from `engine://skills/installed`, agents and profiles from `engine://agents/custom`, a `Use poteto` button that sends `/profile poteto`, and copy buttons for `/profile poteto` and `empryo --profile poteto`) and one `toolbar` button that opens it. The toolbar button is icon only (`glyph: sparkles`); its `label` is the tooltip. `chrome.ui.css` must keep `-webkit-app-region:no-drag` on `[data-morph-toolbar="pstack"]`: the title-bar actions area is a window drag region, so without it a press moves the window instead of opening the page. Do not use a `titlebar.after` extension for it: that place draws the extension title and the button label as text. The icon is the theme yellow (`--warn`, with its outline) only while the `poteto` profile is on, and the muted icon color (`--text-faint`, no outline) otherwise. How: the `profiles` pulse (`engine://profiles`) keeps only the `poteto` row (`map:poteto=pstackexactpoteto | match:pstackexactpoteto=poteto` keeps the exact name only: `map` is an exact match, `match` alone is a substring match and would also keep `poteto-agent`; a row with empty text is dropped), `accent` reads that row's `active` and resolves to `#e8a33d` (on) or `#e8a33e` (off), and `chrome.ui.css` switches the icon color with `@container style(--morph-accent:#e8a33d)`. The two hex values must stay different and the on value must match the CSS: `accent` only takes a hex after templating (`var(...)` falls back to the app accent), `chrome.ui.css` does not fill `{{holes}}`, and `chrome` needs `schemaVersion` 3 with `runtime` 3. `chrome.ui.css` works in the Electron desktop app only; elsewhere the icon keeps the default look. The page stats count every installed skill and every custom agent, so they are labelled that way; the skills pulse uses `limit` 400 so no `ps-*` skill is cut off. `remove` deletes only `pstack.json` and leaves the shared `~/.empryo/morphs` directory in place. No reflex (`mod+shift+p` is refused). Extensions stay off until turned on in My tools. The skills list filters on `match:ps-` (substring), so a non-pstack skill whose name contains `ps-` would also show.
- Ownership lives in the manifest `~/.empryo/pstack.json`. Install, reconcile and remove touch only paths in it; anything else is reported as not ours and left alone.
- `npm run sync` reconciles the Empryo install after writing `skills/ps-*` when the manifest exists: links new skills, unlinks removed ones, refreshes agents. `--no-empryo` skips it.

## Probe results (Empryo headless, 2026-11-25)

- An agent file with omp keys (`model: "@default"`, `thinking-level`, `autoload-skills`) loads without error, but `autoload-skills` is ignored: ps-poteto-mode was not loaded. Hence the translation.
- A translated agent in a subfolder (`.empryo/agents/pstack/`) loads by name and its `skills: [ps-poteto-mode]` is loaded.

## Work Guidance

Keep skill files unchanged; `npm run sync` owns them. Empryo wording lives in `poteto.md` and the translation.

## Verification

```bash
npx vitest run e2e/unit/empryo-install.test.ts e2e/unit/sync-skills.test.ts
npm run empryo -- check
empryo --headless --agent poteto "name the skills loaded in your context"
```

## Child DOX Index

None.
