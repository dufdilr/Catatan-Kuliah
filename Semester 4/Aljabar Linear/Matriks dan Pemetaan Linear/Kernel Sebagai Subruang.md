#Teorema 
Misalkan $V, W$ adalah ruang vektor atas lapangan $\mathbb{F}$ dan $T \in \mathcal{L}(V, W)$. Himpunan $\text{Ker}\left({T}\right)$ membentuk **Subruang Vektor** dari $V$.

---
## Bukti

Berdasarkan [[Semester 4/Aljabar Linear/Matriks dan Pemetaan Linear/Pemetaan Linear Vektor Nol]] maka $T(\mathbf{0_V}) = \mathbf{0_W}$. Artinya $\mathbf{0_V} \in \text{Ker}\left({T}\right)$. Berarti $\text{Ker}\left({T}\right) \neq 0$. Lebih lanjut, ambil $x, y \in \text{Ker}\left({(T)}\right)$ dan $\alpha \in \mathbb{F}$. Perhatikan bahwa berdasarkan [[Semester 4/Aljabar Linear/Ruang Vektor Umum/Sifat Ruang Vektor]] berlaku
$$
\begin{align*}
T(x+y) &= T(x) + T(y) = \mathbf{0_W} + \mathbf{0_W} = \mathbf{0_W} \\
T(\alpha x) &= \alpha T(x) = \alpha \mathbf{0_W} = \mathbf{0_W}
\end{align*}
$$
Artinya $x+y, \alpha x \in \text{Ker}\left({T}\right)$. Berdasarkan [[Semester 4/Aljabar Linear/Ruang Vektor Umum/Karakterisasi Subruang]] maka $\text{Ker}\left({T}\right)$ adalah subruang dari $V$.

***
## Definition Used 
 * [[Semester 4/Aljabar Linear/Matriks dan Pemetaan Linear/Pemetaan Linear]]
 * [[Semester 4/Aljabar Linear/Matriks dan Pemetaan Linear/Range dan Kernel Pemetaan Linear]]
 * [[Semester 4/Aljabar Linear/Ruang Vektor Umum/Subruang Vektor]]
