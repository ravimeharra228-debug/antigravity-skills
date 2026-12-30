# Antigravity Skills Collection

A personal collection of open-source Agent Skills for Google Antigravity, kept in one place so they can be downloaded and installed without hunting through several repositories.

**None of these skills are my work.** Every skill belongs to its original author and is included under the license its source states. I only gathered them here.

## What is inside

| Source | Skills | License | Folder |
| --- | --- | --- | --- |
| [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) | 308 folders | MIT | `skills/antigravity-skills/` |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 3,793 | per skill, all permissive (see below) | `skills/agentic-awesome-skills/` |
| **Total** | **4,101** | | |

Every skill sits in its own folder with its `SKILL.md` and whatever files it came with. Nothing inside a skill folder was edited, renamed or added to.

## Sources and licenses

### rmyndharis/antigravity-skills (MIT)

The whole `skills/` folder was copied as it is. The upstream README counts 307 skills; the folder holds 308 entries, one of which (`uv-package-manager`) has no `SKILL.md`.

License text, unchanged: [`licenses/rmyndharis-antigravity-skills-LICENSE`](licenses/rmyndharis-antigravity-skills-LICENSE)

### sickn33/agentic-awesome-skills (mixed, per skill)

That repository has 3,939 skills under mixed terms: some are the repository's own MIT work, some are CC BY 4.0 content, and others came from outside projects with their own licenses.

Only skills whose license is stated clearly in the skill's own folder (a `license:` field in its `SKILL.md` front matter, or a `LICENSE` file inside the folder) and is permissive were copied here. The original `license`, `license_source` and `license_attribution` fields are untouched, and each skill's own `LICENSE` file, where it had one, came along with it.

| License | Skills |
| --- | --- |
| MIT | 2,614 |
| CC BY 4.0 | 744 |
| Apache-2.0 | 421 |
| BSD-3-Clause | 9 |
| CC0 1.0 | 3 |
| CC BY 3.0 | 1 |
| SD-3-Clause license | 1 |

Upstream license texts, unchanged:

- [`licenses/sickn33-agentic-awesome-skills-LICENSE`](licenses/sickn33-agentic-awesome-skills-LICENSE)
- [`licenses/sickn33-agentic-awesome-skills-LICENSE-CONTENT`](licenses/sickn33-agentic-awesome-skills-LICENSE-CONTENT)

### What was left out

146 skills were not copied because their license is copyleft, restrictive, or not stated clearly enough to redistribute. The full list, with each skill's stated license, is in [`catalog/not-included.md`](catalog/not-included.md).

| Reason | Skills |
| --- | --- |
| No license field | 46 |
| AGPL | 40 |
| NOASSERTION | 20 |
| CC BY-SA | 18 |
| LicenseRef-Treg | 7 |
| GPL | 5 |
| FSL | 3 |
| Unknown | 3 |
| CC BY-NC | 2 |
| Only a link to another project's license | 2 |

## Layout

```
skills/
  antigravity-skills/<skill-name>/SKILL.md
  agentic-awesome-skills/<skill-name>/SKILL.md
licenses/     upstream license texts
catalog/      one line per skill, in parts
```

## Using a skill with Antigravity

Copy only the folders you want into the place Antigravity reads skills from:

- project: `.agents/skills/` (older setups use `.agent/skills/`)
- global: `~/.gemini/config/skills/`

Install selectively. Antigravity loads the `name` and `description` of every installed skill at session start, so a large set costs context and makes unrelated skills more likely to trigger.

## Keeping it up to date

Both upstream repositories change. To refresh a skill, take the new copy from upstream and replace the folder here:

```bash
git clone --depth 1 https://github.com/rmyndharis/antigravity-skills.git /tmp/upstream1
cp -r /tmp/upstream1/skills/* skills/antigravity-skills/

git clone --depth 1 https://github.com/sickn33/agentic-awesome-skills.git /tmp/upstream2
cp -r /tmp/upstream2/skills/<skill-name> skills/agentic-awesome-skills/
```

Before copying anything new, check that skill's license again. A new skill may be copyleft or may have no license, in which case it does not belong here.

## License of this collection

No license is claimed over the collection as a whole. Each skill stays under its own license, listed above and inside its folder.

## Credit

All skills are the work of their original authors and are used under the licenses listed above. Please keep the `LICENSE` files and the front matter `license_attribution` fields intact when you copy a skill somewhere else.
