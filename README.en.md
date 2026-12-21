<p align="center">
  <img src="assets/easyplot-promo-simple.png" alt="EasyPlot bar chart logo" width="720">
</p>

<p align="center">
  <img alt="AI Agent Skill" src="https://img.shields.io/badge/AI%20Agent-Skill-252A2E?style=for-the-badge">
  <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4C8C74?style=for-the-badge">
  <img alt="R and Python" src="https://img.shields.io/badge/R%20%2B%20Python-supported-568FC3?style=for-the-badge">
</p>

<div align="center">

# EasyPlot

[简体中文](./README.md) · **English**

**Create publication figures from experimental data or an existing results table.** EasyPlot uses R and ggplot2 by default and supports Python on request. It can plot your reported confidence intervals without recalculating them.

[Quick start](#quick-start) · [Palette catalog](#palette-catalog) · [Figure layouts](references/templates.md) · [Skill instructions](SKILL.md)

</div>

<details>
<summary>Preview scientific, East Asian and color vision deficiency palettes</summary>

<table>
  <tr>
    <th>ggsci and journal palettes</th>
    <th>East Asian colors</th>
    <th>Color vision deficiency candidates</th>
  </tr>
  <tr>
    <td><img src="assets/palette-gallery/01-ggsci-journals.png" alt="Scientific color swatches" width="100%"></td>
    <td><img src="assets/palette-gallery/02-china-original.png" alt="Palettes based on 2kil colors" width="100%"></td>
    <td><img src="assets/palette-gallery/04-cvd-friendly.png" alt="Discrete, sequential and diverging candidates" width="100%"></td>
  </tr>
</table>

[Search the offline palette catalog](assets/palette-gallery/index.html) · [Palette rules and sources](references/palette-library.md)
</details>

## Quick start

Load [`SKILL.md`](SKILL.md) in a client that supports agent skills. Prepare R and ggplot2 for the default workflow or Python for this example. Attach a table with groups, point estimates and lower and upper confidence limits. Include `$easyplot` if your client supports explicit invocation.

```text
$easyplot
Plot these estimates and confidence intervals in Python. Preserve the original group order
and interval endpoints. Use ggsci.npg.nrc. Export a PDF and a PNG with the plotting script.
```

Check the axis order against the table. Pick one group and verify the estimate and both endpoints. Keep the script to reproduce the figure after changing the size or palette.

## Examples

### Start with experimental observations

```text
$easyplot
Check replication and missing values before analyzing how treatment affects response.
Use the experimental unit for analysis. Report the effect size and interval.
Return a reproducible R script and a plot.
```

### Combine panels

```text
Place these plots side by side. Keep their units, use consistent group colors,
align the plotting regions and check for clipped labels at the final print width.
```

## Data, figures and exports

- **Analysis.** Review experimental units, variables, missing values, replication and uncertainty. Preserve existing analyses when plotting supplied results.
- **Charts.** Create bar charts, distributions with individual observations, time series, scatter and regression plots, heat maps, diagrams and multi-panel figures.
- **Maps.** Document the basemap source, projection, extent and scale. Use `ggmapcn` for maps of China. Distinguish compromise projections such as Robinson from equal-area projections such as Equal Earth.
- **Color.** Save exact palette IDs and group order in the script. Available families include ggsci, ColorBrewer, viridis, CET, HCL, Okabe–Ito, Paul Tol, Scientific Colour Maps, cmocean and East Asian palettes.
- **Export.** Check physical size, font, format, resolution and final-size preview. Metadata, contrast, grayscale and provenance checks complement scientific review and the journal's requirements.

## Palette catalog

The [offline catalog](assets/palette-gallery/index.html) lists 335 core records and 1,202 additional ggsci iTerm schemes. Filter by family, data type or evidence for color vision accessibility, then copy an ID or code snippet. Candidates depend on whether the data are discrete, continuous or diverging and how many groups are present.

`china.*` combines source colors from 2kil and retains their names. `dongfang.*` denotes candidates derived from earlier classic palettes. The catalog records their origins separately.

For new figures without an established scheme, choose automatic matching, muted journal colors, classic scientific palettes, accessible candidates, East Asian colors or an exact ID or HEX value. One decision applies across related figures.

## Plotting conventions and limits

- Keep titles, figure numbers, captions and statistical methods outside the plot. Keep axes, units, panel labels and direct annotations inside.
- Keep group colors consistent. Grayscale and color vision simulations flag potential issues without automatically adding shapes or line types.
- Never invent observations, sample sizes, error bars, significance or other results. Record uncertainty definitions and transformations in the script or notes.
- Verify labels, legends, clipping and alignment at the final size. Consult the journal's own specifications for dimensions and fonts.

## Guides

- [Skill entry point](SKILL.md)
- [Figure templates and panel layouts](references/templates.md)
- [Diagrams, node and edge inputs, overlap checks](references/schematics.md)
- [Palette IDs, selection and provenance](references/palette-library.md)
- [Map projections and cartography](references/global-maps.md)
- [Offline color gallery](assets/palette-gallery/index.html)

## License

The [MIT License](LICENSE) covers EasyPlot's original scripts, instructions, documentation and palette designs. Third-party palettes and code retain their original licenses and attribution requirements. See [notices](assets/palette-licenses/NOTICES.md) and adjacent license files. Traditional East Asian color names and HEX values are recorded as public facts with credit to 2kil. Its website layout and design are excluded.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Feasyplot&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Feasyplot&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Feasyplot&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/easyplot">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Feasyplot&type=date&legend=top-left)
