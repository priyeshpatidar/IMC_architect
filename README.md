# ICM Architect

A Claude skill that designs a process, idea, or body of knowledge into an **ICM (Interpretable Context Methodology) workspace**, or restructures an existing folder, repo, or vault into one.

In an ICM, the folder structure *is* the architecture. Numbered folders carry the sequence, folder hierarchy scopes the context, and plain markdown files hold the state. One agent reads the right files at the right moment, and a person can open any folder to see where the work stands.

> Method: Interpretable Context Methodology (Van Clief & McDermott, arXiv:2603.16021, MIT-licensed). It runs in any agent or model that can read files.

## What it does

| Mode | Use it when |
|---|---|
| **Build** | You have a process, idea, or problem and want a workspace designed for it. The skill asks you a few questions, picks a form, and scaffolds the smallest structure that works. |
| **Restructure** | You have an existing folder, repo, or vault that has grown messy. The skill inventories it, finds the hidden structure, proposes a migration map, and moves things only after you approve. |

### The five forms

| Form | Built from | Reach for it when |
|---|---|---|
| **Pipeline** | a sequence | the same steps run again and produce a deliverable each run |
| **Record library** | a shelf of records | the unit accumulates over time (a person, client, or session) |
| **Knowledge bundle** | linked notes, often filled from sources | the product is the knowledge itself, such as how someone thinks |
| **Context map** | teams, processes, and data | the subject is an organization |
| **System map** | nouns and verbs plus an impact index | a tree that later agents will edit |

## When it triggers

Phrases like these should invoke the skill:

- "make this an ICM", "ICM this"
- "build me a workspace", "structure this for agents"
- "map this repo", "audit this folder", "what would a change hit"
- a second brain, team brain, or context map
- turning transcripts and research into material for lectures, scripts, or docs

## Folder layout

```
icm-architect/
├── SKILL.md                      # entry point: the ten invariants, both modes, the walk test
├── references/
│   ├── core.md                   # context hierarchy, contract format, naming
│   ├── forms.md                  # the five forms in depth
│   ├── system-map.md             # audit pipeline for a System map
│   └── bundle-from-sources.md    # knowledge bundle with every quote checked
├── assets/
│   └── templates/                # copyable starters (entry, CONTEXT, concept, claim, ...)
└── scripts/                      # optional helper scripts (Python standard library only)
```

## Installing

1. Name the folder `icm-architect` so it matches the `name` in `SKILL.md`.
2. **Claude Code:** put the folder in `.claude/skills/` (project) or `~/.claude/skills/` (personal).
3. **Claude app:** zip the folder and upload it from the skills section of your settings. The exact menu name can change, so check the current docs.

## The scripts

Copy any you need into a workspace's `_tools/` folder. They use only the standard library (Python 3) and are run from anywhere with `python -I`.

| Script | What it does |
|---|---|
| `links.py` | Lists every relative link and input path that doesn't resolve. `--graph FILE` also writes the link graph. Exits 1 if anything is broken. |
| `index.py FOLDER ...` | Rebuilds `_index.md` in each folder from the notes' own frontmatter. Never hand-edit these files. |
| `quotes.py` | Checks that every quoted line appears word for word in its raw source, that cuts don't drop a negation, and that nothing from `_meta/keep-out.txt` leaks outside the sources. |
| `viz.py graph.jsonl` | Draws one or more graph files as `viz.html`. The page loads its libraries from a CDN, so viewing it needs internet access. |

Example, from a workspace root:

```bash
python -I _tools/links.py --graph graph.jsonl
python -I _tools/index.py concepts
python -I _tools/quotes.py
python -I _tools/viz.py graph.jsonl -o viz.html
```

## The walk test

Every workspace the skill builds is checked by walking it cold, as an agent with no memory:

- Can you tell *where am I* and *where do I go for this task* from the entry file plus at most two reads?
- Does every working folder have a contract naming its inputs, job, output, and check?
- Can status be read purely from what exists on disk?
- Is any routing file carrying content, or any fact stored in two places?
- Does `links.py` pass, and does one contract plus its inputs stay under about 8,000 tokens?

If a step fails, the fix is to move or split files until the walk works, not to explain more.

## Where ICM is the wrong tool

ICM suits sequential, checked, repeatable work. Real-time multi-agent collaboration, high-concurrency serving, and automated mid-pipeline branching need framework code instead. The skill also says when *not* to build: if the whole job fits in one saved prompt, it won't create a workspace.

## License

MIT
