---
name: explain-genome-nexus
description: Analyze Genome Nexus variant annotation and explain canonical transcript selection or hgvsp_short derivation. Use this skill whenever someone asks why a variant picks a specific transcript, why a variant has a specific protein change, why it has a specific hgvsp or hgvsp_short value (e.g. "why does this variant have p.V600E", "why is hgvsp_short p.C536fs", "why does this have this protein change"), or asks to analyze a genomic variant in hgvsg format (e.g., 20:g.57428930G>T) or MAF-style (e.g., 20,57428930,57428930,G,T or 20:57428930:57428930:G:T). This skill walks through the full IsoformAnnotationEnricher pipeline step by step, checking VEP output, isoform overrides, and OncoKB gene membership to explain exactly why each transcript was or wasn't chosen. When the question is specifically about hgvsp_short, also run the hgvsp_short debug section.
---

# Genome Nexus Annotation Analysis

This skill analyzes why Genome Nexus selects a specific canonical transcript for a variant, and why that choice leads to a particular protein change. It mirrors the live IsoformAnnotationEnricher + CanonicalTranscriptResolver logic using public APIs or local MongoDB.

**Accuracy rule**: Only state what you directly observe from API or database responses. If a field is missing, a gene is not found, or data is ambiguous, say so explicitly — do not infer or make up values.

---

## Mode Detection

By default use the **public API** (`vep111.genomenexus.org`).

Activate **localhost mode** (all calls go to `http://localhost:38080`) if the user says any of:
- "in my local"
- "in local genome-nexus" / "in local genome nexus" / "in local gn"
- "in localhost" / "in localhost 38080"
- "use localhost" / "use localhost:38080"
- "local installation" / "local instance"

In localhost mode:
- All calls to `vep111.genomenexus.org` → `http://localhost:38080`
- OncoKB checks → mongosh command (see Step 4)
- Isoform overrides → mongosh command (see Step 3)
- Raw VEP cache → mongosh command (see Step 2)

Otherwise use the public API endpoints.

---

## Step 0 — Parse the Variant

Accept any of these input formats and normalize to `chr,start,end,ref,var`:

| Format | Example | Parse rule |
|---|---|---|
| hgvsg | `20:g.57428930G>T` | chr=20, pos=57428930, ref=G, var=T, end=start (SNV) |
| hgvsg indel | `7:g.140453136_140453137delinsAT` | parse delins/del/ins carefully |
| MAF comma | `20,57428930,57428930,G,T` | fields: chr,start,end,ref,var |
| MAF colon | `20:57428930:57428930:G:T` | same, colon-separated |

For hgvsg SNVs the end equals start. For deletions, end = start + len(ref) - 1.

The normalized form for API calls is: `chr,start,end,ref,var` (comma-separated, no "chr" prefix).

---

## Step 1 — Get VEP Annotation (Enricher Output)

**Default mode:**
```
GET http://vep111.genomenexus.org/annotation/genomic/{chr},{start},{end},{ref},{var}?isoformOverrideSource=mskcc
```

**Localhost mode:**
```
GET http://localhost:38080/annotation/genomic/{chr},{start},{end},{ref},{var}?isoformOverrideSource=mskcc
```

From the response, extract:
- `most_severe_consequence` (top-level field)
- `transcript_consequences[]` — for each entry note:
  - `transcript_id` (ENST...)
  - `gene_symbol`
  - `gene_id`
  - `biotype`
  - `canonical` (1 or absent — this is the **enricher-modified** canonical flag)
  - `consequence_terms[]`
  - `hgvsp` / `amino_acids` / `protein_start` / `protein_end`

This is the **final** result after enrichment. The transcript with `canonical=1` is what Genome Nexus selected.

Note the selected transcript, its gene, consequence, and protein change (if any). This is the answer to "why does this variant have protein change X" — because the selected canonical transcript produces that change.

---

## Step 1b — Get Biotype Information from Ensembl REST API

The Genome Nexus VEP response often lacks `biotype` for individual transcripts. Before proceeding, fetch biotypes directly from Ensembl using the hgvsg form of the variant:

```
GET http://grch37.rest.ensembl.org/vep/human/hgvs/{VARIANT}?content-type=application/json&xref_refseq=1&ccds=1&canonical=1&domains=1&hgvs=1&numbers=1&protein=1&AlphaMissense=1&biotype=1
```

Where `{VARIANT}` is the original hgvsg string (e.g. `20:g.57428930G>T`).

From the response, for each entry in `transcript_consequences[]`, extract:
- `transcript_id` (ENST...)
- `biotype` (e.g. `protein_coding`, `nonsense_mediated_decay`, `antisense`, `lncRNA`, etc.)

**Merge these biotypes into the Genome Nexus transcript list by matching `transcript_id`.** For any Genome Nexus transcript whose `biotype` field was absent or null, fill it in from this Ensembl response. If a transcript does not appear in the Ensembl response, keep its biotype as null (priority 10).

---

## Step 2 — Get Raw VEP Cache (Pre-Enricher)

**Default mode:**
```
GET http://vep111.genomenexus.org/annotation/genomic/{chr},{start},{end},{ref},{var}
```

**Localhost mode (reads directly from MongoDB):**
```bash
mongosh mongodb://localhost:27017/annotator --quiet --eval "
var doc = db['vep.annotation'].findOne({'seq_region_name': '<CHR>', start: <POS>});
doc.transcript_consequences.forEach(function(t) {
  print(t.transcript_id, 'canonical='+t.canonical, 'biotype='+t.biotype, 'gene='+t.gene_symbol, 'refseq='+JSON.stringify(t.refseq_transcript_ids));
});
"
```

The `canonical` field here reflects VEP's own Ensembl-based canonical — `1` means Ensembl picked it, absent means it did not. This is the **true starting point** before the enricher runs.

Compare raw vs enriched canonical flags to see what the enricher changed.

---

## Step 3 — Look Up Isoform Overrides Per Gene

For each unique `gene_symbol` found in Step 1:

**Default mode:**
```
GET https://vep111.genomenexus.org/ensembl/canonical-transcript/hgnc/{GENE_NAME}?isoformOverrideSource=mskcc
GET https://vep111.genomenexus.org/ensembl/canonical-transcript/hgnc/{GENE_NAME}?isoformOverrideSource=uniprot
GET https://vep111.genomenexus.org/ensembl/canonical-transcript/hgnc/{GENE_NAME}?isoformOverrideSource=ensembl
```

**Localhost mode (reads directly from MongoDB):**
```bash
mongosh mongodb://localhost:27017/annotator --quiet --eval "
db['ensembl.canonical_transcript_per_hgnc'].findOne({hgnc_symbol: '<GENE>'})"
```

For each gene, also look up the **mskcc explanation** from the canonical transcript source file to explain *why* that transcript was designated as the mskcc canonical. Use this command regardless of mode (it reads the authoritative source file directly):

```bash
curl -s "https://raw.githubusercontent.com/genome-nexus/genome-nexus-importer/refs/heads/master/data/grch37_ensembl111/export/ensembl_biomart_canonical_transcripts_per_hgnc.txt" | \
  awk -F'\t' -v gene="{GENE_NAME}" \
  'NR==1{for(i=1;i<=NF;i++){if($i=="hgnc_symbol")s=i; if($i=="mskcc_canonical_transcript")m=i; if($i=="mskcc_canonical_transcript_explanation")e=i}} \
   NR>1 && $s==gene{print "mskcc_transcript="$m" explanation="$e}'
```

If the gene is not found in the file, or the mskcc_canonical_transcript field is empty, state that explicitly — do not guess.

---

## Step 4 — Check OncoKB Gene Membership

**Default mode:**
```bash
curl -s "https://www.oncokb.org/api/v1/utils/allCuratedGenes?includeEvidence=false" | \
  python3 -c "
import sys, json
genes = json.load(sys.stdin)
symbols = {g['hugoSymbol'] for g in genes}
for g in ['{GENE1}', '{GENE2}']:
    print(g, 'in OncoKB:', g in symbols)
"
```

**Localhost mode:**
```bash
mongosh mongodb://localhost:27017/annotator --quiet --eval "
print(db['oncokb.gene'].findOne({hugoSymbol: '<GENE>'}) ? 'YES' : 'NO');"
```

For each gene involved in the variant, report whether it is in the OncoKB curated gene list or not.

---

## Step 5 — Walk the Enricher Logic

Now trace through the IsoformAnnotationEnricher pipeline using the data you collected (Genome Nexus transcript list with biotypes merged from Step 1b).

All canonical flags are **reset to null** before Phase A begins.

### Phase A — Gene-Level Reduction

#### Gene-Level Biotype Filter

Group all transcripts by gene. Compute each gene's best (lowest) biotype priority using this table:

| Priority | Biotypes |
|---|---|
| 1 | protein_coding |
| 2 | LRG_gene, IG_C/D/J/V_gene, TR_C/D/J/V_gene |
| 3 | miRNA, snRNA, snoRNA, lincRNA, lncRNA, rRNA, scRNA, tRNA, sRNA, scaRNA, ribozyme |
| 4 | Mt_tRNA, Mt_rRNA, vault_RNA, macro_lncRNA, known_ncrna |
| 5 | antisense, antisense_RNA, misc_RNA, non_coding, sense_intronic, sense_overlapping, 3prime_overlapping_ncRNA |
| 6 | processed_transcript, TEC, protein_coding_CDS_not_defined, regulatory_region, disrupted_domain |
| 7 | retained_intron, nonsense_mediated_decay, non_stop_decay, ambiguous_orf, TF/CTCF_binding_site |
| 8 | pseudogenes (all variants) |
| 9 | artifact |
| 10 | unrecognized / null |

Find the global minimum biotype priority across all genes. Keep only genes whose best biotype equals that minimum.

- If 1 gene survives → skip OncoKB filter, go directly to Per-Transcript Biotype Filter
- If multiple genes survive → proceed to OncoKB Gene Preference

#### OncoKB Gene Preference

Among surviving genes from the biotype filter, check which are in the OncoKB gene list (from Step 4).

- If ≥ 1 OncoKB gene found → keep only those genes
- If 0 OncoKB genes → keep all genes from biotype filter

### Phase B — Transcript-Level Selection

#### Per-Transcript Biotype Filter

Within the surviving genes, keep only transcripts whose biotype equals the best (lowest) priority among all remaining transcripts.

- If 1 transcript → mark canonical, done
- If multiple → proceed to mskcc override

#### Isoform Override Source

Among surviving transcripts, check which transcript IDs appear in the mskcc override list (from Step 3).

- If ≥ 1 match → keep those
- If 0 matches → the override transcript is absent from VEP output for this position; keep all from Per-Transcript Biotype Filter

#### Final — Mark Canonical and Resolve

All surviving transcripts get `canonical="1"`. Then `CanonicalTranscriptResolver` picks one:

- If 1 canonical → return it directly
- If > 1 canonical → run `transcriptWithMostSevereConsequence(canonicals, mostSevereConsequence)` (see below)
- If 0 canonical → run `transcriptWithMostSevereConsequence` on all transcripts

### Consequence Selection (when tiebreaking is needed)

**Pass A** — collect all transcripts whose `consequence_terms` contain `most_severe_consequence`. If none match, use all input transcripts.

**Pass B** — among Pass A candidates, find the minimum effect priority. Keep all transcripts at that level.

| Priority | Consequence |
|---|---|
| 1 | transcript_ablation, exon_loss_variant |
| 2 | splice_donor_variant, splice_acceptor_variant |
| 3 | stop_gained, frameshift_variant, stop_lost |
| 4 | start_lost, initiator_codon_variant |
| 5 | transcript_amplification |
| 7 | inframe_insertion, inframe_deletion |
| 9 | missense_variant |
| 10 | splice_region_variant |
| 11 | synonymous_variant |
| 16 | intron_variant |
| 19 | upstream_gene_variant, downstream_gene_variant |
| 21 | intergenic_variant |

If still multiple, return `candidates.get(0)` — the first in VEP list order (deterministic fallback).

---

## Step 6 — Output: Summary and Explanation

Produce **only** the following two sections. Do not output the raw transcript tables, raw vs enriched comparison, or per-step intermediate tables from Steps 1–5 — those are internal working data only.

### Section A — Pipeline Summary Table

One row per filter step that ran. Use descriptive filter names — do not use internal step codes like A1, B3, etc.

| Filter | In | Out | What was eliminated and why |
|---|---|---|---|
| Filter genes by biotype | N transcripts across G genes | N transcripts, G genes | e.g. "GNAS-AS1 dropped: best biotype=antisense (priority 5) vs winning priority=1 (protein_coding from GNAS)" |
| Filter genes by OncoKB | *(only if biotype filter left multiple genes)* | — | e.g. "GeneX dropped: not in OncoKB; GeneY kept" |
| Filter transcripts by biotype | N transcripts | N transcripts | e.g. "9 processed_transcript transcripts dropped (priority 6); 12 protein_coding kept (priority 1)" |
| mskcc override | N transcripts | N transcripts | e.g. "Override=ENST00000288602 (mskcc isoform override) found → 1 other dropped" OR "Override=ENST00000371085 not in VEP output → pass-through, all N kept" |
| Resolver | N transcripts | **1 transcript** | e.g. "most_severe_consequence=missense_variant (priority 9); ENST00000371075 dropped (intron_variant only); ENST00000371100 matched → selected" |

Fill in the actual numbers and transcript IDs from the analysis. Skip rows for steps that were bypassed (e.g. OncoKB filter is skipped when gene biotype filter leaves only one gene — note that in the biotype filter row).

Always include in the table:
- The winning biotype name and its priority number for both biotype filter rows
- The mskcc override transcript ID, the explanation from the source file (e.g. "mskcc isoform override", "ensembl longest"), and whether it was found in VEP output
- The `most_severe_consequence` value and its consequence priority number for the Resolver row

### Section B — Plain-Language Explanation

3–6 sentences covering:
- Which transcript was selected, from which gene, and what protein change (or lack thereof) it produces
- Which step was the decisive filter and why
- Any notable edge case (absent override transcript, multi-gene phase-A tie, NMD suppression, actual vs predicted discrepancy if the API result differs from enricher logic)
- OncoKB status of the gene(s) involved

---

## hgvsp_short Debug Section

Run this section when the user's question is specifically about **why a variant has a particular `hgvsp_short`** (e.g. "why does this have p.V600E", "why is hgvsp_short p.C536fs", "why does it have this protein change").

This section uses data already fetched in Step 1. Look at the **canonical transcript consequence** fields:

| Field | Example |
|---|---|
| `hgvsp` | `"ENSP00000288602.6:p.Val600Glu"` or absent |
| `hgvsc` | `"ENST00000288602.6:c.1799T>A"` |
| `amino_acids` | `"V/E"` |
| `protein_start` | `600` |
| `consequence_terms[0]` | `"missense_variant"` |

Then trace through **three stages in order**, stopping at the first that produces a non-null result:

### Stage 1 — From VEP's `hgvsp` field

**Runs when:** `hgvsp` is present AND variant classification does not contain "splice"

Steps:
1. Strip transcript prefix: `"ENSP00000288602.6:p.Val600Glu"` → `"p.Val600Glu"`
2. URL-decode synonymous: `"(p.%3D)"` → `"p.="`
3. Convert 3-letter → 1-letter amino acid codes:
   `Ala→A, Arg→R, Asn→N, Asp→D, Cys→C, Glu→E, Gln→Q, Gly→G, His→H, Ile→I, Leu→L, Lys→K, Met→M, Phe→F, Pro→P, Ser→S, Thr→T, Trp→W, Tyr→Y, Val→V, Xxx→X, Ter→*`

**Example:** BRAF V600E — `"p.Val600Glu"` → `Val→V`, `Glu→E` → **`p.V600E`**

**Skipped when:** `hgvsp` absent (common for frameshifts at CDS/UTR boundaries or variants shifted into an intron by VEP's right-alignment).

### Stage 2 — From VEP's `hgvsc` field

**Runs when:** Stage 1 skipped, and `hgvsc` is present

Steps:
1. Extract cDNA position with regex `.*[cn].-?\*?(\d+).*`
2. Compute protein position: `pPos = (cPos + 2) / 3`
3. Branch:
   - `hgvsc` contains literal `"c.*"` → return null (UTR, falls to Stage 3)
   - `consequence_terms[0]` is `splice_acceptor_variant`, `splice_donor_variant`, or `splice_region_variant` → `"p.X{pPos}_splice"`
   - `amino_acids` is null AND frameshift classification → `"p.*{pPos}fs*"`
   - `amino_acids` is null AND non-frameshift → `"p.*{pPos}*"`
   - `amino_acids` is NOT null → return null (falls to Stage 3)

**Known limitation:** splice check only looks at `consequence_terms[0]`. If `frameshift_variant` is listed first, `splice_region_variant` at index 1 is missed and Stage 2 returns null.

### Stage 3 — From amino acids + consequence terms

**Runs when:** Stages 1 & 2 both returned null, and `amino_acids` is not null

Split `amino_acids` on `/`: ref = `aaParts[0]`, alt = `aaParts[1]`

Branch on `consequence_terms[0]`:
- **`inframe_insertion`**: check `hgvsc` for "dup":
  - dup + 1 alt AA → `"p.{altAA}{proteinStart-1}dup"`
  - dup + multiple alt AAs → `"p.{firstAltAA}{proteinStart+1}_{lastAltAA}{proteinStart+altLen}dup"`
  - other insertion → `"p.X{proteinStart}_X{proteinEnd}ins{altAAs}"`
- **`inframe_deletion`**: `"p.{refAAs}del"`
- **else (frameshift or substitution)**:
  - base: `"p." + aaParts[0].substring(0,1) + proteinStart`
  - if `frameshift_variant` → append `"fs"` → e.g. **`p.C536fs`**
  - otherwise → append `aaParts[1]` → e.g. **`p.V600E`**

**Known limitation:** Stop codon distance (`*N`) is never appended. VEP would provide it in `hgvsp`, but skips it for variants crossing the CDS/UTR boundary or shifted into intronic positions. Tools like maf2maf compute `*N` independently via sequence translation; genome-nexus does not.

### Stage 4 — VUE override (check last)

After Stages 1–3, if the variant matches a curated VUE entry, `hgvsp_short` is overwritten with the manually curated protein effect. Check this if the value doesn't match any stage above.

### Quick diagnostic

```
hgvsp present?
  YES → Stage 1: strip prefix, convert 3-letter AA codes
  NO  → hgvsc present?
          YES, contains "c.*"? → Stage 2 returns null → Stage 3
          YES, amino_acids null? → Stage 2 produced result (splice/stop)
          YES, amino_acids present? → Stage 2 returns null → Stage 3
              consequence_terms[0]?
                inframe_insertion → dup or ins branch
                inframe_deletion  → del branch
                frameshift_variant→ p.<refAA[0]><proteinStart>fs
                other             → p.<refAA[0]><proteinStart><altAA>
Output still unexpected? → check VUE override
```

---

## Key Edge Cases to Mention

- **Override transcript absent from VEP output**: If the mskcc override transcript doesn't appear in the VEP results, the override step passes through unchanged. This happens when the variant is too far from the override transcript's coordinates.
- **Variant overlapping two genes**: Gene biotype filter keeps all genes with the same best biotype. OncoKB filter then narrows to OncoKB genes, so the cancer gene wins before isoform overrides are consulted.
- **NMD transcripts with severe consequences**: Per-transcript biotype filter eliminates NMD (priority 7) before protein_coding (priority 1), so a `stop_gained` on an NMD transcript cannot override an `intron_variant` on the protein_coding transcript.
- **No biotype after Ensembl merge**: If a transcript is absent from both Genome Nexus and the Ensembl REST response, it receives priority 10. This is rare — the Ensembl REST call (Step 1b) is the authoritative biotype source and should cover all transcripts that VEP emits.
- **API result vs enricher logic discrepancy**: If the actual canonical from the API does not match what the enricher logic predicts, note both, explain the likely cause (e.g. override absent from VEP output causing fallback to raw VEP canonical), and state which transcript the enricher logic would have selected.
- **Missing data**: If any field (biotype, override transcript, OncoKB membership, mskcc explanation) cannot be confirmed from the actual API or database response, state that explicitly rather than assuming a value.
