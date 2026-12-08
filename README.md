# RTL-BenchLS overview and case browser

We provide **18,851 cases** for RTL generation, completion, and debugging at
Module-level and Project-level scopes, using Direct and Round-trip protocols.
The benchmark includes **12 task formulations**, organized into **14 task
entries** with the three Direct Project-level debugging subtypes listed separately.

This website presents the benchmark overview and design-size figures. Its case
browser provides filters, agent contracts, round-trip stages, file browsing,
and reference/oracle access.

- **Website:** [RTL-BenchLS overview and case browser](https://jing-wang-1999.github.io/RTL-BenchLS-Preview/) ([case browser](https://jing-wang-1999.github.io/RTL-BenchLS-Preview/review.html))
- **Official repository:** [hkust-zhiyao/RTL-BenchLS on GitHub](https://github.com/hkust-zhiyao/RTL-BenchLS)
- **Dataset:** [RTL-BenchLS on Hugging Face](https://huggingface.co/datasets/sebsastianWJ007/RTL-BenchLS)

## Browse a case

Choose a task, filter by case ID, source group, or balanced slice, and open a
case. The page identifies the agent input, expected output, reference RTL, and
verification oracle. Task 2.3 retains both whole-module and masked-region
protocol views. Open a file name to read or download its content.

“Public” and “private” are evaluation boundaries: humans may inspect reference
files, but evaluated models must not receive them. This website does not run
models or verification tools.

## Files and updates

| Path | Purpose |
| --- | --- |
| `index.html`, `home.css`, `home.js` | Benchmark homepage and compatibility redirects |
| `figures/` | Vector exports of paper figures |
| `review.html`, `app.js`, `style.css` | Case browser |
| `catalog.json` | Task index and case membership |
| `evaluation-status.json` | Verification method and evaluation metadata |
| `viewer-data/` | Script-loadable static data for the case browser |
| `cases/` | Case-specific contracts and file lists |
| `assets/` | Content-addressed specifications, RTL, scripts, and retained metadata |
| `.nojekyll`, `robots.txt` | Static publication and indexing preferences |
