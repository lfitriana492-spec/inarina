# 🧪 Skenario Testing & Eksperimen

Kumpulan skenario yang bisa Anda coba untuk memahami dan optimize simulator neuroevolusi.

## 📋 Skenario Dasar

### 1. **Straight Lane** (Mudah - 2 menit)
**Objective**: Test basic movement dan target reaching

```
SETUP:
- Obstacle: 1 garis horizontal di tengah (top atau bottom)
- Target: Lurus di hadapan (opposite side)
- Population: 30
- Mutation: 20%
- Time: ~30 generasi

EXPECTED:
- Gen 1-5: Mobil random movement
- Gen 6-15: Start mendekati target
- Gen 20+: Majority reach target
- Success Rate: 80-100%

METRIC:
- Convergence time (generasi ke-berapa 80%+ reach target)
- Average fitness trend
```

### 2. **Simple Maze** (Sedang - 5 menit)
**Objective**: Test maze navigation dengan path finding

```
SETUP:
```
Canvas:
┌─────────────────┐
│     ┌────┐      │
│ S   │    │  T   │
│     └────┘      │
└─────────────────┘
```

- S = Start area (left)
- T = Target (right)
- 1 obstacle di tengah
- Population: 50
- Mutation: 22%

EXPECTED:
- Gen 1-10: Crash banyak
- Gen 11-20: Finding alternate path
- Gen 25+: Consistent path

INSIGHT:
- Neural net belajar steering & spatial awareness
- Success rate: 60-90%
```

### 3. **Double Gate** (Medium - 4 menit)
**Objective**: Multi-decision making

```
SETUP:
Obstacle pattern:
═══╗   ╔═══
    ║   ║
═══╝   ╚═══

Target: Far end

Population: 80
Mutation: 25%

CHALLENGE:
- 2 gates untuk pilih
- Mobil harus decide which path
- Path yang salah lead to dead-end

SUCCESS METRIC:
- How many find optimal gate
- Path efficiency (direct vs zigzag)
```

### 4. **Spiral/Circular** (Sulit - 8 menit)
**Objective**: Test curve navigation

```
SETUP:
        ┌─────┐
        │ T   │
        │ ╔═╗ │
        │ ║ ║ │
        │S║ ║ │
        │ ╚═╝ │
        │     │
        └─────┘

- S = Start (outside)
- T = Target (inside circle)
- Spiral/circular obstacle
- Population: 100
- Mutation: 28%

DIFFICULTY:
- Require precise steering
- Multi-layered neural decisions
- Complex path planning
```

---

## 🔬 Penelitian Ilmiah

### **Experiment 1: Mutation Rate Impact**
**Goal**: Quantify mutation rate effect on learning speed

```
SETUP:
- Same environment (Simple Maze)
- Same population (50)
- Variable mutation rate

CONDITIONS:
1. Low mutation (5%)
2. Medium mutation (20%)
3. High mutation (40%)

MEASURE:
- Generation to 50% success
- Generation to 80% success
- Final best fitness
- Convergence smoothness

EXPECTED OUTCOME:
- Too low (5%): Slow convergence, local optima
- Optimal (15-25%): Smooth convergence, good diversity
- Too high (40%): Noisy, takes longer to stabilize

RECORD:
- Screenshot each chart
- Note observations
- Write conclusion
```

### **Experiment 2: Population Size Impact**
**Goal**: How population size affects evolution speed

```
SETUP:
- Same environment (Straight Lane)
- Same mutation (20%)
- Variable population

CONDITIONS:
1. Small (20 cars)
2. Medium (50 cars)
3. Large (150 cars)

MEASURE:
- Convergence time (generations)
- Best fitness reached
- Average fitness trend
- Computational cost (FPS)

EXPECTED:
- Larger = faster convergence
- But diminishing returns
- Trade-off: FPS vs learning speed
- Optimal: ~50-80 for balance
```

### **Experiment 3: Network Architecture Comparison**
**Goal**: Compare different NN topologies

```
CURRENT:
Input (8) → Hidden (6) → Output (2)

HYPOTHETICAL (requires code change):
Option A: Input (8) → Output (2) [Direct, no hidden]
Option B: Input (8) → Hidden (12) → Output (2)
Option C: Input (8) → Hidden (6) → Hidden (6) → Output (2)

MEASURE:
- Learning speed
- Final solution quality
- Fitness stability

HYPOTHESIS:
- No hidden layer: Too simple, won't learn complex patterns
- 1 hidden (6): Balanced, good for this domain
- More hidden: Slower to train but potentially better solutions
```

---

## 🎯 Challenge Scenarios

### **Challenge 1: The Gauntlet**
```
SETUP:
Multiple obstacles forming corridor:

S ═══╗ ═══╗ ═══╗ T
    ║     ║     ║

GOAL: Navigate through without hitting walls
SUCCESS: 100% reach target
STRETCH: Reach target fastest (highest speed)
```

### **Challenge 2: U-Turn Master**
```
SETUP:
T
└───────┐
        │
S───────┘

GOAL: Make 180° turn and reach target
CHALLENGE: Reverse/complex steering
METRIC: Can neural network learn this?
```

### **Challenge 3: Obstacle Course**
```
SETUP:
Random scattered obstacles
Target hidden among them
Population start scattered

GOAL: Find target through crowd
DIFFICULTY: Path finding in complex environment
SUCCESS: How long to find? Success rate?
```

---

## 📈 Data Collection Template

Gunakan template ini untuk mencatat eksperimen:

```
EXPERIMENT: [Nama Eksperimen]
Date: [Tanggal]
Environment: [Skenario]

PARAMETERS:
- Population Size: ___
- Mutation Rate: ___
- Simulation Speed: ___

RESULTS:
- Generation 0-10 Avg Fitness: ___
- Generation 20-30 Avg Fitness: ___
- Gen 50+ Avg Fitness: ___
- Success Rate Final: ___
- Time to 50% Success: ___
- Time to 80% Success: ___

OBSERVATIONS:
[Describe what you observed]

INSIGHTS:
[What did you learn?]

NEXT STEPS:
[Ideas to test next]
```

---

## 🚀 Advanced Scenarios

### **Scenario: Multi-Target Racing**
(Requires code modification)
```
SETUP:
T1────T2────T3
      ↑
      S

GOAL: Visit targets in sequence
NEURAL NETWORK: Must learn goal prioritization
```

### **Scenario: Adaptive Difficulty**
(Requires code modification)
```
Gen 1-10: Simple straight path
Gen 11-20: Add obstacles gradually
Gen 21+: Full maze

HYPOTHESIS: Curriculum learning helps?
```

### **Scenario: Population Diversity**
(Visualization idea)
```
COLOR CARS BY STRATEGY:
- Red: Target chasers
- Blue: Obstacle avoiders  
- Green: Balanced approach

METRIC: How diverse are solutions?
```

---

## 📊 Comparison Table

Gunakan tabel untuk compare hasil eksperimen:

| Skenario | Pop | Mutation | Gen to 50% | Gen to 80% | Best Fitness | Notes |
|----------|-----|----------|-----------|-----------|--------------|-------|
| Straight Lane | 30 | 20% | 5 | 12 | 450 | Baseline |
| Simple Maze | 50 | 22% | 18 | 35 | 380 | More complex |
| Double Gate | 80 | 25% | 25 | 50 | 320 | Harder |
| Spiral | 100 | 28% | 40 | 80 | 250 | Hardest |

---

## 💡 Eksperimen Custom Ideas

1. **Sensor Ablation**: Disable certain sensors, see which are important
2. **Fitness Function Tweaking**: Emphasize different components
3. **Environmental Scaling**: Larger/smaller canvas effect
4. **Obstacle Density**: How many obstacles still solvable?
5. **Training Transfer**: Can trained networks solve different mazes?

---

## 🎬 Recording & Documentation

### Dokumentasi Best Practices:
1. **Screenshot Starting Config**
   - Settings panel
   - Canvas dengan obstacle & target
   - Initial statistics

2. **Screenshot Mid-Training**
   - Generasi 10-20
   - Fitness/success chart progress
   - Neural network visualization

3. **Screenshot Final Results**
   - Final generation
   - Best fitness reached
   - Success rate 100%
   - Best car trajectory highlighted

4. **Notes**
   - Observations
   - Interesting behaviors
   - Performance metrics

---

Selamat bereksperimen! 🧪✨
