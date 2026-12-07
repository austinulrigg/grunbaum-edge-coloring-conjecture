# Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three

Supplement to *Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three* by Austin Ulrigg.

The paper constructs a cubic graph $G_3$ on 64 vertices with a polyhedral embedding in the orientable surface of genus three and a cubic graph $G_4$ on 76 vertices with a polyhedral embedding in genus four. Neither graph has a Tait coloring. For both embeddings, this repository gives the rotation system, the facial cycles, a check that the embedding is polyhedral, and the drawing and 3D model made by [PAGE](https://github.com/SanderGi/Genus). The same material, with interactive 3D models, is at [austinulrigg.com/post-grunbaum.html](https://austinulrigg.com/post-grunbaum.html).

| | $G_3$ | $G_4$ |
| --- | --- | --- |
| Vertices, edges, faces | 64, 96, 28 | 76, 114, 32 |
| Genus of the embedding | 3 | 4 |
| Rotation system | [G3/rotation.txt](G3/rotation.txt) | [G4/rotation.txt](G4/rotation.txt) |
| Facial cycles | [G3/faces.txt](G3/faces.txt) | [G4/faces.txt](G4/faces.txt) |
| Drawing | [G3/drawing.svg](G3/drawing.svg), [TikZ](G3/drawing.tex) | [G4/drawing.svg](G4/drawing.svg), [TikZ](G4/drawing.tex) |
| 3D model | [G3/model.obj](G3/model.obj) | [G4/model.obj](G4/model.obj) |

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

PAGE's C program computes the genus of a graph. It reads the order of the neighbors in each row as a rotation, so the embedding in the rotation file gives PAGE its first upper bound on the genus. If PAGE rules out every smaller genus, it writes the facial cycles of this embedding to its output.

```sh
git clone -b polyhedral-check https://github.com/austinulrigg/genus.git
cd genus/PAGE && make page
STDOUT=1 S=1 DEG=3 ADJ=adjacency_lists/grunbaum-G3.txt ./page > grunbaum-G3.out
STDOUT=1 S=1 DEG=3 ADJ=adjacency_lists/grunbaum-G4.txt ./page > grunbaum-G4.out
```

The two input files in that branch are copies of `G3/rotation.txt` and `G4/rotation.txt`. PAGE's cycle generation uses at most 1024 MiB of memory unless the environment variable `MAX_CYCLE_MEMORY_MB` sets a larger limit.

## References

A. Metzger and A. Ulrigg, [An efficient genus algorithm based on graph rotations](https://doi.org/10.1016/j.disc.2026.115308), Discrete Math. 349 (2026), no. 12, Article 115308.

G. Brinkmann, [Drawing maps on oriented surfaces](https://arxiv.org/abs/2505.01480), arXiv:2505.01480 (2025).
