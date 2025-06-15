# Mathematical and physical foundations

----
  
# Quaternion  
[Back to Table of contents](Home#table-of-contents)  
  
note:  
This is an explanation of homogeneous coordinates defined  
in the order w, x, y, z, .... The order is different, but the function is the same...  
NAS6LIB comes from the DirectX environment rather than OpenGL, and so employs a left-handed coordinate system,  
but right- and left-handed transformations should not pose any major problems if you are careful  
in their straightforward application and keep system-specific calculations properly isolated.  
  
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
  
[PosVec DEMO](https://nas6.net/postest.htm)
  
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
  
First, look at [Axial orthogonality and imaginary axis relationship](axial-orthogonality-and-imaginary-axis-relationship)  
  
The inversion axis is X^2=-I  
The orthogonal axis is X=iI  
  
If we consider quaternions with this understanding  
This means that the parameters wxyz are mutually orthogonal  
Therefore, it has a high affinity with the Euclidean system  
It can be used for rotation transformations in the Euclidean system  
  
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

