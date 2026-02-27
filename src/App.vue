<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'
import gsap from 'gsap'

const canvasRef = ref(null)
const answerText = ref('')
const isFlipping = ref(false)
const showAnswer = ref(false)

const answers = [
  '是的，毫无疑问',
  '现在不是时候',
  '相信你的直觉',
  '尝试另一种方式',
  '等待更好的机会',
  '全力以赴去做',
  '需要更多耐心',
  '结果会如你所愿',
  '寻求他人帮助',
  '保持现状就好',
  '改变即将来临',
  '不要犹豫',
  '还有更好的选择',
  '顺其自然',
  '勇敢迈出第一步',
  '答案就在心中',
  '时机尚未成熟',
  '坚持就是胜利',
  '放下执念',
  '惊喜在等着你',
  '重新审视问题',
  '相信过程',
  '很快会有答案',
  '需要更多努力',
  '跟随内心',
  '不要被表象迷惑',
  '好运正在靠近',
  '谨慎行事',
  '大胆尝试',
  '结果超出预期'
]

let scene, camera, renderer, bookGroup, particles
let animationId

const initThree = () => {
  if (!canvasRef.value) return

  // Scene
  scene = new THREE.Scene()
  scene.fog = new THREE.FogExp2(0x0a0a0a, 0.02)

  // Camera
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.z = 5

  // Renderer
  renderer = new THREE.WebGLRenderer({ 
    canvas: canvasRef.value, 
    antialias: true,
    alpha: true 
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  // Book Group
  bookGroup = new THREE.Group()

  // Book Cover (Front)
  const coverGeometry = new THREE.BoxGeometry(2.5, 3.5, 0.15)
  const coverMaterial = new THREE.MeshStandardMaterial({
    color: 0x1a1a2e,
    metalness: 0.7,
    roughness: 0.2,
    emissive: 0x0f0f23,
    emissiveIntensity: 0.2
  })
  const frontCover = new THREE.Mesh(coverGeometry, coverMaterial)
  frontCover.position.z = 0.08
  bookGroup.add(frontCover)

  // Book Cover (Back)
  const backCover = new THREE.Mesh(coverGeometry, coverMaterial.clone())
  backCover.position.z = -0.08
  bookGroup.add(backCover)

  // Book Spine
  const spineGeometry = new THREE.BoxGeometry(0.15, 3.5, 0.3)
  const spine = new THREE.Mesh(spineGeometry, coverMaterial.clone())
  spine.position.x = -1.25
  bookGroup.add(spine)

  // Book Pages
  const pagesGeometry = new THREE.BoxGeometry(2.3, 3.3, 0.25)
  const pagesMaterial = new THREE.MeshStandardMaterial({
    color: 0xf5f5dc,
    metalness: 0.1,
    roughness: 0.8
  })
  const pages = new THREE.Mesh(pagesGeometry, pagesMaterial)
  bookGroup.add(pages)

  // Decorative border on cover
  const borderGeometry = new THREE.PlaneGeometry(2.2, 3.2)
  const borderMaterial = new THREE.MeshBasicMaterial({
    color: 0xc9a227,
    transparent: true,
    opacity: 0.8,
    side: THREE.DoubleSide
  })
  const border = new THREE.Mesh(borderGeometry, borderMaterial)
  border.position.z = 0.16
  bookGroup.add(border)

  // Inner border
  const innerBorderGeometry = new THREE.PlaneGeometry(1.8, 2.8)
  const innerBorder = new THREE.Mesh(innerBorderGeometry, new THREE.MeshBasicMaterial({
    color: 0x1a1a2e,
    side: THREE.DoubleSide
  }))
  innerBorder.position.z = 0.17
  bookGroup.add(innerBorder)

  // Center ornament
  const ornamentGeometry = new THREE.CircleGeometry(0.4, 32)
  const ornamentMaterial = new THREE.MeshBasicMaterial({
    color: 0xc9a227,
    side: THREE.DoubleSide
  })
  const ornament = new THREE.Mesh(ornamentGeometry, ornamentMaterial)
  ornament.position.z = 0.18
  bookGroup.add(ornament)

  // Inner circle
  const innerCircleGeometry = new THREE.CircleGeometry(0.3, 32)
  const innerCircle = new THREE.Mesh(innerCircleGeometry, new THREE.MeshBasicMaterial({
    color: 0x1a1a2e,
    side: THREE.DoubleSide
  }))
  innerCircle.position.z = 0.19
  bookGroup.add(innerCircle)

  // Eye symbol
  const eyeGeometry = new THREE.SphereGeometry(0.15, 32, 32)
  const eyeMaterial = new THREE.MeshBasicMaterial({
    color: 0x00ffff,
    emissive: 0x00ffff,
    emissiveIntensity: 0.5
  })
  const eye = new THREE.Mesh(eyeGeometry, eyeMaterial)
  eye.position.z = 0.2
  eye.scale.z = 0.3
  bookGroup.add(eye)

  scene.add(bookGroup)

  // Ambient Light
  const ambientLight = new THREE.AmbientLight(0x404040, 2)
  scene.add(ambientLight)

  // Point Lights
  const light1 = new THREE.PointLight(0x00ffff, 2, 50)
  light1.position.set(5, 5, 5)
  scene.add(light1)

  const light2 = new THREE.PointLight(0xff00ff, 2, 50)
  light2.position.set(-5, -5, 5)
  scene.add(light2)

  const light3 = new THREE.PointLight(0xc9a227, 1.5, 50)
  light3.position.set(0, 0, 10)
  scene.add(light3)

  // Particles
  const particlesGeometry = new THREE.BufferGeometry()
  const particlesCount = 1000
  const posArray = new Float32Array(particlesCount * 3)
  const colorArray = new Float32Array(particlesCount * 3)

  for (let i = 0; i < particlesCount * 3; i += 3) {
    posArray[i] = (Math.random() - 0.5) * 20
    posArray[i + 1] = (Math.random() - 0.5) * 20
    posArray[i + 2] = (Math.random() - 0.5) * 20

    // Random colors (cyan, magenta, gold)
    const colorChoice = Math.random()
    if (colorChoice < 0.33) {
      colorArray[i] = 0
      colorArray[i + 1] = 1
      colorArray[i + 2] = 1
    } else if (colorChoice < 0.66) {
      colorArray[i] = 1
      colorArray[i + 1] = 0
      colorArray[i + 2] = 1
    } else {
      colorArray[i] = 0.79
      colorArray[i + 1] = 0.64
      colorArray[i + 2] = 0.15
    }
  }

  particlesGeometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3))
  particlesGeometry.setAttribute('color', new THREE.BufferAttribute(colorArray, 3))

  const particlesMaterial = new THREE.PointsMaterial({
    size: 0.05,
    vertexColors: true,
    transparent: true,
    opacity: 0.8,
    blending: THREE.AdditiveBlending
  })

  particles = new THREE.Points(particlesGeometry, particlesMaterial)
  scene.add(particles)

  // Animation loop
  const animate = () => {
    animationId = requestAnimationFrame(animate)

    if (bookGroup && !isFlipping.value) {
      bookGroup.rotation.y += 0.005
      bookGroup.rotation.x = Math.sin(Date.now() * 0.001) * 0.1
    }

    if (particles) {
      particles.rotation.y += 0.002
      particles.rotation.x += 0.001
    }

    renderer.render(scene, camera)
  }
  animate()

  // Resize handler
  const handleResize = () => {
    camera.aspect = window.innerWidth / window.innerHeight
    camera.updateProjectionMatrix()
    renderer.setSize(window.innerWidth, window.innerHeight)
  }
  window.addEventListener('resize', handleResize)

  return () => {
    window.removeEventListener('resize', handleResize)
  }
}

const flipBook = () => {
  if (isFlipping.value) return
  isFlipping.value = true
  showAnswer.value = false

  // Random answer
  const randomAnswer = answers[Math.floor(Math.random() * answers.length)]
  answerText.value = randomAnswer

  // Flip animation
  gsap.to(bookGroup.rotation, {
    y: bookGroup.rotation.y + Math.PI * 4,
    x: Math.PI * 2,
    duration: 2,
    ease: "power2.inOut",
    onComplete: () => {
      bookGroup.rotation.x = 0
      isFlipping.value = false
      showAnswer.value = true
    }
  })

  // Scale animation
  gsap.to(bookGroup.scale, {
    x: 1.2,
    y: 1.2,
    z: 1.2,
    duration: 1,
    yoyo: true,
    repeat: 1,
    ease: "power2.inOut"
  })
}

onMounted(() => {
  const cleanup = initThree()
  
  onUnmounted(() => {
    if (animationId) cancelAnimationFrame(animationId)
    if (cleanup) cleanup()
    if (renderer) renderer.dispose()
  })
})
</script>

<template>
  <div class="container">
    <canvas ref="canvasRef" class="canvas"></canvas>
    
    <div class="ui-layer">
      <h1 class="title">答案之书</h1>
      <p class="subtitle">The Book of Answers</p>
      
      <div class="answer-container" :class="{ show: showAnswer }">
        <div class="answer-glow"></div>
        <p class="answer-text">{{ answerText }}</p>
      </div>

      <button 
        class="ask-button" 
        @click="flipBook"
        :disabled="isFlipping"
        :class="{ flipping: isFlipping }"
      >
        <span class="button-text">{{ isFlipping ? '寻找答案中...' : '点击提问' }}</span>
        <div class="button-glow"></div>
      </button>

      <p class="hint">在心中默念你的问题，然后点击按钮</p>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  width: 100vw;
  height: 100vh;
  background: radial-gradient(ellipse at center, #1a1a2e 0%, #0a0a0a 100%);
  overflow: hidden;
  position: relative;
}

.canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.ui-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  pointer-events: none;
  z-index: 10;
}

.title {
  font-size: 4rem;
  font-weight: 700;
  background: linear-gradient(135deg, #c9a227 0%, #f0e68c 50%, #c9a227 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 30px rgba(201, 162, 39, 0.5);
  margin-bottom: 0.5rem;
  letter-spacing: 0.5rem;
  animation: titleGlow 3s ease-in-out infinite;
}

@keyframes titleGlow {
  0%, 100% { filter: brightness(1); }
  50% { filter: brightness(1.3); }
}

.subtitle {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.5);
  letter-spacing: 0.3rem;
  margin-bottom: 2rem;
  text-transform: uppercase;
}

.answer-container {
  position: relative;
  padding: 2rem 3rem;
  margin-bottom: 3rem;
  opacity: 0;
  transform: translateY(20px) scale(0.9);
  transition: all 0.5s ease;
}

.answer-container.show {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.answer-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 120%;
  height: 120%;
  background: radial-gradient(ellipse at center, rgba(0, 255, 255, 0.3) 0%, transparent 70%);
  filter: blur(20px);
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; transform: translate(-50%, -50%) scale(1); }
  50% { opacity: 1; transform: translate(-50%, -50%) scale(1.1); }
}

.answer-text {
  position: relative;
  font-size: 2rem;
  color: #fff;
  text-align: center;
  font-weight: 500;
  text-shadow: 0 0 20px rgba(0, 255, 255, 0.8), 0 0 40px rgba(0, 255, 255, 0.4);
  letter-spacing: 0.2rem;
  z-index: 1;
}

.ask-button {
  position: relative;
  padding: 1.2rem 4rem;
  font-size: 1.3rem;
  font-weight: 600;
  color: #1a1a2e;
  background: linear-gradient(135deg, #c9a227 0%, #f0e68c 50%, #c9a227 100%);
  border: none;
  border-radius: 50px;
  cursor: pointer;
  pointer-events: auto;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(201, 162, 39, 0.4);
}

.ask-button:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 15px 40px rgba(201, 162, 39, 0.6);
}

.ask-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.ask-button.flipping {
  animation: buttonPulse 0.5s ease-in-out infinite;
}

@keyframes buttonPulse {
  0%, 100% { box-shadow: 0 10px 30px rgba(201, 162, 39, 0.4); }
  50% { box-shadow: 0 10px 50px rgba(201, 162, 39, 0.8), 0 0 30px rgba(0, 255, 255, 0.5); }
}

.button-text {
  position: relative;
  z-index: 1;
}

.button-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 0;
  height: 0;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.8) 0%, transparent 70%);
  transition: all 0.5s ease;
}

.ask-button:hover .button-glow {
  width: 300px;
  height: 300px;
}

.hint {
  position: absolute;
  bottom: 3rem;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.4);
  letter-spacing: 0.1rem;
}

@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
    letter-spacing: 0.3rem;
  }
  
  .subtitle {
    font-size: 1rem;
  }
  
  .answer-text {
    font-size: 1.5rem;
  }
  
  .ask-button {
    padding: 1rem 3rem;
    font-size: 1.1rem;
  }
}
</style>