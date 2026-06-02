# 🚀 Quick Start Guide - Simulator Neuroevolusi

## ⚡ 1 Menit Setup

### Langkah 1: Buka File
1. Double-click `simulator_neuroevolusi.html` 
2. Atau buka di browser: `File > Open > simulator_neuroevolusi.html`

### Langkah 2: Gambar Rintangan (2 menit)
- Mode default sudah "Gambar Rintangan"
- Drag mouse di canvas untuk membuat kotak rintangan
- Bisa buat lebih dari satu rintangan (labyrinth/maze)
- Gunakan tombol "🗑️ Hapus Rintangan" untuk reset

### Langkah 3: Tempatkan Target
1. Klik tombol "🎯 Tempatkan Target"
2. Klik di canvas di mana mobil harus menuju (hijau circle akan muncul)
3. Otomatis kembali ke mode gambar

### Langkah 4: Mulai!
1. Klik "▶️ Mulai Simulasi"
2. Lihat mobil-mobil belajar navigasi!
3. Grafik akan update real-time

## 🎯 Eksperimen Pertama (5 Menit)

### Skenario 1: Lurus Sederhana
```
1. Gambar 2 rintangan di sisi kiri
2. Target di kanan atas
3. Jalankan dengan default settings
4. Amati: Mobil akan belajar steering
```

### Skenario 2: Maze
```
1. Gambar maze dengan beberapa obstacle
2. Target di tengah/akhir maze
3. Population: 80+
4. Mutation rate: 25%
5. Amati: Genetic algorithm finding path
```

### Skenario 3: Sprint Race
```
1. Minimal obstacle
2. Target jauh di depan
3. Population: 50
4. Mutation rate: 15%
5. Amati: Evolusi velocity & acceleration
```

## 📊 Understanding the Panels

### Kiri Bawah: Grafik 📈
```
Fitness Chart → Meningkat = Evolusi berjalan baik
Success Chart → % mobil yang reach target
```

### Kanan: Statistics 📋
```
Generation → Cycle evolusi
Best Fitness → Score terbaik saat ini
Success Rate → Berapa % yang reach target
FPS → Performance check
```

### Kanan Bawah: Neural Network 🧠
```
Biru   → Input neurons (sensor)
Orange → Hidden neurons (processing)
Hijau  → Output neurons (control)
Gelap  → Neuron yang "aktif"
```

## ⚡ Tweaking untuk Hasil Lebih Baik

### Jika Terlalu Lambat Belajar
- Tingkatkan "Kecepatan Simulasi" ke 2-3x
- Naikkan population size ke 100+
- Naikkan mutation rate ke 30%

### Jika Terlalu Random
- Turunkan mutation rate ke 10%
- Tambah population size
- Sederhanakan obstacle

### Jika Mobil Crash Terus
- Turunkan population size (lebih fokus)
- Buat obstacle lebih sederhana
- Tambah mutation diversity

## 🎮 Pro Tips

1. **Record Journey**: 
   - Buka DevTools (F12)
   - Console > screenshot saat mobil mencapai target

2. **Extreme Speed Testing**:
   - Set simulation speed 5x
   - Population 30 (lebih cepat)
   - Watch 20+ generations per second

3. **Observe Best Car**:
   - Ada highlight KUNING di mobil terbaik
   - Lihat path yang dia buat
   - Neural visualization di panel kanan

4. **Color Customize**:
   - Ubah warna mobil & target
   - Bikin UI lebih personal
   - Lebih mudah track different populations

## 🔍 Debugging Issues

### "Mobil tidak bergerak sama sekali"
- ✅ Pastikan target sudah di-click (green circle muncul)
- ✅ Coba reset (🔄 button)
- ✅ Check neural visualization berubah ga

### "FPS drop drastis"  
- ✅ Reduce population (50 → 30)
- ✅ Close other browser tabs
- ✅ Reduce simulation speed ke 1x

### "Obstacle tidak muncul"
- ✅ Pastikan drag distance cukup (min 5x5 px)
- ✅ Drawing harus SEBELUM simulasi mulai
- ✅ Warna obstacle hitam solid (check latar belakang)

## 📚 Next Steps

Setelah comfortable dengan basics:

1. **Learn the Theory**
   - Read NEAT algorithm (Google it)
   - Understand fitness landscapes
   - Neural network topology

2. **Experiment Advanced**
   - Create multi-target scenarios
   - Test different network architectures
   - Measure convergence time

3. **Customize Code**
   - Add more sensors
   - Change fitness function
   - Implement crossover

4. **Share Results**
   - Record best solutions
   - Compare parameter impacts
   - Document findings

---

**Happy Evolving! 🚗✨**

Untuk info lengkap, baca `README_SIMULATOR.md`
