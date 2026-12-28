---
title: '任意形状填充非重叠的程序化花卉图案'
date: 2026-12-28T09:44:01+08:00
draft: false
source: "Hacker News"
originalTitle: 'Project Overview ‹ Filling Arbitrary Shapes with Non-Overlapping Procedural Floral Patterns'
originalUrl: "https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/"
hnUrl: ""
points: 
comments: 
---

> ##### Groups

##### 组

> *Presenting a novel algorithm that allows filling of arbitrary shapes with interlocking, procedurally generated floral patterns, with application in typography.*

*介绍一种新算法，该算法允许将任意形状填充为交错、程序生成的花卉图案，并应用于排版。*

> It seems that the aesthetics of our current time often favors minimalism. There also seems to be a time where everything (or at least, the nice ones) is filled with ornate decorative patterns: from furniture to fabric, from weapons to wares, from medieval manuscripts to Chinese ceramics...

似乎我们当前时代的审美往往偏好 minimalism。也似乎存在一个时期，在这个时期（至少，漂亮的事物）充满 ornate decorative patterns：从 furniture 到 fabric，从 weapons 到 wares，从 medieval manuscripts 到 Chinese ceramics……

> While there exist countless distinctive styles and associated motifs, perhaps a few features are commonly shared between such artworks of decorative nature: high spatial frequency (elements are evenly distributed avoiding large clumps or voids), planarity (major elements appear laid out on a 2D surface with minimal overlapping), and plasticity (patterns may be used to fill arbitrarily-shaped areas according to need).

虽然存在无数种独特的风格及其关联的 motif，但或许某些特征被这样类装饰性艺术作品普遍共享：高空间频率（元素均匀分布，避免大块或空洞）、平面性（主要元素以 2D 表面铺展，重叠最少）和塑性（图案可按需用于填充任意形状的区域）。

> These features, while more likely natural instinct rather than actual constraint for human artists, provide interesting challenges for procedural generation programs. Here I present a program that solves these challenges. While it focuses on floral and foliage-based patterns of somewhat specific styles, I believe the core ideas can be generalized to ornamental patterns of most kinds.

这些特征虽然更可能是人类艺术家的自然直觉而非实际约束，但为 procedural generation 程序提供了有趣的挑战。下面我展示了一个程序，它解决了这些挑战。虽然它专注于某种特定风格的花卉和植被基模式，但我认为其核心思想可以推广到大多数种类的装饰性图案。

> First, generate a relatively even distribution of random points, which will serve as "anchors" for ornamental elements (such as leaves and flowers), using Poisson disk sampling (Mitchel's best candidate algorithm). Compute the Voronoi diagram of these points, which tells us the boundary of each ornamental element, if overlap is not to occur.

首先，使用 Poisson disk sampling (Mitchel's best candidate algorithm) 生成一组相对均匀分布的随机点，这些点将作为装饰元素（例如叶片和花朵）的“锚点”。计算这些点的 Voronoi 图，它告诉我们每个装饰元素的边界，假设不允许发生重叠。

> The first major problem arises when considering the necessity of connecting leaves and flowers with vines or stems (as is in nature and the majority of depictions thereof). If the vines are to connect the Voronoi sites directly, then they will overlap with the leaves and flowers that reside in the cells. In other words, the vines must go around the Voronoi cells without cutting through them.

考虑到有必要将叶子和花朵用藤蔓或茎连接起来（如同在自然界中以及大多数描绘中那样）时，第一个主要问题便随之出现。如果藤蔓要直接连接 Voronoi sites，那么它们将与位于 Voronoi cells 中的叶子和花朵重叠。换句话说，藤蔓必须绕过 Voronoi cells，而不得切穿它们。

> Alternative solutions are possible, to name one: use Delaunay triangulation instead of Voronoi, its dual, and place the leaves and flowers in the triangles whilst the vines walk along the triangle edges.

也可以有替代方案，例如：使用 Delaunay 三角剖分（Voronoi 的对偶）来代替 Voronoi，将叶片和花朵放置在三角形中，而藤蔓则沿着三角形的边行走。

> However, I went with the idea of walking around the contour of the Voronoi cells, as the final result looks more natural. The subsequent problem with this approach is that the vertices on the contours of the Voronoi cells (henceforth referred to as "Voronoi corners") are spaced unevenly, for unlike the sites which can be deliberately placed, they're more of a complication produced by the former. This unevenness will likely produce kinks and unnatural tension on the vines (and perhaps other difficulties when attaching leaves and flowers to the vines). Therefore, yet another Voronoi diagram is computed with the (unique) Vornoi corners as sites -- a Voronoi of Voronoi. Then, a few iterations of Lloyd relaxation are applied to the new Voronoi to space out the former cell vertices more evenly. The former Voronoi diagram now becomes a Voronoi-resembling diagram where each cell is equilateral-polygon-resembling.

然而，我选择沿着 Voronoi 单元的轮廓走动，因为最终结果看起来更自然。该方法带来的后续问题是，Voronoi 单元的轮廓上的顶点（此后称为 "Voronoi corners"）分布不均匀，而这些点并非可以有意放置，而是由前者产生的复杂性。这种不均匀性很可能在藤蔓上产生弯曲和不自然的张力（以及可能在将叶子和花朵附加到藤蔓时遇到其他困难）。因此，还有一个 Voronoi 图被计算，其中使用唯一的 "Voronoi corners" 作为站点——即 Voronoi of Voronoi。然后，对新的 Voronoi 进行几次 Lloyd relaxation 迭代，从而使前一代单元的顶点更加均匀分布。现在前一个 Voronoi 图变成了一个形似 Voronoi 的图，每个单元都近似于等边多边形形状。

> Next, a spanning forest is created out of the Voronoi corners, with the edges selected from the (unique, undirected) edges of the cells of the former Voronoi diagram. The strategy I employed was based on depth-first search, yet at each node, I look at all available edges and pick one which will introduce the least abrupt turn. Optionally, bias toward one turn direction to create more whirly, winding, brain-coral-like patterns. When a path can no longer be continued, or not without introducing turns sharper than a certain threshold, I simply start a new path, preferably branching off from a previously visited node with unvisited neighbor(s), or otherwise completely anew from an unvisited node.

接下来，由 Voronoi 的角构成生成一棵生成森林，边的选择取自前一幅 Voronoi 图各格子的唯一、无向边。我采用的策略基于深度优先搜索，但在每个节点，我会查看所有可用的边，并选择一个能引入最少急剧转弯的边。可选地，偏向于某一转弯方向，以创建更多卷曲、蜿蜒、类似脑珊瑚的图案。当一条路径无法继续，或者不能无断崖式转弯，则直接开始一条新路径，最好从之前访问过的节点以未访问邻居分支出来，或者完全从未访问的节点开始。

> These rules can of course be set according to the look desired. One of the many maze-generating algorithms can perhaps also be employed. The parameters can be tweaked to favor smoother turns, longer runs, fewer trees etc.

这些规则当然可以根据期望的外观进行设置。众多迷宫生成算法中的一种或许也可以被采用。这些参数可以调整，以偏向更平滑的转弯、更长的运行、更少的树等。

> Splines are subsequently used to interpolate the points on the vines, to produce a smooth and organic-looking result. Possible candidates include Catmull-Rom splines, natural cubic Bezier splines, and Hobby splines, etc. Catmull-Rom (C1 continuity) is perhaps the easiest to implement yet produces the least natural result. Both natural cubic splines, which guarantees C2 continuity, and Hobby splines, which sacrifices C- continuity for smaller variance in curvature, work well in this case. Hobby splines tend to have these larger "swings" to produce more circular paths, which can "eat" into the Voronoi cells too much sometimes. Natural cubic splines are more "true" to the original polyline, though they do look slightly less nice.

随后使用样条对藤蔓上的点进行插值，以产生平滑且看起来有机的结果。可能的候选包括 Catmull-Rom splines、natural cubic Bezier splines 和 Hobby splines 等。Catmull-Rom (C1 continuity) 也许是最容易实现的，但产生的结果最不自然。natural cubic splines（保证 C2 连续性）和 Hobby splines（以更小的曲率方差为代价牺牲 C- 连续性）在这种情况下都效果不错。Hobby splines 倾向于具有这些更大的 “swings” 以产生更圆形的路径，有时可能会过度 “eat into” Voronoi cells。natural cubic splines 对原始折线 更 “true”，尽管它们看起来稍微差一点。

> Another problem to solve before proceeding, is to clip the Voronoi cells by the desired overall bounding shape. For the simplest case, the bounding shape would be a rectangle of the dimension of the canvas; For general cases, it would be an arbitrary polygon with potential holes, as our program is set out to deal with from the beginning.

继续之前，需要解决的另一个问题，是按照所需的总体边界形状裁剪 Voronoi cells。最简单的情况是，边界形状为与画布尺寸相同的矩形；一般情况下，它会是一个带有潜在孔洞的任意多边形，而我们的程序从一开始就设计用来处理这种情况。

> This can of course be achieved with a general purpose clipping algorithm. However, due to the nature of the polygons to be clipped (convex Voronoi cells that are much smaller than the bounding shape), the following approximative technique can be used for reasonably good results, and much less complexity and much smaller code size: For each cell to be clipped, compute all the intersections between the edges of the cell and that of the bounding shape. Put these intersections, as well as any vertex of the cell that's within the bounding shape, and vice versa, into a list. Compute the convex hull of the point list -- the hull can then be used as an approximation of the clipped cell. The additional benefit of this approximation is that the property of maintaining convexity can be advantageous in later steps.

对于每个需要剪辑的细胞 (cell) 来说，计算该细胞边缘与包围形状 (bounding shape) 边缘之间的所有交点。将这些交点、以及任何位于包围形状内的细胞顶点、以及反过来、放入列表中。计算点列表的凸壳体 ( convex hull ) -- 凸壳体可作为被剪辑细胞的近似。此近似技术的额外好处是，保持凸性的属性在后续步骤中可能带来优势。

> The clipping step is performed before Lloyd's relaxation, and all boundary points are marked to be immobile during relaxation.

裁剪步骤在 Lloyd's relaxation 之前执行，并且所有边界点在 relaxation 期间被标记为静止的。

> (In some of the illustrative figures, another approximative clipping algorithm is used, which "nudges" out of bound vertices inwards into bounds, keeping the original vertex count and correspondence intact for each cell. This convenient invariant was forgone for simplicity and robustness against complex bounding shapes introduced by the aforementioned hull-based algorithm, which was adopted in the end.)

在一些示例图中，使用了另一种 approximative 削切算法，该算法 "nudges" 将超出边界的顶点向内推入边界，保持每个单元格的原始顶点数量和对应关系完整。为了简化以及提高对前文提到的 hull-based algorithm 引入的复杂边界形状的鲁棒性，舍弃了这一便利的不变性，最终采用了该 hull-based algorithm。

> Now that the scaffolding is done, it is time to plan out ornamental ornaments, more specifically: to assign each Voronoi cell to contain either a leaf or a flower, as well as a nearby vine segment to which the element shall attach. The optimal assignment would allow the element to rest at the most natural and least distorted orientation or pose.

现在骨架已完成，是时候规划装饰元素，具体来说： 为每个 Voronoi 单元指定它包含要么是 leaf 要么是 flower ， 以及一个附近的 vine 段，该元素应附着于该段。最优的分配将使 元素以最自然、 最少失真（变形） 的方向或姿态安放。

> For flowers, the following heuristic is applied: For each vine endpoint, lookup the associated cells (ones which have it as a vertex), and score them with two metrics: maximizing area and minimizing the turn angle between the tangent at the endpoint, and the line connecting the endpoint and the site. Intuitively, one wants large flowers that do not bend their necks backwards. The best cell is assigned to the endpoint, and may no longer be re-assigned.

对于花朵，应用了以下启发式方法：对于每个藤蔓端点，查找关联的单元格（其作为顶点的单元格），并使用两个指标对它们进行评分：最大化面积和最小化端点切线与连接端点和站点的线之间的转角。直观上，人们希望得到面积较大且不使茎干向后弯曲的花朵。最佳单元格被分配给端点，且不再允许重新分配。

> For leaves, the following heuristic is applied: For each free cell, lookup all associated vine segments (ones which are among its edges), and find the cell vertex that is furthest away from each of these segments. The vine segment that can introduce the furthest of the furthest vertices prevails. Intuitively, most leaves in nature are somewhat oblong shapes and one wants to orient them along the primary component of the cell shape. Each leaf is roughly bounded by the triangle formed by the segment and the far vertex.

针对叶子，以下启发式方法被应用：对于每个空闲单元格，查找所有与之相连的藤段（即属于其边缘的一条藤段），并找出该单元格中每个藤段最远离它的顶点；若某藤段使得对应的最远顶点更远，则该藤段优先。直观上，大自然中的大多数叶子都是略呈椭圆形的，并且倾向于沿着细胞形状的主要成分对齐。每片叶子大致被由该藤段与远端顶点构成的三角形限定。

> Until now, thanks to the even Poisson disk sampling, all the cells and thus their contained elements are roughly the same size, which, for certain designs, may very well work. However, in many other designs, flowers are typically the more prominent feature compared to leaves, occupying larger area and containing more detail. To enable such designs, the following modifications are made to the process:

迄今为止，得益于 Poisson disk sampling 的均匀性，所有单元格，以及因此其所包含的元素，其大小大致相同，这，对于某些设计，可能效果很好。然而，在许多其他设计中，花通常比叶子更突出，占据更大的面积并包含更多细节。为了实现这类设计，对流程进行以下修改：

> During the initial sampling with Mitchel's best candidate, each point can be given a higher "weight", which makes it "appear" closer to prospective points, causing the latter to favor locations further from it. These "heavier" samples then correspond to larger cells in the Voronoi step that follows. Power diagrams, a generalization of Voronoi diagrams, are perhaps another viable, yet more complicated approach to this effect.

在 Mitchel's best candidate 的初始采样过程中，每个点都可以被赋予更高的“权重”，使其“看起来”更接近待选点，从而促使后者倾向于选择距离它更远的位置。这些“更重”的采样点随后会对应到接下来 Voronoi 步骤中更大的单元。Power 图作为 Voronoi 图的一种推广，或许是实现此效果的另一种可行但更复杂的方法。

> During Lloyd's relaxation step on the corners, further measures need to be taken to prevent the contrast in sizes from being undone by the averaging tendencies of the operation. Instead of directly moving a corner to the centroid of the Voronoi cell of which it's site, everything is now calculated in forces, as if in a physics simulation. The corner gets a small "push" toward the centroid, as well as a "repulsion" from heavy initial sites. Small steps and simple Euler integration proved reliable.

在对角点进行的 Lloyd 的松弛步骤中，还需要采取进一步措施，以防止尺寸对比被操作的平均趋势撤销。不再直接将角移动到其所属 Voronoi 单元的质心，而是现在所有内容都以力的形式计算，仿佛在物理仿真中一样。该角会受到朝向质心的微小 "push"，同时也会受到较重初始站点产生的 "repulsion"。小步长和简单的欧拉积分被证明是可靠的。

> Finally, during spanning forest creation, when starting a new path, a corner of a heavy site will be picked if eligible; when a path reaches an eligible corner of a heavy site, it ends there. To be considered eligible, the site must not introduce sharp turns, as before. In other words, this essentially ensures that the heavy sites will end up being flowers. The cells which would've been assigned to be flowers by the original heuristic but are not blessed by heavy sites, are now given the role of "little flowers", or "buds", depending on the design.

最后，在 spanning forest 创建过程中，开始新路径时，如果符合条件，将选择一个 heavy site 的角；当路径到达 heavy site 符合条件的角时，路径即终止。为了被考虑为符合条件，该 heavy site 必须不引入尖锐的转折，正如之前所述。换言之，这基本上确保 heavy site 会最终变成 flowers。原本由 original heuristic 分配为 flowers 的 cells，但未被 heavy site 祝福的，现在根据设计被赋予了 "little flowers" 或 "buds" 的角色。

> Any un-assignable cells (typically few) at the end of the process are assigned "fallen petal". Thus each cell is one of the four: leaf, flower, bud, petal. Again, depending on different designs, these can correspond to other elements featured by the plant depicted.

过程结束时， un-assignable cells (typically few) at the end of the process are assigned 'fallen petal'。因此，每个单元格都是四种状态之一： leaf, flower, bud, petal。此外，根据不同的设计，这些可以对应所描绘植物上展示的其他元素。

> Now that the type, orientation and bounding shape of each of the ornamental element are fixed, the actual rendering of the element is up to the procedural generation artist. Here only a few techniques are listed for reference:

现在，每个装饰元素的类型、朝向和边界形状已固定，元素的实际渲染工作交给程序生成艺术家。此处仅列出少数技术供参考：

> To maximize space utilization when placing petals of a flower, cast great many rays pointing in all directions from the center of the flower, intersecting them with the cell boundary. Pick rays that travelled long enough before intersection to grow petals along. Bezier curves can be used to model the shapes of leaves and petals. Randomize the order of the petals if they overlap, to produce a more organic look.

为了在放置花瓣时最大化空间利用，从花的中心向四周投射大量射线，与细胞边界相交。选择在与细胞边界相交前行驶足够远的射线，以便沿其生长花瓣。Bezier 曲线可用于建模叶片和花瓣的形状。如果花瓣重叠，随机化顺序以产生更自然的外观。

> In addition to generating ornamental patterns of various shapes and sizes, the program can also be used to generate typefaces, turning any input font to one lavishly decorated by flowers. A few open fonts underwent the conversion, samples below. The colors are implemented with COLR table of the OTF format.

除了生成各种形状和尺寸的装饰性图案外，该程序还可以用于生成字体，即将任何输入字体转换为一款用花朵装饰得富丽堂皇的字体。少数几个开源字体完成了转换，如下面的示例。颜色是通过 OTF 格式的 COLR 表实现的。

> You can try out an online version of the [font converter here](https://malfunction.netlify.app/floral-font/).

你可以在这里尝试使用[字体转换器](https://malfunction.netlify.app/floral-font/)的在线版本。

> As a stress test, the algorithm is also applied to every frame of the popular 1-bit video, "Bad Apple".

作为压力测试，该算法还被应用到流行 1-bit 视频的每一帧，"Bad Apple"。

<iframe src="https://player.vimeo.com/video/1211611634?autoplay=1&amp;loop=1" width="640" height="640" allowfullscreen=""></iframe>

> The program is written in [Dither, a new programming language](https://dither-lang.netlify.app/) for creative coding, made by the author.

该程序是用 [Dither, a new programming language](https://dither-lang.netlify.app/) 编写的，该语言用于创意编码，由作者制作。

> The source code can be found [here (presets demo)](https://github.com/LingDong-/dither-sketches/blob/main/ornalt.dh), [here (font demo)](https://github.com/LingDong-/dither-sketches/blob/main/orntxt.dh) and [here (video demo)](https://github.com/LingDong-/dither-sketches/blob/main/ornvid.dh).

源代码可以在以下位置找到：[此处（预设演示）](https://github.com/LingDong-/dither-sketches/blob/main/ornalt.dh)，[此处（字体演示）](https://github.com/LingDong-/dither-sketches/blob/main/orntxt.dh) 和 [此处（视频演示）](https://github.com/LingDong-/dither-sketches/blob/main/ornvid.dh)。
