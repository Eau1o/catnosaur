# 🐛 Bug 分析：100分时里程碑连锁触发

## Bug 描述

用户反馈：得分到 100 分时出现 Bug。

## 根因分析

`updateScore()` 每帧执行一次，逻辑顺序：
1. `score += speed * 0.005` （距离得分）
2. `speed = ...` （难度递增）
3. `milestone = floor(score/100)*100`
4. **if** `milestone > lastMilestone`: `score += 100`, `lastMilestone = milestone`

### 问题推演（关键帧）

假设无障碍物躲避，仅靠距离得分到达 100 分：

| 帧 | 操作前 score | speed | milestone | milestone>last? | 操作后 score | lastMilestone |
|----|------------|-------|-----------|----------------|-------------|--------------|
| N-1 | 99.9725 | 5.0 | 0 | ❌ | 100.0 | 0 |
| **N** | **100.0** | 5.5 | **100** | ✅ 100>0 | **200.0** | **100** |
| N+1 | 200.0 | 6.0 | **200** | ✅ 200>100 | **300.0** | **200** |
| N+2 | 300.0 | 6.5 | **300** | ✅ 300>200 | **400.0** | **300** |
| N+3 | 400.0 | 7.0 | 400 | ❌ (速度太高) | ... | ... |

### 🐛 连锁触发机制

1. **帧 N**：score=100 → milestone=100 → bonus=+100 → score=200 → lastMilestone=100
2. **帧 N+1**：此时 score=200（已包含 bonus） → milestone=200 → 200>100 → **又触发 bonus**
3. **帧 N+2**：score=300 → milestone=300 → 300>200 → **再次触发**
4. **帧 N+3**：speed=7.0，距离增量 > 100/帧，连锁中断

### 影响评估

- **触发次数**：连续 3 次里程碑 bonus（100、200、300）全部在同一帧或连续帧触发
- **分数跳动**：100 → 200 → 300 → 400，瞬间跳变
- **用户体验**：得分显示从 100 瞬间跳到 200/300/400，玩家困惑

## 修复方案

引入独立的 `distanceTraveled` 变量，专门用于里程碑判定：

```javascript
let distanceTraveled = 0; // 新增：独立记录行进距离

function updateScore() {
    if (phase !== 'playing') return;
    
    // 距离得分：基于独立变量，不受 bonus 影响
    distanceTraveled += speed * 0.005;
    score += speed * 0.005;
    speed  = Math.min(13, 5 + Math.floor(distanceTraveled / 100) * 0.5);

    const milestone = Math.floor(distanceTraveled / 100) * 100;
    if (milestone > lastMilestone && milestone > 0) {
      score += 100;
      lastMilestone = milestone;
      milestoneFlash = 80;
      playMilestone();
    }
}
```

### 修复原理

里程碑判定基于 `distanceTraveled`（仅累加，不受 bonus 影响）：
- 到达 100 米：milestone=100，触发一次 +100 bonus
- 到达 200 米：milestone=200，触发一次 +100 bonus
- 不再有"bonus 得分触发 bonus"的问题

### 需同步修改的位置

1. `startGame()`: `distanceTraveled = 0` 初始化
2. `doGameOver()`: 可选重置（取决于是否保留累计追踪）
