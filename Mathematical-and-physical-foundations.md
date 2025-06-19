# Mathematical and physical foundations  
[Back to Table of contents](Home#table-of-contents)  
  
# Vector  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
Since NAS6LIB is not a renderer, there is no right-handed or left-handed system,  
and it mainly follows the coordinate system of the renderer.  
However, the cross product of vectors is defined in the right-handed system,  
and as long as it follows the coordinate system of the renderer, no major problems will occur.  
  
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
````math
|\mathbf{V}| = \sqrt{V_0^2 + V_1^2 + \dots + V_{n-1}^2}
````
    
The proof of this is that since length is the shortest distance between two points,  
you can find the radius of a circle or sphere,  
for example, in two dimensions it becomes the Pythagorean theorem.  
  
Also, a vector with a norm of 1 is called a unit vector,  
and changing the norm of a vector to 1 is called normalizing it.  

  * 4-2.
````math
\mathbf{V}_{\text{norm}} = \frac{\mathbf{V}}{|\mathbf{V}|}
````
  
* **Basic property 5:**  
  * 5-1.|P|≧0  
  * 5-2.|P|=0←→p=[0,0,...,0]  
  * 5-3.|aP|=|a||P|  
  * 5-4.|P+Q|≦|P|+|Q|  

* **Basic property 6:**  
  * Vector dot product, dot, scalar product  
  
  *6.1
````math
\mathbf{P} \cdot \mathbf{Q} = \sum_{i=0}^{n-1} P_i Q_i = P_0 Q_0 + P_1 Q_1 + \dots + P_{n-1} Q_{n-1}
````  
  
  * 6-2.If the angle is θ, then 
````math
\mathbf{P} \cdot \mathbf{Q} = |\mathbf{P}||\mathbf{Q}|\cos\theta
````
  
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
````math
\mathbf{P}_{\text{proj}(\mathbf{Q})} = |\mathbf{P}|\cos\theta = \frac{(\mathbf{P} \cdot \mathbf{Q})\mathbf{Q}}{|\mathbf{Q}|^2}
````
  
The vertical component is (represented by prep)  
  
  * 8-2.
````math
\mathbf{P}_{\text{perp}(\mathbf{Q})} = \mathbf{P} - \mathbf{P}_{\text{proj}(\mathbf{Q})} = \mathbf{P} - \frac{(\mathbf{P} \cdot \mathbf{Q})\mathbf{Q}}{|\mathbf{Q}|^2}
````
  
  * 8-3. In summary, the three-dimensional transformation matrix for projection is  
  
````math
\mathbf{P}_{\text{proj}(\mathbf{Q})} = \frac{1}{|\mathbf{Q}|^2}
\begin{pmatrix}
Q_0^2 & Q_0 Q_1 & Q_0 Q_2 \\
Q_1 Q_0 & Q_1^2 & Q_1 Q_2 \\
Q_2 Q_0 & Q_2 Q_1 & Q_2^2
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}
````
    
* **Basic properties 9:**  
  * Vector cross product, cross, vector product  
  
  * 9-1. In the case of three dimensions, 
````math
\mathbf{P} \times \mathbf{Q} = [P_1 Q_2 - P_2 Q_1, P_2 Q_0 - P_0 Q_2, P_0 Q_1 - P_1 Q_0]
````
  
The cross product is a vector that is perpendicular to the two vectors being multiplied.  
  
Therefore, it is used to calculate normal vectors, etc.  
  
  * 9-2. In summary, the three-dimensional transformation matrix of the cross product is  
  
````math
\mathbf{P} \times \mathbf{Q} =
\begin{pmatrix}
0 & -P_2 & P_1 \\
P_2 & 0 & -P_0 \\
-P_1 & P_0 & 0
\end{pmatrix}
\begin{pmatrix} Q_0 \\ Q_1 \\ Q_2 \end{pmatrix}
````
  
  * 9-3. For any three-dimensional vectors P and Q, (P×Q)・P=0 and (P×Q)・Q=0 hold.  
  
This is because the cross product returns vectors that are perpendicular to each other,  
and the perpendicular inner product is 0.  
  
  * 9-4.
````math
|\mathbf{P} \times \mathbf{Q}| = |\mathbf{P}||\mathbf{Q}|\sin\theta
````
  
This can be found from 6-2. by squaring |P×Q|.  
  
Therefore, it is equal to the area of the parallelogram created by them.  
  
![image of cross](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/cross.jpg)  
Cross product  
  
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
Since NAS6LIB is not a renderer, there is no right-handed or left-handed system,  
and it mainly follows the coordinate system of the renderer.  
However, the cross product of vectors is defined in the right-handed system,  
and as long as it follows the coordinate system of the renderer, no major problems will occur.  
  
* **Basic properties 11:**  
  * 11-1.P×Q=-(Q×P)  
  * 11-2.(aP)×Q=a(P×Q)  
  * 11-3.P×(Q+R)=P×Q+P×R  
  * 11-4.
````math
\mathbf{P} \times \mathbf{P} = \mathbf{0} \leftrightarrow [0, 0, 0]
````  
  * 11-5.(P×Q)・R=(R×P)・Q=(Q×R)・P  
  * 11-6.
````math
\mathbf{P} \times (\mathbf{Q} \times \mathbf{P}) = (\mathbf{P} \cdot \mathbf{P})\mathbf{Q} - (\mathbf{P} \cdot \mathbf{Q})\mathbf{P} = |\mathbf{P}|^2 \mathbf{Q} - (\mathbf{P} \cdot \mathbf{Q})\mathbf{P}
````
    
* **Basic property 12:**  
  * Direction cosine, direction cosine, normalized vector  
  
When the angles between the x, y, and z unit vectors and vector P in three dimensions are αβγ, respectively  
  
  * 12-1.
````math
\mathbf{P}_{\text{dircos}} = \left[ |\mathbf{P}|\cos\alpha, |\mathbf{P}|\cos\beta, |\mathbf{P}|\cos\gamma \right] = \left[ \frac{P_0}{|\mathbf{P}|}, \frac{P_1}{|\mathbf{P}|}, \frac{P_2}{|\mathbf{P}|} \right]
````
  
This holds the directional information of the vector,  
and multiplying it by the length or size will restore the actual original vector.  
  
----
  
# Matrix  
[Back to Table of contents](Home#table-of-contents)  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
Since NAS6LIB is not a renderer, there is no right-handed or left-handed system,  
and it mainly follows the coordinate system of the renderer.  
However, the cross product of vectors is defined in the right-handed system,  
and as long as it follows the coordinate system of the renderer, no major problems will occur.  
  
* **Basic property 0:**  
  * 0-1.An i x j matrix M is composed of elements denoted as M_ij,  
    where i represents the row index and j represents the column index.  
  
````math

M = 
\begin{pmatrix}
M_{00} & M_{01} & \cdots & M_{0(j-1)} \\
M_{10} & M_{11} & \cdots & M_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} & M_{(i-1)1} & \cdots & M_{(i-1)(j-1)}
\end{pmatrix}


````
The matrix i=j is called a square matrix, the component i=j is called the diagonal component,  
and a square matrix with all components except the diagonal component being 0 is called a diagonal matrix.  
  
  * 0-2. The transpose of an i x j matrix M, denoted as M.trans(), is a j x i matrix where the rows  
and columns are swapped. Each element M_ij in the original matrix becomes M_ji in the transposed matrix.  
The standard notation for A $M_{\text{trans()}}$ is M^T
  
````math

M_{\text{trans()}} = 
\begin{pmatrix}
M_{00} & M_{10} & \cdots & M_{(i-1)0} \\
M_{01} & M_{11} & \cdots & M_{(i-1)1} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{0(i-1)} & M_{1(i-1)} & \cdots & M_{(i-1)(i-1)}
\end{pmatrix}

````
  
* **Basic property 1:**  
  * Multiply a matrix by a scalar (real number)  
  
  * 1-1.  
  
````math

aM = 
\begin{pmatrix}
aM_{00} & aM_{01} & \cdots & aM_{0(j-1)} \\
aM_{10} & aM_{11} & \cdots & aM_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
aM_{(i-1)0} & aM_{(i-1)1} & \cdots & aM_{(i-1)(j-1)}
\end{pmatrix}

````
  
For homogeneous matrices (as described later), the homogeneous coordinate (often M_00 or the last row/column)  
is typically not scaled by 'a' during scalar multiplication, maintaining its value for proper homogeneous transformations.  
  
1-2.  
  
````math

aM = 
\begin{pmatrix}
M_{00} & M_{01} & \cdots & M_{0(j-1)} \\
M_{10} & aM_{11} & \cdots & aM_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} & aM_{(i-1)1} & \cdots & aM_{(i-1)(j-1)}
\end{pmatrix}

````
  
Assuming that.  
  
* **Basic property 2:**  
  * Addition and subtraction of matrices  
  
  * 2-1.  
  
````math

M \pm N = 
\begin{pmatrix}
M_{00} \pm N_{00} & M_{01} \pm N_{01} & \cdots & M_{0(j-1)} \pm N_{0(j-1)} \\
M_{10} \pm N_{10} & M_{11} \pm N_{11} & \cdots & M_{1(j-1)} \pm N_{1(j-1)} \\
\vdots & \vdots & \ddots & \vdots \\ 
M_{(i-1)0} \pm N_{(i-1)0} & M_{(i-1)1} \pm N_{(i-1)1} & \cdots & M_{(i-1)(j-1)} \pm N_{(i-1)(j-1)}
\end{pmatrix}

````
  
* **Basic property 3:**  
  * Multiplication of matrices  
For two matrices M (i x m) and N (m x j), their product MN is defined if the number of columns  
in M (m) equals the number of rows in N (m).  
The element at the i-th row and j-th column of the product MN is calculated as:  
  
  * 3-1.
````math
MN_{ij} = \sum_{k=0}^{m-1} M_{ik} N_{kj}  
````
  
  * 3-2. The identity matrix I is a square matrix for which MI=IM=M holds, and it is  
  
````math

I = 
\begin{pmatrix}
1 & 0 & \cdots & 0 \\
0 & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\ 
0 & 0 & \cdots & 1
\end{pmatrix}


````
  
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

````math

\begin{pmatrix}
1 & -1 & 1 \\
2 & 1 & -3 \\
3 & 2 & -1
\end{pmatrix}
\begin{pmatrix} x \\ y \\ z \end{pmatrix}
 = 
\begin{pmatrix} -5 \\ 19 \\ 16 \end{pmatrix}

````
  
If you google **"matrix simultaneous equation solution"**, you can solve it as  
Specific solutions include using the inverse matrix and Gaussian elimination.  
  
````math

\begin{pmatrix} x \\ y \\ z \end{pmatrix}
 = 
\begin{pmatrix} 2 \\ 3 \\ -4 \end{pmatrix}

````
  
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
  
````math
  
P' = 
\begin{pmatrix}
a & 0 & \cdots & 0 \\
0 & b & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\ 
0 & 0 & \cdots & k
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

````
  
* **Basic property 12:**  
  * Rotation transformation around an arbitrary axis  
  
When rotating vector P around the axis of unit vector A,  
  
  * 8-1, 8-2 and A on the vector page, part 1 are  
  
    $P.proj(A)=(A・P)A$
  
    $P.prep(A)=P-(A・P)A$

Since we want to rotate P.prep(A) by θ, we also need to consider  
that the orthogonality of A and P is the cross product  
    (P-(A・P)A)cosθ+(A×P)sinθ  
Add P.proj Add (A)  
    P'=Pcosθ+(A×P)sinθ+A(A・P)(1-cosθ)  
From the above, the rotation transformation around any axis is  
  
  * 12-1.  
When s=sinθ, c=cosθ, c1=1-c,  
  
````math
  
P_{\text{rot}}(A, \theta) = 
\begin{pmatrix}
c+A_{0}^2c1 & A_{0}A_{1}c1-A_{2}s & A_{0}A_{2}c1+A_{1}s \\
A_{1}A_{0}c1+A_{2}s & c+A_{1}^2c1 & A_{1}A_{2}c1-A_{0}s \\
A_{2}A_{0}c1-A_{1}s & A_{2}A_{1}c1+A_{0}s & c+A_{2}^2c1
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

````
  
This is also the same as the transformation when the norm of |R| is 1 in the rotation vector RV[θ,R0,R1,R2].  
This inverse transformation is done by Rodrigues' formula, where m is a 3x3 matrix.  
  
12-2.  

````JavaScript

tr = m.trace()
if(tr < -1.0) {
  m = m/(-tr)
  tr = m.trace()
}

````
````math
\theta = \arccos{((tr - 1) / 2)}
````  
````math
R = 
\begin{pmatrix} m_{21}-m_{12} \\ m_{02}-m_{20} \\ m_{10}-m_{01} \end{pmatrix}  
````
  
* **Basic Properties 13:**  
  
* Homogeneous Coordinates  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
Since NAS6LIB is not a renderer, there is no right-handed or left-handed system,  
and it mainly follows the coordinate system of the renderer.  
However, the cross product of vectors is defined in the right-handed system,  
and as long as it follows the coordinate system of the renderer, no major problems will occur.  
  
When treating a 3D vector as a 3x3 matrix,  
it is difficult (or impossible) to preserve the translation component.  
  
So homogeneous coordinates are created by adding a dimension w for concise representation.  
  
13-1. Given a matrix M, a vector P, and a translation vector T (which of course are not homogeneous),  
the homogeneous coordinate transformation F is given as follows:  
  
Since we want to convert in the format P'=MP+T, and in the general mathematical conventions,  
  
````math

F =
\begin{pmatrix}
M_{00} & M_{01} & M_{02} & T_0 \\
M_{10} & M_{11} & M_{12} & T_1 \\
M_{20} & M_{21} & M_{22} & T_2 \\
0 & 0 & 0 & 1
\end{pmatrix}

````
And if we multiply R=[Rx,Ry,Rz,1] from the back of F,  
  
$R'x = M_{00}Rx + M_{01}Ry + M_{02}Rz + T_0$  
$R'y = M_{10}Rx + M_{11}Ry + M_{12}Rz + T_1$  
$R'z = M_{20}Rx + M_{21}Ry + M_{22}Rz + T_2$  
$R'w = 1$  
  
It is converted as follows.  
The same thing can be said if you multiply F by a matrix similar to F, but we will not explain it here.  
If R'w is not 1, that is, F33 is not 1,  
you can normalize and get the correct result by dividing the whole by (F33 = Fw) or Rw.  
  
And here we will explain the implementation of NAS6LIB.  
We want to convert in the format Q'=MQ+T, so  
  
````math

G =
\begin{pmatrix}
1 & 0 & 0 & 0 \\
T_0 & M_{00} & M_{01} & M_{02} \\
T_1 & M_{10} & M_{11} & M_{12} \\
T_2 & M_{20} & M_{21} & M_{22}
\end{pmatrix}

````
  
And if we multiply S=[1,Sx,Sy,Sz] from the back of G,  
  
$S'w = 1$  
$S'x = M_{00}Sx + M_{01}Sy + M_{02}Sz + T_0$  
$S'y = M_{10}Sx + M_{11}Sy + M_{12}Sz + T_1$  
$S'z = M_{20}Sx + M_{21}Sy + M_{22}Sz + T_2$  
  
This format is the same as the general mathematical convention format mentioned earlier,  
so it is converted correctly without any major problems.  
  
Mij is the rotational transformation component.  
Tk is the translational component.  
Row N0 is the w component row.  
Row N1 is the row for the x-axis component of the rotation matrix (local coordinate system).  
Row N2 is the row for the y-axis component of the rotation matrix (local coordinate system).  
Row N3 is the row for the z-axis component of the rotation matrix (local coordinate system).  
  
note:  
Vector × matrix calculations are column-major calculations  
Matrix × vector calculations are row-major calculations  
The advantage of the row-major calculation format used by NAS6LIB  
is that each axis of the local rotation transformation can be extracted straightforwardly as a row  
The translation components in this case are arranged in columns  
But by multiplying them with a homogeneous zero vector,  
they can also be extracted straightforwardly  
In this case, the row-major notation for the formula is mainly N6LMatrix.Mul(N6LVector),  
but it is also possible to write it as column-major notation  
N6LVector.Mul(N6LMatrix) depending on the situation.  
  
13-2. Any homogeneous vector S or homogeneous matrix G can be standardized  
by dividing the whole by (S0 = Sw) and (G00 = Gw), that is, **by dividing by the "w element"** (1 in 13-1).  
  
* **Basic property 14:**  
  * Rotation vector  
  
This is closely related to quaternions, which will be described later.  
  
Homogeneous coordinates (4x4) can be stored as four elements:  
the rotation axis vector (3) and the rotation angle.  
  
The rotation vector is the result of this, based on basic property 12.  
  
As mentioned in 12-2,  


the inverse transformation of a rotation matrix is given by Rodrigues' formula, where m is a 3x3 matrix.  
  
  * 12-2.  
  
````JavaScript

tr = m.trace()
if(tr < -1.0) {
  m = m/(-tr)
  tr = m.trace()
}

````
````math
\theta = \arccos{((tr - 1) / 2)}
````  
````math
R = 
\begin{pmatrix} m_{21}-m_{12} \\ m_{02}-m_{20} \\ m_{10}-m_{01} \end{pmatrix}  
````

If R results in a zero vector (indicating a rotation angle of 0 or π radians, or multiple axes for 180-degree rotation),  
the rotation vector alone may not uniquely determine the axis. In such cases, converting the rotation matrix to  
a quaternion might provide a more robust method to find the rotation axis and angle.  
  
The following is how to convert a rotation vector to a rotation matrix  
  
12-1.  
When s=sinθ,c=cosθ,c1=1-c  

````math
  
P_{\text{rot}}(A, \theta) = 
\begin{pmatrix}
c+A_{0}^2c1 & A_{0}A_{1}c1-A_{2}s & A_{0}A_{2}c1+A_{1}s \\
A_{1}A_{0}c1+A_{2}s & c+A_{1}^2c1 & A_{1}A_{2}c1-A_{0}s \\
A_{2}A_{0}c1-A_{1}s & A_{2}A_{1}c1+A_{0}s & c+A_{2}^2c1
\end{pmatrix}
\begin{pmatrix} P_0 \\ P_1 \\ P_2 \end{pmatrix}

````
  
----  
    
# Quaternion  
[Back to Table of contents](Home#table-of-contents)  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
Since NAS6LIB is not a renderer, there is no right-handed or left-handed system,  
and it mainly follows the coordinate system of the renderer.  
However, the cross product of vectors is defined in the right-handed system,  
and as long as it follows the coordinate system of the renderer, no major problems will occur.  
  
Quaternion are introduced as rotations around arbitrary axes.  
This is because it reduces memory capacity and the number of calculations.  
  
* **Basic property 0:** What is a quaternion Q?  
  
  * 0-1.Q=[w,x,y,z]=w+xi+yj+zk=s+v  
  
It can be written as follows. i,j,k are the imaginary units of each axis,  
s is w, and v is the [x,y,z] vector.  
  
The properties of the imaginary unit are  
  
  * 0-2.i^2=j^2=k^2=-1  
  * 0-3.ij=-ji=k  
  * 0-4.jk=-kj=i  
  * 0-5.ki=-ik=j  
  
* **Basic property 1:**  
  * Product of quaternions  
  
When q1=[w1,x1,y1,z1],q2=[w2,x2,y2,z2]  
  
  * 1-1.
  
```math
q1q2 = (w1w2-x1x2-y1y2-z1z2)
```
```math
+(w1x2+x1w2+y1z2-z1y2)i
```
```math
+(w1y2-x1z2+y1w2+z1x2)j
```
```math
+(w1z2+x1y2-y1x2+z1w2)k
```
  
When q1=[s1,v1],q2=[s2,v2]  
  
  * 1- 2.q1q2=s1s2-v1・v2+s1v2+s2v1+v1×v2  
  
* **Basic property 2:**  
  * Conjugate  
  
  * 2-1.When q=[s,v] is given, q~=[s,-v] is called the conjugate  
  * 2-2.qq~=q~q=q・q=|q|^2=q^2 is the square of the magnitude  
  
* **Basic property 3:**  
  * Inverse  
  
  * 3-1.The inverse q^-1=q~/q^2  
  
* **Basic property 4:**  
  * Rotation  
  
  * 4-1.For a vector P and a quaternion q, P.rot(q)=qPq^-1.  
  
If q=[s,v] is the unit quaternion, then q^-1=[s,-v], and  
  
  * 4-2.  
```math
qPq^-1=(s+v)P(s-v)=(-v・P+sP+v×P)(s-v)
```
```math
=-sv・P+s^2P+s(v×P)+(v・P)v-sPv-(v×P)v=s^2P+2s(v×P)+(v・P)v-(v×P×v)
```
  
Here, if v=tA as unit vector A, then  
  
4-3.qPq^-1=(s^2-t^2)P+2st(A×P)+2t^2(A・P)A  
  
Compared to matrix rotation,  
t =√((1-cosθ)/2)=sin(θ/2), and from s^2+t^2=1, s=cos(θ/2)  
  
4-4. Quaternion of angle θ around axis A q=cos(θ/2)+Asin(θ/2)  
  
4-5. In summary, the conversion of quaternions is  
  
```math
P_{\text{rot(q)}} = 
\begin{pmatrix}
1-2y^2-2z^2 & 2xy-2wz & 2xz+2wy \\
2yx+2wz & 1-2x^2-2z^2 & 2yz-2wx \\
2zx-2wy & 2zy+2wx & 1-2x^2-2y^2
\end{pmatrix}
\begin{pmatrix} P_1 & P_2 & P_3 \end{pmatrix}
````
  
This inverse transformation is done with homogeneous matrix m  
  
4-6.  
```JavaScript
QSIGN = function(x) {
  if(0.0 <= x) return 1.0
  return -1.0
}

ret = [( m11 + m22 + m33 + 1.0) / 4.0, ( m.x11 - m22 - m33 + 1.0) / 4.0,
       (-m11 + m22 - m33 + 1.0) / 4.0, (-m11 - m22 + m33 + 1.0) / 4.0)]
if(ret0 < 0) ret0 = 0
if(ret1 < 0) ret1 = 0
if(ret2 < 0) ret2 = 0
if(ret3 < 0) ret3 = 0
ret0 = √(ret0)
ret1 = √(ret1)
ret2 = √(ret2)
ret3 = √(ret3)
r = ret0
if(r < ret1) r = ret1
if(r < ret2) r = ret2
if(r < ret3) r = ret3
if(r == ret0) {
  ret0 *= 1
  ret1 *= QSIGN(m32 - m23)
  ret2 *= QSIGN(m13 - m31)
  ret3 *= QSIGN(m21 - m12)
}
else if(r == ret.q.x[1]) {
  ret0 *= QSIGN(m32 - m23)
  ret1 *= 1
  ret2 *= QSIGN(m21 + m12)
  ret3 *= QSIGN(m13 + m31)
}
else if(r == ret.q.x[2]) {
  ret0 *= QSIGN(m13 - m31)
  ret1 *= QSIGN(m21 + m12)
  ret2 *= 1
  ret3 *= QSIGN(m32 + m23)
}
else {
  ret0 *= QSIGN(m21 - m12)
  ret1 *= QSIGN(m13 + m31)
  ret2 *= QSIGN(m32 + m23)
  ret3 *= 1
}
return ret

```
  
It is.  
  
  * 4-7.  
  
Calculate rotation axis and rotation angle from quaternion  
  
The rotation angle θ can be calculated as  
  
θ=2 * cos^-1(q.w)  
  
and the rotation axis R can be calculated as  
  
R=[q.x/sin(θ/2), q.y/sin(θ/2), q.z/sin(θ/2)]  
  
When θ=0, the rotation axis cannot be calculated from it, so  
  
calculate the rotation matrix from the quaternion:  
  
R=[m32-m23, m13-m31, m21-m12]  
  
If this is a zero vector  
  
R=[m32, m13, m21]  
  
If this is a zero vector  
  
R=[m11, m22, m33]  
  
  * 4-8.  
To perform rotation operations with a rotation vector,  
quaternion operations can be used as is.  
When the rotation vector is θ,  
the quaternion is expressed as q=cos(θ/2)+Asin(θ/2)  
  
from 4-4., and the rotation operation can be performed  
with that quaternion without using a matrix.  
  
For 3D rotation, if you have a rotation vector, you can get a quaternion  
from it and rotate it, so the only place matrices are used is translation.  
  
I wonder if it's possible to create a quaternion that also includes translation.  
  
I think it will probably be an octonion of θ, 3D axis, homogeneous W, and 3D point.  
  
If this can be done, it will be 4x4 homogeneous coordinates. Matrices will probably become obsolete  
  
It was easier than I thought  
  
  * 4-9.  
The attitude vector P is defined as follows  
  
When homogeneous translation T and quaternion Q are used  
  
P = [T, Q]  
  
Also, this product is  
  
When P1 = [T1, Q1] and P2 = [T2, Q2]  
  
P1P2 = [T1 + Q1T2Q1^-1, Q1Q2]  
  
This should make it easier to calculate without expressing it as a homogeneous coordinate matrix  
  
  * Confirmation calculation  
  
[PosVec DEMO (External Link)](https://nas6.net/postest.htm)
  
The above works fine when compared to the matrix, so it should be correct  
  
The speed is calculated by counting the number of product terms  
The matrix product is 16^2=256  
  
The attitude vector product is  
P1P2＝[T1+Q1T2Q1^-1, Q1Q2]  
  
Q1T2Q1^-1  
and the (quaternion → matrix) vector  
is added to T1's vector and multiplied by Q1Q2's quaternion, so the calculation is  
  
It's 18 x 3 + 4^2 = 70, but I don't know if it's really that fast.  
The capacity is 16 matrices and 8 orientation vectors (7 if homogeneous information is shaped).  
  
Summary: Three dimensions can be completely described with 7 parameters: ternary translation T + quaternion Q.  
This is defined as the orientation vector P. P = [1, T, Q]  
The product of P1 and P2, that is, the rotation, is written as P1P2 = [T1 + Q1T2Q1^-1, Q1Q2].  
The speed is calculated by counting the number of product terms, and the matrix product is 16^2 = 256,  
and the attitude vector product is P1P2 = [T1 + Q1T2Q1^-1 ○ Q1Q2], and Q1T2Q1^-1 (quaternion → matrix) vector.  
Add T1 to the vector and multiply it by the quaternion of Q1Q2, and the result is 18 x 3 + 4^2 = 70.  
  
* **Basic property 5:**  
  * Linear interpolation  
  
  * 5-1.0≦t≦1, initial q1, end q2  
  
q.lerp(t)=(1-t)q1+tq2  
  
* **Basic property 6:**  
  * Spherical linear interpolation  
  
  * 6-1.s=sinθ=√(1-(q1・q2)^2), 0≦t≦1, initial q1, end q2  
  
q.slerp(t)=(s(1-t)/s)q1+(st/s)q2  
  
What are quaternions and quaternions essentially?  
  
Orthogonal and imaginary axis relationships  
  
First, look at [Geometric Interpretation of Imaginary Units and Rotations](#geometric-interpretation-of-imaginary-units-and-rotations)  
  
The inversion axis is X^2=-I  
The orthogonal axis is X=iI  
  
If we consider quaternions with this understanding  
This means that the parameters wxyz are mutually orthogonal  
Therefore, it has a high affinity with the Euclidean system  
It can be used for rotation transformations in the Euclidean system  
  
----  
  
# Mathematical Appendix  
  
----
  
# Geometric Interpretation of Imaginary Units and Rotations  
[Back to Table of contents](Home#table-of-contents)  
  
What are quaternions and quaternions essentially? The relationships between orthogonal and imaginary axes.  
  
First, refer to the understanding of axial orthogonality and imaginary axis relationships.  
  
The "inversion axis" ($X^2 = -I$) and the "orthogonal axis" ($X = iI$).  
*(Note: These terms "inversion axis" and "orthogonal axis" as used here are non-standard in a typical mathematical context.  
If they are specific to NAS6LIB's internal definitions, please clarify. Generally, i^2 = -1 defines the imaginary unit,  
and its geometric interpretation in rotations is through complex numbers or quaternions.)*  
  
If we consider quaternions with this understanding, it means that the parameters $w, x, y, z$ are mutually orthogonal.  
Therefore, it has a high affinity with the Euclidean system, making it suitable for rotation transformations in the Euclidean system.  
  
----
  
**Graph as a rotation transformation of the complex plane**  
  
It is convenient to use imaginary numbers for axis orthogonality.  
  
For 2D, the relationship $(kr)^2=(ix)^2+(jy)^2$ is mentioned.  
Here, $r$ is radius, $x,y$ are real parts, and $i,j,k$ are imaginary parts.  
*(Note: In 2D, only one imaginary unit is typically used (e.g., i for the complex plane).  
The expression seems to involve two imaginary units for a 2D context, which might be confusing.)*  
  
Why do we do it like this?  
  
The rotation matrix $R(\theta)$ for 2D is:  
````math
R(\theta) = \begin{pmatrix} \cos{\theta} & -\sin{\theta} \\ \sin{\theta} & \cos{\theta} \end{pmatrix}
````
The product of two rotation matrices $R(\phi)R(\theta)$ is:  
  
````math
R(\phi)R(\theta) = \begin{pmatrix} \cos{\phi} & -\sin{\phi} \\ \sin{\phi} & \cos{\phi} \end{pmatrix} \begin{pmatrix} \cos{\theta} & -\sin{\theta} \\ \sin{\theta} & \cos{\theta} \end{pmatrix}
````
Calculating this product gives:  
  
````math
\begin{pmatrix}
\cos{\phi}\cos{\theta}-\sin{\phi}\sin{\theta} & -\cos{\phi}\sin{\theta}-\sin{\phi}\cos{\theta} \\
\sin{\phi}\cos{\theta}+\cos{\phi}\sin{\theta} & -\sin{\phi}\sin{\theta}+\cos{\phi}\cos{\theta}
\end{pmatrix}
````
From the angle addition formulas:  
  
````math
R(\phi)R(\theta) = \begin{pmatrix} \cos{(\theta+\phi)} & -\sin{(\theta+\phi)} \\ \sin{(\theta+\phi)} & \cos{(\theta+\phi)} \end{pmatrix} = R(\theta+\phi)
````
So if $\phi=\theta$:  
  
````math
R^2(\theta) = R(2\theta) = \begin{pmatrix} \cos{2\theta} & -\sin{2\theta} \\ \sin{2\theta} & \cos{2\theta} \end{pmatrix}
````
In other words, for a $\theta=\pi/2$ rotation, the square of the rotation results in $-1$ times the identity matrix $I$.  
This implies that the imaginary axis rotates $\pi/2$ from the real axis. This perspective is useful for understanding.  
  
The 2D relationship $(kr)^2=(ix)^2+(jy)^2$ is explained here.  
(Note: Re-evaluate this equation's relevance and clarity in the context of 2D complex numbers vs. 3D quaternions. In 2D complex numbers,  
$z = x + iy$, and multiplication by $i$ rotates by $\pi/2$.)  
  
A $\pi/2$ rotation, when performed twice, results in a $\pi$ rotation, leading to a negative identity matrix.  
This means the orthogonal axis can be viewed as an imaginary axis ($X^2=R^2(\pi/2)=-I$).  
When rotated by $\pi$ twice, it becomes a $2\pi$ rotation, resulting in a positive identity matrix ($X^4=R^4(\pi/2)=I$).  
  
Also, the orthogonality of axes is related to the dot product.  
For example, in the case of a rotation of the x-axis around the y-axis:  
  
A $\pi/2$ rotation results in a dot product of 0 (orthogonal).  
A $\pi$ rotation (two $\pi/2$ rotations) results in a dot product of -1 (opposite direction).  
This directly relates to the definition of the dot product itself.  
In short, if you multiply the axis by an imaginary unit to make it an imaginary axis, the axes are  
in an orthogonal relationship. Also, since it is an imaginary axis, two $\pi/2$ rotations result  
in a $\pi$ rotation, leading to $-I$.  
  
* **Digression**  
  
The definition of $\pi$ comes from Archimedes' principle, Pythagoras' Theorem,  
Fourier Transform, and properties of trigonometric functions, circles, etc.  
You can just calculate $\pi=3.1415926...$, $\pi/2=1.5707967...$, $2\pi=6.2831853...$  
using a regular calculator. The use of 360 degrees ($2\pi=360^\circ$) in astronomy  
(Earth's year being 365.2425 days) for celestial sphere rotation (approx. 1 degree per day)  
is a historical convention due to 360 being a natural number with many divisors.  
  
The concept of "positive world" (in front), "negative world" (behind), and "imaginary world"  
(to the side) provides a conceptual analogy. Strictly speaking, up/down are also distinct,  
but using a mirror in front of you as an analogy to visualize the "negative world" behind you can be helpful.  
  
----  
  
# Relationship between vector dot product, cross product and orthogonal axes  
[Back to Table of contents](Home#table-of-contents)  
  
In this section, we expand on the concepts introduced in the previous section,  
"The Geometric Interpretation of Imaginary Units and Rotations,"  
by providing a detailed description of the main operations on vectors in 3D space:  
dot and cross products, and how they relate to orthogonality and rotation axes.  
  
* **Dot product**  
  
The dot product (also called scalar product) of two vectors is important and often used in 3D graphics  
  
This shows the difference in the direction of the vectors,  
and also the extent to which one vector "aligns" (projects) with respect to the other.
  
* Vector dot product, dot, scalar product  
  
*6.1  
````math
\mathbf{P} \cdot \mathbf{Q} = \sum_{i=0}^{n-1} P_i Q_i = P_0 Q_0 + P_1 Q_1 + \dots + P_{n-1} Q_{n-1}
````
This further becomes when $\alpha$ is the angle between the vectors  
````math
\mathbf{P} \cdot \mathbf{Q} = \| \mathbf{P} \| \| \mathbf{Q} \| \cos{\alpha}
````
  
It satisfies and can be written as the product of $\cos{\alpha}$, so if the dot product is equal to 0, the angle $\alpha$ is 90°  
  
![image of dot](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/dot.jpg)  
Relationship between the angle θ and the dot product of each vector  
  
* **Cross product**  
  
The cross product (also called vector product) of two three-dimensional vectors returns  
the normal vector of the plane in which the two vectors exist  
  
Therefore, the direction has a front and a back, and this determines whether it is a left-handed or right-handed system  
  
* Vector cross product, cross, vector product  
  
* 9-1. In the case of three dimensions,  
````math
\mathbf{P} \times \mathbf{Q} = [P_1 Q_2 - P_2 Q_1, P_2 Q_0 - P_0 Q_2, P_0 Q_1 - P_1 Q_0]
````
Therefore  
````math
(\mathbf{P} \times \mathbf{Q}) \cdot \mathbf{P} = (\mathbf{P} \times \mathbf{Q}) \cdot \mathbf{Q} = 0
````
and the magnitude of the cross product is  
````math
\| \mathbf{P} \times \mathbf{Q} \| = \| \mathbf{P} \| \| \mathbf{Q} \| \sin{\alpha}
````
Therefore, the cross product of a vector returns the normal of the plane in the left-handed or right-handed system.  
  
![image of cross](https://raw.githubusercontent.com/NAS6mixfoolv/NAS6LIB/main/img/cross.jpg)  
Cross product  
  
----  
    
[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  

