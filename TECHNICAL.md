# 🔧 Technical Architecture Documentation

Dokumentasi teknis untuk developer yang ingin memahami atau memodifikasi simulator.

## 📐 Arsitektur Overall

```
┌─────────────────────────────────────────────────┐
│         UIController (Main Orchestrator)         │
├─────────────────────────────────────────────────┤
│  ↓ Manages          ↓ Manages      ↓ Manages   │
│ Simulator      Renderer         User Input    │
│  ↓               ↓                  ↓        │
│ ┌──────────┐  ┌──────────┐    ┌──────────┐   │
│ │ Physics  │  │ Canvas   │    │ Event    │   │
│ │ Cars     │  │ Drawing  │    │ Handlers │   │
│ │ Evolution│  │ Charts   │    │ Controls │   │
│ └──────────┘  └──────────┘    └──────────┘   │
│       ↑              ↑              ↑        │
│  ┌────────────────────────────────────────┐   │
│  │    NeuralNetwork (Car Brain)           │   │
│  │    - Predict output from sensors       │   │
│  │    - Mutation & genetic operations     │   │
│  └────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

## 🏗️ Class Structure

### 1. **NeuralNetwork Class**
```javascript
class NeuralNetwork {
  // Properties
  inputCount, hiddenCount, outputCount
  weightsIH[][]    // Input → Hidden
  weightsHO[][]    // Hidden → Output
  biasH[]          // Hidden bias
  biasO[]          // Output bias

  // Methods
  predict(inputs) → {outputs, hidden}
  clone()         // Deep copy untuk reproduction
  mutate(rate)    // Genetic mutation
}
```

**Key Methods**:
- `predict()`: Forward pass through network
  - Input → Hidden: `hidden[j] = tanh(Σ input[i]*weight[i][j] + bias[j])`
  - Hidden → Output: `output[k] = tanh(Σ hidden[j]*weight[j][k] + bias[k])`
  - Returns activations untuk visualization

- `mutate()`: Random weight changes
  - Probability-based: `if(Math.random() < rate) weight += random(-0.25, 0.25)`
  - Applied to all weights and biases

### 2. **Car Class**
```javascript
class Car {
  // Physics
  x, y                     // Position
  vx, vy                   // Velocity
  angle, angularVel        // Rotation

  // AI
  nn                       // Neural network brain
  sensors[]                // 8 sensor inputs
  nnOutput                 // NN output + hidden activations

  // Evaluation
  fitness                  // Score
  reachedTarget            // Boolean flag
  distanceToTarget         // Euclidean distance
  totalDistance            // For fitness calc

  // Methods
  getSensors(obstacles, target)
  raycast(angle, obstacles)
  pointInObstacle(px, py, obstacle)
  checkCollision(obstacles)
  update(obstacles, target)
  clone()
  draw(ctx, color)
}
```

**Key Methods**:
- `getSensors()`: Prepare 8 inputs untuk neural network
  - Raycast 5 rays: `-90°, -45°, 0°, +45°, +90°` relative to car
  - Target bearing: `cos(angle_to_target - car_angle)`
  - Target bearing: `sin(...)`
  - Distance normalized: `distance / 300`

- `raycast()`: Ray-casting collision detection
  - Cast ray from car position
  - Step 5 pixels per iteration
  - Return distance to first obstacle hit
  - Max 200 pixels range

- `update()`: Single timestep simulation
  - Get sensor input
  - NN predict output
  - Apply physics
  - Check collisions
  - Update fitness
  - Check target reach

- `draw()`: Canvas rendering
  - Rectangle rotated by angle
  - White dot for "front"
  - Sensor visualization

### 3. **Simulator Class**
```javascript
class Simulator {
  // State
  cars[]                   // Population
  obstacles[]              // Fixed obstacles
  target                   // Target position
  
  // Evolution
  generation               // Current generation number
  currentTime              // Frame counter in generation
  
  // Logging
  generationHistory[]
  successHistory[]
  bestFitnesses[]
  avgFitnesses[]

  // Methods
  initialize(populationSize)
  update()
  evolve()
  selectParent(cars)
}
```

**Evolution Pipeline**:
```
1. initialize()
   - Create random population
   - Reset generation counter
   
2. update() [Called every frame]
   - For each car: update physics/AI
   - If time >= maxGenerationTime: call evolve()
   
3. evolve()
   - Calculate fitness stats
   - Sort by fitness
   - Elitism: keep top 10%
   - Reproduction: tournament selection + mutation
   - Reset positions for next generation
```

### 4. **Renderer Class**
```javascript
class Renderer {
  canvas, ctx          // Main canvas
  chartCanvas1/2, chartCtx1/2   // Chart canvases
  neuralCanvas, neuralCtx       // Neural viz canvas

  // Methods
  draw(simulator, carColor, targetColor)
  drawCharts(simulator)
  drawChart(ctx, canvas, data, color, type)
  drawNeuralNetwork(car)
  drawPreviewObstacle(x1, y1, x2, y2)
}
```

**Rendering Pipeline**:
```
1. Clear canvas
2. Draw grid background
3. Draw obstacles (filled rectangles)
4. Draw target (filled circle)
5. Draw cars (rectangles + sensor visualization)
6. Highlight best car (gold border)
7. Draw generation info
```

### 5. **UIController Class**
```javascript
class UIController {
  drawMode, placeTargetMode    // Current interaction mode
  simulator, renderer          // Main objects
  isDrawing                    // Drawing state
  startX, startY              // Draw start position
  currentX, currentY          // Current mouse position
  
  // Methods
  initEventListeners()
  initSettings()
  onCanvasMouseDown(e)
  onCanvasMouseMove(e)
  onCanvasMouseUp()
  updateModeIndicator()
  updateButtons()
  updateStats()
  gameLoop()
}
```

**Event Flow**:
```
mousedown
  ↓
  ├─ If placeTargetMode: Place target, switch to drawMode
  └─ If drawMode: Start drawing (isDrawing = true)
       ↓
mousemove
  ├─ Update currentX/Y (mouse tracking)
  └─ Preview drawn in gameLoop

mouseup
  ├─ Create obstacle if width/height > 5px
  └─ isDrawing = false
```

## 🧮 Genetic Algorithm Details

### Tournament Selection
```javascript
selectParent(cars) {
  tournament = randomSelect(cars, 5)
  return tournament with highest fitness
}
```
- Random 5 cars
- Return the fittest one
- Ensures strong bias towards high-fitness parents
- Maintains population diversity

### Mutation
```javascript
mutate(rate) {
  for each weight:
    if (Math.random() < rate)
      weight += (Math.random() - 0.5) * 0.5
}
```
- Gaussian-like mutation centered at 0
- Standard deviation ≈ 0.125
- Applied to all weights and biases

### Elitism
```javascript
newCars = []
sortedCars = sort(cars, by fitness DESC)
for top 10%:
  newCars.push(clone(sortedCars[i]))
while newCars.length < population:
  parent = selectParent(cars)
  child = clone(parent)
  child.mutate(mutationRate)
  newCars.push(child)
```

## 📊 Fitness Function

```javascript
fitness = 0
fitness -= distanceToTarget * 0.01     // Encourage proximity
if (reachedTarget)
  fitness += 1000                       // Reward for reaching
fitness += speed * 0.1                  // Reward for movement
if (collision)
  fitness -= 10                         // Penalize collision
```

**Trade-offs**:
- Distance penalty dominates most of evolution
- Speed bonus prevents "stuck" solutions
- Collision penalty minimal (only -10)
- Reaching target: massive +1000 bonus

**Alternative Fitness Ideas**:
```javascript
// Efficiency-based
fitness = 1 / (distanceToTarget + 1)

// Time-based  
fitness = (maxTime - timeTaken) / maxTime

// Multiple objectives (weighted)
fitness = 
  0.5 * (1/distance) +
  0.3 * speed +
  0.2 * reachedTarget
```

## 🎨 Visualization Details

### Main Canvas Drawing
```
Layer 1: Background (grid pattern)
Layer 2: Obstacles (filled black rectangles)
Layer 3: Target (filled circle)
Layer 4: Cars (rotated rectangles + sensors)
Layer 5: Best car highlight (gold border)
Layer 6: Text (generation, time info)
```

### Neural Network Visualization
```
Input Layer (Left)
- 8 neurons, evenly spaced
- Color: #4299e1 (blue)
- Size: radius 4

Hidden Layer (Center)
- 6 neurons, evenly spaced
- Color: #f6ad55 (orange)
- Size: radius 4

Output Layer (Right)
- 2 neurons, evenly spaced
- Color: #48bb78 (green)
- Size: radius 4

Connections
- Line width: 1px
- Positive weights: blue
- Negative weights: red
- Opacity: based on |weight|

Neuron Activation
- Fill with layer color
- Opacity: 0.5 + 0.5 * |activation|
- Higher activation = brighter
```

### Charts
```
Fitness Chart:
- X-axis: Generation (left to right)
- Y-axis: Fitness value (bottom to top)
- Line: Best fitness trend
- Fill: Shaded area under curve

Success Chart:
- X-axis: Generation
- Y-axis: Success percentage (0-100%)
- Line: % of cars reaching target
- Y range: Fixed 0-100
```

## ⚙️ Physics Parameters

| Parameter | Value | Effect |
|-----------|-------|--------|
| carMaxSpeed | 8 | Velocity limit |
| carAccel | 0.3 | Multiplier for NN output |
| friction | 0.92 | Decay factor (0-1) |
| angularSpeed | 0.15 | Steering multiplier |
| carWidth | 15 | Hitbox width (pixels) |
| carHeight | 10 | Hitbox height (pixels) |

**Physics Update Loop**:
```javascript
// Get NN output
[accel, turn] = nn.predict(sensors)

// Apply forces
vx += cos(angle) * accel * 0.3
vy += sin(angle) * accel * 0.3

// Limit speed
if (speed > 8) normalize to 8

// Apply friction
vx *= 0.92
vy *= 0.92

// Update rotation
angle += turn * 0.15

// Update position
x += vx
y += vy

// Boundary clamp
x = clamp(x, 0, width)
y = clamp(y, 0, height)
```

## 🔄 Game Loop

```javascript
gameLoop() {
  1. Calculate deltaTime & FPS
  
  2. Update simulation (speedMultiplier times)
     simulator.update()
     
  3. Clear & draw main canvas
     renderer.draw(simulator, ...)
     
  4. Draw preview obstacle (if drawing)
     renderer.drawPreviewObstacle(...)
     
  5. Draw neural network of best car
     renderer.drawNeuralNetwork(bestCar)
     
  6. Draw charts
     renderer.drawCharts(simulator)
     
  7. Update UI
     updateStats()
     updateModeIndicator()
     
  8. Schedule next frame
     requestAnimationFrame(gameLoop)
}
```

## 🔌 DOM Event Listeners

```javascript
// Main buttons
#drawMode.click        → setMode(DRAW)
#placeTaget.click      → setMode(TARGET)
#startBtn.click        → simulator.isRunning = true
#pauseBtn.click        → toggle pause
#resetBtn.click        → reinitialize
#clearBtn.click        → clear obstacles

// Canvas events
canvas.mousedown       → startDraw or placeTarget
canvas.mousemove       → update mouse position
canvas.mouseup         → finalize draw
canvas.mouseout        → cancel draw

// Settings
#popSize.change        → reinitialize population
#simSpeed.input        → change speedMultiplier
#mutationRate.input    → change mutation probability
#carColor.input        → color picker
#targetColor.input     → color picker
```

## 💾 Data Flow

```
User Input (Canvas click)
    ↓
UIController event handler
    ↓
Update simulator state (cars, obstacles, target)
    ↓
gameLoop calls simulator.update()
    ↓
Each car:
  - Get sensors
  - NN predict
  - Apply physics
  - Check collision/target
  - Update fitness
    ↓
If time >= max: simulator.evolve()
    ↓
Sort, select, reproduce, mutate
    ↓
Update history & statistics
    ↓
Renderer draws everything
    ↓
UI updates statistics/charts
```

## 🔍 Configuration Object

```javascript
const CONFIG = {
  canvas: {
    width: 800,
    height: 600
  },
  physics: {
    carWidth: 15,
    carHeight: 10,
    carMaxSpeed: 8,
    carAccel: 0.3,
    friction: 0.92,
    angularSpeed: 0.15
  },
  nn: {
    inputCount: 8,
    hiddenCount: 6,
    outputCount: 2
  },
  genetics: {
    mutationRate: 0.2,      // 20%
    elitism: 0.1            // Top 10%
  },
  simulation: {
    maxGenerationTime: 300,  // Frames per generation
    simSpeed: 1              // Multiplier
  }
};
```

**Modification Ideas**:
- Increase `maxGenerationTime` for longer evaluation
- Change `hidden count` for different network capacity
- Adjust `mutationRate` for exploration vs exploitation
- Modify `physics` parameters for different driving dynamics

## 🐛 Common Modifications

### Add More Raycast Sensors
```javascript
// In Car.getSensors():
const rayAngles = [-Math.PI/2, -Math.PI/4, 0, Math.PI/4, Math.PI/2];
// Add more angles:
const rayAngles = [-PI, -3PI/4, -PI/2, -PI/4, 0, PI/4, PI/2, 3PI/4];
// Update inputCount in CONFIG.nn.inputCount
```

### Change Fitness Function
```javascript
// In Car.update():
// Current:
this.fitness -= this.distanceToTarget * 0.01;

// Alternative: Distance-based reward
this.fitness += 1 / (this.distanceToTarget + 1);

// Alternative: Survival-based
if (!collision) this.fitness += 0.1;
```

### Multiple Hidden Layers
```javascript
// Currently: 1 hidden layer
// To add 2 hidden layers (requires significant changes):

predict(inputs) {
  // Hidden layer 1
  hidden1 = applyLayer(inputs, weightsIH1, biasH1);
  
  // Hidden layer 2  
  hidden2 = applyLayer(hidden1, weightsH1H2, biasH2);
  
  // Output
  output = applyLayer(hidden2, weightsH2O, biasO);
  
  return output;
}
```

---

## 📚 References

### Algorithms
- **Neuroevolution**: NEAT (Stanley & Miikkulainen, 2002)
- **Genetic Algorithm**: Holland (1992)
- **Neural Networks**: Goodfellow et al. (2016)

### Related Work
- Evolution Strategies (Rechenberg, 1973)
- Particle Swarm Optimization (Kennedy & Eberhart, 1995)
- Deep Q-Learning (Mnih et al., 2013)

---

Happy coding! 🚀
