# 📁 Project Files Index

Panduan lengkap untuk semua file dalam project Simulator Neuroevolusi Interaktif.

## 🎯 Mulai dari Mana?

### Untuk User Biasa (Tidak perlu coding)
1. **[simulator_neuroevolusi.html](simulator_neuroevolusi.html)** ← BUKA INI!
   - File utama aplikasi web
   - Buka langsung di browser
   - Tidak perlu instalasi apapun

2. **[QUICK_START.md](QUICK_START.md)** ← BACA INI DULU
   - Panduan singkat 1-5 menit
   - Setup awal
   - Skenario pertama

3. **[README_SIMULATOR.md](README_SIMULATOR.md)**
   - Dokumentasi lengkap fitur
   - Penjelasan algoritma
   - Tips & troubleshooting

4. **[SCENARIOS.md](SCENARIOS.md)**
   - 10+ skenario siap pakai
   - Eksperimen ilmiah
   - Challenge untuk dicoba

### Untuk Developer (Ingin modifikasi kode)
1. **[simulator_neuroevolusi.html](simulator_neuroevolusi.html)**
   - Baca kode (dibagi jadi sections dengan komentar)
   - Single HTML file = easy to modify

2. **[TECHNICAL.md](TECHNICAL.md)**
   - Arsitektur detail
   - Class documentation
   - Algoritma penjelasan
   - Contoh modifikasi

3. **[README_SIMULATOR.md](README_SIMULATOR.md)**
   - Untuk konteks & teori
   - Lihat fitness function explanation
   - NN architecture details

---

## 📋 File Descriptions

### 1. **simulator_neuroevolusi.html** (45 KB)
```
TIPE: Web Application (Single File)
BAHASA: HTML + CSS + JavaScript
DIAKSES: Buka di browser (double-click atau File > Open)
DEPENDENSI: Tidak ada (pure vanilla)
```

**Isi**:
- HTML struktur (canvas, buttons, panels)
- CSS styling (grid layout, colors, responsive)
- JavaScript classes:
  - `NeuralNetwork`: AI brain untuk mobil
  - `Car`: Physics & control
  - `Simulator`: Evolution loop
  - `Renderer`: Canvas drawing
  - `UIController`: User interaction & orchestration

**Modifikasi Mudah**:
- Line 1-2: Bahasa & title
- Line 5-200: CSS styling (fonts, colors, layout)
- Line 300-500: HTML structure
- Line 500+: JavaScript (organized by sections)

---

### 2. **README_SIMULATOR.md** (15 KB)
```
TIPE: Documentation (Markdown)
AUDIENCE: User & Developer
DIBACA: Text editor atau GitHub
```

**Isi**:
1. Feature list lengkap
2. Cara menggunakan step-by-step
3. Pengaturan & parameter reference
4. Fitness function explanation
5. Neural network architecture
6. Genetic algorithm details
7. Monitoring & metrics
8. Tips & troubleshooting
9. Ideas untuk advanced features
10. Technical stack overview

**Gunakan untuk**:
- Memahami semua fitur
- Reference cepat parameter
- Troubleshooting issues
- Ide untuk eksperimen

---

### 3. **QUICK_START.md** (5 KB)
```
TIPE: Tutorial (Markdown)
AUDIENCE: Beginner
WAKTU: 5-10 menit
```

**Isi**:
1. 1-minute setup
2. 3 skenario pertama
3. Panel explanation
4. Tweaking tips
5. Pro tips
6. Debugging 3 isu umum

**Gunakan untuk**:
- First time users
- Quick hands-on learning
- Immediate troubleshooting

---

### 4. **SCENARIOS.md** (12 KB)
```
TIPE: Tutorial + Eksperimen (Markdown)
AUDIENCE: User dengan basic understanding
WAKTU: Varies (2-20 menit per scenario)
```

**Isi**:
1. 4 basic scenarios (dari mudah ke sulit)
2. 3 scientific experiments (mutation impact, population impact, NN architecture)
3. 3 challenge scenarios (advanced)
4. Data collection template
5. Advanced experiment ideas
6. Comparison table

**Gunakan untuk**:
- Hands-on learning
- Understand mechanics
- Scientific method practice
- Compare different settings

**Scenarios Overview**:
```
BASIC:
├─ Straight Lane (2 min) → Simple movement
├─ Simple Maze (5 min) → Navigation
├─ Double Gate (4 min) → Decision making
└─ Spiral (8 min) → Curve handling

SCIENTIFIC:
├─ Mutation Rate Impact
├─ Population Size Impact
└─ Network Architecture Impact

CHALLENGES:
├─ The Gauntlet
├─ U-Turn Master
└─ Obstacle Course
```

---

### 5. **TECHNICAL.md** (18 KB)
```
TIPE: Developer Documentation (Markdown)
AUDIENCE: Developer / Advanced User
DETAIL: Very comprehensive
```

**Isi**:
1. Overall architecture diagram
2. Class structure & methods
   - NeuralNetwork
   - Car
   - Simulator
   - Renderer
   - UIController
3. Genetic algorithm details
4. Fitness function breakdown
5. Visualization details
6. Physics parameters
7. Game loop flowchart
8. DOM event listeners
9. Data flow diagram
10. Configuration reference
11. Common modifications examples
12. References & further reading

**Gunakan untuk**:
- Understanding code structure
- Modifying algorithms
- Adding new features
- Performance optimization
- Learning machine learning basics

**Code Examples Included**:
```javascript
// Tournament selection
// Mutation algorithm
// Physics update
// Neural network forward pass
// Fitness calculation
// Event handling
```

---

## 🗺️ Hubungan Antar File

```
START HERE
    ↓
simulator_neuroevolusi.html (BUKA)
    ↓
QUICK_START.md (BACA) ← Jika pemula
    ↓
    ├─→ README_SIMULATOR.md (UNTUK DETAIL)
    │   └─→ TECHNICAL.md (UNTUK KODE)
    │
    └─→ SCENARIOS.md (UNTUK EKSPERIMEN)
        └─→ Test berbagai scenario
            └─→ Learn principles
                └─→ Modify code (TECHNICAL.md)
```

---

## 🔍 Quick Reference

### Mencari Informasi Tertentu?

**"Bagaimana cara..."**
| Pertanyaan | File | Section |
|-----------|------|---------|
| ...membuka aplikasi? | QUICK_START.md | Langkah 1 |
| ...menggambar obstacle? | QUICK_START.md | Langkah 2 |
| ...mengubah warna? | README_SIMULATOR.md | Warna Kustom |
| ...memahami fitness? | README_SIMULATOR.md | Sistem Penilaian |
| ...mengoptimalkan? | SCENARIOS.md | Eksperimen |
| ...modifikasi kode? | TECHNICAL.md | Common Modifications |

**"Apa itu..."**
| Konsep | File | Section |
|--------|------|---------|
| Neuroevolusi? | README_SIMULATOR.md | Teori Dasar |
| Genetic Algorithm? | TECHNICAL.md | Genetic Algorithm Details |
| Neural Network? | README_SIMULATOR.md | Arsitektur NN |
| Fitness function? | TECHNICAL.md | Fitness Function Details |
| Ray casting? | README_SIMULATOR.md | Teori Dasar |

**"Saya ingin..."**
| Goal | File | Action |
|------|------|--------|
| Belajar cepat | QUICK_START.md | Baca semua |
| Eksperimen | SCENARIOS.md | Pilih scenario |
| Understand kode | TECHNICAL.md | Baca class docs |
| Tambah feature | TECHNICAL.md | Lihat examples |
| Debug masalah | README_SIMULATOR.md | Troubleshooting |

---

## 💾 File Sizes & Loading Time

| File | Size | Type | Load Time |
|------|------|------|-----------|
| simulator_neuroevolusi.html | 45 KB | Application | < 1 sec |
| README_SIMULATOR.md | 15 KB | Documentation | Instant |
| QUICK_START.md | 5 KB | Tutorial | Instant |
| SCENARIOS.md | 12 KB | Experiments | Instant |
| TECHNICAL.md | 18 KB | Developer Docs | Instant |
| **Total** | **95 KB** | Mixed | **< 2 sec** |

---

## 🚀 Recommended Learning Path

### Path 1: User Journey (2-3 hours)
```
0. Open simulator_neuroevolusi.html
   ↓
1. Read QUICK_START.md (5 min)
   ↓
2. Try Scenario 1: Straight Lane (5 min)
   ↓
3. Try Scenario 2: Simple Maze (10 min)
   ↓
4. Read README_SIMULATOR.md - Theory section (15 min)
   ↓
5. Try Scenario 3-4 (20 min)
   ↓
6. Run one of SCENARIOS.md experiments (30-60 min)
   ↓
7. Create own scenario (30 min+)
```

### Path 2: Developer Journey (4-6 hours)
```
0. Same as Path 1: Steps 0-5
   ↓
1. Read TECHNICAL.md - Architecture (30 min)
   ↓
2. Read TECHNICAL.md - Class Structure (45 min)
   ↓
3. Read simulator_neuroevolusi.html code (1-2 hours)
   - Follow along with TECHNICAL.md
   ↓
4. Make small code modification (30 min)
   - e.g., change colors, fitness, parameters
   ↓
5. Implement new feature (1-2 hours)
   - e.g., add sensors, new UI element
   ↓
6. Test & document (30 min)
```

### Path 3: Research Journey (Open-ended)
```
1-2. Same as Path 2: Setup & documentation
   ↓
3. Design experimental setup (SCENARIOS.md)
   ↓
4. Collect data (multiple runs)
   ↓
5. Analyze results
   ↓
6. Modify code to test hypothesis
   ↓
7. Write report/conclusion
```

---

## 📝 Edit & Customize

### File mana yang boleh diubah?

**✅ Aman diubah**:
- `simulator_neuroevolusi.html` - Main application
  - CSS styling
  - Parameter values
  - Algorithm tuning
  - UI elements

**❌ Jangan diubah** (unless you know what you're doing):
- `README_SIMULATOR.md` - For documentation only
- `QUICK_START.md` - For reference only
- `SCENARIOS.md` - For learning only
- `TECHNICAL.md` - For reference only

### Bagaimana cara backup sebelum edit?
```
1. Buka folder project
2. Copy simulator_neuroevolusi.html
3. Rename to simulator_neuroevolusi_backup.html
4. Edit original file
5. Jika ada error, gunakan backup
```

---

## 🔗 File Format & Compatibility

**simulator_neuroevolusi.html**:
- Format: HTML5 + JavaScript (ES6)
- Browser Support: Chrome, Firefox, Safari, Edge (all modern)
- No dependencies required
- Works offline (no internet needed)
- File encoding: UTF-8

**Markdown files**:
- Format: GitHub-Flavored Markdown
- Readable in: Text editor, GitHub, VS Code, Notion, etc.
- Syntax highlighting support

---

## 🆘 Troubleshooting File Issues

**"File tidak bisa dibuka"**
- HTML: Coba browser lain (Chrome/Firefox)
- MD: Gunakan text editor (VS Code, Notepad++)

**"Perubahan tidak tersimpan"**
- HTML: Use "Save As" sebelum edit
- MD: Gunakan proper editor dengan save function

**"File terlalu besar / lambat"**
- Normal (45 KB untuk full simulator)
- Kurangi population size dalam app
- Update browser ke versi terbaru

---

## 📚 External Resources

Untuk learning lebih lanjut:
- NEAT Algorithm: `https://en.wikipedia.org/wiki/Neuroevolution_of_augmenting_topologies`
- Genetic Algorithms: `https://en.wikipedia.org/wiki/Genetic_algorithm`
- Neural Networks: `http://neuralnetworksanddeeplearning.com/`
- Physics Simulation: `https://en.wikipedia.org/wiki/Physics_engine`

---

**Selamat menggunakan Simulator Neuroevolusi! 🚀🧬**

Mulai dari QUICK_START.md atau langsung buka simulator_neuroevolusi.html di browser.

Pertanyaan? Baca README_SIMULATOR.md atau TECHNICAL.md.
Mau eksperimen? Lihat SCENARIOS.md.
Mau code? Edit simulator_neuroevolusi.html dengan text editor.

Happy learning! 🎓✨
