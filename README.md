# Perbandingan Algoritma Particle Swarm Optimization (PSO) dan Ant Colony Optimization (ACO)

Implementasi dan analisis performa algoritma **Particle Swarm Optimization (PSO)** dan **Ant Colony Optimization (ACO)** menggunakan Python untuk menyelesaikan permasalahan optimasi kontinu dengan fungsi benchmark **Ackley Function**.

---

# Deskripsi Project

Project ini bertujuan untuk membandingkan performa dua algoritma metaheuristik populer, yaitu **Particle Swarm Optimization (PSO)** dan **Ant Colony Optimization (ACO)**, dalam menemukan solusi optimal pada fungsi benchmark Ackley.

Penelitian dilakukan dengan melakukan proses tuning parameter, pengujian berulang (multiple trials), serta evaluasi berdasarkan kualitas solusi, waktu komputasi, dan kecepatan konvergensi.

Project ini dapat digunakan sebagai referensi pembelajaran mengenai algoritma optimasi berbasis swarm intelligence.

---

# Tujuan Project

* Mengimplementasikan algoritma Particle Swarm Optimization (PSO).
* Mengimplementasikan algoritma Ant Colony Optimization for Continuous Domain (ACOR).
* Membandingkan performa kedua algoritma.
* Melakukan tuning parameter untuk memperoleh konfigurasi terbaik.
* Menganalisis kualitas solusi dan proses konvergensi.

---

# Algoritma yang Digunakan

## Particle Swarm Optimization (PSO)

PSO merupakan algoritma optimasi yang terinspirasi dari perilaku kawanan burung atau ikan dalam mencari lokasi terbaik.

Karakteristik:

* Velocity Update
* Position Update
* Personal Best (PBest)
* Global Best (GBest)

Parameter yang diuji:

* Jumlah Partikel
* Jumlah Iterasi
* Inertia Weight (w)
* Cognitive Coefficient (c1)
* Social Coefficient (c2)

---

## Ant Colony Optimization (ACO)

Implementasi menggunakan pendekatan **Ant Colony Optimization for Continuous Domain (ACOR)**.

Karakteristik:

* Archive Solution
* Gaussian Sampling
* Probabilistic Selection
* Pheromone Update
* Evaporation

Parameter yang diuji:

* Jumlah Semut
* Jumlah Iterasi
* Alpha
* Beta
* Evaporation Rate

---

# Fungsi Objektif

Project menggunakan **Ackley Function** sebagai benchmark optimasi.

Karakteristik Ackley Function:

* Global Minimum = 0
* Domain = [-32.768, 32.768]
* Memiliki banyak local minima sehingga cocok digunakan sebagai benchmark algoritma optimasi.

Visualisasi yang dihasilkan meliputi:

* Surface Plot 3D
* Contour Plot

---

# Teknologi yang Digunakan

* Python
* NumPy
* Pandas
* Matplotlib
* Jupyter Notebook

---

# Struktur Project

```text
PSO-ACO-Comparison/
│
├── PSO_ACO_UAS_KELOMPOK4.ipynb
├── berlin52.xlsx
└── README.md
```

---

# Tahapan Project

## 1. Visualisasi Ackley Function

Melakukan visualisasi fungsi benchmark dalam bentuk:

* Surface Plot
* Contour Plot

---

## 2. Implementasi PSO

Meliputi:

* Inisialisasi Partikel
* Update Velocity
* Update Position
* Update Personal Best
* Update Global Best

---

## 3. Implementasi ACOR

Meliputi:

* Inisialisasi Archive
* Probabilistic Sampling
* Gaussian Distribution
* Pheromone Update
* Evaporation

---

## 4. Parameter Tuning

Dilakukan pengujian berbagai kombinasi parameter.

### Parameter PSO

* Number of Particles
* Number of Iterations
* Inertia Weight
* c1
* c2

### Parameter ACO

* Number of Ants
* Number of Iterations
* Alpha
* Beta
* Evaporation Rate

---

## 5. Multiple Trial Evaluation

Setelah memperoleh parameter terbaik, dilakukan pengujian sebanyak beberapa kali untuk memperoleh:

* Mean Best Score
* Standard Deviation
* Mean Convergence Iteration
* Mean Execution Time

---

# Metrik Evaluasi

Project membandingkan kedua algoritma berdasarkan:

* Best Fitness Score
* Mean Fitness
* Standard Deviation
* Execution Time
* Convergence Iteration
* Stability

---

# Cara Menjalankan

## Clone Repository

```bash
git clone https://github.com/MBAHSINGO22/UAS-Optimization-Algorithm.git
```

## Install Dependency

```bash
pip install numpy pandas matplotlib
```

## Jalankan Notebook

```bash
jupyter notebook PSO_ACO_UAS_KELOMPOK4.ipynb
```

atau menggunakan Google Colab.

---

# Output Project

Notebook menghasilkan:

* Visualisasi Ackley Function
* Parameter terbaik PSO
* Parameter terbaik ACO
* Grafik konvergensi
* Perbandingan performa PSO dan ACO
* Statistik hasil pengujian
* Ringkasan evaluasi algoritma

---

# Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:

* Implementasi pada Traveling Salesman Problem (TSP)
* Integrasi dataset TSPLIB seperti Berlin52
* Hybrid PSO-ACO
* Parallel Optimization
* Multi Objective Optimization
* Visualisasi animasi proses optimasi
* Pengujian pada benchmark lain seperti Rastrigin, Sphere, Rosenbrock, dan Griewank.

---

# Author

**Eugenius Kriswinar Adi Cahya**
