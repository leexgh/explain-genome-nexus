# explain-genome-nexus

A Claude Code skill that explains why [Genome Nexus](https://www.genomenexus.org/) annotates a genomic variant the way it does — which canonical transcript was selected and why, and how `hgvsp_short` was derived.

## Trigger phrases

The skill activates when you:

- Ask why a variant picks a specific transcript: *"why does this variant use ENST00000288602"*
- Ask about a protein change: *"why does this variant have p.V600E"*, *"why is hgvsp_short p.C536fs"*
- Say **"analyze variant \<variant\>"** or **"analysis variant \<variant\>"** — runs both Transcript Analysis and HGVSp Analysis automatically

## Supported input formats

| Format | Example |
|---|---|
| HGVSg SNV | `20:g.57428930G>T` |
| HGVSg indel | `7:g.140453136_140453137delinsAT` |
| MAF comma | `20,57428930,57428930,G,T` |
| MAF colon | `20:57428930:57428930:G:T` |

## Localhost mode

If you have a local Genome Nexus instance running, add any of these phrases to your request:

- `in my local` / `in local genome-nexus` / `in local gn`
- `in localhost` / `use localhost:38080`

All API calls will route to `http://localhost:38080` and MongoDB queries will be used

## Installation

Copy the `.claude/` directory into your project root, or install the skill globally:

```bash
cp -r .claude/skills/explain-genome-nexus ~/.claude/skills/
```

## Example

```
analyze variant 7,140453136,140453136,A,T
```

```
analyze variant X,1331518,1331537,GCCGCCCCATGCCTGAAACA,CTGT
```
