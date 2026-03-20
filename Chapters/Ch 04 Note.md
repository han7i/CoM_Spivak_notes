## 4. 链上的积分

### 代数预备

> （多重线性型（multilinear）， $k$ 阶张量（$k$-tensor））对于 $\mathbb{R}$ 上的向量空间 $V,$ 定义函数 \[
 T : V^{k} \to \mathbb{R}, \\
  \forall i \in [1,k]_\mathbb{Z}, T(\mathbf{v}_{1}, \dots , \mathbf{v}_{i} + \mathbf{v}_{i}^{\prime}, \dots , \mathbf{v}_{k}) = \hskip{1.5cm} \\ \hskip{1.5cm}
  T(\mathbf{v}_{1}, \dots , \mathbf{v}_{i}, \dots , \mathbf{v}_{k}) + T (\mathbf{v}_{1}, \dots , \mathbf{v}_{i}^{\prime}, \dots , \mathbf{v}_{k}),
\] 此类 $T$ 称为多重线性型，此处的 $T$ 称为 $V$ 上的 $k$ 阶张量。$V$ 上的所有 $k$ 阶张量所成集合配备运算得到向量空间 $\mathfrak{I}^k(V).$ 

> （张量积（tensor product））给定 $S \in \mathfrak{I}^k(V), T \in \mathfrak{I}^l(V),$ 定义张量积 $S \otimes T \in \mathfrak{I}^{k+l}(V):$ \[
 S \otimes T (\mathbf{v}_1, \ldots , \mathbf{v}_k, \mathbf{v}_{k+1}, \ldots \mathbf{v}_{k+l}) = \hskip{1.5cm} \\ \hskip{1.5cm}
 S(\mathbf{v}_1, \ldots \mathbf{v}_k) \cdot T(\mathbf{v}_{k+1}, \ldots \mathbf{v}_{k+l}).
\]

> 对于 $n$ 维向量空间 $V,$ 记 $\{ \mathbf{v}_i \}$ 为其一组基，$\{ \varphi_i \}$ 为对偶基，$\varphi_i(\mathbf{v}_j) = \delta_{ij}.$ 所有 \[
 \varphi_{i_1} \otimes \cdots \otimes \varphi_{i_k}, \quad 1 \leq i_1 \leq \cdots \leq i_k \leq n
\] 所成之集为 $\mathfrak{I}^k(V)$ 的一组基。$\mathfrak{I}^1(V)$ 即对偶空间 $V^*.$ 

> （交替（alternating） $k$ 阶张量） \[
 \forall i \in [1,k]_\mathbb{Z}, \omega(\mathbf{v}_1, \ldots , \mathbf{v}_i, \ldots \mathbf{v}_j, \ldots \mathbf{v}_k) = \hskip{1.5cm} \\ \hskip{1.5cm}
 -\omega(\mathbf{v}_1, \ldots , \mathbf{v}_j, \ldots \mathbf{v}_i, \ldots \mathbf{v}_k).
\] 所有交替 $k$ 阶张量所成集合记为 $\Lambda^k(V).$ \[
 \forall T \in \mathfrak{I}^k(V), \operatorname{Alt}(T)(\mathbf{v}_1, \ldots \mathbf{v}_k) := \hskip{1.5cm} \\ \hskip{1.5cm} 
 \frac{1}{k!} \sum_{\sigma \in S_k} \operatorname{sgn} \sigma \cdot T(\mathbf{v}_{\sigma(1)}, \ldots , \mathbf{v}_{\sigma(k)}),
\] 其中 $S_k$ 为 $[1,k]_{\mathbb{Z}}$ 上所有排列之集合。
$\operatorname{Alt}$ 为从张量到交替张量的投影算子，即 \[
 \forall T \in \mathfrak{I}^k(V), \operatorname{Alt}(T) \in \Lambda^k(V), \\
 \forall \omega \in \Lambda^k(V), \operatorname{Alt}(\omega) = \omega.
\] 

> （楔积（wedge product）） 对于 $\omega \in \Lambda^k(V), \eta \in \Lambda^l(V),$ 定义楔积 $\omega \wedge \eta \in \Lambda^{k+l}(V):$ \[
 \omega \wedge \eta = \frac{(k+l)!}{k!l!}\operatorname{Alt}(\omega \otimes \eta).
\] 所有 \[
 \varphi_{i_1} \wedge \cdots \wedge \varphi_{i_k}, \quad 1 \leq i_1 \leq i_k \leq n
\] 所成之集为 $\Lambda^k(V)$ 的一组基。

> （叉乘（cross product）） 对于 $\mathbf{v}_1, \ldots , \mathbf{v}_{n-1} \in \mathbb{R}^n,$ 定义 $\varphi \in \Lambda^1(\mathbb{R}^n):$ \[
 \varphi(\mathbf{w}) = \det (\mathbf{v}_1, \ldots , \mathbf{v}_{n-1}, \mathbf{w})^T,
\] 存在唯一的 $\mathbf{z} \in \mathbb{R}^n$ 满足 $\varphi(\mathbf{w}) = \langle \mathbf{w}, \mathbf{z} \rangle,$ 定义 \[
 \mathbf{v}_1 \times \cdots \times \mathbf{v}_{n-1} = \mathbf{z}.
\] 

> （$k$-形式（$k$-form））\[\begin{aligned}
  \omega: \mathbb{R}^n &\to \Lambda^k(\mathbb{R}^n_{\mathbf{p}}) \\
  \mathbf{p} &\mapsto \sum_{i_1 < \cdots < i_k} \omega_{i_1, \ldots , i_k} (\mathbf{p}) \cdot [\varphi_{i_1}(\mathbf{p}) \wedge \cdots \wedge \varphi_{i_k}(\mathbf{p})],
\end{aligned}\] 楔积部分即一组基。对于 $k > n$ 必然线性相关，进而有 $\omega(\mathbf{p}) = \mathbf{0},$ 因而 $\mathbb{R}^n$ 上最高只考虑 $n$-形式。

> 定义 $1$-形式 $\mathrm{d}f:$ \[
 \mathrm{d}f(\mathbf{p})(\mathbf{v}_{\mathbf{p}}) = Df(\mathbf{p})(\mathbf{v}),
\] 特别地， \[
 \mathrm{d}x^i(\mathbf{p})(\mathbf{v}_{\mathbf{p}}) = \mathrm{d}\pi^i(\mathbf{p})(\mathbf{v}_{\mathbf{p}}) = D\pi^i(\mathbf{p})(\mathbf{v}) = v^i, \\
 \mathrm{d}x^i(\mathbf{p}) = (\varphi_i)_{\mathbf{p}}.
\] 