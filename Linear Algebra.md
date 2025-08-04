# Linear Algebra

## 1 Vectors and Matrices

$$
\left.
\begin{matrix}
\text{Vectors } \vec{v} \\
\text{Matrices } \mathbf{A}
\end{matrix}
\right\}
\text{ are the basic objects that we add, subtract, and multiply in linear algebra}
$$

2-dimensional vectors:    $
\vec{v} = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix}, \quad
\vec{w} = \begin{bmatrix} w_1 \\ w_2 \end{bmatrix}
$ 

**Linear combination**:   $
c\vec{v} + d\vec{w} = 
c\begin{bmatrix} v_1 \\ v_2 \end{bmatrix} +
d\begin{bmatrix} w_1 \\ w_2 \end{bmatrix} =
\begin{bmatrix} cv_1 + dw_1 \\ cv_2 + dw_2 \end{bmatrix}
$

**Length (norm)**:   $\lVert \vec{v} \rVert = \sqrt{v_1^2 + v_2^2}$ 
**Dot product**:   $\vec{v} \cdot \vec{w} = v_1w_1 + v_2w_2$

A **matrix** containing two **column vectors(列向量)**:   $
\mathbf{A} = \begin{bmatrix} 
\vec{v} & \vec{w} 
\end{bmatrix} = 
\begin{bmatrix} 
v_1 & w_1 \\ 
v_2 & w_2 
\end{bmatrix}
$ 

**Matrix-vector multiplication**:   $
\mathbf{A}\begin{bmatrix} c \\ d \end{bmatrix} = 
\begin{bmatrix} 
v_1 & w_1 \\ 
v_2 & w_2 
\end{bmatrix}
\begin{bmatrix} c \\ d \end{bmatrix} = 
\begin{bmatrix} 
cv_1 + dw_1 \\ 
cv_2 + dw_2 
\end{bmatrix} = 
c\vec{v} + d\vec{w}
$ 

The set of all $\mathbf{A}\vec{x}$ (for any $c$ and $d$) forms the **column space(列空间)** of $\mathbf{A}$ (a plane).

If $\vec{z} = \vec{v} + \vec{w}$, define:   $
\mathbf{B} = \begin{bmatrix} 
\vec{v} & \vec{w} & \vec{z} 
\end{bmatrix} = 
\begin{bmatrix} 
v_1 & w_1 & v_1 + w_1 \\ 
v_2 & w_2 & v_2 + w_2 
\end{bmatrix}
$

Then:   $
\mathbf{B}\begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix} = 
\vec{v} + \vec{w} - \vec{z} = 
\begin{bmatrix} 0 \\ 0 \end{bmatrix}
$ 

The column space of $\mathbf{B}$ is still a plane (2-dimensional). 
$\vec{v}$ and $\vec{w}$ are **linearly independent**, but $\vec{v}, \vec{w}, \vec{z}$ are **linearly dependent**.

<div STYLE="page-break-after: always;"></div>

### 1.1 Vectors and Linear Combinations

An $m \times n$ matrix $\mathbf{A}$ ($n$ vectors in $m$-dimensional space) ($m$ rows, $n$ columns):
$$
\mathbf{A} = \begin{bmatrix} 
\vec{v_1} & \vec{v_2} & \ldots & \vec{v_n}
\end{bmatrix}
$$
Questions:

1   Describe all the combinations $
\mathbf{A}\vec{x}=x_1\vec{v_1}+x_2\vec{v_2}+\ldots+x_n\vec{v_n}
$ of the columns

2   Find the numbers $x_1$ to $x_n$ that produce a desired output $
\mathbf{A}\vec{x}=\vec{b}
$

$3 \times 3$ **identity matrix(单位矩阵)**: $
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}
$ 

We have: $
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}
\begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix}
=\begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix}
$

<div STYLE="page-break-after: always;"></div>

### 1.2 Lengths and Angles from Dot Products

**COSINE FORMULA**: If $\vec{v}$ and $\vec{w}$ are nonzero vectors then $
\frac{\vec{v} \cdot \vec{w}}{\lVert \vec{v} \rVert\lVert \vec{w} \rVert}=cos\,\theta
$ 

**SCHWARZ INEQUALITY**: $
\lvert \vec{v} \cdot \vec{w} \rvert \leq \lVert \vec{v} \rVert\lVert \vec{w} \rVert
$ 

**TRIANGLE INEQUALITY**: $
\lVert \vec{v} + \vec{w} \rVert \leq \lVert \vec{v} \rVert +  \lVert \vec{w} \rVert
$ 

<div STYLE="page-break-after: always;"></div>

### 1.3 Matrices and Their Column Spaces

$
\begin{matrix}
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \\
\bold{Identity} \\
\text{matrix} \\
\text{(单位矩阵)}
\end{matrix}
\quad
\begin{matrix}
\begin{bmatrix} 2 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 5 \end{bmatrix} \\
\bold{Diagonal} \\
\text{matrix} \\
\text{(对角矩阵)}
\end{matrix}
\quad
\begin{matrix}
\begin{bmatrix} 2 & 1 & -3 \\ 0 & 4 & 7 \\ 0 & 0 & 5 \end{bmatrix} \\
\bold{Triangular} \\
\text{matrix} \\
\text{(三角矩阵)}
\end{matrix}
\quad
\begin{matrix}
\begin{bmatrix} 2 & 1 & -3 \\ 1 & 4 & 7 \\ -3 & 7 & 5 \end{bmatrix} \\
\bold{Symmetric} \\
\text{matrix} \\
\text{(对称矩阵)}
\end{matrix}
$  

Define: **Difference matrix(差分矩阵)**
$$
\mathbf{A} = \begin{bmatrix} 
\vec{a_1} & \vec{a_2} & \vec{a_3} & \vec{a_4}
\end{bmatrix} = 
\begin{bmatrix} 
-1 & 1 & 0 & 0 \\ 
0 & -1 & 1 & 0 \\
0 & 0 & -1 & 1
\end{bmatrix}
$$
Question: How does an $m \times n$ matrix $\mathbf{A}$ multiply an $n \times 1$ vector $\vec{x}$ ?

**Row picture (the way to compute)**: Compute the **dot products** of each row of $\mathbf{A}$ and the column vector $\vec{x}$
$$
\mathbf{A}\vec{x}=
\begin{bmatrix} 
-1 & 1 & 0 & 0 \\ 
0 & -1 & 1 & 0 \\
0 & 0 & -1 & 1
\end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}
=\begin{bmatrix} row\ 1 \cdot \vec{x} \\ row\ 2 \cdot \vec{x} \\ row\ 3 \cdot \vec{x} \end{bmatrix}=
\begin{bmatrix} x_2-x_1 \\ x_3-x_2 \\ x_4-x_3 \end{bmatrix}
$$
**Column picture (the way to understand)**: The matrix $\mathbf{A}$ multiplies the vector $\vec{x}$ is a **combination of the columns of $\mathbf{A}$ ** 
$$
\mathbf{A}\vec{x}=
x_1 \begin{bmatrix} -1 \\ 0 \\ 0 \end{bmatrix} +
x_2 \begin{bmatrix} 1 \\ -1 \\ 0 \end{bmatrix} +
x_3 \begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix} +
x_4 \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} =
\begin{bmatrix} x_2-x_1 \\ x_3-x_2 \\ x_4-x_3 \end{bmatrix}
$$
**Independence**:

1. Each column gives a new direction (a vector that we don't already have as a combination of previous columns)

2. The only combination of columns that produces $\mathbf{A}\vec{x}=(0,0,\ldots,0)$ is $\vec{x}=(0,0,\ldots,0)$

3. The combinations of $n$ independent columns with $n$ components fill the $n$-dimensional space $\mathbb{R}^n$ 

Theorem: The columns of a triangular matrix whose main diagonal has no zeros are independent

**Dependence**:

1. A column can be the combination of other columns
2. The combinations of $n$ dependent columns with $n$ components fill a subspace of the $n$-dimensional space $\mathbb{R}^n$ (a line or plane in 3D, for example)

**Column space**: The column space $C(\mathbf{A})$  contains all vectors $\mathbf{A}\vec{x}$ : **All combinations of the columns** 

**Span(张成空间)**: All the linear combinations of a set of vectors

**The span of the columns of $\mathbf{A}$** (independent or not) **is the column space** 

**Rank(秩)**：The number of independent columns (denoted by $r$)

A **basis(基)** for the column space: The first $r$ independent columns

**Every matrix of rank $r$ is the sum of $r$ matrices of rank one** 

**The row rank equals the column rank for every matrix** (If $\mathbf{A}$ has $r$ independent columns, then $\mathbf{A}$ has $r$ independent rows)

<div STYLE="page-break-after: always;"></div>

### 1.4 Matrix Multiplication $\mathbf{A}\mathbf{B}$ and $\mathbf{C}\mathbf{R}$ 

To multiply $\mathbf{A}\mathbf{B}$ we need *row length* (the number of columns) for $\mathbf{A}$ = *column length* (the number of rows) for $\mathbf{B}$ 

When $\mathbf{A}$ is $m \times n$ and $\mathbf{B}$ is $n \times p$, then $\mathbf{A}\mathbf{B}$ is $m \times p$ 

Four ways to compute the matrix multiplication $\mathbf{A}\mathbf{B}$:

1. **Multiply $\mathbf{A}$ times each column of $\mathbf{B}$** 
   $$
   \text{If }\mathbf{B}=\begin{bmatrix}\vec{b_1} & \ldots & \vec{b_p}\end{bmatrix}\,\text{then}\,\mathbf{A}\mathbf{B}=\begin{bmatrix}\mathbf{A}\vec{b_1} & \ldots & \mathbf{A}\vec{b_p}\end{bmatrix}
   $$
   Define: **Exchange matrix(交换矩阵)**
   $$
   \mathbf{B}=\begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}
   $$
   $$
   \,\,\,\,\,\,\,\,\,\begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}=\begin{bmatrix}\begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix}0 \\ 1 \end{bmatrix} & \begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix}1 \\ 0 \end{bmatrix}\end{bmatrix}=\begin{bmatrix}2 & 1 \\ 4 & 3 \end{bmatrix}\quad\text{(exchange the columns)}
   $$
   $$
   \begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}=\begin{bmatrix}\begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix}1 \\ 3 \end{bmatrix} & \begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix}2 \\ 4 \end{bmatrix}\end{bmatrix}=\begin{bmatrix}3 & 4 \\ 1 & 2 \end{bmatrix}\quad\text{(exchange the rows)}
   $$
   
   
   
2. **Take the dot product of each row of $\mathbf{A}$ with each column of $\mathbf{B}$**
   $$
   \begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix}5 & 6 \\ 7 & 8 \end{bmatrix}=\begin{bmatrix}row\ 1 \cdot col\ 1 & row\ 1 \cdot col\ 2 \\ row\ 2 \cdot col\ 1 & row\ 2 \cdot col\ 2\end{bmatrix}=\begin{bmatrix}19 & 22 \\ 43 & 50 \end{bmatrix}
   $$

3. **Multiply each row of $\mathbf{A}$ times $\mathbf{B}$**
   $$
   \begin{bmatrix}1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}=\begin{bmatrix}\begin{bmatrix}1 & 2 \end{bmatrix}\begin{bmatrix}0 & 1\\ 1 & 0 \end{bmatrix} \\ \begin{bmatrix}3 & 4 \end{bmatrix}\begin{bmatrix}0 & 1\\ 1 & 0 \end{bmatrix}\end{bmatrix}=\begin{bmatrix}2 & 1 \\ 4 & 3 \end{bmatrix}
   $$

4. **Multiply columns of $\mathbf{A}$ times rows of $\mathbf{B}$ (outer products)** 
   $$
   \begin{bmatrix}1 & 4 \\ 2 & 5 \\ 3 & 6\end{bmatrix}\begin{bmatrix}7 & 8 & 9 \\ 10 & 11 & 12\end{bmatrix}=\begin{bmatrix}1 \\ 2 \\ 3\end{bmatrix}\begin{bmatrix}7 & 8 & 9\end{bmatrix}+\begin{bmatrix}4 \\ 5 \\ 6\end{bmatrix}\begin{bmatrix}10 & 11 & 12\end{bmatrix}=\begin{bmatrix}7 & 8 & 9 \\ 14 & 16 & 18 \\ 21 & 24 & 27\end{bmatrix}+\begin{bmatrix}40 & 44 & 48 \\ 50 & 55 & 60 \\ 60 & 66 & 72\end{bmatrix}=\begin{bmatrix}47 & 52 & 57 \\ 64 & 71 & 78 \\ 81 & 90 & 99\end{bmatrix}
   $$

The properties of matrix multiplication:

1. **Not commutative**: In general $\mathbf{B}\mathbf{A}\neq\mathbf{A}\mathbf{B}$
   $$
   \begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix}0 & 1 \\ 1 & 0 \end{bmatrix}=\mathbf{I}
   $$

2. **Associative**: $(\mathbf{A}\mathbf{B})\mathbf{C}=\mathbf{A}(\mathbf{B}\mathbf{C})$
3. **Distributive**: $\mathbf{A}(\mathbf{B}+\mathbf{C})=\mathbf{A}\mathbf{B}+\mathbf{A}\mathbf{C}$

**Matrix factorization(矩阵分解)** $\mathbf{A}=\mathbf{C}\mathbf{R}$:

If the rank of $\mathbf{A}$ is $r$, our goal is to allow the first $r$ independent columns in $\mathbf{C}$ and to find $r$ rows in $R$

Let:
$$
\mathbf{A}=\begin{bmatrix}2 & 6 & 4 \\ 4 & 12 & 8 \\ 1 & 3 & 5\end{bmatrix}
$$
Then:
$$
\mathbf{A}=\mathbf{C}\mathbf{R}\;\;\text{is}\,\begin{bmatrix}2 & 6 & 4 \\ 4 & 12 & 8 \\ 1 & 3 & 5\end{bmatrix}=\begin{bmatrix}2 & 4 \\ 4 & 8 \\ 1 & 5 \end{bmatrix}\begin{bmatrix}1 & 3 & 0 \\ 0 & 0 & 1\end{bmatrix}
$$
The properties of $\mathbf{C}$ and $\mathbf{R}$:

1. $\mathbf{C}$ contains a full set of $r$ **independent columns** (chosen from left to right) in $\mathbf{A}$

2. $\mathbf{R}$ tells **how to recover all columns of $\mathbf{A}$ from the independent columns in $\mathbf{C}$**

3. $\mathbf{R}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}$ contains the **identity matrix $\mathbf{I}$** in the same $r$ columns that held $\mathbf{C}$ (when a column of $\mathbf{A}$ goes into $\mathbf{C}$, a column of $\mathbf{I}$ goes into $\mathbf{R}$)

4. **The dependent columns of $\mathbf{A}$ are combinations $\mathbf{C}\mathbf{F}$** of the independent columns in $\mathbf{C}$
5. The ranks of $\mathbf{C}$ and $\mathbf{R}$ equal the rank of $\mathbf{A}$ 

6. **$\mathbf{C}$ has the same column space as $\mathbf{A}$**

   **$\mathbf{R}$ has the same row space(行空间) as $\mathbf{A}$**

7. **Column $j$ of $\mathbf{A}$** = $\mathbf{C}$ times **column $j$ of $\mathbf{R}$**

   **Row $i$ of $\mathbf{A}$** = **row $i$ of $\mathbf{C}$** times $\mathbf{R}$

8. The $r$ columns of $\mathbf{C}$ are a **basis** for the column space of $\mathbf{A}$: **dimension $r$**

   The $r$ rows of $\mathbf{R}$ are a **basis** for the row space of $\mathbf{A}$: **dimension $r$**

If all columns of $\mathbf{A}$ are independent, then $\mathbf{C}=\mathbf{A}$,  $\mathbf{R}=\mathbf{I}$

An informal proof that **the row rank of $\mathbf{A}$ equals the column rank of $\mathbf{A}$**:

1. The $r$ columns of $\mathbf{C}$ are independent (they are chosen that way from $\mathbf{A}$)
2. Every column of $\mathbf{A}$ is a combination of those $r$ columns of $\mathbf{C}$ (this is $\mathbf{A}=\mathbf{C}\mathbf{R}$)
3. The $r$ rows of $\mathbf{R}$ are independent (they contain the $r \times r$ matrix $\mathbf{I}$)
4. Every row of $\mathbf{A}$ is a combination of the $r$ rows of $\mathbf{R}$ (this is $\mathbf{A}=\mathbf{C}\mathbf{R}$ by rows!)

The way to find matrix $\mathbf{R}$: **Elimination**

Let:
$$
\mathbf{A}=\begin{bmatrix}1 & 3 & 4 \\ 2 & 4 & 2 \\ 3 & 7 & 6\end{bmatrix}
$$
Then:
$$
\begin{align}
&\mathbf{A}\,\,\,=\begin{bmatrix}1 & 3 & 4 \\ 2 & 4 & 2 \\ 3 & 7 & 6\end{bmatrix}\xrightarrow{\text{row reduction}}\mathbf{B}=\begin{bmatrix}1 & 3 & 4 \\ 0 & -2 & -6 \\ 0 & -2 & -6\end{bmatrix}\rightarrow\begin{matrix}\bold{upper\ triangular} \\ \bold{matrix(上三角矩阵)}\end{matrix}\,\mathbf{U}=\begin{bmatrix}1 & 3 & 4 \\ 0 & -2 & -6 \\ 0 & 0 & 0\end{bmatrix}\rightarrow\begin{bmatrix}1 & 3 & 4 \\ 0 & 1 & 3 \\ 0 & 0 & 0\end{bmatrix}\rightarrow \\ &\mathbf{R_0}=\begin{bmatrix}1 & 0 & -5 \\ 0 & 1 & 3 \\ 0 & 0 & 0\end{bmatrix}
\end{align}
$$
Hence:
$$
\mathbf{A}=\begin{bmatrix}1 & 3 & 4 \\ 2 & 4 & 2 \\ 3 & 7 & 6\end{bmatrix}=\begin{bmatrix}1 & 3 \\ 2 & 4 \\ 3 & 7 \end{bmatrix}\begin{bmatrix}1 & 0 & -5 \\ 0 & 1 & 3\end{bmatrix}=\mathbf{C}\mathbf{R}
$$
For a $n \times n$ matrix $\mathbf{A}$, if its rank $r<n$:

1. $\mathbf{A}$ has no **inverse matrix(逆矩阵)**: it is **not invertible(不可逆)**
2. The **determinant(行列式)** of $\mathbf{A}$ is zero

The matrix $\mathbf{R}$ in $\mathbf{A}=\mathbf{C}\mathbf{R}$ is called the **reduced row echelon form(行简化阶梯形)** of $\mathbf{A}$, denoted by $RREF(\mathbf{A})$ 

<div STYLE="page-break-after: always;"></div>

### Thoughts on Chapter 1

Each of the $m$ equations in $\mathbf{A}\vec{x}=\vec{b}$ represents a flat surface:
$$
2x+5y-4z=6\quad\text{is a plane in three-dimensonal space}\\
2x+5y-4z+7w=9\quad\text{is a 3D plane (hyperplane?) in four-dimensional space}
$$
Here is what we expect for a random $m \times n$ matrix $\mathbf{A}$:

$m<n$     Probably many solutions to the $m$ equations $\mathbf{A}\vec{x}=\vec{b}$

$m=n$     Probably one solution to the $n$ equations $\mathbf{A}\vec{x}=\vec{b}$

$m>n$     Probably no solution: too many equations with only $n$ unknowns in $\vec{x}$

But this count is not necessarily what we get! Columns of $\mathbf{A}$ can be combinations of previous columns: nothing new. An equation can be a combination of previous equations. **The rank $r$ tells us the real size of our problem**, from independent columns and rows.

Proof to the **associative law** $(\mathbf{A}\mathbf{B})\mathbf{C}=\mathbf{A}(\mathbf{B}\mathbf{C})$:

1. Suppose $\mathbf{C}$ has 1 column

2. $\mathbf{AB}$ has columns $\mathbf{A}\vec{b_1},\ldots,\mathbf{A}\vec{b_n}$ and then $(\mathbf{AB})\vec{c}=c_1\mathbf{A}\vec{b_1}+\ldots+c_n\mathbf{A}\vec{b_n}$

3. $\mathbf{B}\vec{c}$ has one column $c_1\vec{b_1}+\ldots+c_n\vec{b_n}$ and then $\mathbf{A}(\mathbf{B}\vec{c})=\mathbf{A}(c_1\vec{b_1}+\ldots+c_n\vec{b_n})$

4. Linearity (**the fundamental properties of matrix multiplication by $\mathbf{A}$ as a linear transformation (线性变换): additivity (可加性) and homogeneity (齐次性)**) gives equality of the two sums

   (**Applying $\mathbf{A}$ after forming the linear combination is equivalent to applying $\mathbf{A}$ first to the basis and then forming the same linear combination**)

5. The same is true for every columns of $\mathbf{C}$

**NOTICE: For $\mathbf{A}\vec{x}$ and $\mathbf{AB}$ and $\mathbf{CR}$, we write about linear combinations of columns of $\mathbf{A}$ and $\mathbf{C}$, not about dot products of the rows! (geometric intuition > numeric operations)**

<div STYLE="page-break-after: always;"></div>

## &sect;1 Supplementary Notes to Chapter 1 from 3Blue1Brown

**The geometric understanding is what lets you judge what tools to use to solve specific problems, feel why they work, and know how to interpret the results. And the numeric understanding is what lets you actually carry through the application of those tools.**

**The connection between the computation and the visual intuitions is typically straightforward in linear algebra. When you digest these, and really understand the relationship between the geometry and the numbers, the details of this subject, as well as how it's used in practice, start to feel a lot more reasonable.**

<div STYLE="page-break-after: always;"></div>

### &sect;1.1 Vectors, what even are they?

The **physics student** perspective: Vectors are **arrows pointing in space**. What defines a given vector is its **length**, and **the direction it's pointing**. **But as long as those two facts are the same, you can move it all around and it's still the same vector**. (In linear algebra, it's almost always the case that your vector will be rooted at the origin.) Vectors that live in the flat plane are **two-dimensional**, and those sitting in broader space that humans live in are **three-dimensional**.

The **computer science student** perspective: Vectors are **ordered lists of numbers**. The **dimension** of the vector is **the length of the list**.

The **mathematician** perspective: A vector can be anything where there's a sensible notion of **vector addition(向量加法)** and **scalar multiplication(标量乘法)** (they play an important role throughout linear algebra!)
$$
\vec{v}+\vec{w} \\
\lambda\vec{v}
$$

(For example, polynomials, continuous functions, matrices, and convergent sequences can all be viewed as some sorts of *vectors*!)

Linear algebra gives the data analyst **a nice way to conceptualize many lists of numbers in a visual way**, which can seriously **clarify patterns in data**, and give **a global view of what certain operations do**. And on the flip side, it gives people like physicists and computer graphic programmers **a language to describe space and the manipulation of space using numbers that can be crunched and run through a computer**.

<div STYLE="page-break-after: always;"></div>

### &sect;1.2 Linear combinations, span, and bases

In the xy-coordinate system, there are two very special vectors:

$\hat{\imath}$: **the unit vector in the x-direction**

$\hat{\jmath}$: **the unit vector in the y-direction**

A random vector $(a,b)$ can be described as the sum of two scaled vectors: $a\hat{\imath}$ and $b\hat{\jmath}$ ($a$ and $b$ are the scalars)

$\hat{\imath}$ and $\hat{\jmath}$ are called the **basis** of a coordinate system.

We can choose a new pair of basis vectors, and it still gives us a valid way to go back and forth between pairs of numbers (scalars) and two-dimensional vectors, but the association is definitely different from the one that you get using the more standard basis of $\hat{\imath}$ and $\hat{\jmath}$.

**Any time we describe vectors numerically, it depends on an implicit choice of what basis vectors we're using.**

**Linear combination**: Scaling two vectors and adding them together
$$
a\vec{v}+b\vec{w}
$$
The **span** of $\vec{v}$ and $\vec{w}$  is the set of all their linear combinations.

It's common to represent a vector with the point at the tip of it.

When we have multiple vectors and we could remove one without reducing the span, that is to say that they are **linearly dependent**. Another way of phrasing that would be to say that one of the vectors can be expressed as a linear combination of the others, since it's already in the span of the others.

If each vector really does add another dimension to the span, they'ar said to be **linearly independent**.

(Another definition of linear independence: vectors $\vec{v}$, $\vec{w}$, $\vec{u}$ are linearly independent if the only solution to $a\vec{v}+b\vec{w}+c\vec{u}=\vec{0}$ is $a=b=c=0$)

**The basis of a vector space is a set of linearly independent vectors that span that full space**.

<div STYLE="page-break-after: always;"></div>

### &sect;1.3 Matrices as linear transformations

In linear algebra, **linear transformation** can be viewed as a kind of **function**: It take in some vector and spit out another vector.

Why use the word **transformation**? $\implies$ It's a kind of **movement**.

A transformation is **linear** if it has two properties:

1. All lines remain lines, without getting curved.
2. The origin must remain fixed in place.

We can think of linear transformation as "keeping grid lines **parallel** and **evenly spaced**".

If we want to describe linear transformations numerically, we can simply **record where the two basis vectors $\hat{\imath}$ and $\hat{\jmath}$ each land**, and everything else will follow from that.
$$
\vec{v}=a\hat{\imath}+b\hat{\jmath} \\
\vec{v'}=a\hat{\imath}'+b\hat{\jmath}' \\
$$
A two-dimensional linear transformation is completely described by just four numbers: **The two coordinates for where $\hat{\imath}$ lands and the two coordinates for where $\hat{\jmath}$ lands**.

It's common to package these coordinates into a $2 \times 2$ grid of numbers, called a $2 \times 2$ **matrix**, where you can interpret the **columns** as the two special vectors where $\hat{\imath}$ and $\hat{\jmath}$ lands.

If you're given a $2 \times 2$ matrix describing a linear transformation and some specific vector, and you want to know where that linear transformation takes that vector, you can **take the coordinates of the vector, multiply them by the corresponding columns of the matrix, then add together what you get**.

**Matrix-vector multiplication**: You can put the matrix on the left of the vector like it's **a function that applies to the vector**.
$$
\text{Let }\hat{\imath}'\text{ be }\begin{bmatrix}a \\ c\end{bmatrix}\text{, }\hat{\jmath}'\text{ be }\begin{bmatrix}b \\ d\end{bmatrix},\text{ and }\vec{v}\text{ be }\begin{bmatrix}x \\ y\end{bmatrix} \\
\text{Then the linear transformation can be described as a }2\times2\text{ matrix}\begin{bmatrix}a & b \\ c & d\end{bmatrix} \\
\vec{v'}=\begin{bmatrix}a & b \\ c & d\end{bmatrix}\begin{bmatrix}x \\ y\end{bmatrix}=x\begin{bmatrix}a \\ c\end{bmatrix}+y\begin{bmatrix}b \\ d\end{bmatrix}=\begin{bmatrix}ax+by \\ cx+dy\end{bmatrix}
$$
The **columns** of the matrix are **the transformed versions of the basis vectors**, and the result is **the appropriate linear combination of those vectors**.

Some linear transformations described as matrices:

$90\degree$ rotation counterclockwise: $\begin{bmatrix}0 & -1 \\1 & 0\end{bmatrix}$

Shear: $\begin{bmatrix}1 & 1 \\0 & 1\end{bmatrix}$

If the vectors $\hat{\imath}$ and $\hat{\jmath}$ are **linearly dependent**, it means that **the linear transformation squishes all of 2D space onto the line where those two vectors sit**, also known as **the one-dimensional span of those two linearly dependent vectors**.

Thoughts: 

How can we find the **inverse linear transformation** that take in $\vec{v'}$ and spit out $\vec{v}$? $\implies$ The **inverse matrix(逆矩阵)** $\mathbf{A}^{-1}$

Under what conditions is a matrix **invertible**? $\implies$ It's an $n \times n$ matrix and its rank $r=n$

<div STYLE="page-break-after: always;"></div>

### &sect;1.4 Matrix multiplication as composition

Matrix multiplication: **The composition of two linear transformation**.

**Multiplying two matrices this has the geometric meaning of applying one transformation then another.**

Note: $\mathbf{AB}$ means first applying transformation represented by $\mathbf{B}$ and then the transformation represented by $\mathbf{A}$ (read from right to left) (Why? Analogy with **the composition of functions**!)

How to compute the multiplication of two matrices? $\implies$ **Figure out where $\hat{\imath}$ and $\hat{\jmath}$ go**!
$$
\text{Let }\mathbf{M_2}\text{ be }\begin{bmatrix}a & b \\ c & d\end{bmatrix}\text{, }\mathbf{M_1}\text{ be }\begin{bmatrix}e & f \\ g & h\end{bmatrix} \\
\text{Then }\hat{\imath}\text{ initially lands at }\begin{bmatrix}e \\ g\end{bmatrix}\text{ and }\hat{\jmath}\text{ initially lands at }\begin{bmatrix}f \\ h\end{bmatrix}\text{ after applying }\mathbf{M_1} \\
\text{By multiplying }\begin{bmatrix}e \\ g\end{bmatrix}\text{ and }\begin{bmatrix}f \\ h\end{bmatrix}\text{ by }\mathbf{M_2},\text{ we can tell where }\hat{\imath}\text{ and }\hat{\jmath}\text{ end up at} \\
\mathbf{M_2M_1}=\begin{bmatrix}a & b \\ c & d \end{bmatrix}\begin{bmatrix}e & f \\ g & h \end{bmatrix}=\begin{bmatrix}\begin{bmatrix}a & b \\ c & d \end{bmatrix}\begin{bmatrix}e \\ g \end{bmatrix} & \begin{bmatrix}a & b\\ c & d \end{bmatrix}\begin{bmatrix}f \\ h \end{bmatrix}\end{bmatrix}=\begin{bmatrix}e\begin{bmatrix}a \\ c \end{bmatrix}+g\begin{bmatrix}b \\ d \end{bmatrix} & f\begin{bmatrix}a \\ c \end{bmatrix}+h\begin{bmatrix}b \\ d \end{bmatrix}\end{bmatrix}=\begin{bmatrix}ae+bg & af+bh \\ ce+dg & cf+dh \end{bmatrix}
$$
The order of applying linear transformations matters $\implies$ Matrix multiplication is **not commutative**!

We always apply linear transformations from right to left $\implies$ $(\mathbf{A}\mathbf{B})\mathbf{C}=\mathbf{A}(\mathbf{B}\mathbf{C})$ $\implies$ Matrix multiplication is **associative**!

<div STYLE="page-break-after: always;"></div>

### &sect;1.5 Linear transformations in three dimensions

The three standard basis vectors that we typically use in three-dimensional space: $\hat{\imath}$, $\hat{\jmath}$, and $\hat{k}$

$90\degree$ rotation around the y-axis: $\begin{bmatrix}0 & 0 & 1 \\ 0 & 1 & 0 \\ -1 & 0 & 0\end{bmatrix}$ 

3D matrix multiplication is pretty important for fields like **computer graphics and robotics**. **Rotations in three dimensions can be hard to describe, but they're easier to understand if you break them down as the composition of separate, easier-to-think-about rotations**.

Thought: We can connect **$3 \times 3$ matrices** with **quaternions(四元数)**, since they can both represent **rotations in 3D spaces**!

<div STYLE="page-break-after: always;"></div>

## 2 Solving Linear Equations $\mathbf{A}\vec{x}=\vec{b}$

**Square matrix**: $n \times n$

$\mathbf{A}\vec{x}=\vec{b}$ gives $n$ equations, which have $n$ unknowns in the vector $\vec{x}$

Often but not always there is one solution $\vec{x}$ for each $\vec{b}$

In this case $\mathbf{A}$ has an **inverse** $\mathbf{A}^{-1}$: $\mathbf{A}^{-1}\mathbf{A}=\mathbf{A}\mathbf{A}^{-1}=\mathbf{I}$
$$
\mathbf{A}\vec{x}=\vec{b}\xrightarrow{\text{Multiplying by }\mathbf{A}^{-1}}\vec{x}=\mathbf{A}^{-1}\vec{b}
$$

$$
\mathbf{A}\vec{x}=\vec{b}\xrightarrow{\text{elimination}}\text{triangular system(三角方程组) }\mathbf{U}\vec{x}=\vec{c}\xrightarrow{\text{back substitution(回代法)}}\text{the solution }\vec{x}!
$$

The key matrices in this chapter:
$$
\begin{matrix}\text{Coefficient matrix }\mathbf{A}\\\text{系数矩阵}\end{matrix}\quad\begin{matrix}\text{Upper triangular }\mathbf{U}\\\text{上三角矩阵}\end{matrix}\quad\begin{matrix}\text{Lower triangular }\mathbf{L}\\\text{下三角矩阵}\end{matrix}
$$

$$
\begin{matrix}\text{Elimination matrix }\mathbf{E_ij}\\\text{消元矩阵}\end{matrix}\quad\begin{matrix}\text{Overall elimination }\mathbf{E}\\\text{整体消元矩阵}\end{matrix}\quad\begin{matrix}\text{Inverse matrix }\mathbf{A}^{-1}\\\text{逆矩阵}\end{matrix}
$$

$$
\begin{matrix}\text{Permutation matrix }\mathbf{P}\\\text{置换矩阵}\end{matrix}\quad\begin{matrix}\text{Transpose matrix }\mathbf{A}^{T}\\\text{转置矩阵}\end{matrix}\quad\begin{matrix}\text{Symmertric matrix }\mathbf{S}=\mathbf{S}^{T}\\\text{对称矩阵}\end{matrix}
$$

$$
\mathbf{A}\implies\mathbf{EA}=\mathbf{U}\implies\mathbf{A}=\mathbf{E}^{-1}\mathbf{U}=\mathbf{LU}\implies\vec{x}
$$

<div STYLE="page-break-after: always;"></div>

### 2.1 Elimination and Back Substitution

Three possibilities of $\mathbf{A}\vec{x}=\vec{b}$:

1. There is **no vector** $\vec{x}$ that solves $\mathbf{A}\vec{x}=\vec{b}$ $\implies$ $\mathbf{A}$ is **rank-deficient(秩亏)** and $\vec{b}$ **is not in the column space of** $\mathbf{A}$

2. There is **exactly one solution** $\vec{x}$ that solves $\mathbf{A}\vec{x}=\vec{b}$ $\implies$ $\mathbf{A}$ is **full-rank(满秩)** and **has an inverse matrix** $\mathbf{A}^{-1}$

3. There are **infinitely many solution vectors** $\vec{x}$ that solves $\mathbf{A}\vec{x}=\vec{b}$ $\implies$ $\mathbf{A}$ is **rank-deficient** and $\vec{b}$ **is in the column space of** $\mathbf{A}$

   In this case, there will be infinitely many solutions to $\mathbf{A}\vec{X}=\vec{0}$. If $\vec{x}$ is a solution to $\mathbf{A}\vec{x}=\vec{b}$, then all the vectors $\vec{x}+\alpha\vec{X}$ solve the same equations.
   $$
   \text{For any number }\alpha\quad\mathbf{A}(\vec{x}+\alpha\vec{X})=\mathbf{A}\vec{x}+\alpha\mathbf{A}\vec{X}=\vec{b}+\vec{0}=\vec{b}
   $$

**Elimination**: We do the same operations to both sides of the equation, and those operations are reversible. It simplifies the matrix $\mathbf{A}$ without changing any solution $\vec{x}$ to the equation $\mathbf{A}\vec{x}=\vec{b}$ (keeps all the solutions $\vec{x}$ and creates no new ones)

Let:
$$
\mathbf{A}=\begin{bmatrix}2&3&4\\4&11&14\\2&8&17\end{bmatrix}\quad\vec{b}=\begin{bmatrix}19\\55\\50\end{bmatrix}
$$
$\mathbf{E_{21}}$ **multiplies equation 1 by 2 and subtracts from equation 2**:
$$
\mathbf{E_{21}}=\begin{bmatrix}1&0&0\\-2&1&0\\0&0&1\end{bmatrix}\quad\mathbf{E_{21}A}=\begin{bmatrix}2&3&4\\0&5&6\\2&8&17\end{bmatrix}\quad\mathbf{E_{21}}\vec{b}=\begin{bmatrix}19\\17\\50\end{bmatrix}
$$
Then we subtract row 1 from row 3 using $\mathbf{E_{31}}$:
$$
\mathbf{E_{31}}=\begin{bmatrix}1&0&0\\0&1&0\\-1&0&1\end{bmatrix}\quad\mathbf{E_{31}E_{21}A}=\begin{bmatrix}2&3&4\\0&5&6\\0&5&13\end{bmatrix}\quad\mathbf{E_{31}E_{21}}\vec{b}=\begin{bmatrix}19\\17\\31\end{bmatrix}
$$
Finally, multiply row 2 by the number 1 and subtract form row 3:
$$
\mathbf{E_{32}}=\begin{bmatrix}1&0&0\\0&1&0\\0&-1&1\end{bmatrix}\quad\mathbf{U}=\begin{bmatrix}2&3&4\\0&5&6\\0&0&7\end{bmatrix}\quad\vec{c}=\begin{bmatrix}19\\17\\14\end{bmatrix}
$$

$$
\mathbf{U}\vec{x}=\vec{c}\quad\text{is}\;\begin{bmatrix}2&3&4\\0&5&6\\0&0&7\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}19\\17\\14\end{bmatrix}
$$

**Back substitution**:

1. The last equation $7x_3=14$ gives $x_3=2$
2. The next equation $5x_2+6\times2=17$ gives $x_2=1$
3. The first equation $2x_1+3\times1+4\times2=19$ gives $x_1=4$
4. The only solution to $\mathbf{U}\vec{x}=\vec{c}$ is $x=(4,1,2)$

Note: **The pivots(主元) on the main diagonal of $\mathbf{U}$ must be nonzero** (or there will be no solution!)

**The test for independent columns in $\mathbf{A}$ is $n$ nonzero pivots in $\mathbf{U}$ (after possible row exchanges)**

Every full-rank square matrix $\mathbf{A}$ can be reduced to a full-rank triangular matrix $\mathbf{U}$ with nonzero pivots

**Row exchanges**:

Elimination might fail and zero can appear in a pivot position:
$$
\mathbf{A}=\begin{bmatrix}2&3&4\\4&6&14\\2&8&17\end{bmatrix}\rightarrow\mathbf{B}=\mathbf{E_{31}E_{21}A}=\begin{bmatrix}2&3&4\\0&0&6\\0&5&13\end{bmatrix}
$$
We can **exchange row 2 with the zero for row 3 with the 5**:
$$
\mathbf{P}=\begin{bmatrix}1&0&0\\0&0&1\\0&1&0\end{bmatrix}\quad\mathbf{PB}=\begin{bmatrix}1&0&0\\0&0&1\\0&1&0\end{bmatrix}\begin{bmatrix}2&3&4\\0&0&6\\0&5&13\end{bmatrix}=\begin{bmatrix}2&3&4\\0&5&13\\0&0&6\end{bmatrix}
$$
We produced $\mathbf{U}$ with nonzero pivots. The row exchange was a success!

**Caution!** Sometimes the elimination is helpless: **No pivot is available**.
$$
\mathbf{A}^*=\begin{bmatrix}2&3&4\\4&6&14\\2&3&17\end{bmatrix}\rightarrow\mathbf{U}^*=\begin{bmatrix}2&3&4\\0&0&6\\0&0&13\end{bmatrix}\\
\text{The columns of }\mathbf{A}^*\text{ and }\mathbf{U}^*\text{ are dependent}\\
\text{The matrix }\mathbf{A}^*\text{ is rank-deficient}\\
\text{There will be nonzero solutions }\vec{X}\text{ to }\mathbf{A}^*\vec{X}=\vec{0}
$$
**A triangular matrix $\mathbf{U}$ has full rank exactly when its main diagonal has no zeros**

Upper triangular with an extra zero on its diagonal $\implies$ The matrix is **singular(奇异的)** (not full-rank) (no inverse)

The geometric pictures of $\mathbf{A}\vec{x}=\vec{b}$:

**The row picture**: View each of the equations as a line

1. **Parallel lines** mean **no solution**.
2. **Intersecting lines** give **one solution**. The solution is **where the lines meet**.
3. **One line twice** means **a line of solutions** (infinitely many solutions)

**The column picture**: The goal of $\mathbf{A}\vec{x}=\vec{b}$ is to **combine the columns of $\mathbf{A}$** so as to produce the vector $\vec{b}$. This is always possible when the columns of $\mathbf{A}$ ($n$ vectors in $n$-dimensional space) are independent. Then the column space of $\mathbf{A}$ contains all vectors $\vec{b}$ in $\mathbb{R}^n$. There is exactly one combination $\mathbf{A}\vec{x}$ of the columns that equals $\vec{b}$.

A way to make sure that the operations on the matrix $\mathbf{A}$ are also executed on $\vec{b}$ when you do eliminations: **To included $\vec{b}$ as an extra column with $\mathbf{A}$**. The combination $\begin{bmatrix}\mathbf{A}&\vec{b}\end{bmatrix}$ is called an **augmented matrix(增广矩阵)**.
$$
\mathbf{E_{32}E_{31}E_{21}PA}=\mathbf{U}\implies\mathbf{PA}=\mathbf{E_{21}^{-1}E_{31}^{-1}E_{32}^{-1}U}=(\mathbf{E_{32}E_{31}E_{21}})^{-1}\mathbf{U}=\mathbf{E}^{-1}\mathbf{U}\implies\mathbf{PA}=\mathbf{LU}\\
\text{When no permutations are needed, it produces }\mathbf{A}=\mathbf{LU}
$$
There are $n!$ permutation matrix $\mathbf{P}$, including $\mathbf{P}=\mathbf{I}$ for no row exchanges.

<div STYLE="page-break-after: always;"></div>

### 2.2 Elimination Matrices and Inverse Matrices

Elimination matrix $\mathbf{E_ij}$ : An identity matrix with $\mathscr{e}_{ij}=-\mathscr{l}_{ij}=-\frac{a_{ij}}{a_{jj}}$ (subtracts a multiple $\mathscr{l}_{ij}$ of equation $j$ from equation $i$)

The inverse step of elimination is addition.

The inverse of each matrix $\mathbf{E_ij}$ **adds back $\mathscr{l}_{ij}$(row $j$) to row $i$**. This leads to the inverse of their product:
$$
\mathbf{L}=\mathbf{E}^{-1}=(\mathbf{E_{32}}\mathbf{E_{31}}\mathbf{E_{21}})^{-1}
$$
**Inverse Matrix**: $\mathbf{A}^{-1}\mathbf{A}=\mathbf{A}\mathbf{A}^{-1}=\mathbf{I}$

The facts about inverse matrix:

1. **The inverse exists if and only if elimination produces $n$ pivots** (row exchanges are allowed) 

2. The matrix $\mathbf{A}$ **cannot have two different inverses**. 

   Proof by **associative law**:
   $$
   \text{Suppose }\mathbf{BA}=\mathbf{I}\text{ and }\mathbf{AC}=\mathbf{I}\implies\mathbf{B}(\mathbf{A}\mathbf{C})=(\mathbf{B}\mathbf{A})\mathbf{C}\implies\mathbf{BI}=\mathbf{IC}\implies\mathbf{B}=\mathbf{C}
   $$
   This shows that **a left inverse and a right inverse must be the same matrix**.

3. If $\mathbf{A}$ is invertible, the one and only solution to $\mathbf{A}\vec{x}=\vec{b}$ is $\vec{x}=\mathbf{A}^{-1}\vec{b}$

4. Suppose there is a nonzero vector $\vec{x}$ such that $\mathbf{A}\vec{x}=\vec{0}$, then $\mathbf{A}$ has dependent columns and cannot have an inverse (no matrix can bring $\vec{0}$ back to $\vec{x}$!)

   If $\mathbf{A}$ is invertible, then $\mathbf{A}\vec{x}=\vec{0}$ only has the zero solution $\vec{x}=\mathbf{A}^{-1}\vec{0}=\vec{0}$

5. A square matrix is invertible if and only if its columns are independent (full-rank)

6. A $2 \times 2$ matrix is invertible if and only if the number $ad-bc$ is not zero:
   $$
   \begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
   $$
   The number $ad-bc$ is the **determinant(行列式)** of $\mathbf{A}$.

   A matrix is invertible if its determinant is not zero.

7. A triangular matrix has an inverse provided no diagonal entries $d_i$ are zero:
   $$
   \text{If }\mathbf{A}=\begin{bmatrix}d_1&\times&\times&\times\\0&\cdot&\times&\times\\0&0&\cdot&\times\\0&0&0&d_n\end{bmatrix}\text{ then }\mathbf{A}^{-1}=\begin{bmatrix}\frac{1}{d_1}&\times&\times&\times\\0&\cdot&\times&\times\\0&0&\cdot&\times\\0&0&0&\frac{1}{d_n}\end{bmatrix}
   $$

**The product $\mathbf{AB}$ of matrix $\mathbf{A}$ and $\mathbf{B}$ has an inverse if and only if $\mathbf{A}$ and $\mathbf{B}$ are separately invertible (and the same size)**.
$$
(\mathbf{AB})^{-1}=\mathbf{B}^{-1}\mathbf{A}^{-1}\quad\quad(\mathbf{AB})(\mathbf{B}^{-1}\mathbf{A}^{-1})=\mathbf{AIA}^{-1}=\mathbf{AA}^{-1}=\mathbf{I}
$$
**Inverses come in reverse order**:
$$
(\mathbf{ABC})^{-1}=\mathbf{C}^{-1}\mathbf{B}^{-1}\mathbf{A}^{-1}
$$
Inverse of an elimination matrix $\mathbf{E}$: Just turn $-\mathscr{l}_{ij}$ into $\mathscr{l}_{ij}$ ! (The inverse step of elimination is addition!)

**For square matrices, an inverse on one side is automatically an inverse on the other side**.
$$
\mathbf{E}=\begin{bmatrix}1&0&0\\0&1&0\\0&-\mathscr{l}_{32}&1\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\\-\mathscr{l}_{31}&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\-\mathscr{l}_{21}&1&0\\0&0&1\end{bmatrix}=\begin{bmatrix}1&0&0\\-\mathscr{l}_{21}&1&0\\\mathscr{l}_{32}\mathscr{l}_{21}-\mathscr{l}_{31}&-\mathscr{l}_{32}&1\end{bmatrix}
$$

$$
\mathbf{E}^{-1}=\begin{bmatrix}1&0&0\\\mathscr{l}_{21}&1&0\\0&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\\\mathscr{l}_{31}&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\\0&\mathscr{l}_{32}&1\end{bmatrix}=\begin{bmatrix}1&0&0\\\mathscr{l}_{21}&1&0\\\mathscr{l}_{31}&\mathscr{l}_{32}&1\end{bmatrix}=\mathbf{L}
$$

**All the multipliers $\mathscr{l}_{ij}$ appear in their correct positions in $\mathbf{L}$** !

This remains true for all matrix sizes. Then $\mathbf{EA}=\mathbf{U}$ becomes $\mathbf{A}=\mathbf{LU}$.

<div STYLE="page-break-after: always;"></div>

### 2.3 Matrix Computations and $\mathbf{A}=\mathbf{LU}$

Question: How to compute the inverse of an $n \times n$ matrix $\mathbf{A}$?

The identity matrix $\mathbf{I}$ has $n$ columns $\vec{e_1}$, $\vec{e_2}$, $\ldots$ , $\vec{e_n}$. The inverse matrix $\mathbf{A}^{-1}$ is the solution to $\mathbf{A}\mathbf{A}^{-1}=\mathbf{I}$, which is equivalent to **$n$ equations $\mathbf{A}\vec{x_1}=\vec{e_1}$ to $\mathbf{A}\vec{x_n}=\vec{e_n}$ for the $n$ columns $\vec{x_k}$ of $\mathbf{A}^{-1}$**.
$$
\mathbf{A}\mathbf{A}^{-1}=\mathbf{I}\quad\mathbf{A}\begin{bmatrix}\vec{x_1} & \ldots & \vec{x_n}\end{bmatrix}=\begin{bmatrix}\vec{e_1} & \ldots & \vec{e_n}\end{bmatrix}
$$
**Gauss-Jordan elimination(高斯-约当消元法)**: We have a matrix $\begin{bmatrix}\mathbf{A}&\mathbf{I}\end{bmatrix}$ augmented by $n$ right hand sides (the columns of $\mathbf{I}$) so that we can solve the $n$ equations (which have the same coefficient matrix $\mathbf{A}$) together. Then as $\mathbf{A}$ changes to $\mathbf{I}$, elimination produces $\begin{bmatrix}\mathbf{I}&\mathbf{A}^{-1}\end{bmatrix}$.
$$
\begin{bmatrix}\mathbf{A}&\mathbf{I}\end{bmatrix}=\left[\begin{array}{ccc|ccc}1 & 0 & 0 & 1 & 0 & 0\\-1 & 1 & 0 & 0 & 1 & 0\\0 & -1 & 1 & 0 & 0 & 1\end{array}\right]\rightarrow\left[\begin{array}{ccc|ccc}1 & 0 & 0 & 1 & 0 & 0\\0 & 1 & 0 & 1 & 1 & 0\\0 & -1 & 1 & 0 & 0 & 1\end{array}\right]\rightarrow\left[\begin{array}{ccc|ccc}1 & 0 & 0 & 1 & 0 & 0\\0 & 1 & 0 & 1 & 1 & 0\\0 & 0 & 1 & 1 & 1 & 1\end{array}\right]=\begin{bmatrix}\mathbf{I} & \mathbf{A}^{-1}\end{bmatrix}
$$
The elimination steps on $\mathbf{A}$ **only have to be done once**. The same steps are applied to the $n$ right hand sides.

The $n$ solutions $\vec{x_i}$ to $\mathbf{A}\vec{x_i}=\vec{e_i}$ go into the $n$ columns of $\mathbf{A}^{-1}$. Here the elimination is equivalent to multiplication by $\mathbf{A}^{-1}$.

**Reducing $\mathbf{A}$ to $\mathbf{U}$ requires about $\frac{1}{3}n^3$ multiplications and $\frac{1}{3}n^3$ subtractions**:
$$
\text{The number of multiplications and subtractions needed to produce zeros below the first pivot in column 1: }\\n(n-1)=n^2-n\approx n^2\\
\text{The number of multiplications and subtractions needed to clear out the second column below the second pivot: }\\(n-1)^2\\
\vdots \\
\text{The sum:}\\
n^2+(n-1)^2+\ldots+2^2+1^2=\frac{1}{3}n(n+\frac{1}{2})(n+1)\approx\frac{1}{3}n^3
$$
**To go from $\vec{b}$ to $\vec{x}$, each right side needs $n^2$ multiplications and $n^2$ subtractions**:
$$
\text{The number of steps needed for forward elimination (from }\vec{b}\text{ to }\vec{c}\text{):}\\
(n-1)+(n-2)+\ldots+1=\frac{1}{2}(n^2-n)\\
\text{The number of steps needed for back substitution (from }\vec{c}\text{ to }\vec{x}\text{):}\\
1+2+\ldots+(n-1)+n=\frac{1}{2}(n^2+n)\\
\text{The sum:}\\
\frac{1}{2}(n^2-n)+\frac{1}{2}(n^2+n)=n^2
$$
**Going from $\vec{b}$ to $\vec{c}$ to $\vec{x}$ costs a lot less than the left side!**

According to the $n^3$ rule, the computing time is multiplied by about 8 when $n$ is multiplied by 2. For large matrices, it will take a lot of time. However, most large matrices in practice are **sparse** (many zero entries). In that case $\mathbf{A}=\mathbf{LU}$ **is much faster**.

Proof to $\mathbf{A}=\mathbf{LU}$:

Proof 1 (**the row perspective**):

When a row becomes a pivot row by elimination, it **never changes again** and becomes a part of $\mathbf{U}$.
When computing the lower rows of $\mathbf{U}$, we **subtract multiples of the pivot rows**:
$$
\text{Row 3 of }\mathbf{U}=\text{(Row 3 of }\mathbf{A}\text{)}-\mathscr{l}_{31}\text{(Row 1 of }\mathbf{U}\text{)}-\mathscr{l}_{32}\text{(Row 2 of }\mathbf{U}\text{)}
$$

$$
\implies \text{Row 3 of }\mathbf{A}=\mathscr{l}_{31}\text{(Row 1 of }\mathbf{U}\text{)}+\mathscr{l}_{32}\text{(Row 2 of }\mathbf{U}\text{)}+1\text{(Row 3 of }\mathbf{U}\text{)}=\begin{bmatrix}\mathscr{l}_{31}&\mathscr{l}_{32}&1\end{bmatrix}\mathbf{U}
$$

This is exactly row 3 of $\mathbf{A}=\mathbf{LU}$! That row of $\mathbf{L}$ holds $\mathscr{l}_{31}$,$\mathscr{l}_{32}$,1.
All rows look like this, whatever the size of $\mathbf{A}$.
With no row exchanges, we have $\mathbf{A}=\mathbf{LU}$.


Proof 2 (**the outer product perspective**):

The idea is to see elimination as **removing one column of $\mathbf{L}$ times one row of $\mathbf{U}$ from $\mathbf{A}$**.

$$
\text{Step one removes }\begin{bmatrix}1(\text{row 1})\\\mathscr{l}_{21}(\text{row 1})\\\mathscr{l}_{31}(\text{row 1})\\\mathscr{l}_{41}(\text{row 1})\end{bmatrix}\text{ from }\mathbf{A}\text{ to leave }\mathbf{A_2}=\begin{bmatrix}0&0&0&0\\0&\times&\times&\times\\0&\times&\times&\times\\0&\times&\times&\times\end{bmatrix}
$$

We removed a **rank one matrix**: column times row.
It was the column $\vec{\mathscr{l}_1}=(1,\mathscr{l}_{21},\mathscr{l}_{31},\mathscr{l}_{41})$ times row 1 of $\mathbf{A}$-the first pivot row $\vec{u_1}$.
$$
\text{Step two removes }\begin{bmatrix}0(\text{row 2 of }\mathbf{A_2})\\1(\text{row 2 of }\mathbf{A_2})\\\mathscr{l}_{32}(\text{row 2 of }\mathbf{A_2})\\\mathscr{l}_{42}(\text{row 2 of }\mathbf{A_2})\end{bmatrix}\text{ from }\mathbf{A_2}\text{ to reach }\mathbf{A_3}=\begin{bmatrix}0&0&0&0\\0&0&0&0\\0&0&\times&\times\\0&0&\times&\times\end{bmatrix}
$$

Row 2 of $\mathbf{A_2}$ was the second pivot row=second row $\vec{u_2}$ of $\mathbf{U}$.
We removed a column $\vec{\mathscr{l}_2}=(0,1,\mathscr{l}_{32},\mathscr{l}_{42})$ times that second pivot row.
Continuing in the same way, every step **removes a column $\vec{\mathscr{l}_j}$ of $\mathbf{L}$ times a pivot row $\vec{u_j}$ of $\mathbf{U}$**.
Now we **add those pieces back together**:
$$
\mathbf{A}=\vec{\mathscr{l}_1}\vec{u_1}+\vec{\mathscr{l}_2}\vec{u_2}+\ldots+\vec{\mathscr{l}_n}\vec{u_n}=\begin{bmatrix}\mathscr{l}_1&\ldots&\mathscr{l}_n\end{bmatrix}\begin{bmatrix}u_1\\\vdots\\u_n\end{bmatrix}=\mathbf{LU}
$$

**$\mathbf{A}=\mathbf{LU}$ is possible with no row exchanges and no zeros in the pivots if and only if all upper left $k \times k$ submatrices of $\mathbf{A}$ are invertible (size $k=1$ to $n$).**

The reason is that elimination is also factoring every one of those $k \times k$ corners of $\mathbf{A}$. Those corner matrices $\mathbf{A_k}$ agree with $\mathbf{L_{k}U_{k}}$.
$$
\begin{bmatrix}\mathbf{A_k}& *\\{*} & *\end{bmatrix}=\begin{bmatrix}\mathbf{L_k}& 0\\{*} & *\end{bmatrix}\begin{bmatrix}\mathbf{U_k}& *\\0 & *\end{bmatrix}\implies\mathbf{A_k}=\mathbf{L_{k}U_{k}}
$$
So each corner matrix $\mathbf{A_k}$ must be invertible to reach the final form $\mathbf{A}=\mathbf{LU}$.

<div STYLE="page-break-after: always;"></div>

### 2.4 Permutations and Transposes

A **permutation matrix** $\mathbf{P}$ has the same rows as $\mathbf{I}$ (in a certain order). $\mathbf{P}\vec{x}$ puts the components $x_1$ to $x_n$ in that new order.
$$
\begin{align}
\mathbf{P}\vec{x}=&\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}x_3\\x_1\\x_2\end{bmatrix}\\
\mathbf{P}^2\vec{x}=&\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix}^2\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}x_2\\x_3\\x_1\end{bmatrix}\\
\mathbf{P}^3\vec{x}=&\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix}^3\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\mathbf{I}\vec{x}
\end{align}
$$
There are $n!$ different permutation matrices of size $n$.

Half of the $n!$ permutations of size $n$ are **even** and half are **odd**. An even permutation needs an even number of simple row exchanges to reach the matrix $\mathbf{I}$, and an odd permutation needs an odd number of simple row exchanges to reach the matrix $\mathbf{I}$.

Properties of permutation matrices:

1. $\mathbf{P}^{-1}=\mathbf{P}^T$: The rows of any $\mathbf{P}$ is the columns of $\mathbf{P}^{-1}$.
2. The $n$ 1's appear in $n$ different rows and $n$ different columns of $\mathbf{P}$.
3. The columns of $\mathbf{P}$ are **orthogonal(正交的)**: Dot products between columns are all zero.
4. The product $\mathbf{P_{1}P_{2}}$ of permutations is a permutation. So is the inverse of $\mathbf{P}$.
5. If $\mathbf{A}$ is invertible, there is a permutation $\mathbf{P}$ to order its rows in advance, so that elimination on $\mathbf{PA}$ meets no zeros in the pivot positions. Then $\mathbf{PA}=\mathbf{LU}$.

To keep track of the permutations, we can have the matrix $\mathbf{A}$ augmented by $\begin{bmatrix}1\\2\\\vdots\\n\end{bmatrix}$.

The computation is more stable if we exchange the rows to produce the largest possible number in the pivot. All entries of $\mathbf{L}$ are $\leq 1$ when we make each pivot larger than all the numbers below it.

$\mathbf{PA}$ exchanges the rows of $\mathbf{A}$, and $\mathbf{AP}$ exchanges the columns of $\mathbf{A}$.

All $\mathbf{PAQ}$ make 36 different matrices, and the column space of $\mathbf{PAQ}$ equals the column space of $\mathbf{A}$.

The columns of $\mathbf{A}$'s **transpose matrix** $\mathbf{A}^T$ are the rows of $\mathbf{A}$.

When $\mathbf{A}$ is a $m \times n$ matrix, the transpose is $n \times m$.
$$
(\mathbf{A}^T)_{ij}=\mathbf{A}_{ji}
$$
The transpose of a lower triangular matrix is upper triangular. The transpose of $\mathbf{A}^T$ is $\mathbf{A}$.

Properties of transposes:

1. **Sum**: $(\mathbf{A}+\mathbf{B})^T=\mathbf{A}^T+\mathbf{B}^T$

2. **Product**: $(\mathbf{AB})^T=\mathbf{B}^T\mathbf{A}^T$

   Proof:

   $\mathbf{A}\vec{x}$ combines the columns of $\mathbf{A}$ while $\vec{x}^T\mathbf{A}^T$ combines the rows of $\mathbf{A}^T$. It is the same combinations of the same vectors!

   So we have:
   $$
   (\mathbf{A}\vec{x})^T=\vec{x}^T\mathbf{A}^T
   $$
    Then:
   $$
   (\mathbf{AB})^T=\begin{bmatrix}\mathbf{A}\vec{x_1}&\mathbf{A}\vec{x_2}&\ldots\end{bmatrix}^T=\begin{bmatrix}\vec{x_1}^T\mathbf{A}^T\\\vec{x_2}^T\mathbf{A}^T\\\vdots\end{bmatrix}=\mathbf{B}^T\mathbf{A}^T
   $$

3. **Inverse**: $(\mathbf{A}^{-1})^T=(\mathbf{A}^T)^{-1}$

   Proof:
   $$
   \begin{align}
   &\mathbf{A}^{-1}\mathbf{A}=\mathbf{I}\\
   \implies&(\mathbf{A}^{-1}\mathbf{A})^T=\mathbf{I}^T\\
   \implies&\mathbf{A}^T(\mathbf{A}^{-1})^T=\mathbf{I}\\
   \implies&(\mathbf{A}^{-1})^T=(\mathbf{A}^T)^{-1}
   \end{align}
   $$

Note: $\mathbf{A}^T$ is invertible exactly when $\mathbf{A}$ is invertible.

**The inner product can be represented by $\vec{x}^T\vec{y}$, and the outer product can be represented by $\vec{x}\vec{y}^T$.**

**Inner product of $\mathbf{A}\vec{x}$ with $\vec{y}$ $=$ Inner product of $\vec{x}$ with $\mathbf{A}^T\vec{y}$ !**
$$
(\mathbf{A}\vec{x})^T\vec{y}=\vec{x}^T(\mathbf{A}^T\vec{y})\\
$$
Analogy to calculus:
$$
\mathbf{A}\overset{def}{=}\frac{d}{dt}\quad\quad\vec{x}^T\vec{y}\overset{def}{=}\int_{-\infty}^{\infty}x(t)y(t)dt\\
\text{(Boundary conditions: }x(\pm\infty)=0,\,y(\pm\infty)=0\text{)}\\
(\mathbf{A}\vec{x})^T\vec{y}=\vec{x}^T(\mathbf{A}^T\vec{y})\implies\int_{-\infty}^{\infty}\frac{dx}{dt}y(t)dt=\int_{-\infty}^{\infty}x(t)(\mathbf{A}^Ty)(t)dt\\
\text{With integration by parts, we have:}\\
\int_{-\infty}^{\infty}\frac{dx}{dt}y(t)dt=\int_{-\infty}^{\infty}x(t)(-\frac{dy}{dt})dt\\
\implies\mathbf{A}^T=-\mathbf{A}=-\frac{d}{dt}\\
\text{The derivative is }\bold{anti}\text{-}\bold{symmertric}\text{ !}
$$
Symmetric matrices have $\mathbf{A}^T=\mathbf{A}$, and anti-symmetric matrices have $\mathbf{A}^T=-\mathbf{A}$.

A **symmetric matrix** has $\mathbf{S}^T=\mathbf{S}$. This means that every $s_{ij}=s_{ji}$.

**The inverse of a symmetric matrix is a symmetric matrix**:
$$
(\mathbf{S}^{-1})^T=(\mathbf{S}^T)^{-1}=\mathbf{S}^{-1}
$$
When $\mathbf{S}$ is invertible, this says $\mathbf{S}^{-1}$ is symmetric.

The matrix $\mathbf{A}^T\mathbf{A}$ and $\mathbf{A}\mathbf{A}^T$ are square symmetric matrices with positive diagonals:
$$
(\mathbf{A}^T\mathbf{A})^T=\mathbf{A}^T(\mathbf{A}^T)^T=\mathbf{A}^T\mathbf{A}\\
(\mathbf{A}\mathbf{A}^T)^T=(\mathbf{A}^T)^T\mathbf{A}^T=\mathbf{A}\mathbf{A}^T
$$
Note: **$\mathbf{A}^T\mathbf{A}$ and $\mathbf{A}\mathbf{A}^T$ are probably different matrices!**

A symmetric matrix can be factorized into triple product $\mathbf{S}=\mathbf{LDL}^T$:
$$
\begin{bmatrix}1&2\\2&7\end{bmatrix}=\begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}1&0\\0&3\end{bmatrix}\begin{bmatrix}1&2\\0&1\end{bmatrix}
$$
For a $m \times n$ rectangular matrix $\mathbf{A}$, this **saddle-point matrix(鞍点矩阵)** $\mathbf{A}$ is symmetric and important:
$$
\mathbf{S}=\begin{bmatrix}\mathbf{I}&\mathbf{A}\\\mathbf{A}^T&\mathbf{0}\end{bmatrix}\text{ has size }m+n
$$
Apply **block elimination(块消元)**, we have:
$$
\begin{bmatrix}\mathbf{I}&\mathbf{0}\\-\mathbf{A}^T&\mathbf{I}\end{bmatrix}\mathbf{S}=\begin{bmatrix}\mathbf{I}&\mathbf{0}\\-\mathbf{A}^T&\mathbf{I}\end{bmatrix}\begin{bmatrix}\mathbf{I}&\mathbf{A}\\\mathbf{A}^T&\mathbf{0}\end{bmatrix}=\begin{bmatrix}\mathbf{I}&\mathbf{A}\\\mathbf{0}&-\mathbf{A}^T\mathbf{A}\end{bmatrix}
$$

$$
\implies\mathbf{S}=\begin{bmatrix}\mathbf{I}&\mathbf{0}\\\mathbf{A}^T&\mathbf{I}\end{bmatrix}\begin{bmatrix}\mathbf{I}&\mathbf{A}\\\mathbf{0}&-\mathbf{A}^T\mathbf{A}\end{bmatrix}=\begin{bmatrix}\mathbf{I}&\mathbf{0}\\\mathbf{A}^T&\mathbf{I}\end{bmatrix}\begin{bmatrix}\mathbf{I}&\mathbf{0}\\\mathbf{0}&-\mathbf{A}^T\mathbf{A}\end{bmatrix}\begin{bmatrix}\mathbf{I}&\mathbf{A}\\\mathbf{0}&\mathbf{I}\end{bmatrix}=\mathbf{LDL}^T\\
\mathbf{S}\text{ is invertible}\Leftrightarrow\mathbf{A}^T\mathbf{A}\text{ is invertible}\Leftrightarrow\mathbf{A}\vec{x}\neq\vec{0}\text{ whenever }\vec{x}\neq\vec{0}
$$

<div STYLE="page-break-after: always;"></div>

### 2.5 Derivatives and Finite Difference Matrices(有限差分矩阵)

With **Taylor series**, we have:
$$
y(x+h) \approx y(x)+h\frac{dy}{dx}(x)+\frac{1}{2}h^2\frac{d^2y}{dx^2}(x)
$$
Question: If we know $y(x)$, $y(x+h)$, and $y(x-h)$, **how do we estimate $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$?**

We can get the approximations that:
$$
y(x+h)-y(x) \approx h\frac{dy}{dx}+\frac{1}{2}h^2\frac{d^2y}{dx^2}\\
y(x-h)-y(x) \approx -h\frac{dy}{dx}+\frac{1}{2}h^2\frac{d^2y}{dx^2}
$$
Hence:
$$
\bold{Centered}\text{ }\bold{difference}\text{ (中心差分)}\quad\frac{y(x+h)-y(x-h)}{2h}\approx\frac{dy}{dx}\\
\bold{Second}\text{ }\bold{difference}\text{ (二阶差分)}\quad\frac{y(x+h)-2y(x)+y(x-h)}{h^2}\approx\frac{d^2y}{dx^2}
$$
With these two formulas, we can now **approximate a differential equation**!

Many important differential equations are **second order** (include first and second derivatives):
$$
\frac{d^2y}{dx^2}+a\frac{dy}{dx}+by=f(x)
$$
At a typical point $x$, a good finite difference approximation is
$$
\frac{y(x+h)-2y(x)+y(x-h)}{h^2}+a\frac{y(x+h)-y(x-h)}{2h}+by(x)=f(x)
$$
Three important second difference matrices: **the fixed-fixed matrices** $\mathbf{K}$, **the free-fixed matrices** $\mathbf{T}$, and **the free-free matrices** $\mathbf{B}$. They all have the $1, -2, 1$ pattern found in approximating $\frac{d^2y}{dx^2}$. (However, the actual numbers will **reverse signs** to $$-1, 2, -1$$, and we are approximating $-\frac{d^2y}{dx^2}$!) By extending the pattern from a second difference at one point to second differences at many points, we will need matrices.

Our goal is to approximate a differential equation by $N$ difference equations at $N$ **meshpoints(网格点)**. We normally use equally spaced points $x_1=h, x_2=2h, \ldots, x_N=Nh$. The spacing $h$ is the **meshwidth(网格宽度)**. The **boundary points** are $x_0=0$ and $x_{N+1}=1$. Thus $(N+1)h$ equals the total length 1. The meshwidth is $h=\frac{1}{N+1}$. $h$ will appear in first differences, and $h^2$ appears in second differences.

Start with the equation $-\frac{d^2u}{dx^2}=f(x)$. Suppose the boundary points $x=0$ and $x=1$ are both **fixed at zero**. This means $u(0)=0$ and also $u(1)=0$. (**A second differential equation requires two boundary conditions to guarantee a unique solution!**) For the difference equation these boundary conditions translate into $u_0=0$ and $u_{N+1}=0$. The unknown numbers $u_1, u_2, \ldots, u_N$ will be **approximations** to the values $u(h), u(2h), \ldots, u(Nh)$ of the exact solution of the differential equation between $x=0$ and $x=1$.

Our unknown is the vector $\vec{U}=(u_1, \ldots, u_N)$. We need $N$ difference equations, one at each meshpoint. We express those $N$ equations as **one matrix equation**:
$$
\frac{1}{h^2}\begin{bmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{bmatrix}\begin{bmatrix}u_1\\u_2\\u_3\\u_4\end{bmatrix}=\begin{bmatrix}\frac{2u_1-u_2}{h^2}\\\frac{-u_1+2u_2-u_3}{h^2}\\\frac{-u_2+2u_3-u_4}{h^2}\\\frac{-u_3+2u_4}{h^2}\end{bmatrix}=\begin{bmatrix}f(h)\\f(2h)\\f(3h)\\f(4h)\end{bmatrix}\\
-\frac{d^2u}{dx^2}=f(x)\implies\frac{1}{h^2}\mathbf{K}\mathbf{U}=\mathbf{F}\\
\text{(For }N=4\text{ and }h=\frac{1}{5}\text{)}\\
\text{The boundary conditions }u_0=0\text{ and }u_5=0\text{ have been naturally incorporated into the matrix }\mathbf{K}\text{ !}
$$
Properties of $\mathbf{K}$:

1. **Symmetry**: $\mathbf{K}^T=\mathbf{K}$

2. **Sparsity**: All the nonzeros in $\mathbf{K}$ lie in a **band** around the main diagonal. The band has only three diagonals, so $\mathbf{K}$ is a **tridiagonal matrix(三对角矩阵)**. (This means that $\frac{1}{h^2}\mathbf{K}\mathbf{U}=\mathbf{F}$ can be quickly solved because elimination is easy and fast!)

3. **Shift-invariance(平移不变性)**: $\mathbf{K}$ has constant diagonals.

4. **$\textreferencemark$Invertibility**: $\mathbf{K}$ is invertible. It has an inverse matrix $\mathbf{K}^{-1}$ !
   $$
   \mathbf{K}_4^{-1}=\frac{1}{5}\begin{bmatrix}4&3&2&1\\3&6&4&2\\2&4&6&3\\1&2&3&4\end{bmatrix}
   $$
   The inverse matrix $\mathbf{K}^{-1}$ is also symmetric, but it is not tridiagonal. It is a **dense matrix**.

5. **Positive definite(正定)**: $\mathbf{K}$ and $\mathbf{T}$ are **positive definite**, while $\mathbf{B}$ is **positive semidefinite(半正定)**
   $$
   \bold{Pivots}
   \left\{
   \begin{matrix}
   \begin{align}
   &\text{An invertible matrix has }n\text{ nonzero pivots}\\
   &\text{A positive definite symmetric matrix has }n\text{ positive pivots}\\
   &\text{A positive semidefinite symmetric matrix has }n\text{ nonnegative pivots}
   \end{align}
   \end{matrix}
   \right.
   $$
   

$\mathbf{T}$ and $\mathbf{B}$ are variations on $\mathbf{K}$. Those variations come from **changing the boundary conditions**.

$\mathbf{T}$ is symmetric and tridiagonal like $\mathbf{K}$, but the $(1,1)$ entry in $\mathbf{T}$ is changed from 2 to 1. The first row $1,-1$ represents a **free boundary condition** $\frac{du}{dx}=0$:
$$
\mathbf{T_4}=\begin{bmatrix}1&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{bmatrix}
$$
$\mathbf{T}$ is no longer shift-invariant, because its main diagonal is not constant. But it has a simpler factorization than $\mathbf{K}$ (because every pivot of $\mathbf{T}$ equals 1):
$$
\mathbf{T}=\begin{bmatrix}1&0&0&0\\-1&1&0&0\\0&-1&1&0\\0&0&-1&1\end{bmatrix}\begin{bmatrix}1&-1&0&0\\0&1&-1&0\\0&0&1&-1\\0&0&0&1\end{bmatrix}=\mathbf{LU}
$$
$\mathbf{T}$ comes form multiplying a **backward difference(后向差分)** $\mathbf{L}$ times its transpose $\mathbf{U}=\mathbf{L}^T$. $\mathbf{U}$ is *minus* a **forward difference(前向差分)**. That gives the minus sign which makes $\mathbf{T}$ *minus* a second difference. $\mathbf{T}=\mathbf{LL}^T$ is also **positive definite**.

The inverses of $\mathbf{T},\mathbf{L},\mathbf{U}$ (beautiful!) :
$$
\mathbf{U}^{-1}=\begin{bmatrix}1&1&1&1\\0&1&1&1\\0&0&1&1\\0&0&0&1\end{bmatrix}\quad\mathbf{L}^{-1}=\begin{bmatrix}1&0&0&0\\1&1&0&0\\1&1&1&0\\1&1&1&1\end{bmatrix}\quad\mathbf{T}^{-1}=\mathbf{U}^{-1}\mathbf{L}^{-1}=\begin{bmatrix}4&3&2&1\\3&3&2&1\\2&2&2&1\\1&1&1&1\end{bmatrix}
$$
$\mathbf{B}$ is **singular** (not invertible): its determinant $=$ zero. Or we can find a nonzero vector $\vec{x}$ such that $\mathbf{B}\vec{x}=\vec{0}$:
$$
\mathbf{B_3}=\begin{bmatrix}1&-1&0\\-1&2&-1\\0&-1&1\end{bmatrix}\text{ has }\mathbf{B_3}\vec{x}=\begin{bmatrix}1&-1&0\\-1&2&-1\\0&-1&1\end{bmatrix}\begin{bmatrix}1\\1\\1\end{bmatrix}=\begin{bmatrix}0\\0\\0\end{bmatrix}
$$
The vector $\vec{x}=(1,1,1)$ solves  $\mathbf{B_3}\vec{x}=\vec{0}$. That vector $\vec{x}$ (and all the constant vectors $\vec{x}=(c,c,c)$) is in the **nullspace(零空间)** of $\mathbf{B_3}$.

Question: Why $\mathbf{B_3}$ is singular when $\mathbf{K_3}$ and $\mathbf{T_3}$ are invertible?

Analogy to physics:

Suppose we have three models. They have three masses connected by springs. The differences are at the ends (the boundaries). For $\mathbf{K_3}$, both ends are connected to **fixed supports**. For $\mathbf{T_3}$, one end is free at the top and the other is fixed at the bottom. For $\mathbf{B_3}$, both of the ends are **free**: **no support**. Now we add a weight $W$ in the middle box,

the $\mathbf{K_3}$ and $\mathbf{T_3}$ springs will adjust to that weight:
$$
\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}\begin{bmatrix}\frac{W}{2}\\W\\\frac{W}{2}\end{bmatrix}=\begin{bmatrix}0\\W\\0\end{bmatrix}
$$

$$
\begin{bmatrix}1&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}\begin{bmatrix}2W\\2W\\W\end{bmatrix}=\begin{bmatrix}0\\W\\0\end{bmatrix}
$$

(The physical meaning of the equations $\mathbf{A}\vec{u}=\vec{f}$: $\mathbf{A}$ is the **stiffness matrix(刚度矩阵)**, $\vec{u}$ is the **displacement of the masses**, and $\vec{f}$ is the **load**.)

however, the $\mathbf{B_3}$ strings cannot adjust because they have no support:
$$
\text{No solution to }\begin{bmatrix}1&-1&0\\-1&2&-1\\0&-1&1\end{bmatrix}\vec{u}=\begin{bmatrix}0\\W\\0\end{bmatrix}\text{ !}
$$
**Masses and springs lead to matrices. Elastic bars lead to differential equations**.

<div STYLE="page-break-after: always;"></div>

### Thoughts on Chapter 2

The equations $\mathbf{A}\vec{x}=\vec{b}$ that $\mathbf{A}=\mathbf{LU}$ or $\mathbf{PA}=\mathbf{LU}$ solve are the nice ones - and mathematics is not so much about nice ones.

Questions:

1. What to do if $\mathbf{A}$ is not invertible?
2. What to do if $\mathbf{A}$ is not square?
3. What to do if $\mathbf{A}$ has very many columns and/or very many rows?

Invertible $n \times n$ matrices have column space $\mathbb{R}^n$ and row space $\mathbb{R}^n$. The columns of $\mathbf{A}$ are independent and the rows of $\mathbf{A}$ are independent.

<div STYLE="page-break-after: always;"></div>

## 3 The Four Fundamental Subspaces(子空间)

Question: How do we define a **vector space**? $\implies$ The eight rules that the vectors $\vec{v}$ nd the scalars $c$ must satisfy.

The rules can be applied to matrices and functions (we can add them and multiply them by $c$ !), so we can have **matrix spaces** and **function spaces**.

Inside $\mathbb{R}^n$, we could allow only vectors $\vec{x}$ that satisfy $\mathbf{A}\vec{x}=\vec{0}$. That produces the **nullspace** of $\mathbf{A}$. All combinations of solutions to $\mathbf{A}\vec{x}=\vec{0}$ are also solutions: The nullspace is a subspace.

To solve $\mathbf{A}\vec{x}=\vec{0}$, we can factorize $\mathbf{A}$ into $\mathbf{A}=\mathbf{CR}$, and simplify $\mathbf{A}\vec{x}=\vec{0}$ to $\mathbf{R}\vec{x}=\vec{0}$.

**Basis**: A set of vectors that perfectly describes the space. Their combinations give one and only one way to produce every vector in the space. The $r$ independent columns of $\mathbf{A}$ are a basis for $C(\mathbf{A})$. The $n-r$ special solutions to $\mathbf{A}\vec{x}=\vec{0}$ are a basis for $N(\mathbf{A})$. Those subspaces $C$ and $N$ have **dimensions** $r$ and $n-r$.

All four of the matrices in $\mathbf{PA}=\mathbf{LU}$ have full rank $r=m=n$. The column space and row space of $\mathbf{A}$ are the full space $\mathbb{R}^n$. The nullspaces of $\mathbf{A}$ and $\mathbf{A}^T$ contain only the zero vectors. However, when every $m \times n$ matrix is allowed, there will surely be nonzero solutions to $\mathbf{A}\vec{x}=\vec{0}$ if $n>m$.

The four subspaces and their dimensions:

1. Column space of $\mathbf{A}$, dimension $r$
2. Row space of $\mathbf{A}$, dimension $r$
3. Nullspace of $\mathbf{A}$, dimension $n-r$
4. Nullspace of $\mathbf{A}^T$, dimension $m-r$

<div STYLE="page-break-after: always;"></div>

### 3.1 Vector Spaces and Subspaces

The vector space $\mathbb{R}^n$ contains all column vectors $\vec{v}$ of length $n$. The components $v_1$ to $v_n$ are real numbers. (When complex numbers are allowed, the space becomes $\mathbb{C}^n$!) We can find **linear combinations** $c\vec{v}+d\vec{w}$ in the vector space $\mathbb{R}^n$.

The eight fundamental rules for any vector space:

1. $\vec{x}+\vec{y}=\vec{y}+\vec{x}$

2. $\vec{x}+(\vec{y}+\vec{z})=(\vec{x}+\vec{y})+\vec{z}$

3. There is a unique **zero vector** such that $\vec{x}+\vec{0}=\vec{x}$ for all $\vec{x}$

4. For each $\vec{x}$ there is a unique vector $-\vec{x}$ such that $\vec{x}+(-\vec{x})=\vec{0}$

5. 1 times $\vec{x}$ equals $\vec{x}$

6. $(c_1c_2)\vec{x}=c_1(c_2\vec{x})$

7. $c(\vec{x}+\vec{y})=c\vec{x}+c\vec{y}$

8. $(c_1+c_2)\vec{x}=c_1\vec{x}+c_2\vec{x}$

One important requirement: All linear combinations $c\vec{v}+d\vec{w}$ **stay in the vector space**.

The idea of a **subspace**: **A vector space inside another vector space**!

The space $Z$ that only contains the zero vector $\vec{0}=(0,0,\ldots,0)$ counts as a subspace of $\mathbb{R}^n$! $Z$ is the smallest vector space. We often see $Z$ as the nullspace of an invertible matrix.

The space $\mathbb{R}^{3 \times 3}$ contains all $3 \times 3$ matrices. One subspace would be the $3 \times 3$ matrices with all 9 entries equal. $S=$ all symmetric $3 \times 3$ matrices is also a subspace.

The line of functions $y=ce^x$ (any $c$) would be a line in function space. That line contains all the solutions to the differential equation $\frac{dy}{dx}=y$. Another function space contains all quadratics $y=a+bx+cx^2$. Those are the solutions to $\frac{d^3y}{dx^3}=0$. (Linear differential equations replace linear algebraic equations $\mathbf{A}\vec{x}=\vec{0}$ when we move into function space!)

In some way the space of all $3 \times 3$ matrices is essentially the same space as $\mathbb{R}^9$. The space of functions $f(x)=a+bx+cx^2$ is essentially the same as $\mathbb{R}^3$. (**Isomorphism(同构)**!)

A plane going through $(0,0,0)$ in three-dimensional space is a vector space **inside $\mathbb{R}^3$**.It is a **subspace** of $\mathbb{R}^3$.

**DEFINITION**: A **subspace** of a vector space is a set of vectors (including **$\vec{0}$**) that satisfies two requirements: **If $\vec{v}$ and $\vec{w}$ are vectors in the subspace and $c$ is any scalar, then**

1. $\vec{v}+\vec{w}$ is in the subspace
2. $c\vec{v}$ is in the subspace

In other words, the set of vectors is **closed** under addition (and subtraction) and multiplication. **All linear combinations stay in the subspace**.

(The eight requirements are automatic since the operations follow the rules of the host space.)

Fact: **Every subspace contains the zero vector.**

The possible subspace of $\mathbb{R}^3$:

1. ($L$) Any **line** through $(0,0,0)$
2. ($P$) Any **plane** through $(0,0,0)$
3. ($\mathbb{R}^3$) The **whole space**
4. ($Z$) The **single vector** $(0,0,0)$

**DEFINITION**: The **column space** consists of **all linear combinations of the columns**. Those combinations are all possible vectors $\mathbf{A}\vec{x}$. They fill the column space $C(\mathbf{A})$.

For a $m \times n$ matrix $\mathbf{A}$, its column space is a subspace of $\mathbb{R}^m$.

**To solve $\mathbf{A}\vec{x}=\vec{b}$ is to express $\vec{b}$ as a combination of the columns. The equations $\mathbf{A}\vec{x}=\vec{b}$ are solvable if and only if $\vec{b}$ is in the column space of $\mathbf{A}$!**

The rows of $\mathbf{A}$ are the columns of $\mathbf{A}^T$.

**DEFINITION**: The **row space** of $\mathbf{A}$ is the **column space** $C(\mathbf{A}^T)$ of the transpose matrix $\mathbf{A}^T$.

 For a $m \times n$ matrix $\mathbf{A}$, its row space is a subspace of $\mathbb{R}^n$.

The equations $\mathbf{A}^T\vec{y}=\vec{c}$ are solvable exactly when the vector $\vec{c}$ is in the subspace $C(\mathbf{A}^T)=$ row space of $\mathbf{A}$.

For a rank 1 matrix $\mathbf{A}=\vec{u}\vec{v}^T$, one vector $\vec{u}$ spans the column space of $\mathbf{A}$, and one vector $\vec{v}$ spans the column space of $\mathbf{A}$.

Suppose we have a set $S$ of vectors in $\mathbb{R}^m$, and $S$ contains only $n$ vectors. If we include all combinations of the vectors in $S$, then we have a vector space $V$. In this case **the set $S$ spans $V$**. $V$ is **the smallest vector space containing $S$**.

If the $n \times n$ matrix $\mathbf{A}$ is invertible, then its columns span $\mathbb{R}^n$.

The invertible $n \times n$ matrices span the whole matrix space $\mathbb{R}^{n \times n}$. The singular $n \times n$ ($n \neq 1$) matrices also span the whole matrix space $\mathbb{R}^{n \times n}$.

<div STYLE="page-break-after: always;"></div>

### 3.2 Computing the Nullspace by Elimination: $\mathbf{A}=\mathbf{CR}$

When $\mathbf{A}$ is a square invertible matrix (rank $r=n$), the only solution to $\mathbf{A}\vec{x}=\vec{0}$ is $\vec{x}=\vec{0}$. Then the nullspace only contains the zero vector. But in general $\mathbf{A}$ has $r$ independent columns. The other $n-r$ columns are combinations of those independent columns. We will find $n-r$ vectors in the nullspace of $\mathbf{A}$-special solutions to $\mathbf{A}\vec{x}=\vec{0}$. (**These $n-r$ special solutions are linearly independent and form a basis of the nullspace of $\mathbf{A}$!**)

For matrices of all shapes, elimination will simplify $\mathbf{A}\vec{x}=\vec{0}$ to an **echelon form(阶梯形)** $\mathbf{R}\vec{x}=\vec{0}$. ($\mathbf{R}=\mathbf{I}$ when $\mathbf{A}$ is invertible.)

Let:
$$
\mathbf{R}=\begin{bmatrix}\mathbf{I} & \mathbf{F}\end{bmatrix}=\begin{bmatrix}1 & 0 & 3 & 5 \\ 0 & 1 & 4 & 6\end{bmatrix}\quad\mathbf{R}\vec{x}=\vec{0}\text{ is } \left\{\begin{matrix}x_1+3x_3+5x_4=0 \\ x_2+4x_3+6x_4=0 \end{matrix} \right.
$$

$\mathbf{R}$ is an example of a matrix in **reduced row echelon form** (the 1's in the identity matrix are the first nonzeros in their rows, and the zero rows come last if they exist). The $x_3$ and $x_4$ are the **free variables(自由变量)**, and we can freely choose $1,0$ and $0,1$:

Set $x_3=1$ and $x_4=0$.     Equation 1 gives $x_1=-3$.     Equation 2 gives $x_2=-4$.

Set $x_3=0$ and $x_4=1$.     Equation 1 gives $x_3=-5$.     Equation 2 gives $x_2=-6$.

These two solutions $\vec{s_1}=(-3,-4,1,0)$ and $\vec{s_2}=(-5,-6,0,1)$ are in the nullspace of $\mathbf{R}$. They gives $\mathbf{R}\vec{s_1}=\vec{0}$ and $\mathbf{R}\vec{s_2}=\vec{0}$. Any combination of those two solutions will also be in the nullspace. The matrix $\mathbf{R}$ times the vector $\vec{x}=c_1\vec{s_1}+c_2\vec{s_2}$ produces zero. We can call those special solutions $\vec{s_1}$ and $\vec{s_2}$ a **basis for the nullspace**.

If we want to keep the identity matrix $\mathbf{I}$ in $\mathbf{R}$ in the columns that come first, we will need a permutation matrix $\mathbf{P}$, since $\mathbf{RP}$ exchanges the columns of $\mathbf{R}$. 

Our plan: Start with any $m \times n$ matrix $\mathbf{A}$ $\implies$apply elmination and change $\mathbf{A}$ into its reduced row echelon form $\mathbf{R_0}=rref(\mathbf{A})$ $\implies$removing all zero rows of $\mathbf{R_0}$ leaves $\mathbf{R}$.

Simplest case: $\mathbf{R}=\begin{bmatrix}\mathbf{I} & \mathbf{R}\end{bmatrix}$          as in $\begin{bmatrix}1&0&3&5\\0&1&4&6\end{bmatrix}$

General case: $\mathbf{R_0}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\\\mathbf{0}&\mathbf{0}\end{bmatrix}\mathbf{P}$          as in $\begin{bmatrix}1&7&0&8\\0&0&1&9\\0&0&0&0\end{bmatrix}$

$\mathbf{I}$ and $\mathbf{R}$ have $r$ rows. The reduced matrix $\mathbf{R_0}$ and the original $\mathbf{A}$ have $m$ rows. So $\mathbf{R_0}$ have $m-r$ rows of zeros. When we remove those zero rows, we have $\mathbf{R}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}\mathbf{P}$.

When $\mathbf{A}$ is square and invertible, elimination on $\mathbf{A}$ stops at the upper triangular matrix $\mathbf{U}$. Here we allow any matrix $\mathbf{A}$ of rank $r$. Elimination continues until we reach an $r \times r$ identity matrix $\mathbf{I}$. Now we go form $\mathbf{A}$ to $\mathbf{C}$ and $\mathbf{R}$.

How does elimination work? In any order, we may execute these three different steps:

1. Subtract a multiple of one row from another row (above or below!)
2. Multiply a row by any nonzero number
3. Exchange any rows.

$$
\mathbf{A}=\begin{bmatrix}1&2&11&17\\3&7&37&57\end{bmatrix}\xrightarrow{\text{subtract 3 times row 1 from row 2}}\begin{bmatrix}1&2&11&17\\0&1&4&6\end{bmatrix}\xrightarrow{\text{subtract 2 times the new row 2 from row 1}}\begin{bmatrix}1&0&3&5\\0&1&4&6\end{bmatrix}=\mathbf{R}
$$

The elimination **inverted the leading $2 \times 2$ matrix $\mathbf{W}=\begin{bmatrix}1&2\\3&7\end{bmatrix}$**. The matrix $\mathbf{W}$ at the start of $\mathbf{A}$ became $\mathbf{I}$ at the start of $\mathbf{R}$:

$$
\mathbf{R}=\mathbf{W}^{-1}\mathbf{A}=\mathbf{W}^{-1}\begin{bmatrix}\mathbf{W}&\mathbf{H}\end{bmatrix}=\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\end{bmatrix}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}
$$

Now we see $\mathbf{H}=\mathbf{WF}$. **The matrix $\mathbf{F}$ is tellng us how to combine the independent columns of $\mathbf{A}$ to produce the dependent columns!**

$\mathbf{R}$ is completely determined by $\mathbf{A}$ (even if there are different elimination steps that lead from $\mathbf{A}$ to $\mathbf{R}$):

1. The first $r$ independent columns of $\mathbf{A}$ locates the columns of $\mathbf{R}$ containing $\mathbf{I}$. The permutation $\mathbf{P}$ puts those columns into their correct places in $\mathbf{A}$.
2. The remaining columns $\mathbf{F}$ in $\mathbf{R}$ are determined by the equation $\mathbf{H}=\mathbf{WF}$: (**Dependent columns of $\mathbf{A}$**)=(**Independent columns of $\mathbf{A}$**) times $\mathbf{F}$
3. The last $m-r$ rows of $\mathbf{R_0}$ are rows of zeros.

$$
\begin{align}
&\mathbf{A}=\begin{bmatrix}1&7&3&35\\2&14&6&70\\2&14&9&97\end{bmatrix}\xrightarrow{\text{subtract 2 times row 1 from row 2 and row 3}}\begin{bmatrix}1&7&3&35\\0&0&0&0\\0&0&3&27\end{bmatrix}\\&\xrightarrow{\text{subtract the new row 3 from row 1}}\begin{bmatrix}1&7&0&8\\0&0&0&0\\0&0&3&27\end{bmatrix}\xrightarrow{\text{divide row 3 by 3 and do row exchange}}\begin{bmatrix}1&7&0&8\\0&0&1&9\\0&0&0&0\end{bmatrix}=\mathbf{R_0}
\end{align}
$$

**The algorithm of elimination column by column**:

Elimination goes a column at a time, from left to right. After $k$ columns, that part of the matrix is in its own $rref$ form and we are ready for column $k+1$. This new column has an upper part $\vec{\mathscr{u}}$ and a lower part $\vec{\mathscr{l}}$:

$$
\text{First }k+1\text{ columns}\quad\quad\begin{bmatrix}\mathbf{I_k}&\mathbf{F_k}\\\mathbf{0}&\mathbf{0}\end{bmatrix}\mathbf{P_k}\text{ followed by }\begin{bmatrix}\vec{\mathscr{u}}\\\vec{\mathscr{l}}\end{bmatrix}
$$

Question: **Does this new column $k+1$ join with $\mathbf{I_k}$ or $\mathbf{F_k}$?**

**If $\vec{\mathscr{l}}$ is all zeros**, the new column is **dependent** on the first $k$ columns. Then $\vec{\mathscr{u}}$ joins with $\mathbf{F_k}$ to produce $\mathbf{F_{k+1}}$ in the next stop to column $k+2$.

**If $\vec{\mathscr{l}}$ is not all zero**, the new column is **independent** of the first $k$ columns. Pick any nonzero in $\vec{\mathscr{l}}$ (preferably the largest) as the pivot. Move that row of $\mathbf{A}$ up into row $k+1$. Then subtract multiples of the pivot row  to zero out all the rest of column $k+1$. (That step is expected to change the columns after $k+1$.) Column $k+1$ joins with $\mathbf{I_k}$ to produce $\mathbf{I_{k+1}}$. We are ready for column $k+2$.

At the end of elimination, we have $\mathbf{R_0}$. It tells us **the first $r$ independent columns of $\mathbf{A}$** (the columns of $\mathbf{C}$). It leads to the identity matrix $\mathbf{I}_{r \times r}$ in the row factor $\mathbf{R}$ of $\mathbf{A}=\mathbf{CR}$.

The systematic way to do the matrix factorization $\mathbf{A}=\mathbf{CR}$: Apply elimination to reduce $\mathbf{A}$ to $\mathbf{R_0}$. **Then $\mathbf{I}$ in $\mathbf{R_0}$ locates the matrix $\mathbf{C}$ of independent columns in $\mathbf{A}$**. And removing any zero rows from $\mathbf{R_0}$ produces **the row matrix $\mathbf{R}$ in $\mathbf{A}=\mathbf{CR}$**.

We have one solution to $\mathbf{R}\vec{x}=\vec{0}$ for every column of $\mathbf{F}$ in $\mathbf{R}$: **The special solutions to $\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}\mathbf{P}\vec{x}=\vec{0}$ are the columns of $\mathbf{P}^T\begin{bmatrix}-\mathbf{F}\\\mathbf{I}\end{bmatrix}$!**

$$
\mathbf{R}\vec{x}=\vec{0}\quad\quad\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}\mathbf{P}\text{ times }\mathbf{P}^T\begin{bmatrix}-\mathbf{F}\\\mathbf{I}\end{bmatrix}\text{ reduces to }\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}\begin{bmatrix}-\mathbf{F}\\\mathbf{I}\end{bmatrix}=\begin{bmatrix}\mathbf{0}\end{bmatrix}
$$

Suppose $\mathbf{A}$ has more columns than rows, then $\mathbf{A}\vec{x}=\vec{0}$ has more unknowns than equations ($n>m$). There must be **at least $n-m$ free columns**. **$\mathbf{A}\vec{x}=\vec{0}$ must have nonzero solutions** in $N(\mathbf{A})$.

**The nullspace is a subspace. Its dimension is the number of free variables.**

**The three steps of block elimination**:

1. Exchange columns of $\mathbf{A}$ by $\mathbf{P}_C$ and exchange rows of $\mathbf{A}$ by $\mathbf{P}_R$ to put the $r$ independent columns first and $r$ independent rows first in $\mathbf{P}_{R}\mathbf{A}\mathbf{P}_{C}$:
   $$
   \mathbf{P}_{R}\mathbf{A}\mathbf{P}_{C}=\begin{bmatrix}\mathbf{W}&\mathbf{H}\\\mathbf{J}&\mathbf{K}\end{bmatrix}\quad\quad\mathbf{C}=\begin{bmatrix}\mathbf{W}\\\mathbf{J}\end{bmatrix}\text{ and }\mathbf{B}=\begin{bmatrix}\mathbf{W}&\mathbf{H}\end{bmatrix}\text{ have full rank }r
   $$
   The $r \times r$ matrix $\mathbf{W}$ is invertible.

   Proof:

   From the matrix factorization $\mathbf{A}=\mathbf{CR}$, we have $\mathbf{B}=\mathbf{WR}$. Since $\mathbf{B}$ and $\mathbf{R}$ have rank $r$ and $\mathbf{W}$ is $r \times r$, $\mathbf{W}$ must have rank $r$ and must be invertible.

   ($rank(\mathbf{B})=rank(\mathbf{WR})\leq min(rank(\mathbf{W}),rank(\mathbf{R}))= min(rank(\mathbf{W}),r)\implies rank(\mathbf{W})=r$)

2. Multiply the $r$ top rows by $\mathbf{W}^{-1}$ to produce $\mathbf{W}^{-1}\mathbf{B}=\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\end{bmatrix}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}$

3. Subtract $\mathbf{J}\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\end{bmatrix}$ from the $m-r$ lower rows $\begin{bmatrix}\mathbf{J}&\mathbf{K}\end{bmatrix}$ to produce $\begin{bmatrix}\mathbf{0}&\mathbf{0}\end{bmatrix}$:

   The lower rows $\begin{bmatrix}\mathbf{J}&\mathbf{K}\end{bmatrix}$ must be combinations of the first $r$ independent rows $\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\end{bmatrix}$ since $\mathbf{A}$ have rank $r$. The combinations must be given by $\mathbf{J}$ to get the first $r$ columns correct: $\mathbf{JI}=\mathbf{J}$. Then $\mathbf{J}$ times $\mathbf{W}^{-1}\mathbf{H}$ must equal $\mathbf{K}$ to make the last columns correct.

The result of the three steps is the reduced echelon form $\mathbf{R_0}$:

$$
\mathbf{P}_{R}\mathbf{A}\mathbf{P}_{C}=\begin{bmatrix}\mathbf{W}&\mathbf{H}\\\mathbf{J}&\mathbf{K}\end{bmatrix}\rightarrow\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\\\mathbf{J}&\mathbf{K}\end{bmatrix}\rightarrow\begin{bmatrix}\mathbf{I}&\mathbf{W}^{-1}\mathbf{H}\\\mathbf{0}&\mathbf{0}\end{bmatrix}=\mathbf{R_0}
$$

$$
\mathbf{P}_{R}\mathbf{A}\mathbf{P}_{C}=\begin{bmatrix}\mathbf{W}\\\mathbf{J}\end{bmatrix}\mathbf{W}^{-1}\begin{bmatrix}\mathbf{W}&\mathbf{H}\end{bmatrix}=\mathbf{C}\mathbf{W}^{-1}\mathbf{B}
$$

<div STYLE="page-break-after: always;"></div>

### 3.3 The Complete Solution to $\mathbf{A}\vec{x}=\vec{b}$

When we solve $\mathbf{A}\vec{x}=\vec{0}$, we convert the problem to $\mathbf{R_0}\vec{x}=\vec{0}$ through elimination. We pay no attention to the right side $\vec{b}$ because it stays at zero. When $\vec{b}$ is not zero, row operations on the left side must act also on the right side. $\mathbf{A}\vec{x}=\vec{b}$ is reduced to a simpler system $\mathbf{R_0}\vec{x}=\vec{d}$ with the same solutions (if any). One way to organize that is to augment $\mathbf{A}$ with the right side $\vec{b}$ to produce the **augmented matrix** $\begin{bmatrix}\mathbf{A}&\vec{b}\end{bmatrix}$:
$$
\begin{bmatrix}1&3&0&2\\0&0&1&4\\1&3&1&6\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\\x_4\end{bmatrix}=\begin{bmatrix}1\\6\\7\end{bmatrix}\xrightarrow{\text{has the augmented matrix}}\begin{bmatrix}1&3&0&2&1\\0&0&1&4&6\\1&3&1&6&7\end{bmatrix}=\begin{bmatrix}\mathbf{A}&\vec{b}\end{bmatrix}
$$
When we apply the usual elimination steps to $\mathbf{A}$, reaching $\mathbf{R_0}$, $\vec{b}$ turns into $\vec{d}$ :
$$
\begin{bmatrix}\mathbf{A}&\vec{b}\end{bmatrix}=\begin{bmatrix}1&3&0&2&1\\0&0&1&4&6\\1&3&1&6&7\end{bmatrix}\xrightarrow{\text{elimination}}\begin{bmatrix}1&3&0&2&1\\0&0&1&4&6\\0&0&0&0&0\end{bmatrix}=\begin{bmatrix}\mathbf{R_0}&\vec{d}\end{bmatrix}
$$
The very last row is crucial: **The equation $\mathbf{R_0}\vec{x}=\vec{d}$ is solvable when zero rows of $\mathbf{R_0}$ have zeros in $\vec{d}$ !**

For any easy solution $\vec{x_p}$, **choose the free variables to be zero**: $x_2=x_4=0$. Then the two nonzero equations give the two pivot variables $x_1=1$ and $x_3=6$. Our particular solution to $\mathbf{A}\vec{x}=\vec{b}$ (and also $\mathbf{R_0}\vec{x}=\vec{d}$ ) is $\vec{x_p}=(1,0,6,0)$. (When the free variables are zero, the pivot variables for $\vec{x_p}$ **come directly from $\vec{d}$** !)

The particular solution to $\mathbf{A}\vec{x_p}=\vec{b}$ is $(1,0,6,0)$. The two special nullspace solutions to $\mathbf{A}\vec{x_n}=\vec{0}$ are $(-3,1,0,0)$ and $(-2,0,-4,1)$. The complete solution to $\mathbf{A}\vec{x}=\vec{b}$ : $\vec{x}=$ (one particular solution $\vec{x_p}$) $+$ (any $\vec{x_n}$ in the nullspace):
$$
\vec{x}=\vec{x_p}+\vec{x_n}=\begin{bmatrix}1\\0\\6\\0\end{bmatrix}+x_2\begin{bmatrix}-3\\1\\0\\0\end{bmatrix}+x_4\begin{bmatrix}-2\\0\\-4\\1\end{bmatrix}
$$
When $\mathbf{A}$ is a square invertible matrix, the particular solution is the one and only solution $\vec{x_p}=\mathbf{A}^{-1}\vec{b}$ , and the only vector in the nullspace is $\vec{x_n}=\vec{0}$ (there are no specials solutions or free variables!). The complete solution is $\vec{x}=\vec{x_p}+\vec{x_n}=\mathbf{A}^{-1}\vec{b}$ .

One extreme case: $\mathbf{A}$ has full column rank $r=n$. The matrix is tall and thin ($m \geq n$). Row reduction puts $\mathbf{R}=\mathbf{I}$ at the top, when $\mathbf{A}$ is reduced to $\mathbf{R_0}$ with rank $n$ :
$$
\mathbf{R_0}=\begin{bmatrix}\mathbf{I}\\\mathbf{0}\end{bmatrix}=\begin{bmatrix}n \times n\text{ identity matrix}\\m-n\text{ rows of zeros}\end{bmatrix}
$$
The properties of the matrix $\mathbf{A}$ with full column rank $r=n$:

1. All columns of $\mathbf{A}$ are pivot columns (**independent**). No free variables.
2. The nullspace $N(\mathbf{A})$ contains only the zero vector $\vec{x}=\vec{0}$.
3. **If $\mathbf{A}\vec{x}=\vec{b}$ has a solution (it might not) then it has only one solution.**
4. The square matrix $\mathbf{A}^T\mathbf{A}$ is invertible.

The other extreme case: $\mathbf{A}$ has full row rank $r=m$. The matrix is short and wide ($m \leq n$). Every row is independent and has a pivot. Now $\mathbf{A}\vec{x}=\vec{b}$ has **one or infinitely many solutions**.

Let $\mathbf{A}\vec{x}=\vec{b}$ be:
$$
\begin{bmatrix}1&1&1\\1&2&-1\end{bmatrix}\begin{bmatrix}x\\y\\z\end{bmatrix}=\begin{bmatrix}3\\4\end{bmatrix}
$$
The equations are:
$$
\left\{\begin{matrix}x+y+z=3 \\ x+2y-z=4 \end{matrix} \right.
$$
These are two planes in $xyz$ space. The planes are not parallel so they intersect in a line. This line of solution is exactly what elimination will find. The particular solution will be one point on the line. Adding the nullspace vector $\vec{x_n}$ will move us along the line. Then $\vec{x}=\vec{x_p}+\text{ all }\vec{x_n}$ gives the whole line of solutions.

The properties of the matrix $\mathbf{A}$ with full row rank $r=m$:

1. All rows have pivots, and **$\mathbf{R_0}$ has no zero rows: $\mathbf{R_0}=\mathbf{R}$**.
2. **$\mathbf{A}\vec{x}=\vec{b}$ has a solution for every right side $\vec{b}$**.
3. The column space of $\mathbf{A}$ is the whole space $\mathbb{R}^m$.
4. If $m<n$ the equation $\mathbf{A}\vec{x}=\vec{b}$ is **underdetermined(欠定的)** (many solutions). 

**The four possibilities for linear equations depend on the rank $r$**:

$r=m$ and $r=n$     Square and invertible     $\mathbf{R_0}=\begin{bmatrix}\mathbf{I}\end{bmatrix}$                $\mathbf{A}\vec{x}=\vec{b}$ has 1 solution

$r=m$ and $r<n$     Short and wide                $\mathbf{R_0}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\end{bmatrix}$        $\mathbf{A}\vec{x}=\vec{b}$ has $\infty$ solutions

$r<m$ and $r=n$     Tall and thin                     $\mathbf{R_0}=\begin{bmatrix}\mathbf{I}\\\mathbf{0}\end{bmatrix}$             $\mathbf{A}\vec{x}=\vec{b}$ has 0 or 1 solution

$r<m$ and $r<n$     Not full rank                     $\mathbf{R_0}=\begin{bmatrix}\mathbf{I}&\mathbf{F}\\\mathbf{0}&\mathbf{0}\end{bmatrix}$     $\mathbf{A}\vec{x}=\vec{b}$ has 0 or $\infty$ solutions

In practice, solving linear equations with large-scale matrices requires significant time and computational resources. One way to push through the limit is **randomized linear algebra(随机线性代数)**. We sample the columns of $\mathbf{A}$. We accept the errors involved. Often the approximation of $\mathbf{A}$ is expressed in the 3-factor form $\mathbf{A}=\mathbf{CUR}$. $\mathbf{C}$ comes from sampling the columns of $\mathbf{A}$ and $\mathbf{R}$ comes from the rows of $\mathbf{A}$. The smaller mixing matrix $\mathbf{U}$ is constructed as we go. With high probability, the approximate solution is surprisingly accurate.

**Linear algebra is alive**. The demand for computation (speed and accuracy) lead to new ideas.

If $\vec{y}$ is in the nullspace of $\mathbf{A}^T$ then $\vec{y}$ must be perpendicular to every $\vec{b}$ in the column space of $\mathbf{A}$.

Proof:
$$
\vec{y}^T\vec{b}=\vec{y}^T(\mathbf{A}\vec{x})=(\vec{y}^T\mathbf{A})\vec{x}=(\mathbf{A}^T\vec{y})^T\vec{x}=\vec{0}^T\vec{x}=0
$$

<div STYLE="page-break-after: always;"></div>

### 3.4 Independence, Basis, and Dimension

For a $m \times n$ matrix $\mathbf{A}$, the dimension of $C(\mathbf{A})$ is measured by counting **independent columns**. **The true dimension of the column space is the rank $r$**.

A **basis** is **independent columns that span the space**. **Every vector in the space is a unique combination of the basis vectors**.

**DEFINITION**: The columns of $\mathbf{A}$ are **linearly independent** when the only solution to $\mathbf{A}\vec{x}=\vec{0}$ is $\vec{x}=\vec{0}$. No other combination $\mathbf{A}\vec{x}$ of the columns gives the zero vector.

The columns are independent when the nullspace $N(\mathbf{A})$ contains only the zero vector.

**DEFINITION**: The sequence of vectors $\vec{v_1},\ldots,\vec{v_n}$ is **linearly independent** if the only combination that gives the zero vector is $0\vec{v_1}+0\vec{v_2}+\ldots+0\vec{v_n}$.

To decide whether a sequence of vectors is dependent, we can put them in a matrix $\mathbf{A}$ and try to solve $\mathbf{A}\vec{x}=\vec{0}$.

For a square matrix, dependent columns imply dependent rows and vice versa.

Any set of $n$ vectors in $\mathbb{R}^m$ must be linearly dependent if $n>m$. The columns might be dependent or might be independent if $n \leq m$.

The columns of a matrix span its column space. They might be dependent.

The basis vectors for a vector space are linearly independent and they span the space.

There is one and only one way to write $\vec{v}$ as a combination of the basis vectors. 

Proof:

Suppose $\vec{v}=a_1\vec{v_1}+\ldots+a_n\vec{v_n}$ and also $\vec{v}=b_1\vec{v_1}+\ldots+b_n\vec{v_n}$. By subtraction $(a_1-b_1)\vec{v_1}+\ldots+(a_n-b_n)\vec{v_n}$ is the zero vector. From the independence of the $\vec{v}$ 's, each $a_i-b_i=0$. Hence $a_i=b_i$, and there are not two ways to produce $\vec{v}$.

The columns of the $n \times n$ identity matrix give the **standard basis** for $\mathbb{R}^n$.

The columns of every invertible $n \times n$ matrix give a basis for $\mathbb{R}^n$.

$\mathbb{R}^n$ has infinitely many different bases.

Every set of independent vectors can be extended to a basis. Every spanning set of vectors can be reduced to a basis.

To find a basis for the space that a sequence of vectors in $\mathbb{R}^n$ spans, we can:

1. Make them the **rows of $\mathbf{A}$**, and eliminate to find the nonzero rows in $\mathbf{R}$.
2. Put the five vectors into the **columns of $\mathbf{A}$**. Eliminate to find the pivot columns. Those pivot columns in $\mathbf{C}$ are a basis for the column space.

**All bases for a vector space contain the same number of vectors**. **The number of vectors in any and every basis is the dimension of the space**.

If $\vec{v_1},\ldots,\vec{v_m}$ and $\vec{w_1},\ldots,\vec{w_n}$ are both bases for the same vector space, then $m=n$.

Proof:

Without loss of generality, suppose that $n>m$. The $\vec{v}$ 's are a basis, so each $\vec{w}$ must be a combination of the $\vec{v}$ 's. If $\vec{w_1}=a_{11}\vec{v_1}+\ldots+a_{m1}\vec{v_m}$, this is the first column of a matrix multiplication $\mathbf{VA}=\mathbf{W}$:
$$
\mathbf{W}=\begin{bmatrix}\vec{w_1}&\vec{w_2}&\ldots&\vec{w_n}\end{bmatrix}=\begin{bmatrix}\vec{v_1}&\vec{v_2}&\ldots&\vec{v_m}\end{bmatrix}\begin{bmatrix}a_{11}\quad\quad\quad a_{1n}\\\vdots\quad\quad\quad\vdots\\a_{m1}\quad\quad\quad a_{mn}\end{bmatrix}=\mathbf{VA}
$$
$\mathbf{A}$ is a short wide matrix since $n>m$. So **$\mathbf{A}\vec{x}=\vec{0}$ has a nonzero solution**. $\mathbf{A}\vec{x}=\vec{0}$ gives $\mathbf{VA}\vec{x}=\vec{0}$ which is $\mathbf{W}\vec{x}=\vec{0}$. A combination of the $\vec{w}$ 's gives zero! Then the $\vec{w}$ 's could not be a basis - we find the contradiction! The only way to avoid the contradiction is to have $m=n$. This completes the proof.

**DEFINITION**: The **dimension of a space** is the **number of vectors in every basis**.

The $n-r$ special solutions to $\mathbf{A}\vec{x}=\vec{0}$ always give a basis for the nullspace: dimension $n-r$.

**The row space has dimension $r$**.

**The column space has dimension $r$**.

**The nullspace has dimension $n-r$**.

**$N(\mathbf{A}^T)$ has dimension $m-r$**.

The terms **independence** and **basis** and **dimension** can also be applied to matrices and functions. 

**Matrix spaces**:

The vector space $M$ contains all $2 \times 2$ matrices. Its dimension is 4.

One basis is $\mathbf{A_1},\mathbf{A_2},\mathbf{A_3},\mathbf{A_4}=\begin{bmatrix}1&0\\0&0\end{bmatrix},\begin{bmatrix}0&1\\0&0\end{bmatrix},\begin{bmatrix}0&0\\1&0\end{bmatrix},\begin{bmatrix}0&0\\0&1\end{bmatrix}$

Those matrices are linearly independent. Combinations of those four matrices can produce any matrix in $\mathbf{M}$:
$$
c_1\mathbf{A_1}+c_2\mathbf{A_2}+c_3\mathbf{A_3}+c_4\mathbf{A_4}=\begin{bmatrix}c_1&c_2\\c_3&c_4\end{bmatrix}=\mathbf{A}
$$
$\mathbf{A}$ is zero only if the $c$ 's are all zero - this proves the independence of $\mathbf{A_1},\mathbf{A_2},\mathbf{A_3},\mathbf{A_4}$.

The three matrices $\mathbf{A_1},\mathbf{A_2},\mathbf{A_4}$ are a basis for a subspace - the upper triangular matrices. Its dimension is 3. $\mathbf{A_1},\mathbf{A_4}$ are a basis for the diagonal matrices. $\mathbf{A_1},\mathbf{A_4},\mathbf{A_2+A_3}$ are a basis for the symmetric matrices.

**The dimension of the full $m \times n$ matrix space is $mn$.**

**The dimension of the whole $n \times n$ matrix space is $n^2$.**

**The dimension of the subspace of upper triangular matrices is $\frac{1}{2}n^2+\frac{1}{2}n$.**

**The dimension of the subspace of diagonal matrices is $n$.**

**The dimension of the subspace of symmetric matrices is $\frac{1}{2}n^2+\frac{1}{2}n$.**

**Function spaces**:

The equations $\frac{d^2y}{dx^2}=0$ and $\frac{d^2y}{dx^2}=-y$ and $\frac{d^2y}{dx^2}=y$ involve the second derivative and have a space of solutions. In calculus we solve to find the functions $y(x)$:

$y^{''}=0$ is solved by any linear function $y=cx+d$

$y^{''}=-y$ is solved by any combination $y=c\sin x+d\cos x$

$y^{''}=y$ is solved by any combination $y=ce^{x}+de^{-x}$

The solution space for $y^{''}=-y$ has two basis functions: $\sin x$ and $\cos x$. The solution space for $y^{''}=y$ has two basis functions: $e^x$ and $e^{-x}$. The solution space for $y^{''}=0$ has $x$ and 1. It is the nullspace of the second derivative! Each solution space is given the dimension 2.(The dimension is 2 because the linear equation starts with the second derivative!)

Note: The solutions of $y^{''}=2$ don't form a subspace! (lacking the zero function and aren't close to addition and multiplication) A particular solution is $y(x)=x^2$. The complete solution is $y(x)=x^2+cx+d$. (The particular solution plus any function $cx+d$ in the nullspace!)

For the space $Z$ containing only the zero vector, its dimension is zero. **The empty set (containing no vectors) is a basis for $Z$!**

**The relationship of four fundamental subspaces**:

1. $C(\mathbf{A})$: All combinations of the columns of $\mathbf{A}$. Dimension $r$. $\mathbf{A}\vec{x}=\vec{b}$ is solvable if $\vec{b}$ is in $C(\mathbf{A})$.
2. $N(\mathbf{A}^T)$: All vectors orthogonal to the columns. Dimension $m-r$.

**$C(\mathbf{A})$ and $N(\mathbf{A}^T)$ are both subspaces of $\mathbb{R}^m$ and are orthogonal (any vector in $C(\mathbf{A})$ is perpendicular to any vector in $N(\mathbf{A}^T)$)!**

3. $C(\mathbf{A}^T)$: All combinations of the rows of $\mathbf{A}$. Dimension $r$. Contains the particular solution $\vec{x_r}$ to $\mathbf{A}\vec{x}=\vec{b}$ !
4. $N(\mathbf{A})$: All vectors orthogonal to the rows. Dimension $n-r$. Contains the solutions $\vec{x_n}$ to $\mathbf{A}\vec{x}=\vec{0}$ !

**$C(\mathbf{A}^T)$ and $N(\mathbf{A})$ are both subspaces of $\mathbb{R}^n$ and are orthogonal!**

**Change of basis**:

Start with independent vectors $\vec{w_1},\vec{w_2},\vec{w_3}$. Take combinations of those vectors to produce $\vec{v_1},\vec{v_2},\vec{v_3}$. Write the combinations in matrix form as $\mathbf{V}=\mathbf{WB}$:
$$
\begin{matrix}\vec{v_1}=a\vec{w_1}+b\vec{w_2}+c\vec{w_3}\\\vec{v_2}=d\vec{w_1}+e\vec{w_2}+f\vec{w_3}\\\vec{v_3}=g\vec{w_1}+h\vec{w_2}+i\vec{w_3}\end{matrix}\quad\text{which is}\quad\begin{bmatrix}\vec{v_1}&\vec{v_2}&\vec{v_3}\end{bmatrix}=\begin{bmatrix}\vec{w_1}&\vec{w_2}&\vec{w_3}\end{bmatrix}\begin{bmatrix}a&d&g\\b&e&h\\c&f&i\end{bmatrix}
$$
**Basis of $\vec{v}$ 's from basis of $\vec{w}$ 's when the change of basis matrix $\mathbf{B}$ is invertible.**

<div STYLE="page-break-after: always;"></div>

### 3.5 Dimensions of the Four Subspaces

The **row space** $C(\mathbf{A}^T)$: a subspace of $\mathbb{R}^n$, dimension $r$

The **column space** $C(\mathbf{A})$: a subspace of $\mathbb{R}^m$, dimension $r$

The **nullspace** $N(\mathbf{A})$: a subspace of $\mathbb{R}^n$, dimension $n-r$

The **left nullspace(左零空间)** $N(\mathbf{A}^T)$: a subspace of $\mathbb{R}^m$, dimension $m-r$

If the matrix $\mathbf{A}$ is an **incidence matrix(关联矩阵)** of a graph, then its four subspaces come from nodes and edges and loops and trees.
$$
\begin{align}
&\dim C(\mathbf{A}^T)+\dim N(\mathbf{A})=n\\
&\dim C(\mathbf{A})+\dim N(\mathbf{A}^T)=m
\end{align}
$$
$N(\mathbf{A})$ is perpendicular to $C(\mathbf{A}^T)$, and $N(\mathbf{A}^T)$ is perpendicular to $C(\mathbf{A})$.

When $\mathbf{A}$ is reduced to its row echelon form $\mathbf{R_0}$, $C(\mathbf{A})$ and $N(\mathbf{A}^T)$ change, but $C(\mathbf{A}^T)$ and $N(\mathbf{A})$ stay unchanged. **The four dimensions are the same for $\mathbf{A}$ and $\mathbf{R_0}$.**

In $\mathbf{R_0}$, we can find the dimension $r$ for **row space** and **column space** from the pivot rows and the pivot columns. The dimension of **nullspace** matches the number of free variables, which is $n-r$. The dimension of  **left nullspace** matches the number of zero columns in $\mathbf{R_0}^T$, which is $m-r$.

Question: **Why the four subspace dimensions for $\mathbf{A}$ are the same as for $\mathbf{R_0}$?**

1. **$\mathbf{A}$ has the same row space as $\mathbf{R_0}$ and $\mathbf{R}$. Same dimension $r$ and same basis.**

   Reason: Every row of $\mathbf{A}$ is a combination of the rows of $\mathbf{R_0}$. Also every row of $\mathbf{R_0}$ is a combination of the rows of $\mathbf{A}$. **Elimination changes rows, but not row spaces.** The first $r$ independent rows of $\mathbf{A}$ are still a basis and end up as pivot rows in $\mathbf{R_0}$ and $\mathbf{R}$.

2. **The column space of $\mathbf{A}$ has dimension $r$. The column rank equals the row rank.**

   Reason: The **same combinations** of the columns are zero (or not) for $\mathbf{A}$ and $\mathbf{R_0}$ ($\mathbf{A}\vec{x}=\vec{0}$ exactly when $\mathbf{R_0}\vec{x}=\vec{0}$). Dependent in $\mathbf{A}$ $\Leftrightarrow$ dependent in $\mathbf{R_0}$. The column spaces are different, but their dimensions are the same - equal to the rank $r$. The $r$ pivot columns of $\mathbf{A}$ are a basis for its column space $C(\mathbf{A})$.

3. **$\mathbf{A}$ has the same nullspace as $\mathbf{R_0}$. Same dimension $n-r$ and same basis.**

   Reason: Elimination doesn't change the solutions to $\mathbf{A}\vec{x}=\vec{0}$. The special solutions are a basis for this nullspace. There are $n-r$ free variables, so the nullspace dimension is $n-r$. This is the **Counting Theorem(秩-零化度定理)**:
   $$
   \dim C(\mathbf{A})+\dim N(\mathbf{A})=n
   $$

4. **The left nullspace of $\mathbf{A}$ has dimension $m-r$.**

   Reason: The column space of $\mathbf{A}^T$ is proved to have dimension $r$. Using the **Counting Theorem** for $\mathbf{A}^T$, we can prove the dimension of the nullspace of $\mathbf{A}^T$ is $m-r$, which is the dimension of the left nullspace of $\mathbf{A}$.

**The y 's in the left nullspace combine the rows of $\mathbf{A}$ to give the zero row:**
$$
\mathbf{A}^{T}\vec{y}=\vec{0}\implies\vec{y}^{T}\mathbf{A}=\vec{0}^T
$$
**The incidence matrix $\mathbf{A}$** comes from a connected graph with $n$ nodes and $m$ edges. The row space and column space have dimensions $r=n-1$. The nullspaces of $\mathbf{A}$ and $\mathbf{A}^T$ have dimensions $1$ and $m-n+1$:

$N(\mathbf{A})$: The constant vectors $(c,c,\ldots,c)$ make up the nullspace of $\mathbf{A}$: $\dim = 1$.

$C(\mathbf{A}^T)$: The edges of any tree give $r$ independent rows of $\mathbf{A}$: $r=n-1$.

$C(\mathbf{A})$: The equations $\mathbf{A}\vec{x}=\vec{b}$ give voltages at the nodes and follow **Kirchhoff's Voltage Law**. The components of $\mathbf{A}\vec{x}$ add to zero around all loops: $\dim =n-1$.

$N(\mathbf{A}^T)$: The equations $\mathbf{A}^{T}\vec{y}=\vec{0}$ give currents on the edges and follow **Kirchhoff's Current Law**. They are solved by loop currents. **There are $m-r=m-n+1$ independent small loops in the graph.**

For every graph in a plane, linear algebra yields **Euler's formula**:
$$
(\text{nodes})-(\text{edges})+(\text{small loops})=n-m+(m-n+1)=1
$$
Rank one matrices have the form $\vec{u}\vec{v}^T$. **Every rank $r$ matrix is a sum of $r$ rank one matrices**:
$$
\mathbf{A}=\begin{bmatrix}\vec{u_1}&\vec{u_2}&\ldots&\vec{u_m}\end{bmatrix}\begin{bmatrix}\vec{v_1}^{T}\\\vec{v_2}^{T}\\\vdots\\\text{zero row}\end{bmatrix}=\vec{u_1}\vec{v_1}^T+\vec{u_2}\vec{v_2}^T+\ldots+\vec{u_r}\vec{v_r}^T
$$
All the rows of $\mathbf{AB}$ are combinations of the rows of $\mathbf{B}$. So the row space of $\mathbf{AB}$ is contained in the row space of $\mathbf{B}$. $\bold{Rank}(\mathbf{AB})\leq \bold{rank}(\mathbf{B})$.

All columns of $\mathbf{AB}$ are combinations of the columns of $\mathbf{A}$. So the column space of $\mathbf{AB}$ is contained in the column space of $\mathbf{A}$. 

$\bold{Rank}(\mathbf{AB})\leq \bold{rank}(\mathbf{A})$.

If we multiply $\mathbf{A}$ by an invertible matrix $\mathbf{B}$, the rank will not change. The rank can't drop, because when we multiply by the inverse matrix the rank can't jump back up.

<div STYLE="page-break-after: always;"></div>

### Thoughts on Chapter 3

$\mathbf{R}$ reveals a basis for three of the fundamental subspaces:

The **column space** of $\mathbf{A}$ - choose the **$r$ columns of $\mathbf{A}$** that produce pivots in $\mathbf{R}$.

The **row space** of $\mathbf{A}$ - choose the **$r$ rows of $\mathbf{R}$** as a basis.

The **nullspace** of $\mathbf{A}$ - choose the $n-r$ **special solutions** to $\mathbf{R}\vec{x}=\vec{0}$.

For the **left nullspace** $N(\mathbf{A}^T)$, we look at the elimination step $\mathbf{EA}=\mathbf{R_0}$. The last $m-r$ rows of $\mathbf{R_0}$ are zero. The **last $m-r$ rows of $\mathbf{E}$** are a basis for the left nullspace!

Suppose we fix $\mathbf{C}$ and $\mathbf{B}$ ($m \times r$ and $r \times n$, both rank $r$). Choose any invertible $r \times r$ mixing matrix $\mathbf{M}$. **All the matrices $\mathbf{CMB}$** (and only those) have the **same four fundamental subspaces**.

<div STYLE="page-break-after: always;"></div>

## &sect;3 Supplementary Notes to Chapter 3 from 3Blue1Brown

### &sect;3.1 Inverse matrices, column space and nullspace

Usefulness of matrices: describing the manipulation of space; **solving certain systems of equations**.

**Linear system of equations**: Within each equation, the only thing happening to each variable is that it's scaled by some constant, and the only thing happening to each of those scaled variables is that they're added to each other.

We can package all of the equations together into a single vector equation:
$$
\begin{matrix}
\begin{align}
&2x+5y+3z=-3\\
&4x+0y+8z=0\\
&1x+3y+0z=2
\end{align}
\end{matrix}
\rightarrow
\begin{bmatrix}
2&5&3\\
4&0&8\\
1&3&0
\end{bmatrix}
\begin{bmatrix}
x\\y\\z
\end{bmatrix}
=
\begin{bmatrix}
-3\\0\\2
\end{bmatrix}
\quad
(\mathbf{A}\vec{x}=\vec{b})
$$
Solving $\mathbf{A}\vec{x}=\vec{b}$ means we're looking for a vector $\vec{x}$, which after applying the linear transformation $\mathbf{A}$ lands on $\vec{b}$.

How we think about the solutions to this equation depends on whether the transformation associated with $\mathbf{A}$ squishes all of space into a lower dimension, or if it leaves everything spanning the full dimension where it started. ($\mathbf{A}$ has zero determinant or non-zero determinant?) 

$\det (\mathbf{A})\neq 0$: There will always be one and only one vector that lands on $\vec{b}$, and you can find it by playing the transformation in reverse.

When you play the transformation in reverse, it actually corresponds to a separate linear transformation, commonly called the inverse of $\mathbf{A}$, denoted by $\mathbf{A}^{-1}$.
$$
\mathbf{A}^{-1}\mathbf{A}=\mathbf{I}
$$
To solve $\mathbf{A}\vec{x}=\vec{b}$, we can multiply the equation by the inverse matrix:
$$
\mathbf{A}\vec{x}=\vec{b}\implies \mathbf{A}^{-1}\mathbf{A}\vec{x}=\mathbf{A}^{-1}\vec{b}\implies\vec{x}=\mathbf{A}^{-1}\vec{b}
$$
The non-zero determinant case, corresponds with the idea that there's single unique solution to the linear system of equations when the number of equations equals the number of unknowns.

$\det (\mathbf{A})=0$: The transformation associated with this system of equations squishes space into a smaller dimension. There is no inverse. However, solutions to  $\mathbf{A}\vec{x}=\vec{b}$ can still exist.

When the output of a transformation is a line, meaning it's one-dimensional, we say the transformation has a rank of 1. If all the vectors land on some two-dimensional plane, we say the transformation has a rank of 2. **Rank means the number of dimensions in the output of a transformation.** 

The set of all outputs $\mathbf{A}\vec{x}$ is called the **column space** of $\mathbf{A}$. The column space is the span of the columns of the matrix. the rank is the number of dimensions in the column space. When the rank equals the number of columns, we call the matrix **full-rank**. The zero vector will always be included in the column space, since linear transformation must keep the origin fixed in place. For a full-rank transformation, the only vector that lands at the origin is the zero vector itself. But for matrices that aren't full-rank, which squishes to a smaller dimension, you can have a whole bunch of vectors that land on zero. This set of vectors that land on the origin is called the **nullspace** or **kernel** of the matrix. In terms of the linear system of equations  $\mathbf{A}\vec{x}=\vec{b}$, when $\vec{b}$ happens to be the zero vector, the nullspace gives you all of the possible solutions to the equation.

<div STYLE="page-break-after: always;"></div>

### &sect;3.2 Nonsquare matrices

Nonsquare matrices describe transformation between dimensions. 

The $3 \times 2$ matrix $\begin{bmatrix}2&0\\-1&1\\-2&1\end{bmatrix}$ represents a linear transformation that takes $\hat{\imath}$ to $(2,-1,-2)$ and $\hat{\jmath}$ to $(0,1,1)$. The column space of this matrix is a 2D plane slicing through the origin of 3D space. But the matrix is still full-rank since the number of dimensions in this column space is the same as the number of dimensions of the input space.

The $3 \times 2$ matrix $\begin{bmatrix}3&1&4\\1&5&9\end{bmatrix}$ represents a transformation from 3D space onto the 2D plane. A $1 \times 2$ matrix can represent a transformation from two dimensions to one dimension. It takes in 2D vectors and spits out numbers. **This type of transformations have close ties to the dot product!**

<div STYLE="page-break-after: always;"></div>

### &sect;3.3 Change of Basis

To describe the coordinates of the vectors, we can think of each of the numbers as a scalar that stretches or squishes the basis vectors. The sum of the scaled vectors is what the coordinates are meant to describe.

If we choose different basis vectors to describe the same vector, the coordinates we get will be completely different.

The change of basis can be described by matrix-vector multiplication.

Example:

A uses the basis vectors $\hat{\imath}=(1,0)$ and $\hat{\jmath}=(0,1)$. B uses the basis vectors $\hat{\imath}'=(2,1)$ and $\hat{\jmath}'=(-1,1)$. For a certain vector $\vec{v}$, A will describe it as $(-4,1)$, while B will describe it as $(-1,2)$. The transformation can be described as:
$$
\begin{bmatrix}2&-1\\1&1\end{bmatrix}\begin{bmatrix}-1\\2\end{bmatrix}=\begin{bmatrix}-4\\1\end{bmatrix}
$$
Note: **The matrix $\begin{bmatrix}2&-1\\1&1\end{bmatrix}$ transforms A's grid into B's grid, but numerically it's translating the vector $\vec{v}$ described in B's language to A's language!** It takes A's misconception of what B means and then transforms it into the vector that B really means.

The inverse matrix $\begin{bmatrix}2&-1\\1&1\end{bmatrix}^{-1}$ will instead transform B's grid into A's grid, and translate the vector $\vec{v}$ described in A's language to B's language:
$$
\begin{bmatrix}2&-1\\1&1\end{bmatrix}^{-1}\begin{bmatrix}-4\\1\end{bmatrix}=\begin{bmatrix}\frac{1}{3}&\frac{1}{3}\\-\frac{1}{3}&\frac{2}{3}\end{bmatrix}\begin{bmatrix}-4\\1\end{bmatrix}=\begin{bmatrix}-1\\2\end{bmatrix}
$$
The representation of linear transformations by matrices is also closely tied up in our choice of basis vectors, since we are following them and recording their landing spots in our own coordinate system.

To describe a $90\degree$ counterclockwise rotation, A will use the matrix $\begin{bmatrix}0&-1\\1&0\end{bmatrix}$.

Question: What matrix will B use?

We can start with the vector $(-1,2)$ in B's language. First we're going to translate it into A's language using the change of basis matrix $\begin{bmatrix}2&-1\\1&1\end{bmatrix}$. Then we can apply the transformation matrix $\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ in A's language by multiplying it on the left. Finally, we need to apply the inverse change of basis matrix $\begin{bmatrix}2&-1\\1&1\end{bmatrix}^{-1}$ multiplied on the left in order to translate the transformed vector back into B's language. Hence, the composition of three matrices gives us the transformation matrix in B's language:
$$
\begin{bmatrix}2&-1\\1&1\end{bmatrix}^{-1}\begin{bmatrix}0&-1\\1&0\end{bmatrix}\begin{bmatrix}2&-1\\1&1\end{bmatrix}=\begin{bmatrix}\frac{1}{3}&-\frac{2}{3}\\\frac{5}{3}&-\frac{1}{3}\end{bmatrix}
$$
An expression like $\mathbf{A}^{-1}\mathbf{MA}$ suggests **a mathematical form of empathy**. $\mathbf{M}$ represents a transformation of some kind as you see it, and the outer two matrices represent the shift in perspective. The full matrix product represents the same transformation as someone else sees it.

<div STYLE="page-break-after: always;"></div>

### &sect;3.4 Abstract Vector Spaces

There are other vector-ish things, like functions. Functions are just another type of vector. We can add two functions to get a new function. We can scale a function by a real number. Functions are just like vectors with infinitely many coordinates (function spaces have a tendency to be infinite-dimensional)!

Other terms in linear algebra can also be applied to functions as well.

Linear transformations for functions: **linear operators(线性算子)** (like the derivative $\frac{d}{dx}$)

A transformation is linear if it satisfies two properties, **additivity** and **scaling**:
$$
L(f+g)=L(f)+L(g)\\
L(cf)=cL(f)
$$
Question: Can we describe the derivative with a matrix?

Let's focus on the space of all polynomials. Each of the polynomials in our space will only have finitely many terms, but the full space is going to include polynomials with arbitrarily large degree. The first thing we need to do is to give coordinates to this space, which requires choosing a basis. We can choose pure powers of $x$ as the basis functions: 
$$
b_0(x)=1,b_1(x)=x,b_2(x)=x^2\ldots
$$
This set of basis functions is infinite. When we treat the polynomials as vectors, they're going to have infinitely many coordinates. A polynomial $x^2+3x+5$ can be described as $\begin{bmatrix}5\\3\\1\\0\\0\\\vdots\end{bmatrix}$.

In general, since every individual polynomial has only finitely many terms, it coordinates will be some finite string of numbers with an infinite tail of zeros. In this coordinate system, the derivative is described with an infinite matrix that's mostly full of zeros, but which has the positive integers counting down on the offset diagonal:fr\
$$
\frac{d}{dx}=\begin{bmatrix}0&1&0&0&\cdots\\0&0&2&0&\cdots\\0&0&0&3&\cdots\\0&0&0&0&\cdots\\\vdots&\vdots&\vdots&\vdots&\ddots\end{bmatrix}
$$
To construct the matrix, we can take the derivative of each basis function and put the coordinate of the results in each column. (Analogy to following and recording the landing spots of the basis vectors!)

Dot products for functions: **inner products(内积)**

Eigenvectors for functions: **eigenfunctions(特征函数)**

There are lots of vector-ish things in maths, as long as you're dealing with a set of objects where there's a reasonable notion of scaling and adding. All of the tools developed in linear algebra regarding vectors and linear transformations should be able to apply. These sets of vector-ish things are called **vector spaces**. The rules that a vector space must abide by are called **axioms**. (There are 8 axioms that any vector space must satisfy in modern linear algebra.) These axioms serve as an interface connecting mathematical results with new sorts of vector spaces instead of rules of nature. **The form that the vectors take doesn't really matter.** 

**Abstractness is the price of generality.**

<div STYLE="page-break-after: always;"></div>

## To Be Continued...

### Determinants

### Eigenvalues and Eigenvectors

### Diagonalizing a Matrix

