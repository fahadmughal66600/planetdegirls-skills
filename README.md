# Planet De Girls skills

Claude skills for [planetdegirls.pk](https://planetdegirls.pk), a lingerie store in Lahore, Pakistan. Each skill is a folder inside `skills/` with a `SKILL.md` file that tells Claude how to do one job the store's way.

## Skills

| Skill | What it does |
| --- | --- |
| [`planet-de-girls-brand`](skills/planet-de-girls-brand) | Logo rules, colors, fonts, voice and UI rules. Use it for banners, product pages, emails, social posts, ad copy and theme changes. |

More skills will be added here over time.

## Install a skill

Pick the one that matches where you use Claude. Menu names can change, so check Anthropic's current docs if a step looks different.

### Claude on the web or desktop app

1. Download this repo: green **Code** button, then **Download ZIP**, and unzip it.
2. Zip the one skill folder you want, for example `skills/planet-de-girls-brand`, so the folder itself is inside the zip. In a terminal:
   ```bash
   cd skills
   zip -r planet-de-girls-brand.zip planet-de-girls-brand
   ```
3. In Claude open **Settings**, go to **Capabilities** and find **Skills**, then upload the zip. Turn the skill on.
4. Start a new chat. Claude uses the skill when your request matches its description, for example "make a Eid sale banner for Planet De Girls".

Some organization plans restrict skill uploads. If you can't see the option, ask your workspace admin.

### Claude Code

Copy the skill folder into your personal skills folder to use it in every project:

```bash
git clone https://github.com/fahadmughal66600/planetdegirls-skills.git
mkdir -p ~/.claude/skills
cp -r planetdegirls-skills/skills/planet-de-girls-brand ~/.claude/skills/
```

Or copy it into a single project at `.claude/skills/planet-de-girls-brand`. Restart Claude Code, then ask for work that matches the skill, or type its name.

## Add a new skill

1. Create a folder `skills/<skill-name>/`. Use lowercase letters, digits and hyphens.
2. Add `SKILL.md` with this header, then the instructions:
   ```markdown
   ---
   name: <skill-name>
   description: One or two sentences on what the skill does and when Claude should use it.
   ---
   ```
3. Put supporting files in the same folder, such as `assets/` for images and `references/` for longer notes. Link to them from `SKILL.md`.
4. Add a row to the Skills table above, then commit and push.

## Repo layout

```
.
├── README.md
└── skills/
    └── planet-de-girls-brand/
        ├── SKILL.md
        └── assets/
            ├── logo.png
            └── tokens.css
```
