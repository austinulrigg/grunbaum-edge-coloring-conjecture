# Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three

Supplement to *Grünbaum's Edge-Coloring Conjecture Fails in Every Orientable Genus at Least Three* by Austin Ulrigg.

For the embeddings of $G_3$ and $G_4$ in genus three and four, this repository gives the rotation system, the facial cycles, a check that the embedding is polyhedral, the drawing in Figures 8 and 9 of the paper, and a 3D model made by [PAGE](https://github.com/SanderGi/Genus) [[4]](#references). It also shows that both embeddings have minimum genus. It also gives the embedding of $Y'$ in Figure 5 of the paper and the embeddings of the graphs on 64 and 76 vertices in Section 5. A web version with interactive 3D models of $G_3$ and $G_4$ is at [austinulrigg.com/post-grunbaum.html](https://austinulrigg.com/post-grunbaum.html).

| | $G_3$ | $G_4$ |
| --- | --- | --- |
| Vertices, edges, faces | 54, 81, 23 | 66, 99, 27 |
| Genus of the graph and of the embedding | 3 | 4 |
| Rotation system | [G3/rotation.txt](G3/rotation.txt) | [G4/rotation.txt](G4/rotation.txt) |
| Facial cycles | [G3/faces.txt](G3/faces.txt) | [G4/faces.txt](G4/faces.txt) |
| Drawing | [G3/drawing.svg](G3/drawing.svg), [TikZ](G3/drawing.tex) | [G4/drawing.svg](G4/drawing.svg), [TikZ](G4/drawing.tex) |
| 3D model | [G3/model.obj](G3/model.obj) | [G4/model.obj](G4/model.obj) |

Vertices are numbered as in Figures 8 and 9 of the paper. In $G_3$, the vertices $1,\dots,14$ are the vertices $0,7,1,2,10,11,4,5,8,9,12,14,15,17$ of the Blanuša snark $B$ of Section 4, in this order, and $15,\dots,34$ and $35,\dots,54$ are the two copies of $X=Sn_7-\lbrace a_1a_2,b_1b_2\rbrace$, in the order of the vertex numbers of $Sn_7$. In $G_4$, the vertices $1,\dots,53$ are the vertices $2,\dots,54$ of $G_3$, and $54,\dots,66$ are the Heawood graph minus a vertex, $H-h$.

The first line of a rotation file gives the numbers of vertices and edges, and line $i+1$ lists the neighbors of vertex $i$ in their cyclic order around it in the embedding, which is their clockwise order in Figures 8 and 9. This is PAGE's input format. Each line of a faces file is one facial cycle, written as PAGE writes it, from a vertex back to the same vertex. PAGE traverses each face in the direction of the darts in Figures 8 and 9.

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
print(genus, len(faces), gg.is_polyhedral(faces))  # 3 23 True

genus, obj = gg.embed(rotation, algorithm="none", output_format="3D")
```

For `G4/rotation.txt` the same lines print `4 27 True`. `is_polyhedral` returns whether every facial walk is a cycle and the boundaries of any two distinct faces are disjoint or meet in a single vertex or a single edge, which is the definition of a polyhedral embedding in the paper. The 3D models come from PAGE's 3D output, written by Alexander Metzger. Each `drawing.tex` of $G_3$ and $G_4$ is the figure of the paper as a separate LaTeX file, and each `drawing.svg` is drawn from the same coordinates.

## The genus of the graphs

The graph $G_3$ contains two disjoint copies of $X$, and $G_4$ contains two copies of $X$ and $H-h$, all pairwise disjoint. Each of these subgraphs contains a subdivision of $K_{3,3}$. Since genus is additive over blocks [[1]](#references), $G_3$ has genus at least two and $G_4$ has genus at least three. PAGE's package also runs Gunnar Brinkmann's `multi_genus` [[2]](#references), which computes the genus of a graph from the graph alone. It gives genus three for $G_3$ and four for $G_4$. With `rotation` read as above from `G3/rotation.txt`, these lines print `3`, and from `G4/rotation.txt` they print `4`.

```python
genus, _ = gg.embed(rotation, algorithm="multi_genus")
print(genus)  # 3
```

## The embedding in Figure 5

Let $B$ be the Blanuša snark on 18 vertices with graph6 code `Q???C@?GCoOoDO[?CcAO_?k?J??`, with its vertices numbered $0,\dots,17$ in the order of the code, and let $Y'$ be obtained from $B$ by contracting the edges $\lbrace 3,13\rbrace$ and $\lbrace 6,16\rbrace$ to vertices $z_1$ and $z_2$. Section 4 of the paper uses the embedding of $Y'$ in the torus in Figure 5.

| | $Y'$ |
| --- | --- |
| Vertices, edges, faces | 16, 25, 9 |
| Genus of the embedding | 1 |
| Rotation system | [Bprime/rotation.txt](Bprime/rotation.txt) |
| Facial cycles | [Bprime/faces.txt](Bprime/faces.txt) |
| Vertices of $B$ | [Bprime/labels.txt](Bprime/labels.txt) |

The files use the same formats as for $G_3$ and $G_4$. Vertex $i$ of [Bprime/rotation.txt](Bprime/rotation.txt) is the vertex of $B$ given in [Bprime/labels.txt](Bprime/labels.txt): vertices $1,\dots,13$ are $0,\dots,12$, and $14,15,16$ are $14,15,17$. Vertex 4 is $z_1$, with the order $11,2,13,3$, that is $10,1,12,2$ in the labels of $B$, and vertex 7 is $z_2$, with the order $12,10,16,9$, that is $11,9,17,8$. In both orders the neighbors of $3$ (resp. $6$) alternate with the neighbors of $13$ (resp. $16$). Read clockwise, the orders in Figure 5 are those of the rotation file.

The embedding of $Y'$ is not polyhedral, since faces 3 and 4 of [Bprime/faces.txt](Bprime/faces.txt) meet in the two vertices 4 and 7 and have no common edge. Lemma 2 does not need it to be, so for $Y'$ we check the two conditions of Lemma 2 on the faces directly. For `Bprime/rotation.txt` the lines above print `1 9 False`, and these lines check the two conditions:

```python
edges = [{frozenset(f[i:i + 2]) for i in range(len(f) - 1)} for f in faces]
print(all(len(set(f[:-1])) == len(f) - 1 for f in faces))  # True: every face is a cycle
print(max(len(a & b) for i, a in enumerate(edges) for b in edges[i + 1:]))  # 1
```

## The graphs on 64 and 76 vertices

Section 5 of the paper gives a second counterexample in genus three, on 64 vertices, formed from the Petersen graph $P$ by three successive dot products with $Sn_7$, and a star product of it with the Heawood graph on 76 vertices in genus four.

| | 64 vertices | 76 vertices |
| --- | --- | --- |
| Vertices, edges, faces | 64, 96, 28 | 76, 114, 32 |
| Genus of the embedding | 3 | 4 |
| Rotation system | [G64/rotation.txt](G64/rotation.txt) | [G76/rotation.txt](G76/rotation.txt) |
| Facial cycles | [G64/faces.txt](G64/faces.txt) | [G76/faces.txt](G76/faces.txt) |
| Drawing | [G64/drawing.svg](G64/drawing.svg), [TikZ](G64/drawing.tex) | [G76/drawing.svg](G76/drawing.svg), [TikZ](G76/drawing.tex) |
| 3D model | [G64/model.obj](G64/model.obj) | [G76/model.obj](G76/model.obj) |
| PAGE's output for the genus | [G64/page.out](G64/page.out) | [G76/page.out](G76/page.out) |

The vertices are numbered as in the drawings. In the graph on 64 vertices, the vertices $1,\dots,4$ come from $P$, and $5,\dots,24$, $25,\dots,44$ and $45,\dots,64$ are the three copies of $X$. In the graph on 76 vertices, the vertices $1,\dots,63$ are the vertices $2,\dots,64$ of the graph on 64 vertices, and $64,\dots,76$ are $H-h$. For `G64/rotation.txt` and `G76/rotation.txt` the lines above print `3 28 True` and `4 32 True`. The drawings come from Gunnar Brinkmann's `planar_draw` [[3]](#references), which PAGE's package runs:

```python
genus, tikz = gg.embed(rotation, algorithm="none", output_format="drawing")
```

Each of these two `drawing.svg` files is the matching `drawing.tex` typeset with pdfLaTeX and converted to SVG.

The graph on 64 vertices contains three pairwise disjoint copies of $X$, and the graph on 76 vertices contains three copies of $X$ and $H-h$, all pairwise disjoint, so they have genus at least three and four [[1]](#references). Given these lower bounds as `GLB`, PAGE reports genus three and four. From the folder of this repository, these commands build PAGE from [Alexander Metzger's repository](https://github.com/SanderGi/Genus) and write [G64/page.out](G64/page.out) and [G76/page.out](G76/page.out).

```sh
git clone https://github.com/SanderGi/Genus.git ../Genus
make -C ../Genus/PAGE page
STDOUT=1 GLB=3 ADJ=G64/rotation.txt ../Genus/PAGE/page > G64/page.out
STDOUT=1 GLB=4 ADJ=G76/rotation.txt ../Genus/PAGE/page > G76/page.out
```

The first lines of the two files are `Solution with 28 cycles (genus 3) found in 0 iterations:` and `Solution with 32 cycles (genus 4) found in 0 iterations:`, and the other lines are the facial cycles. The files here were made with PAGE at commit `bfaf13e`.

## References

[1] J. Battle, F. Harary, Y. Kodama, and J. W. T. Youngs, [Additivity of the genus of a graph](https://doi.org/10.1090/S0002-9904-1962-10847-7), Bull. Amer. Math. Soc. 68 (1962), 565–568.

[2] G. Brinkmann, [A practical algorithm for the computation of the genus](https://doi.org/10.26493/1855-3974.2320.c2d), Ars Math. Contemp. 22 (2022), no. 4, #P4.01.

[3] G. Brinkmann, [Drawing maps on oriented surfaces](https://arxiv.org/abs/2505.01480), arXiv:2505.01480 (2025).

[4] A. Metzger and A. Ulrigg, [An efficient genus algorithm based on graph rotations](https://doi.org/10.1016/j.disc.2026.115308), Discrete Math. 349 (2026), no. 12, Article 115308.
