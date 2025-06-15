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
\mathbf{P} \cdot \mathbf{Q} = \sum_{i=0}^{n-1} P_i Q_i = P_0 Q_0 + P_1 Q_1 + \dots + P_{n-1} Q_{n-1} = PQ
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
NAS6LIB comes from the DirectX environment rather than OpenGL, and so employs a left-handed coordinate system,  
but right- and left-handed transformations should not pose any major problems if you are careful  
in their straightforward application and keep system-specific calculations properly isolated.  
  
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
  
* **Basic property 13:**  
  * Homogeneous coordinates  
  
When treating a 3-dimensional vector as a 3x3 matrix,  
it is difficult (or impossible) to preserve the translation component.  
  
Therefore, homogeneous coordinates are created by adding an extra dimension w to express it concisely.  
  
13-1. Given a matrix M, a vector P, and a translation vector T (of course, these are not homogeneous),  
the homogeneous coordinate transformation N is given by  
  
Because we want to transform in the format P'=MP+T  
  
````math
  
N = 
\begin{pmatrix}
1 & 0 & 0 & 0 \\
T_0 & M_{00} & M_{01} & M_{02} \\
T_1 & M_{10} & M_{11} & M_{12} \\ 
T_2 & M_{20} & M_{21} & M_{22} 
\end{pmatrix}

````
  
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

**Note on Coordinate System:**  
NAS6LIB originates from the DirectX environment rather than OpenGL, and therefore employs a left-handed coordinate system.  
However, handling right-handed/left-handed conversions isn't a major obstacle, provided you're careful  
with their direct application and properly segregate system-specific calculations.  
  
Quaternions are primarily introduced for representing rotations around arbitrary axes.  
This method offers advantages in terms of reduced memory usage and computational cost compared to rotation matrices.  
  
----  
  
* **Basic Property 0: What is a Quaternion Q?**  
  
    * **0-1. Definition:** A quaternion Q can be written as:  
  
        $Q = [w, x, y, z] = w + xi + yj + zk = s + \mathbf{v}$  
          
        Here, $i, j, k$ are the imaginary units for each axis, $s$ represents the scalar component $w$, and $\mathbf{v}$ represents the vector component $[x, y, z]$.  
  
    The properties of the imaginary units are:  
    * **0-2. Identity:** $i^2 = j^2 = k^2 = -1$  
    * **0-3. Products:** $ij = -ji = k$  
    * **0-4. Products:** $jk = -kj = i$  
    * **0-5. Products:** $ki = -ik = j$  
  
* **Basic Property 1: Product of Quaternions**  
  
    Given two quaternions $q_1 = [w_1, x_1, y_1, z_1]$ and $q_2 = [w_2, x_2, y_2, z_2]$:  
  
    * **1-1. Component-wise Product:**  
        $q_{1} q_{2} = (w_{1}w_{2} - x_{1}x_{2} - y_{1}y_{2} - z_{1}z_{2})$  
        $+ (w_{1}x_{2} + x_{1}w_{2} + y_{1}z_{2} - z_{1}y_{2})i$  
        $+ (w_{1}y_{2} - x_{1}z_{2} + y_{1}w_{2} + z_{1}x_{2})j$  
        $+ (w_{1}z_{2} + x_{1}y_{2} - y_{1}x_{2} + z_{1}w_{2})k$  
    Alternatively, representing $q_1 = [s_1, \mathbf{v}_1]$ and $q_2 = [s_2, \mathbf{v}_2]$:  
  
    * **1-2. Scalar-Vector Product:**  
        ````math
        q_1 q_2 = s_1 s_2 - \mathbf{v}_1 \cdot \mathbf{v}_2 + s_1 \mathbf{v}_2 + s_2 \mathbf{v}_1 + \mathbf{v}_1 \times \mathbf{v}_2
        ````
  
* **Basic Property 2: Conjugate**  
  
    * **2-1. Definition:** Given a quaternion $q = [s, \mathbf{v}]$, its conjugate, denoted as $\tilde{q}$, is defined as $\tilde{q} = [s, -\mathbf{v}]$.  
    * **2-2. Magnitude Relationship:** The product of a quaternion and its conjugate results in the square of its magnitude (norm): $q\tilde{q} = \tilde{q}q = q \cdot q = |q|^2 = q^2$.  
  
* **Basic Property 3: Inverse**  
  
    * **3-1. Formula:** The inverse of a quaternion $q$, denoted as $q^{-1}$, is given by:  
        ````math
        q^{-1} = \frac{\tilde{q}}{|q|^2}
        ````
  
* **Basic Property 4: Rotation**  
  
    * **4-1. Rotation Formula:** For a vector $\mathbf{P}$ and a quaternion $q$, the rotated vector $\mathbf{P}'$ can be calculated as $\mathbf{P}' = q \mathbf{P} q^{-1}$. (Note: $\mathbf{P}$ must be represented as a pure quaternion $[0, P_x, P_y, P_z]$ for this operation.)  
  
    If $q = [s, \mathbf{v}]$ is a **unit quaternion** (i.e., $|q|=1$), then $q^{-1} = [s, -\mathbf{v}]$. The rotation formula expands as:  
  
    * **4-2. Expansion:**  
        ````math
        q \mathbf{P} q^{-1} = (s + \mathbf{v})\mathbf{P}(s - \mathbf{v}) \\
        = (- \mathbf{v} \cdot \mathbf{P} + s\mathbf{P} + \mathbf{v} \times \mathbf{P})(s - \mathbf{v}) \\
        = -s(\mathbf{v} \cdot \mathbf{P}) + s^2\mathbf{P} + s(\mathbf{v} \times \mathbf{P}) + (\mathbf{v} \cdot \mathbf{P})\mathbf{v} - s(\mathbf{P} \times \mathbf{v}) - (\mathbf{v} \times \mathbf{P}) \times \mathbf{v} \\
        = s^2\mathbf{P} + 2s(\mathbf{v} \times \mathbf{P}) + (\mathbf{v} \cdot \mathbf{P})\mathbf{v} + (\mathbf{v} \times \mathbf{P}) \times \mathbf{v}
        ````
        (Note: $\mathbf{P} \times \mathbf{v} = - (\mathbf{v} \times \mathbf{P})$ and vector triple product identity $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$)  
  
    If $\mathbf{v} = t\mathbf{A}$, where $\mathbf{A}$ is a unit vector representing the axis of rotation:  
  
    * **4-3. Simplified Rotation Formula:**  
        ````math
        q \mathbf{P} q^{-1} = (s^2 - t^2)\mathbf{P} + 2st(\mathbf{A} \times \mathbf{P}) + 2t^2(\mathbf{A} \cdot \mathbf{P})\mathbf{A}
        ````
    Comparing this to the matrix rotation formula (Rodrigues' rotation formula), we have $t = \sin(\theta/2)$ and from $s^2 + t^2 = 1$, we get $s = \cos(\theta/2)$.  
  
    * **4-4. Quaternion from Axis-Angle:** A unit quaternion $q$ representing a rotation of angle $\theta$ around a unit axis $\mathbf{A}$ is given by:  
        ````math
        q = \cos(\theta/2) + \mathbf{A}\sin(\theta/2)
        ````
  
    * **4-5. Conversion from Quaternion to Rotation Matrix:** The 3x3 rotation matrix for a quaternion $q=[w,x,y,z]$ that transforms a vector $\mathbf{P} = [P_x, P_y, P_z]$ to $\mathbf{P}' = R \mathbf{P}$ is:  
        ````math
        R(q) =
        \begin{pmatrix}
        1-2y^2-2z^2 & 2xy-2wz & 2xz+2wy \\
        2yx+2wz & 1-2x^2-2z^2 & 2yz-2wx \\
        2zx-2wy & 2zy+2wx & 1-2x^2-2y^2
        \end{pmatrix}
        ````
        (Note: The original matrix had a trailing `\begin{pmatrix} P_1 & P_2 & P_3 \end{pmatrix}` which should be multiplied on the right, as `P'` is $R(q)P$. Here, I've shown just the rotation matrix $R(q)$.)  
  
    * **4-6. Conversion from Rotation Matrix to Quaternion:**  
        The inverse transformation, converting a 3x3 rotation matrix `m` back into a quaternion, can be done using the following algorithm.  
  
        ````JavaScript
        // Function to determine the sign based on a value
        function QSIGN(x) {
            if (x >= 0.0) return 1.0;
            return -1.0;
        }
  
        // Assuming 'm' is a 3x3 rotation matrix with components m00, m01, ..., m22  
        // For example, m.x11 refers to m[0][0] or m.M00 depending on library implementation  
        // Simplified for clarity, assuming m_ij notation for matrix elements:  
        // m00, m01, m02  
        // m10, m11, m12  
        // m20, m21, m22  
  
        let w = 0.0, x = 0.0, y = 0.0, z = 0.0;  
  
        // Calculate potential squared values for w, x, y, z
        let trace = m[0][0] + m[1][1] + m[2][2]; // trace of the matrix
        if (trace > 0) {
            w = Math.sqrt(trace + 1.0) * 0.5;
            x = (m[2][1] - m[1][2]) / (4.0 * w);
            y = (m[0][2] - m[2][0]) / (4.0 * w);
            z = (m[1][0] - m[0][1]) / (4.0 * w);
        } else {
            // Find the largest diagonal element
            if (m[0][0] > m[1][1] && m[0][0] > m[2][2]) {
                x = Math.sqrt(m[0][0] - m[1][1] - m[2][2] + 1.0) * 0.5;
                w = (m[2][1] - m[1][2]) / (4.0 * x);
                y = (m[0][1] + m[1][0]) / (4.0 * x);
                z = (m[0][2] + m[2][0]) / (4.0 * x);
            } else if (m[1][1] > m[2][2]) {
                y = Math.sqrt(m[1][1] - m[0][0] - m[2][2] + 1.0) * 0.5;
                w = (m[0][2] - m[2][0]) / (4.0 * y);
                x = (m[0][1] + m[1][0]) / (4.0 * y);
                z = (m[1][2] + m[2][1]) / (4.0 * y);
            } else {
                z = Math.sqrt(m[2][2] - m[0][0] - m[1][1] + 1.0) * 0.5;
                w = (m[1][0] - m[0][1]) / (4.0 * z);
                x = (m[0][2] + m[2][0]) / (4.0 * z);
                y = (m[1][2] + m[2][1]) / (4.0 * z);
            }
        }
        // Normalize the resulting quaternion if not already unit length (optional but good practice)
        let norm = Math.sqrt(w*w + x*x + y*y + z*z);
        if (norm > 0) {
            w /= norm; x /= norm; y /= norm; z /= norm;
        }

        return [w, x, y, z];
        ````
        (Note: The provided JavaScript code snippet seems to be a custom implementation for extracting quaternion components from a matrix. The standard approach involves checking the trace and then specific diagonal elements to ensure numerical stability. I've provided a more common, robust algorithm based on `m_ij` matrix notation. You'll need to adapt `m.x11` etc. to your library's actual matrix access methods, e.g., `m[0][0]` or `m.M00`.)  
  
    * **4-7. Calculating Rotation Angle and Axis from Quaternion:**  
        Given a unit quaternion $q = [w, x, y, z]$:  
  
        The rotation angle $\theta$ can be calculated as:  
        ````math  
        \theta = 2 \cdot \arccos(q_w)  
        ````  
        And the rotation axis $\mathbf{R}$ can be calculated as:  
        ````math  
        \mathbf{R} = \left[ \frac{q_x}{\sin(\theta/2)}, \frac{q_y}{\sin(\theta/2)}, \frac{q_z}{\sin(\theta/2)} \right]
        ````
        When $\theta = 0$ (i.e., $q_w = 1$), $\sin(\theta/2) = 0$, so the rotation axis cannot be calculated directly from this formula. In such cases, any axis is valid, or it can be considered $[0,0,0]$.  
  
        For cases where $\sin(\theta/2)$ is very small (near 0 or $\pi$), or to determine the axis from a rotation matrix directly:  
        The rotation axis can be derived from the skew-symmetric part of the rotation matrix $R$:  
        ````math
        \mathbf{R} =
        \begin{pmatrix} m_{21}-m_{12} \\ m_{02}-m_{20} \\ m_{10}-m_{01} \end{pmatrix}
        ````
        If this vector is a zero vector (meaning $\theta=0$ or $\theta=\pi$), further checks are needed.  
  
        If $\theta = \pi$ (180 degree rotation), the axis can be derived from the diagonal elements:  
        ````math
        \mathbf{R}_{\text{normalized}} = \begin{pmatrix} \sqrt{(m_{00} + 1)/2} \\ \sqrt{(m_{11} + 1)/2} \\ \sqrt{(m_{22} + 1)/2} \end{pmatrix} \cdot \text{sign adjustments}
        ````
        (Note: The original text had several `R = [...]` steps; this is a more condensed and mathematically standard way to explain the $\theta=\pi$ case, involving square roots of diagonal elements and sign adjustments.)  
  
    * **4-8. Rotation with Rotation Vectors via Quaternions:**  
        To perform rotation operations using a rotation vector (axis-angle representation), quaternion operations can be directly applied. As derived in 4-4, if the rotation angle is $\theta$ and the unit axis is $\mathbf{A}$, the corresponding quaternion is $q = \cos(\theta/2) + \mathbf{A}\sin(\theta/2)$. By using this quaternion, rotation operations can be performed efficiently without directly employing matrices for the rotation part.  
  
        For 3D rotations, obtaining a quaternion from a rotation vector allows for efficient rotation. Therefore, matrices are primarily used for translation operations in this context.  
  
        The idea of creating a single entity (like an octonion) that includes translation along with rotation (quaternion) is an interesting concept for future exploration. If achievable, it could potentially simplify transformations and make 4x4 homogeneous coordinate matrices obsolete for many use cases.  
        *(Initial thoughts: "I wonder if it's possible to create a quaternion that also includes translation." and "I think it will probably be an octonion..." and "If this can be done..." and "It was easier than I thought" are more conversational. Reframing these to be more definitive or as an established concept if it is, or as a research area if it's not, is better for documentation.)*  
  
    * **4-9. Pose Vector (Position and Orientation)**  
        A **Pose Vector** $\mathbf{P}$ is defined to compactly represent both homogeneous translation and rotation (orientation) using a quaternion.  
        Given a homogeneous translation vector $\mathbf{T}$ and a quaternion $\mathbf{Q}$:  
        ````math
        \mathbf{P} = [\mathbf{T}, \mathbf{Q}]
        ````
        The product of two pose vectors, $\mathbf{P}_1 = [\mathbf{T}_1, \mathbf{Q}_1]$ and $\mathbf{P}_2 = [\mathbf{T}_2, \mathbf{Q}_2]$, representing sequential transformations, is given by:  
        ````math
        \mathbf{P}_1 \mathbf{P}_2 = [\mathbf{T}_1 + \mathbf{Q}_1 \mathbf{T}_2 \mathbf{Q}_1^{-1}, \mathbf{Q}_1 \mathbf{Q}_2]
        ````
        This formulation significantly simplifies calculations, often eliminating the need to explicitly use homogeneous coordinate matrices for combined transformations.  

        **Confirmation Calculation:**  
        [PosVec DEMO](https://nas6.net/postest.htm)
        The above demo confirms the correctness of this approach when compared to matrix-based calculations.  
  
        **Performance and Memory Footprint:**  
        Comparing the computational cost by counting product terms:  
        * Standard 4x4 matrix product: $16 \times 4 = 64$ multiplications and $16 \times 3 = 48$ additions (if simplified, perhaps $16^2 = 256$ is a rough upper bound if every term is considered a product).  
        * Pose vector product ($ \mathbf{P}_1 \mathbf{P}_2 = [\mathbf{T}_1 + \mathbf{Q}_1 \mathbf{T}_2 \mathbf{Q}_1^{-1}, \mathbf{Q}_1 \mathbf{Q}_2]$):  
            * $\mathbf{Q}_1 \mathbf{T}_2 \mathbf{Q}_1^{-1}$ (quaternion-vector rotation): Typically involves 18 multiplications and 12 additions.  
            * $\mathbf{Q}_1 \mathbf{Q}_2$ (quaternion multiplication): 16 multiplications and 12 additions.  
            * $\mathbf{T}_1 + (\text{rotated }\mathbf{T}_2)$ (vector addition): 3 additions.  
            * Total roughly: $18+16 = 34$ multiplications and $12+12+3=27$ additions. This calculation is significantly faster than matrix multiplication.  
        The memory capacity for a 3D pose using this method is 7 parameters (3 for translation, 4 for quaternion) compared to 16 for a 4x4 homogeneous matrix.  
  
        **Summary:** A 3D pose (translation and rotation) can be entirely described with 7 parameters: a 3D translation vector $\mathbf{T}$ and a quaternion $\mathbf{Q}$. This combined entity is defined as a **Pose Vector** $\mathbf{P} = [1, \mathbf{T}, \mathbf{Q}]$ (where 1 indicates the homogeneous coordinate for the translation vector). The product of two pose vectors $\mathbf{P}_1$ and $\mathbf{P}_2$ for sequential transformations is written as $\mathbf{P}_1 \mathbf{P}_2 = [\mathbf{T}_1 + \mathbf{Q}_1 \mathbf{T}_2 \mathbf{Q}_1^{-1}, \mathbf{Q}_1 \mathbf{Q}_2]$. The computational advantage in terms of product terms is significant, with a pose vector product requiring approximately 34 multiplications compared to 64 for a 4x4 matrix product, and a substantial reduction in memory footprint.  
  
* **Basic Property 5: Linear Interpolation (LERP)**  
  
    * **5-1. Formula:** Given an initial quaternion $q_1$ and an end quaternion $q_2$, for an interpolation factor $t$ where $0 \le t \le 1$, linear interpolation is calculated as:  
        ````math
        q_{\text{lerp}}(t) = (1-t)q_1 + tq_2
        ````
  
* **Basic Property 6: Spherical Linear Interpolation (SLERP)**  
  
    * **6-1. Formula:** Given an initial quaternion $q_1$ and an end quaternion $q_2$, for an interpolation factor $t$ where $0 \le t \le 1$, and $s = \sin\theta = \sqrt{1-(q_1 \cdot q_2)^2}$, spherical linear interpolation is calculated as:  
        ````math
        q_{\text{slerp}}(t) = \frac{\sin((1-t)\theta)}{\sin\theta}q_1 + \frac{\sin(t\theta)}{\sin\theta}q_2
        ````
        (Note: The original formula `(s(1-t)/s)q1+(st/s)q2` simplifies to `(1-t)q1 + tq2` which is LERP. SLERP requires using the angle $\theta$ between the quaternions for the sine terms.)  
  
----  
  
### # Axial orthogonality and imaginary axis relationship  
[Back to Table of contents](Home#table-of-contents)  
  
**(Suggestion: Consider renaming this section to something like  
"Geometric Interpretation of Imaginary Units and Rotations" or move some content to a dedicated  
"Advanced Topics" or "Mathematical Appendix" section if it diverges too much from core quaternion usage.)**  
  
**(Note: This section contains many conversational remarks and detailed explanations of basic trigonometric identities  
and historical context. While interesting, for a technical wiki, these could be condensed or moved to an appendix.)**  
  
What are quaternions and quaternions essentially? The relationships between orthogonal and imaginary axes.  
  
First, refer to the understanding of axial orthogonality and imaginary axis relationships.

The "inversion axis" ($X^2 = -I$) and the "orthogonal axis" ($X = iI$).
*(Note: These terms "inversion axis" and "orthogonal axis" as used here are non-standard in a typical mathematical context.  
If they are specific to NAS6LIB's internal definitions, please clarify. Generally, $i^2 = -1$ defines the imaginary unit,  
and its geometric interpretation in rotations is through complex numbers or quaternions.)*  
  
If we consider quaternions with this understanding, it means that the parameters $w, x, y, z$ are mutually orthogonal.  
Therefore, it has a high affinity with the Euclidean system, making it suitable for rotation transformations in the Euclidean system.  
  
----
  
**Graph as a rotation transformation of the complex plane**  
  
It is convenient to use imaginary numbers for axis orthogonality.  
  
For 2D, the relationship $(kr)^2=(ix)^2+(jy)^2$ is mentioned.  
Here, $r$ is radius, $x,y$ are real parts, and $i,j,k$ are imaginary parts.  
*(Note: In 2D, only one imaginary unit is typically used (e.g., $i$ for the complex plane).  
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
  
(Conversational: "Well, you don't need such a long explanation" - Remove this.)  
  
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
  
(Note: The following paragraph seems unrelated to axis orthogonality and imaginary numbers.)  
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
    
[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  

