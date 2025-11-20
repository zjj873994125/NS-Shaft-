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

        <!-- 齿轮设置按钮 -->
        <el-icon class="game-header-icon" size="small" @click="settingsDialogVisible = true">
          <Setting />
        </el-icon>
      </div>
    </div>

    <div class="game-canvas-wrapper">
      <canvas ref="canvasRef" :width="canvasWidth" :height="canvasHeight"></canvas>
    </div>

    <div class="game-footer">
      <el-alert
        v-if="!hasStarted"
        title="想成为和杰少一样无敌的男人吗？"
        description="按 Enter 开始，空格暂停/继续；← → 或 A / D 左右移动，踩在平台上往下掉 100 层！"
        type="info"
        show-icon
        :closable="false"
      />
    </div>

    <!-- 游戏结束弹窗 -->
    <el-dialog v-model="showResultDialog" title="游戏结束" width="30%">
      <p v-if="isWin">恭喜你下完 100 层！成为了和杰少一样无敌的男人🎉</p>
      <p v-else>你掉到了第 {{ floor }} 层，你个娘炮…</p>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showResultDialog = false">关闭</el-button>
          <el-button type="primary" @click="restartFromDialog">再来一把</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 设置弹窗：选择难度 + 自定义画面 -->
    <el-dialog v-model="settingsDialogVisible" title="游戏设置" width="30%">
      <div>
        <div style="margin-bottom: 12px; font-weight: 500">难度</div>
        <el-radio-group v-model="difficulty" size="small">
          <el-radio-button label="easy">简单</el-radio-button>
          <el-radio-button label="normal">普通</el-radio-button>
          <el-radio-button label="hard">困难</el-radio-button>
          <el-radio-button label="custom">自定义</el-radio-button>
        </el-radio-group>

        <div style="margin-top: 16px; font-size: 12px; color: #888;">
          当前难度：{{ difficultyLabel }}
          <br />
          - 简单：移动稍慢，卷轴更慢，适合熟悉操作<br />
          - 普通：默认速度，平衡体验<br />
          - 困难：移动更快，卷轴更快，反应要快一点<br />
          - 自定义：自定义移动速度和卷轴速度
        </div>

        <!-- 自定义难度设置 -->
        <div v-if="difficulty === 'custom'" class="custom-settings">
          <el-form label-width="80px" size="small">
            <el-form-item label="移动速度">
              <el-input-number
                v-model="customMoveSpeed"
                :min="0.5"
                :max="999"
                :step="0.2"
                controls-position="right"
              />
            </el-form-item>
            <el-form-item label="卷轴速度">
              <el-input-number
                v-model="customScrollSpeed"
                :min="0.5"
                :max="999"
                :step="0.1"
                controls-position="right"
              />
            </el-form-item>
          </el-form>
          <div class="custom-hint">
            数值越大游戏越难。可以先参考「普通」难度：
            移动≈{{ speedConfig.normal.move }}，卷轴≈{{ speedConfig.normal.scroll }}。
          </div>
        </div>

        <!-- 画面配色设置（始终可见） -->
        <div class="appearance-settings">
          <div class="appearance-title">画面配色</div>
          <el-form label-width="80px" size="small">
            <el-form-item label="方块颜色">
              <el-color-picker v-model="playerColor" show-alpha />
            </el-form-item>
            <el-form-item label="平台颜色">
              <el-color-picker v-model="platformColor" show-alpha />
            </el-form-item>
            <el-form-item label="画布背景">
              <el-color-picker v-model="bgColor" show-alpha />
            </el-form-item>
          </el-form>
          <div class="custom-hint">
            配色会实时影响游戏画面，并自动保存到浏览器，下次打开会保持你的风格。
          </div>
        </div>
      </div>
      <template #footer>
        <span class="dialog-footer">
          <!-- 返回：应用当前设置并立即重置游戏 -->
          <el-button @click="applySettingsAndReturn">返回游戏</el-button>
          <!-- 重置为默认：清除设置，恢复默认并立即重置游戏 -->
          <el-button type="warning" @click="resetToDefaultSettings">重置为默认</el-button>
          <!-- 确认：校验自定义 + 应用设置 + 重置游戏 -->
          <el-button type="primary" @click="confirmSettings">确认</el-button>
        </span>
      </template>
    </el-dialog>
  </el-card>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { Setting } from '@element-plus/icons-vue'

const SETTINGS_KEY = 'down100_settings_v1'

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

// 设置弹窗
const settingsDialogVisible = ref(false)

// 难度设置
type Difficulty = 'easy' | 'normal' | 'hard' | 'custom'
const difficulty = ref<Difficulty>('normal')

// 不同难度对应的移动速度 & 卷轴速度（预设）
const speedConfig: Record<Exclude<Difficulty, 'custom'>, { move: number; scroll: number }> = {
  easy:   { move: 2.4, scroll: 1.1 },
  normal: { move: 3.0, scroll: 1.5 },
  hard:   { move: 3.6, scroll: 1.9 },
}

// 自定义速度（真正生效的是这两个）
const customMoveSpeed = ref<number>(3.0)
const customScrollSpeed = ref<number>(1.5)

// 默认配色
const DEFAULT_PLAYER_COLOR = '#3b82f6'
const DEFAULT_PLATFORM_COLOR = '#22c55e'
const DEFAULT_BG_COLOR = '#020617'

// 画面配色（方块、平台、背景）
const playerColor = ref<string>(DEFAULT_PLAYER_COLOR)
const platformColor = ref<string>(DEFAULT_PLATFORM_COLOR)
const bgColor = ref<string>(DEFAULT_BG_COLOR)

const difficultyLabel = computed(() => {
  switch (difficulty.value) {
    case 'easy': return '简单'
    case 'normal': return '普通'
    case 'hard': return '困难'
    case 'custom': return '自定义'
  }
})

// 常量
const GRAVITY = 0.4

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

// 从 localStorage 加载设置
function loadSettings() {
  if (typeof window === 'undefined') return
  try {
    const raw = window.localStorage.getItem(SETTINGS_KEY)
    if (!raw) return
    const data = JSON.parse(raw) as any

    if (data.difficulty && ['easy', 'normal', 'hard', 'custom'].includes(data.difficulty)) {
      difficulty.value = data.difficulty as Difficulty
    }
    if (typeof data.customMoveSpeed === 'number') {
      customMoveSpeed.value = data.customMoveSpeed
    }
    if (typeof data.customScrollSpeed === 'number') {
      customScrollSpeed.value = data.customScrollSpeed
    }
    if (data.colors) {
      if (typeof data.colors.player === 'string') {
        playerColor.value = data.colors.player
      }
      if (typeof data.colors.platform === 'string') {
        platformColor.value = data.colors.platform
      }
      if (typeof data.colors.background === 'string') {
        bgColor.value = data.colors.background
      }
    }
  } catch (e) {
    console.warn('加载本地设置失败：', e)
  }
}

// 保存设置到 localStorage
function saveSettings() {
  if (typeof window === 'undefined') return
  const payload = {
    difficulty: difficulty.value,
    customMoveSpeed: customMoveSpeed.value,
    customScrollSpeed: customScrollSpeed.value,
    colors: {
      player: playerColor.value,
      platform: platformColor.value,
      background: bgColor.value,
    },
  }
  try {
    window.localStorage.setItem(SETTINGS_KEY, JSON.stringify(payload))
  } catch (e) {
    console.warn('保存本地设置失败：', e)
  }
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

// 重置玩家和状态（相当于刷新游戏，但不自动开始）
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
  isGameOver.value = false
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

// 公共：保存设置并“刷新”游戏（不自动开始）
function applySettingsAndRefreshGame() {
  saveSettings()
  resetGame()
}

// 设置弹窗：点击“确认”
function confirmSettings() {
  // 简单兜底校验自定义值
  if (difficulty.value === 'custom') {
    if (!customMoveSpeed.value || customMoveSpeed.value <= 0) {
      customMoveSpeed.value = speedConfig.normal.move
    }
    if (!customScrollSpeed.value || customScrollSpeed.value <= 0) {
      customScrollSpeed.value = speedConfig.normal.scroll
    }
  }
  applySettingsAndRefreshGame()
  settingsDialogVisible.value = false
}

// 设置弹窗：点击“返回游戏”（不改动数值，只应用当前设置）
function applySettingsAndReturn() {
  applySettingsAndRefreshGame()
  settingsDialogVisible.value = false
}

// 设置弹窗：点击“重置为默认”
function resetToDefaultSettings() {
  difficulty.value = 'normal'
  customMoveSpeed.value = speedConfig.normal.move
  customScrollSpeed.value = speedConfig.normal.scroll
  playerColor.value = DEFAULT_PLAYER_COLOR
  platformColor.value = DEFAULT_PLATFORM_COLOR
  bgColor.value = DEFAULT_BG_COLOR

  applySettingsAndRefreshGame()
  settingsDialogVisible.value = false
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
  // 根据难度获取移动速度和卷轴速度
  let MOVE_SPEED: number
  let SCROLL_SPEED: number

  if (difficulty.value === 'custom') {
    MOVE_SPEED = customMoveSpeed.value
    SCROLL_SPEED = customScrollSpeed.value
  } else {
    const cfg = speedConfig[difficulty.value]
    MOVE_SPEED = cfg.move
    SCROLL_SPEED = cfg.scroll
  }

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

  // 镜头持续向下移动，等价于平台画面往上移动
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

  // 当方块“底部”碰到或超过游戏框最上方 → 失败
  const screenPlayerBottom = player.y + player.height - cameraY
  if (screenPlayerBottom <= 0 && !isGameOver.value) {
    endGame(false)
    return
  }

  // 掉出底部也算失败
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
  ctx.fillStyle = bgColor.value
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)

  // 平台
  for (const p of platforms) {
    const screenY = p.y - cameraY
    // 不在屏幕附近就不画
    if (screenY > canvasHeight + 20 || screenY < -20) continue

    ctx.fillStyle = platformColor.value
    ctx.fillRect(p.x, screenY, p.width, p.height)
  }

  // 玩家
  const playerScreenY = player.y - cameraY
  ctx.fillStyle = playerColor.value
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

// 键盘事件：左右 + Enter 开始 + 空格暂停/继续
function handleKeyDown(e: KeyboardEvent) {
  // 左右移动
  if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') {
    keys.left = true
    e.preventDefault()
  } else if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') {
    keys.right = true
    e.preventDefault()
  }
  // 回车 = 开始游戏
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
  if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') {
    keys.left = false
  } else if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') {
    keys.right = false
  }
}

onMounted(() => {
  loadSettings()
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

<style scoped lang="less">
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
  align-items: center;
}

.game-canvas-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 8px;
  border: 1px solid #e9e9e9;
  padding: 8px;
}

.game-footer {
  margin-top: 12px;
}

.game-header-icon {
  cursor: pointer;
  transition: transform 0.3s ease-in-out;
  &:hover {
    transform: scale(1.5);
    color: #22c55e;
  }
}

.custom-settings {
  margin-top: 16px;
  padding: 8px 12px;
  border-radius: 8px;
  background: #e9e9e9;
  border: 1px solid #e9e9e9;
}

.appearance-settings {
  margin-top: 16px;
  padding: 8px 12px;
  border-radius: 8px;
  background: #f4f4f5;
  border: 1px solid #e5e7eb;
}

.appearance-title {
  font-weight: 500;
  margin-bottom: 8px;
}

.custom-hint {
  margin-top: 8px;
  font-size: 12px;
  color: #545454;
}
</style>
