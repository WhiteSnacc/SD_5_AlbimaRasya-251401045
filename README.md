Tugas Pertama (deadline 08.00 WIB, 17-Sept-2026)  
Tugas Pertemuan 2 (deadline 08.30 WIB, 01-Okt-2026)

Repositori Selama Semester 3 Praktikum Struktur Data
===================================================
# 📚 LAB SD5-6 — Kompilasi Kode Praktikum Struktur Data

Repository ini berisi kumpulan kode C++ yang dibahas selama pertemuan praktikum **Struktur Data** bersama praktikan kelas SD5-6. Setiap folder mewakili satu pertemuan, sehingga materi bisa dipelajari ulang secara berurutan.

---

## 🗂️ Daftar Isi

- [Struktur Repository](#️-struktur-repository)
- [Materi per Pertemuan](#-materi-per-pertemuan)
- [Cara Menjalankan](#️-cara-menjalankan)
- [Catatan](#-catatan)

---

## 🏗️ Struktur Repository

```
LAB_SD5-6/
├── Pertemuan 1/   → Array & Stack berbasis array
├── Pertemuan 2/   → Linked List (insert & delete)
├── Pertemuan 3/   → Stack, Queue (STL) & Tree
├── Pertemuan 4/   → Pembahasan modul (Modul 1–4)
│   ├── Modul 1/
│   ├── Modul 2/
│   ├── Modul 3/
│   └── Modul 4/
├── Pertemuan 5/   → Searching
├── Pertemuan 7/   → Sorting
├── Pertemuan 8/   → Graph (traversal, shortest path, MST)
└── Pertemuan 9/   → MST lanjutan & Hashing
```

---

## 📖 Materi per Pertemuan

### Pertemuan 1 — Array
| File | Deskripsi |
|------|-----------|
| `arrayVisualization.cpp` | Visualisasi isi array |
| `array3d.cpp` | Array 3 dimensi |
| `dynamicArray.cpp` | Array dinamis dengan input jumlah data dari user |
| `stackArray.cpp` | Implementasi stack menggunakan array (push, pop) |

### Pertemuan 2 — Linked List
| File | Deskripsi |
|------|-----------|
| `insert_delete.cpp` | Operasi insert (first, middle, last) dan delete pada single linked list |

### Pertemuan 3 — Stack, Queue & Tree
| File | Deskripsi |
|------|-----------|
| `stack.cpp` | Stack menggunakan STL `std::stack` |
| `queue.cpp` | Queue menggunakan STL `std::queue` |
| `tree.cpp` | Dasar struktur tree |

### Pertemuan 4 — Pembahasan Modul
| Modul | File | Deskripsi |
|-------|------|-----------|
| Modul 1 | `1_1.cpp`, `1_2.cpp` | Array 3D & array dinamis |
| Modul 2 | `2_1.cpp` | Single linked list non-circular |
| | `2_2.cpp` | Single linked list circular |
| | `2_3.cpp` | Double linked list non-circular |
| | `2_4.cpp` | Double linked list circular |
| Modul 3 | `3_1.cpp` | Membalik kata (reversing word) |
| Modul 4 | `4_1.cpp` | Binary tree |

### Pertemuan 5 — Searching
| File | Deskripsi |
|------|-----------|
| `linearSearch.cpp` | Linear (sequential) search |
| `binarySearch.cpp` | Binary search (iteratif) |
| `interpolationSearch.cpp` | Interpolation search |

### Pertemuan 7 — Sorting
| File | Deskripsi |
|------|-----------|
| `bubbleSort.cpp` | Bubble sort |
| `selectionSort.cpp` | Selection sort |
| `insertionSort.cpp` | Insertion sort |
| `merge.cpp` | Merge sort |
| `quickSort.cpp` | Quick sort |

### Pertemuan 8 — Graph
| File | Deskripsi |
|------|-----------|
| `undirected.cpp` | Representasi graph tidak berarah |
| `bfs.cpp` | Breadth-First Search |
| `dfs.cpp` | Depth-First Search |
| `djikstra.cpp` | Shortest path dengan algoritma Dijkstra |
| `bellmanford.cpp` | Shortest path dengan algoritma Bellman-Ford |
| `prim.cpp` | Minimum Spanning Tree — Prim (adjacency matrix) |
| `kruskal.cpp` | Minimum Spanning Tree — Kruskal (Union-Find/DSU) |

### Pertemuan 9 — MST Lanjutan & Hashing
| File | Deskripsi |
|------|-----------|
| `primMST.cpp` | Implementasi lanjutan MST dengan Prim |
| `kruskalMST.cpp` | Implementasi lanjutan MST dengan Kruskal (Disjoint Set) |
| `Hashing.cpp` | Hash table dengan fungsi hash |

---

## ⚙️ Cara Menjalankan

**Prasyarat:** compiler C++ seperti `g++` (MinGW di Windows) atau IDE seperti Dev-C++, Code::Blocks, atau VS Code.

1. Clone repository:
   ```bash
   git clone https://github.com/SecrizMRF/LAB_SD5-6.git
   cd LAB_SD5-6
   ```
2. Compile file yang ingin dijalankan (gunakan tanda kutip karena nama folder mengandung spasi):
   ```bash
   g++ "Pertemuan 7/bubbleSort.cpp" -o bubbleSort
   ```
3. Jalankan program:
   ```bash
   ./bubbleSort        # Linux / macOS
   bubbleSort.exe      # Windows
   ```

---

## 📝 Catatan

- Kode di repository ini dibuat untuk **keperluan belajar** dan dibahas langsung saat praktikum, jadi beberapa file berisi komentar penjelasan atau bagian kode yang sengaja di-comment.
- Pertemuan 6 tidak memiliki folder kode.
- Silakan gunakan sebagai referensi, tetapi usahakan pahami dan tulis ulang kodenya sendiri 🙂

---

<p align="center">Dibuat untuk praktikan Lab Struktur Data SD5-6</p>
