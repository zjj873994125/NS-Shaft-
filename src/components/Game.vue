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
        title="按 回车 开始游戏，按 空格 暂停 / 继续"
        description="按 ← → 或 A / D 左右移动，踩在平台上往下掉 100 层！"
        type="info"
        :closable="false"
        show-icon
      >
      </el-alert>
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
const isRunning = ref(false)   // 是否在运行（有 requestAnimationFrame）
const isPaused = ref(false)
const hasStarted = ref(false)
const showResultDialog = ref(false)
const isWin = ref(false)
const isGameOver = ref(false)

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

const GRAVITY = 0.4
const MOVE_SPEED = 3
const SCROLL_SPEED = 1.5   // 新增：画面往上移动的速度（可以自己调）

// “镜头”在世界坐标中的 y（视口上边缘位置）
let cameraY = 0

// 玩家（世界坐标）
const player: Player = {
  x: canvasWidth / 2 - 15,
  y: 100,
  width: 30,
  height: 30,
  vx: 0,
  vy: 0,
}

// 平台（世界坐标）
const platforms: Platform[] = []
let maxPlatformY = 0 // 当前平台最下面的 y，用来往下生成新平台

// 按键状态
const keys = {
  left: false,
  right: false,
}

// 初始化平台：在 y=200~1400 之间生成一批
function initPlatforms() {
  platforms.length = 0
  const startY = 200
  const endY = 1400
  const gap = 80
  const platformHeight = 12

  for (let y = startY; y <= endY; y += gap) {
    const width = 80 + Math.random() * 80
    const x = Math.random() * (canvasWidth - width)
    platforms.push({
      x,
      y,
      width,
      height: platformHeight,
    })
  }

  maxPlatformY = endY
}

// 根据需要往下生成更多平台
function ensureMorePlatforms() {
  const gap = 80
  const platformHeight = 12
  const needUntil = cameraY + canvasHeight + 400 // 多生成一点缓冲

  while (maxPlatformY < needUntil) {
    const width = 80 + Math.random() * 80
    const x = Math.random() * (canvasWidth - width)
    maxPlatformY += gap
    platforms.push({
      x,
      y: maxPlatformY,
      width,
      height: platformHeight,
    })
  }
}

// 重置玩家和状态
function resetState() {
  floor.value = 0
  isWin.value = false
  isGameOver.value = false
  cameraY = 0

  player.x = canvasWidth / 2 - player.width / 2
  player.y = 100
  player.vx = 0
  player.vy = 0

  initPlatforms()
  ensureMorePlatforms()
}

// 开始游戏
function startGame() {
  if (!ctx || isRunning.value) return
  hasStarted.value = true
  isPaused.value = false
  resetState()
  isRunning.value = true
  loop()
}

// 从弹窗再来
function restartFromDialog() {
  showResultDialog.value = false
  startGame()
}

// 暂停 / 继续
function togglePause() {
  if (!hasStarted.value) return
  isPaused.value = !isPaused.value
  if (!isPaused.value && !isRunning.value && !isGameOver.value) {
    isRunning.value = true
    loop()
  }
}

// 完全重置，不立刻开始
function resetGame() {
  cancelAnimationFrame(animationId)
  isRunning.value = false
  isPaused.value = false
  hasStarted.value = false
  resetState()
  render()
}

// 判断是否从上面踩到某个平台
function willLandOnPlatform(p: Platform, currentY: number, nextY: number) {
  // 只考虑向下运动
  if (player.vy <= 0) return false

  const fromBottom = currentY + player.height
  const toBottom = nextY + player.height

  // 玩家底边从平台上边之上 -> 之下，说明跨过了平台上边
  const crossTop = fromBottom <= p.y && toBottom >= p.y

  const overlapX =
    player.x + player.width > p.x && player.x < p.x + p.width

  return crossTop && overlapX
}

// 主循环
function loop() {
  if (!ctx) return

  if (isPaused.value || isGameOver.value) {
    isRunning.value = false
    return
  }

  update()
  render()

  animationId = requestAnimationFrame(loop)
}

// 更新逻辑（世界坐标）
function update() {
  // 左右移动
  if (keys.left) {
    player.vx = -MOVE_SPEED
  } else if (keys.right) {
    player.vx = MOVE_SPEED
  } else {
    player.vx = 0
  }

  // 更新 X
  let nextX = player.x + player.vx
  if (nextX < 0) nextX = 0
  if (nextX + player.width > canvasWidth) {
    nextX = canvasWidth - player.width
  }
  player.x = nextX

  // 重力
  player.vy += GRAVITY
  const currentY = player.y
  let nextY = player.y + player.vy
  let grounded = false

  // 碰撞检测：从上往下踩平台
  for (const p of platforms) {
    if (willLandOnPlatform(p, currentY, nextY)) {
      grounded = true
      nextY = p.y - player.height
      player.vy = 0
      break
    }
  }

  player.y = nextY

  // 镜头跟随：让玩家大致保持在屏幕 1/3 处
  // const targetCameraY = player.y - canvasHeight / 3
  // if (targetCameraY > cameraY) {
  //   cameraY = targetCameraY
  // }
  cameraY += SCROLL_SPEED

  // 根据镜头位置估算当前层数（每 60 像素算一层）
  const newFloor = Math.max(0, Math.floor(cameraY / 60))
  if (newFloor > floor.value) {
    floor.value = newFloor
    if (floor.value > bestFloor.value) {
      bestFloor.value = floor.value
    }
  }

  // 根据镜头位置往下生成更多平台
  ensureMorePlatforms()

  // 掉出屏幕底部 → 失败
  // 当方块“底部”碰到或超过游戏框最上方 → 失败
  const screenPlayerBottom = player.y + player.height - cameraY
  if (screenPlayerBottom <= 0 && !isGameOver.value) {
    endGame(false)
    return
  }
  if (screenPlayerBottom > canvasHeight && !isGameOver.value) {
    endGame(false)
    return
  }

  // 通关：下到 100 层
  if (floor.value >= 100 && !isGameOver.value) {
    endGame(true)
    return
  }

  // 避免站在平台上还积累重力
  if (grounded && player.vy > 0) {
    player.vy = 0
  }
}

// 渲染（把世界坐标转换成屏幕坐标）
function render() {
  if (!ctx) return

  ctx.clearRect(0, 0, canvasWidth, canvasHeight)

  // 背景
  ctx.fillStyle = '#020617'
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)

  // 平台
  for (const p of platforms) {
    const screenY = p.y - cameraY
    // 不在屏幕附近就不画
    if (screenY > canvasHeight + 20 || screenY < -20) continue

    ctx.fillStyle = '#22c55e'
    ctx.fillRect(p.x, screenY, p.width, p.height)
  }

  // 玩家
  const playerScreenY = player.y - cameraY
  ctx.fillStyle = '#3b82f6'
  ctx.fillRect(player.x, playerScreenY, player.width, player.height)

  // HUD
  ctx.fillStyle = '#ffffff'
  ctx.font = '14px Arial'
  ctx.fillText(`Floor: ${floor.value}`, 10, 20)
}

// 游戏结束（只会处理一次）
function endGame(win: boolean) {
  if (isGameOver.value) return
  isGameOver.value = true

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
  }   // 回车 = 开始游戏
  else if (e.key === 'Enter') {
    if (!isRunning.value) {
      startGame()
    }
    e.preventDefault()
  }

  // 空格 = 暂停 / 继续
  else if (e.key === ' ') {
    if (hasStarted.value && !isGameOver.value) {
      togglePause()
    }
    e.preventDefault()
  }
}

function handleKeyUp(e: KeyboardEvent) {
  if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
    keys.left = false
  } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
    keys.right = false
  }
}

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
