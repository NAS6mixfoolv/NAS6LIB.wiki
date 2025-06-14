# Mathematical and physical foundations  
[Back to Table of contents](Home#table-of-contents)  
  
# Vector  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
NAS6LIB comes from the DirectX environment rather than OpenGL, and so employs a left-handed coordinate system,  
but right- and left-handed transformations should not pose any major problems if you are careful  
in their straightforward application and keep system-specific calculations properly isolated.  
  
* **Basic property 0:** What is an n-dimensional vector V?  
  
  * 0-1.V=[V0,V1,...,Vn-1]  
  
It can be written as follows. As will be explained later, in NAS6LIB, V0 is set  
as the w (homogeneous) coordinate for homogeneous vectors.  
  
* **Basic property 1:**  
  * Multiply a vector by a scalar (real number)  
  
  * 1-1.aV=Va=[aV0,aV1,...,aVn-1]  
  
However, in the case of homogeneous vectors,  
the homogeneous coordinates are not multiplied by a, but are written as  
  
  * 1-2.aV=Va=[w,aV1,...,aVn-1]  
  
* **Basic property 2:**  
  * Sum and difference of vectors  
  
  * 2-1.P±Q=[P0±Q0,P1±Q1,...,Pn-1±Qn-1]
  
  Let it be  
  
* **Basic property 3:**  
  * 3-1.P+Q=Q+P  
  * 3-2.(P+Q)+R=P+(Q+R)  
  * 3-3.(ab)P=a(bP)  
  * 3-4.a(P+Q)=aP+aQ  
  * 3-5.(a+b)P=aP+bP  
  
* **Basic property 4:**  
  * Vector sum and difference The vector norm, length, absolute value,  
  direction cosine, direction cosine, normalized vector, are all almost the same  
  
  * 4-1.
```math
|\mathbf{V}| = \sqrt{V_0^2 + V_1^2 + \dots + V_{n-1}^2}
```
    
The proof of this is that since length is the shortest distance between two points,  
you can find the radius of a circle or sphere,  
for example, in two dimensions it becomes the Pythagorean theorem.  
  
Also, a vector with a norm of 1 is called a unit vector,  
and changing the norm of a vector to 1 is called normalizing it.  

  * 4-2.
```math
\mathbf{V}_{\text{norm}} = \frac{\mathbf{V}}{|\mathbf{V}|}
```
  
* **Basic property 5:**  
  * 5-1.|P|≧0  
  * 5-2.|P|=0←→p=[0,0,...,0]  
  * 5-3.|aP|=|a||P|  
  * 5-4.|P+Q|≦|P|+|Q|  

* **Basic property 6:**  
  * Vector dot product, dot, scalar product  
  
  *6.1
```math
\mathbf{P} \cdot \mathbf{Q} = \sum_{i=0}^{n-1} P_i Q_i = P_0 Q_0 + P_1 Q_1 + \dots + P_{n-1} Q_{n-1} = PQ
```  
  
  * 6-2.If the angle is θ, then 
```math
\mathbf{P} \cdot \mathbf{Q} = |\mathbf{P}||\mathbf{Q}|\cos\theta
```
  
This can be found from the law of cosines.  
  
![image of dot](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/dot.jpg)  
Relationship between the angle θ and the dot product of each vector  
  
  * 6-3.If the dot product = 0, the vectors are orthogonal.  
  This can be used to determine whether vectors are orthogonal.  
  * 6-4. If the dot product is > 0, the angle θ is ≦ 90°.  
  This can be used to determine whether a polygon is front or back.  
  * 6-5. If the dot product is < 0, the angle θ is ≧ 90°.  
  This can be used to determine whether a polygon is front or back.
  
* **Basic property 7:**  
For a scalar a and three vectors P, Q, and R  
  * 7-1.P・Q=Q・P  
  * 7-2.(aP)・Q=a(P・Q)  
  * 7-3.P・(Q+R)=P・Q+P・R  
  * 7-4.P・P=|P|^2  
  * 7-5.|P・Q|≦|P||Q|  
  
* **Basic property 8:**  
![image of project](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/project.jpg)  
Projection  
When projecting vector P onto axis Q, from the diagram  
  
  * 8-1.
```math
\mathbf{P}_{\text{proj}(\mathbf{Q})} = |\mathbf{P}|\cos\theta = \frac{(\mathbf{P} \cdot \mathbf{Q})\mathbf{Q}}{|\mathbf{Q}|^2}
```
  
The vertical component is (represented by prep)  
  
  * 8-2.
```math
\mathbf{P}_{\text{perp}(\mathbf{Q})} = \mathbf{P} - \mathbf{P}_{\text{proj}(\mathbf{Q})} = \mathbf{P} - \frac{(\mathbf{P} \cdot \mathbf{Q})\mathbf{Q}}{|\mathbf{Q}|^2}
```
  
  * 8-3. In summary, the three-dimensional transformation matrix for projection is  
  
```math
\mathbf{P}_{\text{proj}(\mathbf{Q})} = \frac{1}{|\mathbf{Q}|^2}
\begin{pmatrix}
Q_0^2 & Q_0 Q_1 & Q_0 Q_2 \\
Q_1 Q_0 & Q_1^2 & Q_1 Q_2 \\
Q_2 Q_0 & Q_2 Q_1 & Q_2^2
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}
```
    
* **Basic properties 9:**  
  * Vector cross product, cross, vector product  
  
  * 9-1. In the case of three dimensions, 
```math
\mathbf{P} \times \mathbf{Q} = [P_1 Q_2 - P_2 Q_1, P_2 Q_0 - P_0 Q_2, P_0 Q_1 - P_1 Q_0]
```
  
The cross product is a vector that is perpendicular to the two vectors being multiplied.  
  
Therefore, it is used to calculate normal vectors, etc.  

  * 9-2. In summary, the three-dimensional transformation matrix of the cross product is  
  
```math
\mathbf{P} \times \mathbf{Q} =
\begin{pmatrix}
0 & -P_2 & P_1 \\
P_2 & 0 & -P_0 \\
-P_1 & P_0 & 0
\end{pmatrix}
\begin{pmatrix} Q_0 \\ Q_1 \\ Q_2 \end{pmatrix}
```
  
  * 9-3. For any three-dimensional vectors P and Q, (P×Q)・P=0 and (P×Q)・Q=0 hold.  
  
This is because the cross product returns vectors that are perpendicular to each other,  
and the perpendicular inner product is 0.  
  
  * 9-4.
```math
|\mathbf{P} \times \mathbf{Q}| = |\mathbf{P}||\mathbf{Q}|\sin\theta
```
  
This can be found from 6-2. by squaring |P×Q|.  
  
Therefore, it is equal to the area of ??the parallelogram created by them.  
  
* **Basic property 10:**  
  
When the unit vectors x, y, and z are i, j, and k in three dimensions  
  
  * Right-hand rule  
    * 10-1.i×j=k  
    * 10-2.j×k=i  
    * 10-3.k×i=j  
    * 10-4.j×i=-k  
    * 10-5.k×j=-i  
    * 10-6.i×k=-j  
  
  * Left-hand rule  
    * 10-7.i×j=-k  
    * 10- 8.j×k=-i  
    * 10-9.k×i=-j  
    * 10-10.j×i=k  
    * 10-11.k×j=i  
    * 10-12.i×k=j  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
NAS6LIB comes from the DirectX environment rather than OpenGL, and so employs a left-handed coordinate system,  
but right- and left-handed transformations should not pose any major problems if you are careful  
in their straightforward application and keep system-specific calculations properly isolated.  
  
* **Basic properties 11:**  
  * 11-1.P×Q=-(Q×P)  
  * 11-2.(aP)×Q=a(P×Q)  
  * 11-3.P×(Q+R)=P×Q+P×R  
  * 11-4.
```math
\mathbf{P} \times \mathbf{P} = \mathbf{0} \leftrightarrow [0, 0, 0]
```  
  * 11-5.(P×Q)・R=(R×P)・Q=(Q×R)・P  
  * 11-6.
```math
\mathbf{P} \times (\mathbf{Q} \times \mathbf{P}) = (\mathbf{P} \cdot \mathbf{P})\mathbf{Q} - (\mathbf{P} \cdot \mathbf{Q})\mathbf{P} = |\mathbf{P}|^2 \mathbf{Q} - (\mathbf{P} \cdot \mathbf{Q})\mathbf{P}
```
    
* **Basic property 12:**  
  * Direction cosine, direction cosine, normalized vector  
  
When the angles between the x, y, and z unit vectors and vector P in three dimensions are αβγ, respectively  
  
  * 12-1.
```math
\mathbf{P}_{\text{dircos}} = \left[ |\mathbf{P}|\cos\alpha, |\mathbf{P}|\cos\beta, |\mathbf{P}|\cos\gamma \right] = \left[ \frac{P_0}{|\mathbf{P}|}, \frac{P_1}{|\mathbf{P}|}, \frac{P_2}{|\mathbf{P}|} \right]
```
  
This holds the directional information of the vector,  
and multiplying it by the length or size will restore the actual original vector.  
  
---  
  
# Matrix  
[Back to Table of contents](Home#table-of-contents)  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
NAS6LIB comes from the DirectX environment rather than OpenGL, and so employs a left-handed coordinate system,  
but right- and left-handed transformations should not pose any major problems if you are careful  
in their straightforward application and keep system-specific calculations properly isolated.  
  
* **Basic property 0:**  
  * 0-1.An i x j matrix M is composed of elements denoted as M_ij,  
    where i represents the row index and j represents the column index.  
  
```math

M = 
\begin{pmatrix}
M_{00} & M_{01} & \cdots & M_{0(j-1)} \\
M_{10} & M_{11} & \cdots & M_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} & M_{(i-1)1} & \cdots & M_{(i-1)(j-1)}
\end{pmatrix}


```
The matrix i=j is called a square matrix, the component i=j is called the diagonal component,  
and a square matrix with all components except the diagonal component being 0 is called a diagonal matrix.  
  
  * 0-2. The transpose of an i x j matrix M, denoted as M.trans(), is a j x i matrix where the rows  
and columns are swapped. Each element M_ij in the original matrix becomes M_ji in the transposed matrix.  
The standard notation for A $M_{\text{trans()}}$ is M^T
  
```math

M_{\text{trans()}} = 
\begin{pmatrix}
M_{00} & M_{10} & \cdots & M_{(i-1)0} \\
M_{01} & M_{11} & \cdots & M_{(i-1)1} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{0(i-1)} & M_{1(i-1)} & \cdots & M_{(i-1)(i-1)}
\end{pmatrix}

```
  
* **Basic property 1:**  
  * Multiply a matrix by a scalar (real number)  
  
  * 1-1.  
  
```math

aM = 
\begin{pmatrix}
aM_{00} & aM_{01} & \cdots & aM_{0(j-1)} \\
aM_{10} & aM_{11} & \cdots & aM_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
aM_{(i-1)0} & aM_{(i-1)1} & \cdots & aM_{(i-1)(j-1)}
\end{pmatrix}

```
  
For homogeneous matrices (as described later), the homogeneous coordinate (often M_00 or the last row/column)  
is typically not scaled by 'a' during scalar multiplication, maintaining its value for proper homogeneous transformations.  
  
1-2.  
  
```math

aM = 
\begin{pmatrix}
M_{00} & M_{01} & \cdots & M_{0(j-1)} \\
M_{10} & aM_{11} & \cdots & aM_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} & aM_{(i-1)1} & \cdots & aM_{(i-1)(j-1)}
\end{pmatrix}

```
  
Assuming that.  
  
* **Basic property 2:**  
  * Addition and subtraction of matrices  
  
  * 2-1.  
  
```math

M \pm N = 
\begin{pmatrix}
M_{00} \pm N_{00} & M_{01} \pm N_{01} & \cdots & M_{0(j-1)} \pm N_{0(j-1)} \\
M_{10} \pm N_{10} & M_{11} \pm N_{11} & \cdots & M_{1(j-1)} \pm N_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} \pm N_{(i-1)0} & M_{(i-1)1} \pm N_{(i-1)1} & \cdots & M_{(i-1)(j-1)} \pm N_{(i-1)(j-1)}
\end{pmatrix}

```
  
* **Basic property 3:**  
  * Multiplication of matrices  
For two matrices M (i x m) and N (m x j), their product MN is defined if the number of columns  
in M (m) equals the number of rows in N (m).  
The element at the i-th row and j-th column of the product MN is calculated as:  
  
  * 3-1.
```math
MN_{ij} = \sum_{k=0}^{m-1} M_{ik} N_{kj}  
```
  
  * 3-2. The identity matrix I is a square matrix for which MI=IM=M holds, and it is  
  
```math

I = 
\begin{pmatrix}
1 & 0 & \cdots & 0 \\
0 & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\ 
0 & 0 & \cdots & 1
\end{pmatrix}


```
  
* **Basic property 4:**  
  * For any scalars a, b and any matrices M, N, O  
  
    * 4-1.M+N=N+M  
    * 4-2.(M+N)+O=M+(N+O)  
    * 4-3.a(bM)=(ab)M  
    * 4-4.a(M+N)=aM+aN  
    * 4-5.(a+b)M=aM+bM  
    * 4-6.(aM)N=a(MN)  
    * 4-7.(MN)O=M(NO)  
    * 4-8.(MN).trans()=N.trans()*M.trans()  
  
* **Basic property 5:**  
  * Simultaneous equations  
  
For example, if they are given in the form of  
x-y+z=-5  
2x+y-3z=19  
3x+2y-z=16  

```math

\begin{pmatrix}
1 & -1 & 1 \\
2 & 1 & -3 \\
3 & 2 & -1
\end{pmatrix}
\begin{pmatrix} x \\ y \\ z \end{pmatrix}
 = 
\begin{pmatrix} -5 \\ 19 \\ 16 \end{pmatrix}

```
  
If you google **"matrix simultaneous equation solution"**, you can solve it as  
Specific solutions include using the inverse matrix and Gaussian elimination.  
  
```math

\begin{pmatrix} x \\ y \\ z \end{pmatrix}
 = 
\begin{pmatrix} 2 \\ 3 \\ -4 \end{pmatrix}

```
  
* **Basic property 6:**  
  * Inverse matrix  
When M^-1 exists such that MM^-1=M^-1M=I, matrix M is called a regular matrix. 
Matrix M^-1 is called the inverse matrix of matrix M.  
Also, a matrix that does not have an inverse matrix is called an irregular matrix.  
  
  * 6-1. A matrix with only 0 rows or columns is not regular  
  * 6-2. If matrix M is regular, M.trans() is also regular  
  * 6-3. If M and N are regular, the product MN is also regular, and (MN)^-1=N^-1M^-1 also holds  
  
For how to find the components of an inverse matrix, google **"how to find inverse matrix"**.  
Specific solution methods include using cofactor matrices, row elementary transformations, etc.  
  
* **Basic property 7:**  
  * Determinant  
The determinant of a square matrix is a scalar quantity obtained from the components,  
and is used to determine whether an inverse matrix exists.  
  
To find out how to find a determinant, please Google **"How to find a determinant"**.  
  
* **Basic property 8:**  
  * Eigenvalues, eigenvectors, diagonalization  
These are used to diagonalize and simplify matrix calculations.  
  
To find out how to find eigenvalues, eigenvectors, and diagonalization,  
please Google **"How to find eigenvalues, eigenvectors, diagonalization"**.  
  
* **Basic property 9:**  
  * Orthogonal matrix  
    * 9-1. If a regular square matrix M satisfies M^-1=M.trans(), M is called an orthogonal matrix 
    * 9-2. If the vector group V0, V1, ..., V(n-1) is orthogonal,  
    then a matrix using these in order for rows and columns is an orthogonal matrix
    * 9-3. An orthogonal matrix M preserves length and angle  
  
* **Basic property 10:**  
  * Trace of a matrix  
  * 10-1. 
The trace of a square matrix is the sum of the elements on its main diagonal.  
For homogeneous matrices, this typically excludes the homogeneous coordinate component  
(e.g., the M_00 or M_{n-1,n-1} element depending on convention, if it's not part of  
the primary 3x3 or other square sub-matrix for transformation).  
  
* **Basic property 11:**  
  * Scaling transformation  
  
It is as follows.  
 
  * 11-1.  
  
```math
  
P' = 
\begin{pmatrix}
a & 0 & \cdots & 0 \\
0 & b & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\ 
0 & 0 & \cdots & k
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

```
  
* **Basic property 12:**  
  * Rotation transformation around an arbitrary axis  
  
When rotating vector P around the axis of unit vector A,  
  
  * 8-1, 8-2 and A on the vector page, part 1 are  
  
    P.proj(A)=(A・P)A
  
    P.prep(A)=P-(A・P)A

Since we want to rotate P.prep(A) by θ, we also need to consider  
that the orthogonality of A and P is the cross product  
  
    (P-(A・P)A)cosθ+(A×P)sinθ

Add P.proj Add (A)

    P'=Pcosθ+(A×P)sinθ+A(A・P)(1-cosθ)

From the above, the rotation transformation around any axis is

  * 12-1.  
When s=sinθ, c=cosθ, c1=1-c,  
  
```math
  
P_{\text{rot}}(A, \theta) = 
\begin{pmatrix}
c+A_{0}^2c1 & A_{0}A_{1}c1-A_{2}s & A_{0}A_{2}c1+A_{1}s \\
A_{1}A_{0}c1+A_{2}s & c+A_{1}^2c1 & A_{1}A_{2}c1-A_{0}s \\
A_{2}A_{0}c1-A_{1}s & A_{2}A_{1}c1+A_{0}s & c+A_{2}^2c1
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

```
  
This is also the same as the transformation when the norm of |R| is 1 in the rotation vector RV[θ,R0,R1,R2].  
This inverse transformation is done by Rodrigues' formula, where m is a 3x3 matrix.  
  
12-2.  

```Javascript

tr = m.trace()
if(tr < -1.0) {
  m = m/(-tr)
  tr = m.trace()
}

```
```math
\theta = \arccos{((tr - 1) / 2)}
```  
```math
R = 
\begin{pmatrix} m_{21}-m_{12} \\ m_{02}-m_{20} \\ m_{10}-m_{01} \end{pmatrix}  
```
  
* **Basic property 13:**  
  * Homogeneous coordinates  
  
When treating a 3-dimensional vector as a 3x3 matrix,  
it is difficult (or impossible) to preserve the translation component.  
  
Therefore, homogeneous coordinates are created by adding an extra dimension w to express it concisely.  
  
13-1. Given a matrix M, a vector P, and a translation vector T (of course, these are not homogeneous),  
the homogeneous coordinate transformation N is given by  
  
Because we want to transform in the format P'=MP+T  
  
```math
  
N = 
\begin{pmatrix}
1 & 0 & 0 & 0 \\
T_0 & M_{00} & M_{01} & M_{02} \\
T_1 & M_{10} & M_{11} & M_{12} \\ 
T_2 & M_{20} & M_{21} & M_{22} 
\end{pmatrix}

```
  
Mij is the rotation transformation component  
Tk is the translation component  
Row N0 is the w component row  
Row N1 is the x-axis component row of the rotation matrix (local coordinate system)  
Row N2 is the y-axis component row of the rotation matrix (local coordinate system)  
Row N3 is the z-axis component row of the rotation matrix (local coordinate system)  
  
Become.  
  
13-2.Also, any homogeneous vector V or homogeneous matrix M can be standardized  
by dividing the whole by V0 and M00, that is, by w (1 in 13-1).  
  
* **Basic property 14:**  
  * Rotation vector  
  
This is closely related to quaternions, which will be described later.  
  
Homogeneous coordinates (4x4) can be stored as four elements:  
the rotation axis vector (3) and the rotation angle.  
  
The rotation vector is the result of this, based on basic property 12.  
  
As mentioned in 12-2,  


the inverse transformation of a rotation matrix is ??given by Rodrigues' formula, where m is a 3x3 matrix.  
  
  * 12-2.  
  
```Javascript

tr = m.trace()
if(tr < -1.0) {
  m = m/(-tr)
  tr = m.trace()
}

```
```math
\theta = \arccos{((tr - 1) / 2)}
```  
```math
R = 
\begin{pmatrix} m_{21}-m_{12} \\ m_{02}-m_{20} \\ m_{10}-m_{01} \end{pmatrix}  
```

If R results in a zero vector (indicating a rotation angle of 0 or π radians, or multiple axes for 180-degree rotation),  
the rotation vector alone may not uniquely determine the axis. In such cases, converting the rotation matrix to  
a quaternion might provide a more robust method to find the rotation axis and angle.  
  
The following is how to convert a rotation vector to a rotation matrix  
  
12-1.  
When s=sinθ,c=cosθ,c1=1-c  

```math
  
P_{\text{rot}}(A, \theta) = 
\begin{pmatrix}
c+A_{0}^2c1 & A_{0}A_{1}c1-A_{2}s & A_{0}A_{2}c1+A_{1}s \\
A_{1}A_{0}c1+A_{2}s & c+A_{1}^2c1 & A_{1}A_{2}c1-A_{0}s \\
A_{2}A_{0}c1-A_{1}s & A_{2}A_{1}c1+A_{0}s & c+A_{2}^2c1
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

```
  
---  
    
[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
  