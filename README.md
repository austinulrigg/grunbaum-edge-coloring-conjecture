# Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three

Supplement to *Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three* by Austin Ulrigg.

The paper constructs a cubic graph $G_3$ on 64 vertices with a polyhedral embedding in the orientable surface of genus three and a cubic graph $G_4$ on 76 vertices with a polyhedral embedding in genus four. Neither graph has a Tait coloring. For both embeddings, this repository gives the rotation system, the facial cycles, a check that the embedding is polyhedral, and the drawing and 3D model made by [PAGE](https://github.com/SanderGi/Genus). It also shows that $G_3$ and $G_4$ have genus three and four, so both embeddings have minimum genus. The same material, with interactive 3D models, is at [austinulrigg.com/post-grunbaum.html](https://austinulrigg.com/post-grunbaum.html).

| | $G_3$ | $G_4$ |
| --- | --- | --- |
| Vertices, edges, faces | 64, 96, 28 | 76, 114, 32 |
| Genus of the graph and of the embedding | 3 | 4 |
| Rotation system | [G3/rotation.txt](G3/rotation.txt) | [G4/rotation.txt](G4/rotation.txt) |
| Facial cycles | [G3/faces.txt](G3/faces.txt) | [G4/faces.txt](G4/faces.txt) |
| Drawing | [G3/drawing.svg](G3/drawing.svg), [TikZ](G3/drawing.tex) | [G4/drawing.svg](G4/drawing.svg), [TikZ](G4/drawing.tex) |
| 3D model | [G3/model.obj](G3/model.obj) | [G4/model.obj](G4/model.obj) |
| Disjoint subdivisions of $K_{3,3}$ | [G3/k33.txt](G3/k33.txt) | [G4/k33.txt](G4/k33.txt) |
| PAGE's output for the genus | [G3/page.out](G3/page.out) | [G4/page.out](G4/page.out) |

Vertices are numbered as in Figures 7 and 8 of the paper. The first line of a rotation file gives the numbers of vertices and edges, and line $i+1$ lists the neighbors of vertex $i$ in their cyclic order around it in the embedding. This is PAGE's input format. Each line of a faces file is one facial cycle, written as PAGE writes it, from a vertex back to the same vertex. PAGE traverses each face in the direction opposite to the darts in Figures 7 and 8.

## Reproducing the files

The facial cycles and the polyhedrality check use the `polyhedral-check` branch of PAGE in [austinulrigg/genus](https://github.com/austinulrigg/genus/tree/polyhedral-check), which adds `output_format="faces"` and `is_polyhedral` to PAGE's Python package.

```sh
pip install "git+https://github.com/austinulrigg/genus@polyhedral-check"
```

```python
import graph_genus as gg

rows = open("G3/rotation.txt").read().splitlines()[1:]
rotation = [[int(v) - 1 for v in row.split()] for row in rows]  # PAGE's Python input counts from 0

genus, faces = gg.embed(rotation, algorithm="none", output_format="faces")
print(genus, len(faces), gg.is_polyhedral(faces))  # 3 28 True

genus, tikz = gg.embed(rotation, algorithm="none", output_format="drawing")
genus, obj = gg.embed(rotation, algorithm="none", output_format="3D")
```

For `G4/rotation.txt` the same lines print `4 32 True`. `is_polyhedral` returns whether every facial walk is a cycle and the boundaries of any two distinct faces are disjoint or meet in a single vertex or a single edge, which is the definition of a polyhedral embedding in the paper. The drawings and 3D models come from Gunnar Brinkmann's `planar_draw`, which PAGE's package runs. Each `drawing.svg` is the matching `drawing.tex` typeset with pdfLaTeX and converted to SVG.

## The genus of the graphs

The embeddings show that $G_3$ has genus at most three and $G_4$ has genus at most four. The lower bounds come from the construction in the paper, where $X=Sn_7-\lbrace a_1a_2,b_1b_2\rbrace$. The graph $G_3$ contains three pairwise disjoint copies of $X$, on vertices 5–24, 25–44, and 45–64. The graph $G_4$ contains three copies of $X$, on vertices 4–23, 24–43, and 44–63, and $H-h$, the Heawood graph minus a vertex, on vertices 64–76. Each of these subgraphs contains a subdivision of $K_{3,3}$. The files [G3/k33.txt](G3/k33.txt) and [G4/k33.txt](G4/k33.txt) give one in each, by the branch vertices on its two sides and by its nine paths, one between each pair of branch vertices on opposite sides. Adding 20 to every vertex number maps each copy of $X$ onto the next, together with its subdivision.

Battle, Harary, Kodama, and Youngs proved that the genus of a graph is the sum of the genera of its blocks, and hence of its components. The three subdivisions in $G_3$ form a subgraph with three components. Each component is nonplanar because $K_{3,3}$ is, so this subgraph has genus at least three. An embedding of $G_3$ restricts to an embedding of the subgraph in the same surface, so $G_3$ has genus at least three. In the same way, the four subdivisions in $G_4$ show that $G_4$ has genus at least four.

PAGE's C program takes a lower bound on the genus in the environment variable `GLB`. It reads the order of the neighbors in each row of its input as a rotation, and the faces of this rotation give an upper bound. PAGE searches for an embedding of smaller genus only while the two bounds differ. With the lower bounds above, the bounds agree, so PAGE reports genus three for $G_3$ and genus four for $G_4$ without a search and writes the facial cycles of the embeddings. Run from the folder of this repository, the following commands build PAGE from [Alexander Metzger's repository](https://github.com/SanderGi/Genus) and write [G3/page.out](G3/page.out) and [G4/page.out](G4/page.out).

```sh
git clone https://github.com/SanderGi/Genus.git ../Genus
make -C ../Genus/PAGE page
STDOUT=1 GLB=3 ADJ=G3/rotation.txt ../Genus/PAGE/page > G3/page.out
STDOUT=1 GLB=4 ADJ=G4/rotation.txt ../Genus/PAGE/page > G4/page.out
```

The first line of `G3/page.out` is `Solution with 28 cycles (genus 3) found in 0 iterations:`, and the other 28 lines are the facial cycles in `G3/faces.txt`. The first line of `G4/page.out` is `Solution with 32 cycles (genus 4) found in 0 iterations:`, followed by the 32 facial cycles in `G4/faces.txt`. The two files here were made with PAGE at commit `bfaf13e`.

## References

J. Battle, F. Harary, Y. Kodama, and J. W. T. Youngs, [Additivity of the genus of a graph](https://doi.org/10.1090/S0002-9904-1962-10847-7), Bull. Amer. Math. Soc. 68 (1962), 565–568.

G. Brinkmann, [Drawing maps on oriented surfaces](https://arxiv.org/abs/2505.01480), arXiv:2505.01480 (2025).

A. Metzger and A. Ulrigg, [An efficient genus algorithm based on graph rotations](https://doi.org/10.1016/j.disc.2026.115308), Discrete Math. 349 (2026), no. 12, Article 115308.
