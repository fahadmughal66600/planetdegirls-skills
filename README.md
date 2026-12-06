# Planet De Girls skills

Claude skills for [planetdegirls.pk](https://planetdegirls.pk), a lingerie store in Lahore, Pakistan. Each skill is a folder with a `SKILL.md` file that tells Claude how to do one job the store's way.

## Skills

| Skill | What it does |
| --- | --- |
| [`planet-de-girls-brand`](plugins/planetdegirls/skills/planet-de-girls-brand) | Logo rules, colors, fonts, voice and UI rules. Use it for banners, product pages, emails, social posts, ad copy and theme changes. |
| [`planet-de-girls-promo-reel`](plugins/planetdegirls/skills/planet-de-girls-promo-reel) | Vertical promo reels: approved Roman Urdu script, one ElevenLabs voiceover, HyperFrames video with icons and an end screen. Uses the brand skill. Version 1, still being improved. |

More skills will be added here over time. They all ship in one plugin called `planetdegirls`, so installing it once gives you every skill.

## Install in Claude Code

One step, from inside Claude Code (needs Claude Code 2.1.275 or later):

```
/plugin install planetdegirls --marketplace fahadmughal66600/planetdegirls-skills
```

Or in two steps:

```
/plugin marketplace add fahadmughal66600/planetdegirls-skills
/plugin install planetdegirls@planetdegirls-skills
```

From a normal terminal, without opening a session:

```bash
claude plugin marketplace add fahadmughal66600/planetdegirls-skills
claude plugin install planetdegirls@planetdegirls-skills
```

Check that it loaded:

```bash
claude plugin list
```

Skills run on their own when your request matches their description, for example "make a sale banner for Planet De Girls". You can also call one by name: `/planetdegirls:planet-de-girls-brand`.

### Get new skills later

```bash
claude plugin marketplace update planetdegirls-skills
```

Then restart Claude Code, or run `/reload-plugins` inside a session.

### Remove

```bash
claude plugin uninstall planetdegirls@planetdegirls-skills
claude plugin marketplace remove planetdegirls-skills
```

## Install on Claude web or desktop

The plugin commands above are for Claude Code. For the Claude app, upload one skill as a zip:

1. Download this repo (green **Code** button, then **Download ZIP**) and unzip it.
2. Zip the skill folder so the folder itself is inside the zip:
   ```bash
   cd plugins/planetdegirls/skills
   zip -r planet-de-girls-brand.zip planet-de-girls-brand
   ```
3. In Claude open **Settings**, then **Capabilities**, find **Skills**, and upload the zip. Turn the skill on.

Menu names can change, and some organization plans restrict skill uploads. If you don't see the option, ask your workspace admin.

## Add a new skill

1. Create a folder `plugins/planetdegirls/skills/<skill-name>/`. Use lowercase letters, digits and hyphens.
2. Add a `SKILL.md` that starts with this header, then the instructions:
   ```markdown
   ---
   name: <skill-name>
   description: One or two sentences on what the skill does and when Claude should use it.
   ---
   ```
3. Put supporting files in the same folder, such as `assets/` for images and `references/` for longer notes, and link to them from `SKILL.md`.
4. Add a row to the Skills table above.
5. Check it, then commit and push:
   ```bash
   claude plugin validate .
   ```

## Repo layout

```
.
├── .claude-plugin/
│   └── marketplace.json        lists the plugin so /plugin can find it
├── plugins/
│   └── planetdegirls/
│       ├── .claude-plugin/
│       │   └── plugin.json     plugin name and description
│       └── skills/
│           └── planet-de-girls-brand/
│               ├── SKILL.md
│               └── assets/
│                   ├── logo.png
│                   └── tokens.css
└── README.md
```
