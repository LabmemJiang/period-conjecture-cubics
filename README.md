# Smooth affine cubics and tests for motivic periods

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/affine-cubic-periods)

Every rational Nori motive over $\overline{\mathbb Q}$ embeds into a Tate twist of the top cohomology of a smooth rational affine cubic hypersurface over $\mathbb Q$. A second construction uses coefficients in $\{0,1,-1\}$ and gives the complex points the homotopy type of a bouquet of spheres of a single dimension.

Section 6 uses these embeddings to reduce the Grothendieck period conjecture to a criterion for individual vanishing integrals on these cubics. The criterion remains to be established in general.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
