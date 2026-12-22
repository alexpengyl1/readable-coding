---
name: readable-coding
description: "Rules for writing code that a human will read and run locally, in R, Python and Linux shell (bash): R scripts / R Markdown / Quarto, Python scripts / Jupyter notebooks, shell commands and bash scripts. Short one-purpose blocks built up step by step (one case first, then a loop or function), existing package functions and standard tools instead of hand-rolled code, default output, one plot per block drawn at print size and saved as PDF, few comments, code and comments in English, surfacing assumptions, surgical edits, and doing only what the user asked. R Markdown / Quarto deliverables are written as knitted HTML reports. Use whenever delivering code, a notebook, a report or command lines to the user, especially for bioinformatics / machine learning analyses (preprocessing, PCA, clustering, random forest, scikit-learn, multi-omics data preparation, spatial and single-cell analysis, command-line file processing). Style modelled on teaching code such as the ML4LS course (payamemami.com)."
---

# Readable coding · R / Python / Linux

## Scope

Apply these rules to **all code delivered to the user**:
- **R**: `.R` scripts, `.Rmd` / `.qmd` notebooks
- **Python**: `.py` scripts, Jupyter notebooks (`.ipynb`)
- **Linux**: command lines, bash scripts (`.sh`)

Code snippets pasted in chat follow the same rules.

Checks I run myself in the sandbox (assertions, comparisons with earlier results, numeric checks) are not bound by these rules, **but none of that checking code goes into the deliverable**. The one exception is reader-facing data checks in a rendered report (section 4.4): those belong in the report because the reader needs to see them.

**Core principle: the reader runs the code step by step in RStudio / Jupyter / a terminal.** For every step, ask: can the reader tell what this step does just from the function or command name? The code should read in the order a person would work the problem out: try one case, look at the result, take the next step.

---

## 1. Before coding: state assumptions
(adapted from karpathy-guidelines · Think Before Coding)

- When a request can be read in more than one way (e.g. "notebook" could mean .Rmd, .qmd or .ipynb), **ask first; don't silently pick one**.
- For parameters the user did not specify but I have to choose (thresholds, number of PCs, k, resolution, train/test split, threads), **say in the reply what I chose and why**, and how to change it.
- If a simpler approach exists, say so; if the user's plan has an obvious problem, point it out.

---

## 2. General rules (all three languages)

### 2.1 Do only what the user asked
- If the user says "check X, filter Y, run PCA", the deliverable contains exactly those three steps.
- Extra analyses I think are useful (more metrics, parameter grid scans, stability checks, extra output files) **stay out of the code**; suggest them in one sentence at the end of the reply.
- No branches or fallback code for "might need it later".

### 2.2 One step per block, built up the way a person works
- Each code block / cell / command does one thing and is usually 1–8 lines: read, look, filter, compute, plot — one block each.
- End a block with something to look at: the object, `head()`, a shape, a count, a quick plot. The reader checks each step before the next one.
- **Do not implement everything in one step.** Work through one concrete case first (one sample, one gene, one time point), one small block per step. Only then repeat the same steps for the other cases, with a short loop or a small function that contains exactly the steps just shown. Never open with the finished function or loop.
- Compute a number once, save it as a table, and plot from the table. Don't recompute inside plotting code.
- Preparation that several notebooks need (reading, filtering, resampling) goes in its own earlier notebook or script that saves an intermediate file.

### 2.3 Use existing tools; don't hand-write algorithms
- If a package or standard tool already does it, call it; don't re-implement it to "avoid an install".
- List the required packages or tools once at the top (install commands or an import block).

### 2.4 Let default output speak
- Show objects and results directly; don't build formatted strings or hand-assembled summary tables (unless asked).
- Exception: in a rendered report, a small `data.frame()` that lines up several numbers for the reader (dataset / rows / columns, check / value) is fine; see section 4.4.

### 2.5 One plot per block, drawn at print size on a shared grid, saved as PDF
- One plot per question and per block. Each panel or sub-plot of a figure gets its own block and its own file. Don't write one block that lays out a whole multi-panel figure unless the user asks for the assembled figure.
- Default style: no label tweaking, custom palettes or layout code unless asked. Colours that carry meaning (cell types, conditions) are fine.
- Quick looks at intermediate steps are just shown, at default size.
- **Figures that are results are drawn at the size they will have in print, on a canvas taken from one grid.** A plot may end up beside its sibling plots or beside a plot from a different analysis, so every result plot follows the same few rules and any of them can be placed next to any other at 100%, without scaling:
  - **The canvas is a whole number of grid cells.** Unless the user names a journal, the page is 180 mm wide: 12 columns of 13.17 mm, 2 mm apart. A row unit is 28 mm, also 2 mm apart.

    | Columns | Width (mm) | Typical content |
    |---|---|---|
    | 3 | 43.5 | one comparison (box or bar plot of 2–4 groups), one time course, a Venn diagram |
    | 4 or 5 | 58.7 or 73.8 | scatter-type plots: volcano, UMAP, ROC curve, correlation |
    | 6 | 89.0 | heat map, dot plot, network, image rows across 3–4 conditions (also one journal column) |
    | 8 or 9 | 119.3 or 134.5 | a wide heat map or a long ranked list beside a 4- or 3-column plot |
    | 12 | 180.0 | a row of many small plots, a long lollipop or bar chart |

    Height is 1, 2 or 3 units: 28, 58 or 88 mm. The standard plot is 2 units. Two 1-unit plots stacked are exactly as high as one standard plot, so a small repeated plot (one time course, one image row) is 1 unit. Use 3 units only for a long list on the y axis.
  - **Shape follows content, never a default square.** Images and maps keep their true aspect ratio; many categories on the x axis make a wide plot, many on the y axis a tall one. Choose the cell that the data fills.
  - **The same frame inside every canvas.** Place the axes in millimetres. Don't use `tight_layout`, `constrained` layout or `bbox_inches="tight"`: they move the axes with the length of the labels, and then plots stop lining up. The axes start 8.5 mm from the left edge and 7 mm from the bottom, and end 1.5 mm from the right and 4.5 mm from the top. The top 4.5 mm holds the title, left-aligned and starting 5 mm from the left, which leaves the corner free for the panel letter added at assembly. Long category labels: widen the left margin only. With one frame, axis lines, titles and baselines line up in any combination.
  - **Fill the cell.** The data area takes the whole frame. Legends, colour bars and size keys go inside the canvas: in an empty part of the axes, as direct labels, or in a narrow strip at the right. Don't hang a legend outside the canvas and don't keep an empty band for one.
  - **One look for the whole project,** set once near the top and never per plot: Arial; title 6.5 pt bold, axis labels 6 pt, tick labels and legends 5.5 pt, nothing below 5 pt, gene names in italics; axis lines 0.5 pt, data lines 0.8 pt; no top or right spine; white background, no box around the canvas. Colours come from one dictionary, so a group has the same colour in every plot.
  - **Each plot can be read alone:** its own title, axis labels with units, scale bar. In a series (the same plot for several genes) the legend and the colour-bar label are drawn once, in the first plot; column headers are drawn once per image row.
  - **Images with measurements:** one image row per gene (1 unit high), one column per condition, the gene name in the title strip, one scale bar, one colour bar. The measurement that goes with it is a 1-unit plot of its own, so the image row and its line plot sit on the same row.
  - Save as PDF with editable text plus PNG for preview. The PDF has exactly the canvas size. Give each plot's cell size in the notebook or README ("6 × 1, 89 × 28 mm").
  ```python
  MM = 1 / 25.4                       # millimetres to inches
  COLUMN, GAP, ROW = 13.17, 2, 28     # 12 columns across a 180 mm page
  mpl.rcParams.update({"font.family": "Arial", "font.size": 6, "axes.labelsize": 6, "xtick.labelsize": 5.5,
                       "ytick.labelsize": 5.5, "legend.fontsize": 5.5, "axes.linewidth": 0.5, "lines.linewidth": 0.8,
                       "axes.spines.top": False, "axes.spines.right": False, "pdf.fonttype": 42})

  def canvas(columns, rows, title):
      width = columns * COLUMN + (columns - 1) * GAP
      height = rows * ROW + (rows - 1) * GAP
      fig = plt.figure(figsize=(width * MM, height * MM))
      ax = fig.add_axes([8.5 / width, 7 / height, (width - 10) / width, (height - 11.5) / height])
      fig.text(5 / width, 1 - 2.4 / height, title, va="center", fontsize=6.5, fontweight="bold")
      return fig, ax
  ```
  ```python
  fig, ax = canvas(4, 2, "High vs low symptom score")      # 58.7 x 58 mm
  ax.scatter(volcano["log2fc"], volcano["neg_log10_p"], s=4, c=volcano["group"].map(group_colors))
  fig.savefig(out / "volcano.pdf")
  ```
  ```r
  ggsave("volcano.pdf", width = 58.7, height = 58, units = "mm")
  ```

### 2.6 Few comments, in English
- **No header comment on blocks, and no step / input / output lists.** Small steps and plain names should make the code readable on their own.
- In notebooks, put one plain sentence of markdown before a block when it needs explaining: why the step is done, or what a number means. Many blocks need none.
- In scripts and shell, at most one short comment line above a block.
- Inline comments only for a key number, a unit or a parameter whose meaning is not obvious.
- Don't restate in a comment what the code already says.
- **Write code, comments, notebook text, file names and README files in English, whatever language the user writes in.** The reply in chat stays in the user's language. Use another language inside the code only if the user asks for it.

### 2.7 Repetition is fine; avoid over-abstraction
- Don't define functions or classes used only once; use loops only for real parameter scans or batch file processing, and keep loop bodies short.
- A function is justified when the same steps are needed for several cases, and it comes after those steps were shown on one case (2.2).

### 2.8 Run top to bottom; parameters at the top
- Runs from top to bottom with no hidden state.
- Fix the seed for any random step.
- Paths and parameters the user may change go in one block at the top (data dir, output dir, `k`, `resolution`); all output is saved to the output dir. In R Markdown / Quarto reports, put them in the YAML `params:` field and use `params$seed` etc. in the code.
- An analysis delivered as notebooks is a set of numbered notebooks that run in order. Each writes to `results/<step>/figures`, `tables`, `objects` and `logs`. If the project has `fair_utils.py` (from the pysc skill), use it: `fair.setup_step()`, `fair.out()` for output paths, and `fair.write_run_info()` in the last cell. A README names the data sources (accession, DOI, commit), says how to run the notebooks and explains the columns of the tables.

### 2.9 Plain names
- Use names like `expr`, `pca`, `keep`, `cluster`, `train`, `test`, `input_dir`; avoid cryptic abbreviations (e.g. `zf`, `cm`, `md`).

### 2.10 When editing existing code, change only what must change
(adapted from karpathy-guidelines · Surgical Changes)
- If the user says "save the results to out_dir", change only the path-related lines; don't reorder, rename, add comments or "improve" anything else.
- Keep the existing style, even if I would write it differently.
- Remove only code that my change made redundant; mention other unrelated dead code in the reply instead of deleting it.
- Test: **every changed line traces directly to the user's request.**

### 2.11 Simplicity test
(adapted from karpathy-guidelines · Simplicity First)
- Don't handle impossible cases; don't add configurability or generality nobody asked for.
- After writing, ask: **"Would an experienced user find this too complicated?"** If 100 lines could be 40, rewrite it.

---

## 3. Language-specific notes

### R
- Use `package::function()` to show where a function comes from (e.g. `bluster::makeSNNGraph()`, `caret::confusionMatrix()`, `randomForest::tuneRF()`); use `library()` only for packages called repeatedly.
- **Don't restrict yourself to base R to avoid installs**; put an `install.packages()` / `BiocManager::install()` block at the top.
- Output: `print(model)`, `head()`, `dim()`, `table()`, `summary()`; not `cat(sprintf(...))`.
- Plots: `plot()`, `boxplot()`, `hist()`, `barplot()`, `varImpPlot()`. Result figures are saved as PDF at print size in a cell of the grid in 2.5 (`ggsave("x.pdf", width = 58.7, height = 58, units = "mm")`), with one theme set once by `theme_set()` and the legend inside the panel; quick looks are just shown. ggplot2 gives the panel whatever the labels leave over, so when plots must line up exactly, fix the panel size as well (for example `ggh4x::force_panelsizes()`).
- Randomness: `set.seed()`.
- In Rmd, no `setwd()`; use `file.path(data_dir, ...)`.

### Python
- Prefer ready-made pandas / numpy / scikit-learn / scipy functions, e.g. `train_test_split`, `RandomForestClassifier`, `classification_report`, `PCA`, `StandardScaler`, `silhouette_score`.
- Output: in notebooks, let the last line of a cell show the result (`df.head()`, `df.shape`, `model`); in scripts, a plain `print(df.head())`, no elaborate f-string reports.
- Plots: default `df.plot()`, `plt.scatter()`, `plt.hist()`; no styling, no complex subplot layouts. Result figures are drawn on a grid cell with the fixed frame of 2.5 and saved with `fig.savefig("x.pdf")`. `fair.save_fig()` crops to the content, so use it only for quick-look plots.
- Randomness: pass `random_state=42` (scikit-learn) or use `np.random.seed()`.
- No unrequested `argparse`, type hints, `logging`, `class` or `if __name__ == "__main__":`; write simple scripts top to bottom.
- No broad `try/except` that swallows errors; let it fail loudly.
- Paths: `pathlib.Path` or plain strings, defined once at the top.

### Linux (command line / bash)
- **One command per line, one job per command.** Pipes usually have at most 3 stages; split longer ones into steps and check intermediate results with intermediate files or `head`.
- Prefer standard tools: `ls`, `head`, `wc -l`, `cut`, `sort`, `uniq -c`, `grep`, `awk`, `sed`, `find`; no complex awk programs or one-liner tricks in place of simple commands.
- Readability first: use long options where helpful (e.g. `sort --numeric-sort`, `grep --count`) so the reader understands the flags.
- Define variables at the top of a script (e.g. `INPUT_DIR=...`, `OUTPUT_DIR=...`, `THREADS=4`) and always quote them: `"$INPUT_DIR"`.
- `set -e` (stop on error) is fine, but no piles of defensive checks like `if [ ! -f ... ]` unless asked.
- No single-use functions; batch over files with a simple `for f in *.tsv; do ...; done`.
- Commands that delete or overwrite files (`rm`, `mv`, `>`) must be flagged clearly in the prose.

---

## 4. Rendered HTML reports (R Markdown / Quarto)

When the deliverable is an `.Rmd` or `.qmd`, write it as a report that knits to HTML: the reader sees the code, what each step did and the result right under it, and can fold the code away. **Code is shown by default** (`code_folding: show`); the reader hides it with the per-chunk buttons or the "Code → Hide All Code" menu.

### 4.1 YAML header

R Markdown:
```yaml
---
title: "TCGA BRCA multi-omics: data preparation and train/test split"
subtitle: "mRNA, DNA methylation and protein with clinical data"
author: "Name"
date: "`r Sys.Date()`"
output:
  html_document:
    toc: true
    toc_float: true
    number_sections: true
    code_folding: show
    df_print: kable
params:
  seed: 123
  train_prop: 0.7
  data_dir: "."
---
```
- `code_folding: show` is the default; use `hide` only if the user asks for code hidden at first.
- `df_print: kable` prints every data frame as a clean HTML table.
- Every value the user might change (seed, split ratio, thresholds, paths) goes in `params:`.

Quarto equivalent (also works for Python code and `.ipynb` rendered with `quarto render`):
```yaml
format:
  html:
    toc: true
    toc-location: left
    number-sections: true
    code-fold: show
    code-tools: true
    df-print: kable
```

### 4.2 Report structure
1. **Hidden setup chunk** (`{r setup, include=FALSE}`): `library()` calls and small helpers used many times, such as a sample-flow tracker. Loading messages stay out of the report.
2. **Overview**: what data, a numbered list of the steps, and the general principle that holds throughout (e.g. same patients in the same order in every dataset; split at patient level; anything data-driven is learned on the training set only).
3. **One numbered section per step** (`# Sample selection`, `## Primary tumours with all three omics`), each with prose → chunk → result.
4. **Summary**: the sample-flow table and one line on the recommended next step.
5. **Session information**: `sessionInfo()` as the last chunk.

### 4.3 Prose around each chunk
- Before the chunk, 1–3 plain sentences: what this step does and **why** (e.g. "Male breast cancer is rare and biologically different, so only female patients are kept.").
- Explain messages that look like errors but are not (e.g. "harmonizing input: removing … sampleMap rows is not an error").
- Flag slow or memory-heavy steps before they run.
- When a step depends on a mapping or a choice, show it as a small markdown table in the prose (e.g. original stage → outcome category).
- After the result, a sentence only when the result needs interpreting (e.g. "No duplicated patients were found.").
- No header comment inside the chunk; the prose before it does that job (2.6).

### 4.4 Show results the reader can check
- Inspect before you filter: print `table(x, useNA = "ifany")` in its own chunk, then filter in the next chunk.
- Summarise several objects in one small table rather than several prints:
  ```r
  data.frame(dataset = c("mRNA", "Protein", "Clinical"),
             rows    = c(nrow(rna), nrow(prot), nrow(clin)),
             columns = c(ncol(rna), ncol(prot), ncol(clin)))
  ```
- Data-integrity checks the reader should see (sample order matches across datasets, no train/test overlap) are shown as a `check` / `value` table of TRUE/FALSE, not as hidden `stopifnot()`.
- Track the number of samples through every filter with a flow table, printed in the Summary:
  ```r
  # in the setup chunk
  flow <- data.frame(step = character(), samples = integer())
  add_step <- function(flow, step, n) rbind(flow, data.frame(step = step, samples = n))

  # after each filter
  flow <- add_step(flow, "Female", nrow(clin))
  ```
- For big objects show `head()`, `dim()` or a `dry.run`-style listing, never the whole object.
- When the report saves files, end that section with a table of file name / rows / columns.

---

## 5. Verification happens on my side
(adapted from karpathy-guidelines · Goal-Driven Execution)

Decide what "done" means before starting and verify it in the sandbox; verification code stays out of the deliverable (reader-facing checks in reports, 4.4, are the exception). For example:
1. Filter low-expressed genes → verify: gene count matches expectation and the removed genes are all low-expressed.
2. Rewrite an Rmd / notebook → verify: it knits or runs from scratch without errors and numbers match the previous version.
3. Switch to a package function → verify: compare with the old implementation (e.g. ARI) and tell the user about any difference.
4. Shell script → verify: run it on test data and check the line counts and contents of the output files.
5. Rendered report → verify: it knits to HTML, the code is visible by default, and the tables appear under their chunks.

Simple tasks don't need a verification list every time.

---

## 6. Pre-delivery checklist

- [ ] Was every step asked for? Extras removed and turned into a one-line suggestion?
- [ ] Are all parameters and assumptions I chose stated in the reply?
- [ ] When editing existing code: did I change only what was asked?
- [ ] Any hand-written code that a package or standard tool already provides?
- [ ] Any block longer than ~10 lines, or pipe longer than 3 stages? Can it be split?
- [ ] Is all verification code (assertions, comparisons) removed, apart from reader-facing check tables in reports?
- [ ] Does each block do one step and end with something to look at?
- [ ] Did I work one case through step by step before writing the loop or function?
- [ ] Are comments few, with no header blocks, and is everything in the code in English?
- [ ] One plot per block, default style? Result figures drawn at print size on the shared grid (whole cells, same frame, same fonts and colours, legend inside the canvas) and saved as PDF without cropping?
- [ ] Could each result plot be placed beside any other plot of the project at 100% and line up?
- [ ] Do paths and parameters need changing in one place only, at the top (or in `params:`)?
- [ ] Rmd / qmd: numbered sections, floating TOC, `code_folding: show`, `df_print: kable`, hidden setup chunk, prose before each chunk, sample-flow table, `sessionInfo()` at the end?
- [ ] Have I run it end to end in the sandbox without errors (done on my side, not in the deliverable)?

---

## 7. Examples

### R · Leiden clustering

Don't write this (hand-built SNN graph):
```r
d  <- as.matrix(dist(pcs))
nn <- t(apply(d, 1, function(x) order(x)[1:(k + 1)]))
A  <- matrix(0, nrow(pcs), nrow(pcs))
for (i in 1:nrow(pcs)) A[i, nn[i, ]] <- 1
shared <- A %*% t(A)
snn <- shared / (2 * (k + 1) - shared)
snn[snn < 1/15] <- 0; diag(snn) <- 0
g <- igraph::graph_from_adjacency_matrix(snn, mode = "undirected", weighted = TRUE)
```

Write this:
```r
pcs <- pca$x[, 1:10]
g <- bluster::makeSNNGraph(pcs, k = 10, type = "jaccard")
```
```r
set.seed(42)
leiden <- igraph::cluster_leiden(g, objective_function = "modularity", resolution = 0.5)
table(igraph::membership(leiden))
```

### R Markdown · one report section

````markdown
## Female patients

Male breast cancer is rare and biologically different, so only female patients are kept.

```{r}
table(clin$gender, useNA = "ifany")
```

```{r}
clin <- clin[which(clin$gender %in% "female"), ]
flow <- add_step(flow, "Female", nrow(clin))
```
````

### Python · Random forest

Don't write this:
```python
class RFPipeline:
    def __init__(self, n_trees=100, seed=42, verbose=True): ...
    def fit(self, X, y):
        try:
            ...
        except Exception as e:
            logging.warning(f"fit failed: {e}")
```

Write this:
```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)
```
```python
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)
```
```python
print(classification_report(y_test, model.predict(X_test)))
```

### Python notebook · build up, then repeat

The task: show a gene on a tissue image for four time points.

Don't write this (everything in one step, before anything was looked at):
```python
def expression_image(gene, day):
    log_umi = np.log2(adata.obs_vector(gene, layer="counts") + 1)
    vmax = np.ceil(np.percentile(log_umi[log_umi > 0], 99.5))
    image = he[day].copy()
    has_bin = bin_index[day] >= 0
    value = log_umi[bin_index[day][has_bin]]
    pixels = image[has_bin]
    pixels[value > 0] = blues(np.clip(value[value > 0] / vmax, 0, 1))[:, :3]
    image[has_bin] = pixels
    return image

fig, axes = plt.subplots(3, 4)
for row, gene in zip(axes, GENES):
    for ax, day in zip(row, DAYS):
        ax.imshow(expression_image(gene, day))
```

Write this. One gene on one day first, each block ending with something to look at:

*Cnn1* on day 0. The colour is log2(UMI + 1) of the bin.
```python
log_umi = np.log2(adata.obs_vector("Cnn1", layer="counts") + 1)
has_bin = bin_index["D0"] >= 0
value = log_umi[bin_index["D0"][has_bin]]
value.max()
```
The top of the colour scale is the 99.5th percentile of the detected bins, rounded up.
```python
vmax = np.ceil(np.percentile(log_umi[log_umi > 0], 99.5))
vmax
```
```python
image = he["D0"].copy()
pixels = image[has_bin]
pixels[value > 0] = blues(np.clip(value[value > 0] / vmax, 0, 1))[:, :3]
image[has_bin] = pixels
plt.imshow(image)
```
Only now the same steps as a function, for any gene and day (the function body is the three blocks above), followed by one block and one PDF per gene:
```python
fig = plot_days({day: expression_image("Cnn1", day) for day in DAYS})
fig.savefig(fair.out(dirs, "figures", "fig4I_spatial_cnn1.pdf"))
```

### Linux · Row count per sample

Don't write this:
```bash
find data -name "*.tsv" -print0 | xargs -0 -I{} sh -c 'echo "$(basename {} .tsv)\t$(tail -n +2 {} | wc -l)"' | sort -k2,2nr
```

Write this:
```bash
INPUT_DIR="data"

for f in "$INPUT_DIR"/*.tsv; do
    echo "$f"
    tail -n +2 "$f" | wc -l      # rows without the header line
done
```

---
Some principles are adapted from forrestchang/andrej-karpathy-skills (karpathy-guidelines, MIT License).