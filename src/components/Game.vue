<!-- src/components/Game.vue -->
<template>
  <el-card class="game-card">
    <div class="game-header">
      <div>
        <el-tag type="success">当前层数：{{ floor }}</el-tag>
        <el-tag type="info" style="margin-left: 8px">最高纪录：{{ bestFloor }}</el-tag>
      </div>
      <div class="game-header-buttons">
        <el-button type="primary" size="small" @click="startGame" :disabled="isRunning">
          开始
        </el-button>
        <el-button type="warning" size="small" @click="togglePause" :disabled="!hasStarted">
          {{ isPaused ? '继续' : '暂停' }}
        </el-button>
        <el-button type="danger" size="small" @click="resetGame">
          重置
        </el-button>
      </div>
    </div>

    <div class="game-canvas-wrapper">
      <canvas ref="canvasRef" :width="canvasWidth" :height="canvasHeight"></canvas>
    </div>

    <div class="game-footer">
      <el-alert
        v-if="!hasStarted"
        title="按 ← → 或 A / D 进行左右移动，尽量站在平台上往下掉 100 层！"
        type="info"
        show-icon
      />
    </div>

    <!-- 结算弹窗 -->
    <el-dialog v-model="showResultDialog" title="游戏结束" width="30%">
      <p v-if="isWin">恭喜真男人，下完 100 层！🎉</p>
      <p v-else>你掉到了第 {{ floor }} 层，被游戏支配了…</p>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showResultDialog = false">关闭</el-button>
          <el-button type="primary" @click="restartFromDialog">再来一把</el-button>
        </span>
      </template>
    </el-dialog>
  </el-card>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

// 画布尺寸
const canvasWidth = 400
const canvasHeight = 600

// 引用
const canvasRef = ref<HTMLCanvasElement | null>(null)

// 游戏状态
const floor = ref(0)           // 当前层数
const bestFloor = ref(0)       // 最高纪录
const isRunning = ref(false)   // 是否在运行（requestAnimationFrame 中）
const isPaused = ref(false)
const hasStarted = ref(false)  // 是否按过开始
const showResultDialog = ref(false)
const isWin = ref(false)

// 游戏内部对象
interface Player {
  x: number
  y: number
  width: number
  height: number
  vx: number
  vy: number
}

interface Platform {
  x: number
  y: number
  width: number
  height: number
}

let ctx: CanvasRenderingContext2D | null = null
let animationId = 0

// 玩家 & 平台数据
const player: Player = {
  x: canvasWidth / 2 - 15,
  y: 100,
  width: 30,
  height: 30,
  vx: 0,
  vy: 2, // 下落速度（相对于平台）
}

const platforms: Platform[] = []
const gravity = 0.15          // 模拟重力（可以调小大）
const moveSpeed = 3           // 左右移动速度
const scrollSpeedBase = 1.5   // 基础“下楼”速度

// 按键状态
const keys = {
  left: false,
  right: false,
}

// 初始化平台
function initPlatforms() {
  platforms.length = 0
  const gap = 60
  const platformHeight = 12

  // 纵向生成多层平台
  for (let i = 0; i < 15; i++) {
    const y = canvasHeight - i * gap
    const width = 80 + Math.random() * 80
    const x = Math.random() * (canvasWidth - width)
    platforms.push({
      x,
      y,
      width,
      height: platformHeight,
    })
  }
}

// 重置玩家和状态
function resetState() {
  floor.value = 0
  isWin.value = false
  player.x = canvasWidth / 2 - player.width / 2
  player.y = 100
  player.vx = 0
  player.vy = 2
  initPlatforms()
}

// 开始游戏
function startGame() {
  if (!ctx || isRunning.value) return
  hasStarted.value = true
  isPaused.value = false
  isRunning.value = true
  resetState()
  loop()
}

// 从结算弹窗再来
function restartFromDialog() {
  showResultDialog.value = false
  startGame()
}

// 暂停 / 继续
function togglePause() {
  if (!hasStarted.value) return
  isPaused.value = !isPaused.value
  if (!isPaused.value && !isRunning.value) {
    // 继续时重新启动循环
    isRunning.value = true
    loop()
  }
}

// 完全重置，不一定立刻开始
function resetGame() {
  cancelAnimationFrame(animationId)
  isRunning.value = false
  isPaused.value = false
  hasStarted.value = false
  resetState()
  render()
}

// 碰撞检测：玩家是否站在某个平台上
function isPlayerOnPlatform(p: Platform) {
  const nextY = player.y + player.vy
  const onTop =
    player.y + player.height <= p.y && // 玩家当前在平台上方
    nextY + player.height >= p.y       // 下一个位置碰到平台上表面

  const overlapX =
    player.x + player.width > p.x && player.x < p.x + p.width

  return onTop && overlapX
}

// 游戏主循环
function loop() {
  if (!ctx) return
  if (isPaused.value) {
    isRunning.value = false
    return
  }

  update()
  render()

  animationId = requestAnimationFrame(loop)
}

// 更新逻辑
function update() {
  // 键盘控制左右
  if (keys.left) {
    player.vx = -moveSpeed
  } else if (keys.right) {
    player.vx = moveSpeed
  } else {
    player.vx = 0
  }

  // 更新水平位置
  player.x += player.vx

  // 不允许出界
  if (player.x < 0) player.x = 0
  if (player.x + player.width > canvasWidth) {
    player.x = canvasWidth - player.width
  }

  // 重力作用
  player.vy += gravity
  player.y += player.vy

  // 平台碰撞
  let standing = false
  for (const p of platforms) {
    if (isPlayerOnPlatform(p)) {
      standing = true
      player.y = p.y - player.height
      player.vy = scrollSpeedBase // 让玩家跟着“往下滚动”的速度
    }
  }

  // 如果没站在平台上，继续自由下落（vy 已经加重力）

  // 模拟往下掉：让所有平台整体向上移动
  const scrollSpeed = scrollSpeedBase + floor.value * 0.01 // 层数越高越快
  for (const p of platforms) {
    p.y -= scrollSpeed
  }

  // 当平台移出顶部，就在底部生成新平台，相当于“下一层”
  const threshold = -20
  for (let i = platforms.length - 1; i >= 0; i--) {
    const p = platforms[i]
    if (p.y < threshold) {
      platforms.splice(i, 1)

      const platformHeight = 12
      const width = 80 + Math.random() * 80
      const x = Math.random() * (canvasWidth - width)
      const maxY =
        platforms.reduce((max, pl) => (pl.y > max ? pl.y : max), 0) || canvasHeight
      const newY = maxY + 60 // 间距为 60

      platforms.push({
        x,
        y: newY,
        width,
        height: platformHeight,
      })

      // 这一层通过，层数 +1
      floor.value++
      if (floor.value > bestFloor.value) {
        bestFloor.value = floor.value
      }

      // 通关
      if (floor.value >= 100) {
        endGame(true)
        return
      }
    }
  }

  // 掉出屏幕 → 失败
  if (player.y > canvasHeight) {
    endGame(false)
  }

  // 站在平台上时，微调整 vy，避免无限增大
  if (standing && player.vy > scrollSpeed) {
    player.vy = scrollSpeed
  }
}

// 渲染
function render() {
  if (!ctx) return
  ctx.clearRect(0, 0, canvasWidth, canvasHeight)

  // 背景
  ctx.fillStyle = '#111827' // Tailwind slate-900 差不多
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)

  // 平台
  for (const p of platforms) {
    ctx.fillStyle = '#22c55e' // 绿色平台
    ctx.fillRect(p.x, p.y, p.width, p.height)
  }

  // 玩家
  ctx.fillStyle = '#3b82f6' // 蓝色玩家
  ctx.fillRect(player.x, player.y, player.width, player.height)

  // 画一个简单的 HUD（当前层数）
  ctx.fillStyle = '#ffffff'
  ctx.font = '14px Arial'
  ctx.fillText(`Floor: ${floor.value}`, 10, 20)
}

// 游戏结束
function endGame(win: boolean) {
  cancelAnimationFrame(animationId)
  isRunning.value = false
  isPaused.value = false
  isWin.value = win
  showResultDialog.value = true
}

// 键盘事件
function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
    keys.left = true
  } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
    keys.right = true
  }
}

function handleKeyUp(e: KeyboardEvent) {
  if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
    keys.left = false
  } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
    keys.right = false
  }
}

// 生命周期
onMounted(() => {
  if (canvasRef.value) {
    ctx = canvasRef.value.getContext('2d')
  }
  resetState()
  render()

  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('keyup', handleKeyUp)
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('keyup', handleKeyUp)
})
</script>

<style scoped>
.game-card {
  max-width: 480px;
  margin: 16px auto;
}

.game-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.game-header-buttons {
  display: flex;
  gap: 8px;
}

.game-canvas-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  background: #0f172a;
  border-radius: 8px;
  padding: 8px;
}

.game-footer {
  margin-top: 12px;
}
</style>
