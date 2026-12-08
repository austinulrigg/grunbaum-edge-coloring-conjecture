# Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three

Supplement to *Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three* by Austin Ulrigg.

For the embeddings of $G_3$ and $G_4$ in genus three and four, this repository gives the rotation system, the facial cycles, a check that the embedding is polyhedral, and the drawing and 3D model made by [PAGE](https://github.com/SanderGi/Genus) [[3]](#references). It also shows that both embeddings have minimum genus. It also gives the embeddings of the smaller counterexamples on 54 and 66 vertices in Section 5 of the paper. A web version with interactive 3D models is at [austinulrigg.com/post-grunbaum.html](https://austinulrigg.com/post-grunbaum.html).

| | $G_3$ | $G_4$ |
| --- | --- | --- |
| Vertices, edges, faces | 64, 96, 28 | 76, 114, 32 |
| Genus of the graph and of the embedding | 3 | 4 |
| Rotation system | [G3/rotation.txt](G3/rotation.txt) | [G4/rotation.txt](G4/rotation.txt) |
| Facial cycles | [G3/faces.txt](G3/faces.txt) | [G4/faces.txt](G4/faces.txt) |
| Drawing | [G3/drawing.svg](G3/drawing.svg), [TikZ](G3/drawing.tex) | [G4/drawing.svg](G4/drawing.svg), [TikZ](G4/drawing.tex) |
| 3D model | [G3/model.obj](G3/model.obj) | [G4/model.obj](G4/model.obj) |
| PAGE's output for the genus | [G3/page.out](G3/page.out) | [G4/page.out](G4/page.out) |

Vertices are numbered as in Figures 7 and 8 of the paper. The first line of a rotation file gives the numbers of vertices and edges, and line $i+1$ lists the neighbors of vertex $i$ in their cyclic order around it in the embedding. This is PAGE's input format. Each line of a faces file is one facial cycle, written as PAGE writes it, from a vertex back to the same vertex. PAGE traverses each face in the direction opposite to the darts in Figures 7 and 8.

## Reproducing the files

The polyhedrality check uses the `polyhedral-check` branch of PAGE in [austinulrigg/genus](https://github.com/austinulrigg/genus/tree/polyhedral-check), which adds `is_polyhedral` to PAGE's Python package.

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

For `G4/rotation.txt` the same lines print `4 32 True`. `is_polyhedral` returns whether every facial walk is a cycle and the boundaries of any two distinct faces are disjoint or meet in a single vertex or a single edge, which is the definition of a polyhedral embedding in the paper. The drawings come from Gunnar Brinkmann's `planar_draw` [[2]](#references), which PAGE's package runs, and the 3D models come from PAGE's 3D output, written by Alexander Metzger. Each `drawing.svg` is the matching `drawing.tex` typeset with pdfLaTeX and converted to SVG.

## The genus of the graphs

The graph $G_3$ contains three pairwise disjoint copies of $X=Sn_7-\lbrace a_1a_2,b_1b_2\rbrace$, and $G_4$ contains three copies of $X$ and the Heawood graph minus a vertex, all pairwise disjoint. Each of these subgraphs contains a subdivision of $K_{3,3}$. Since genus is additive over blocks [[1]](#references), $G_3$ has genus at least three and $G_4$ has genus at least four. Given these lower bounds as `GLB`, PAGE reports genus three and four. From the folder of this repository, these commands build PAGE from [Alexander Metzger's repository](https://github.com/SanderGi/Genus) and write [G3/page.out](G3/page.out) and [G4/page.out](G4/page.out).

```sh
git clone https://github.com/SanderGi/Genus.git ../Genus
make -C ../Genus/PAGE page
STDOUT=1 GLB=3 ADJ=G3/rotation.txt ../Genus/PAGE/page > G3/page.out
STDOUT=1 GLB=4 ADJ=G4/rotation.txt ../Genus/PAGE/page > G4/page.out
```

The first lines of the two files are `Solution with 28 cycles (genus 3) found in 0 iterations:` and `Solution with 32 cycles (genus 4) found in 0 iterations:`, and the other lines are the facial cycles. The files here were made with PAGE at commit `bfaf13e`.

## The counterexamples on 54 and 66 vertices

Section 5 of the paper gives a smaller counterexample in genus three. Let $B$ be the Blanuša snark on 18 vertices with graph6 code `Q???C@?GCoOoDO[?CcAO_?k?J??`, with its vertices numbered $0,\dots,17$ in the order of the code, and let $B'$ be obtained from $B$ by contracting the edges $\lbrace 3,13\rbrace$ and $\lbrace 6,16\rbrace$. By Lemma 2 of the paper, an embedding of $B'$ in the torus in which every face is bounded by a cycle, two faces share at most one edge, and the order is alternating at both new vertices gives a graph on 54 vertices with a polyhedral embedding in genus three and no Tait coloring. A star product of this graph with the Heawood graph gives one on 66 vertices in genus four.

| | $B'$ | 54 vertices | 66 vertices |
| --- | --- | --- | --- |
| Vertices, edges, faces | 16, 25, 9 | 54, 81, 23 | 66, 99, 27 |
| Genus of the embedding | 1 | 3 | 4 |
| Rotation system | [Bprime/rotation.txt](Bprime/rotation.txt) | [G54/rotation.txt](G54/rotation.txt) | [G66/rotation.txt](G66/rotation.txt) |
| Facial cycles | [Bprime/faces.txt](Bprime/faces.txt) | [G54/faces.txt](G54/faces.txt) | [G66/faces.txt](G66/faces.txt) |
| Drawing | | [TikZ](G54/drawing.tex) | [TikZ](G66/drawing.tex) |

The files use the same formats as for $G_3$ and $G_4$. Vertex $i$ of [Bprime/rotation.txt](Bprime/rotation.txt) is the vertex of $B$ given in [Bprime/labels.txt](Bprime/labels.txt): vertices $1,\dots,13$ are $0,\dots,12$, and $14,15,16$ are $14,15,17$. Vertex 4 is the contracted edge $\lbrace 3,13\rbrace$, with the order $11,2,13,3$, that is $10,1,12,2$ in the labels of $B$, and vertex 7 is the contracted edge $\lbrace 6,16\rbrace$, with the order $12,10,16,9$, that is $11,9,17,8$. In both orders the neighbors of $3$ (resp. $6$) alternate with the neighbors of $13$ (resp. $16$). Vertices $1,\dots,53$ of the graphs on 54 and 66 vertices are the same, and vertex 54 of the graph on 54 vertices is replaced by the Heawood graph minus a vertex, numbered $54,\dots,66$.

The same lines as above give the following. The embedding of $B'$ is not polyhedral, since faces 3 and 4 of [Bprime/faces.txt](Bprime/faces.txt) meet in the two vertices 4 and 7 and have no common edge. Lemma 2 does not need it to be, so for $B'$ we check the two conditions of Lemma 2 directly.

For `G54/rotation.txt` and `G66/rotation.txt` the lines above print `3 23 True` and `4 27 True`. For `Bprime/rotation.txt` they print `1 9 False`, and these lines check the two conditions:

```python
edges = [{frozenset(f[i:i + 2]) for i in range(len(f) - 1)} for f in faces]
print(all(len(set(f[:-1])) == len(f) - 1 for f in faces))  # True: every face is a cycle
print(max(len(a & b) for i, a in enumerate(edges) for b in edges[i + 1:]))  # 1
```

## References

[1] J. Battle, F. Harary, Y. Kodama, and J. W. T. Youngs, [Additivity of the genus of a graph](https://doi.org/10.1090/S0002-9904-1962-10847-7), Bull. Amer. Math. Soc. 68 (1962), 565–568.

[2] G. Brinkmann, [Drawing maps on oriented surfaces](https://arxiv.org/abs/2505.01480), arXiv:2505.01480 (2025).

[3] A. Metzger and A. Ulrigg, [An efficient genus algorithm based on graph rotations](https://doi.org/10.1016/j.disc.2026.115308), Discrete Math. 349 (2026), no. 12, Article 115308.
