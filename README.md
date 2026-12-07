# Sam Mozaffari — Experience, Product & Applied AI Portfolio

Live site: [sammozaffari.github.io/portfolio/](https://sammozaffari.github.io/portfolio/)

Static portfolio and design-system architecture documenting frontline operational work across 900+ restaurants and 50,000+ team members at KFC South Pacific, alongside source-audited AI tooling.

## Engineering & Quality Gates

This repository enforces deterministic design-system and content gates (`AGENTS.md`):

- **W3C DTCG Design Tokens (`assets/product/tokens.dtcg.json`):** Generated into CSS via `tools/build_tokens.py --check`.
- **Automated Contrast Audit (`tools/contrast_check.py`):** Fails below 4.5:1 text contrast or 3:1 control border contrast.
- **Component & Content Lint (`tools/lint_site.py`):** Validates declared `p-` component classes, type scale steps, broken local links, and clean editorial rules across all 41 pages.
- **Cross-Surface Fact Consistency (`tools/check_facts.py`):** Verifies metrics and counts match across case studies, homepage, Work index, showcases, and `llms.txt`.
- **Responsive Layout & Visual Checks (`tools/check_layout.py`, `tools/visual_check.py`):** Prevents horizontal overflow and edge collisions across desktop and mobile viewports.

## Verification

```bash
python3 tools/lint_site.py
python3 tools/check_facts.py
python3 tools/contrast_check.py
```
