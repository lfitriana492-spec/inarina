# Simulator Neuroevolusi Interaktif 🤖🧬

Simulator web neuroevolusi yang interaktif dan canggih untuk melatih populasi mobil menggunakan jaringan saraf tiruan (Neural Network) dan algoritma genetika untuk mengnafigasi melewati rintangan dinamis menuju target.

## 🎯 Fitur Utama

### 1. **Neuroevolusi & Algoritma Genetika**
- Populasi mobil yang dilatih secara otomatis dengan neural network
- Algoritma genetika untuk seleksi dan mutasi generasi baru
- Fitness calculation berdasarkan distance traveled, target reaching, dan collision avoidance
- Elitism strategy untuk mempertahankan solusi terbaik

### 2. **Jaringan Saraf Tiruan (Neural Network)**
- Arsitektur: 8 input → 6 hidden neurons → 2 output
- Input sensors: 5 raycast sensors + target direction + target distance
- Activation function: Tanh (untuk smoothness)
- Real-time visualization dari active neural network

### 3. **Sensor & Persepsi Mobil**
- 5 raycast sensors untuk deteksi obstacle di depan mobil
- Bearing angle ke target
- Distance ke target
- Bidirectional feedback untuk navigasi adaptif

### 4. **Kontrol & Fisika Mobil**
- 2 output neural network: acceleration & steering angle
- Realistic car physics: friction, max speed, angular velocity
- Collision detection dengan obstacles
- Boundary detection untuk canvas

### 5. **Rintangan Dinamis**
- Draw tool untuk membuat rintangan berbentuk kotak
- Rintangan dapat dihapus atau direset
- Real-time collision checking

### 6. **Visualisasi & Grafik Real-Time**
- Diagram jaringan saraf dengan aktivasi neuron
- Grafik fitness maksimum per generasi
- Grafik persentase mobil yang mencapai target
- FPS monitoring

### 7. **Pengaturan Interaktif**
- Ukuran populasi (10-200 mobil)
- Kecepatan simulasi (0.1x - 5x)
- Laju mutasi (1-50%)
- Pilihan warna mobil & target

## 🚀 Cara Menggunakan

### 1. **Membuka Aplikasi**
```
Buka file: simulator_neuroevolusi.html di browser modern (Chrome, Firefox, Safari, Edge)
```

### 2. **Setup Lingkungan**
- **Mode Menggambar Rintangan** (Mode Default):
  - Klik tombol "✏️ Gambar Rintangan"
  - Drag mouse untuk menggambar rintangan kotak
  - Dapat menggambar multiple rintangan
  
- **Menempatkan Target**:
  - Klik tombol "🎯 Tempatkan Target"
  - Klik di canvas untuk meletakkan target (lingkaran hijau)
  - Tombol otomatis kembali ke mode draw setelah placement

### 3. **Menjalankan Simulasi**
- Klik "▶️ Mulai Simulasi" untuk memulai
- Simulasi akan melatih populasi mobil secara otomatis
- Setiap generasi berlangsung 300 time steps

### 4. **Kontrol Simulasi**
- **⏸️ Pause**: Jeda/lanjutkan simulasi
- **🔄 Reset**: Reset simulasi dan populasi
- **🗑️ Hapus Rintangan**: Bersihkan semua rintangan

### 5. **Monitoring Evolusi**
- **Statistik Panel**: Lihat generation, best fitness, success rate, FPS
- **Grafik Fitness**: Tracking peningkatan fitness maksimum
- **Grafik Success**: Tracking persentase mobil yang mencapai target
- **Neural Visualization**: Lihat aktivasi jaringan saraf mobil terbaik

## ⚙️ Pengaturan & Parameter

### Pengaturan Populasi
| Parameter | Default | Range | Penjelasan |
|-----------|---------|-------|-----------|
| Ukuran Populasi | 50 | 10-200 | Jumlah mobil dalam populasi |
| Kecepatan Simulasi | 1x | 0.1x-5x | Multiplier kecepatan frame |
| Laju Mutasi | 20% | 1%-50% | Persentase perubahan gen per generasi |

### Warna Kustom
- Warna Mobil: Pilih warna untuk visualisasi mobil
- Warna Target: Pilih warna untuk target circle

## 📊 Sistem Penilaian (Fitness)

Setiap mobil memiliki fitness score berdasarkan:
1. **Jarak ke Target** (-0.01 × distance): Mendorong mobil untuk mendekati target
2. **Mencapai Target** (+1000): Reward besar ketika mencapai target
3. **Kecepatan Gerak** (+0.1 × speed): Mendorong gerakan aktif
4. **Collision Penalty** (-10): Penalti untuk menabrak obstacle

## 🧠 Arsitektur Neural Network

### Input Layer (8 neuron)
```
[0-4]: 5 Raycast distances (normalized 0-1)
[5]:   Cosine of angle to target (bearing)
[6]:   Sine of angle to target (bearing)
[7]:   Distance to target (normalized 0-1)
```

### Hidden Layer (6 neuron)
- Activation: Tanh
- Fully connected dari input
- Weights: Random initialization [-1, 1]

### Output Layer (2 neuron)
- [0]: Acceleration output [-1, 1]
- [1]: Steering angle output [-1, 1]
- Activation: Tanh

## 🧬 Algoritma Genetika

### Seleksi
- Tournament selection (5 competitors)
- Parent 1 & Parent 2 dipilih dari tournament

### Reproduksi
- Elitism: Top 10% populasi langsung ke generasi berikutnya
- Mutation: Setiap weight/bias memiliki peluang untuk bermutasi
- Mutation magnitude: ±0.25 random value

### Evolusi Per Generasi
1. Evaluate fitness semua mobil (300 timesteps)
2. Rank mobil berdasarkan fitness
3. Seleksi parent dan reproduksi
4. Reset posisi untuk generasi berikutnya

## 📈 Metrics & Monitoring

### Real-time Statistics
- **Generasi**: Current generation number
- **Fitness Terbaik**: Highest fitness in current generation
- **Fitness Rata-rata**: Average fitness of population
- **Mencapai Target**: Count & percentage of cars reaching target
- **FPS**: Current frame rate

### Grafik
- **Fitness Chart**: Evolution of maximum fitness over time
- **Success Chart**: Percentage of successful cars per generation

## 🎮 Tips Penggunaan

1. **Untuk Training Optimal**:
   - Mulai dengan populasi kecil (20-30) untuk testing
   - Tingkatkan ke 100+ untuk hasil lebih baik
   - Gunakan mutation rate 15-25% untuk balance

2. **Desain Obstacle**:
   - Buat maze sederhana dulu, baru kompleks
   - Target placement penting untuk guidance
   - Obstacle spacing mempengaruhi difficulty

3. **Monitoring Progress**:
   - Lihat grafik untuk trend improvement
   - Jika fitness flat, coba reset dan ubah parameters
   - Neural visualization menunjukkan pembelajaran

4. **Performance**:
   - Gunakan speedup 3-5x untuk training cepat
   - Reduce population jika FPS drop
   - Chrome/Edge biasanya lebih cepat dari Firefox

## 🔬 Teori Dasar

### Neuroevolusi
Kombinasi neural networks dengan evolutionary algorithms untuk optimize network weights tanpa backpropagation manual.

### Algoritma Genetika
- **Fitness-based selection**: Individu dengan fitness lebih tinggi lebih mungkin dipilih
- **Mutation**: Random changes dalam genes untuk explore solution space
- **Crossover**: (Simplified) Direct cloning + mutation dalam implementasi ini

### Ray Casting
Teknik untuk deteksi obstacle dengan mengirim rays dari mobil dan mengukur distance ke obstacle terdekat.

## 🐛 Troubleshooting

### Mobil tidak bergerak
- Pastikan target sudah ditempatkan
- Coba reset dan mulai ulang
- Check neural network visualization

### Simulasi sangat lambat
- Kurangi population size
- Gunakan speedup 1x untuk performa stabil
- Close browser tabs lain

### Mobil sering crash
- Ubah obstacle design (kurangi kompleksitas)
- Tingkatkan population size (more diversity)
- Tingkatkan laju mutasi

## 💡 Ide Pengembangan Lanjutan

1. **Advanced Features**:
   - Multi-layer neural networks
   - Crossover genetics (tidak hanya mutation)
   - Speciation (NEAT algorithm)
   - Save/load trained networks

2. **Visualization**:
   - 3D visualization
   - Heatmap dari frequently visited areas
   - Sensor ray visualization lebih detail

3. **Challenges**:
   - Moving targets
   - Multiple target points
   - Racing leaderboard
   - Competitive multi-agent

## 📝 License
Open source untuk pendidikan dan research

## 👨‍💻 Technical Stack
- **HTML5 Canvas**: Rendering & visualization
- **Vanilla JavaScript**: Pure JS, no dependencies
- **ES6 Classes**: OOP architecture
- **RequestAnimationFrame**: Smooth 60 FPS animation
