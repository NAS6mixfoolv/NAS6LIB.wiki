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
  
[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
  
