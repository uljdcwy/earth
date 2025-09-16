<script setup>
import { useHead } from '#imports'
import * as THREE from "three";
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

definePageMeta({ auth: false, layout: "views" });

const post = {
  title: 'three 示例地球',
  summary: 'three 制作三维地球的示例。',
  keywords: '三维地球， three, WebGL, JavaScript'
}

useHead({
  title: post.title,
  meta: [
    { name: 'description', content: post.summary },
    { name: 'keywords', content: post.keywords }
  ]
});

const canvasRef = ref(null)
let scene, camera, renderer, earth, controls, group;
let rotateStatus = ref(true);
let loading = ref(true); // 🌟 新增加载状态

// ------------------ 工具函数 ------------------
function createBorderTexture(geojson, baseImage) {
  const canvas = document.createElement("canvas");
  canvas.width = baseImage.width;
  canvas.height = baseImage.height;
  const ctx = canvas.getContext("2d");

  ctx.drawImage(baseImage, 0, 0, canvas.width, canvas.height);

  ctx.strokeStyle = "red";
  ctx.lineWidth = 2.0;

  geojson.features.forEach(feature => {
    const type = feature.geometry.type;
    if (type === "Polygon") {
      feature.geometry.coordinates.forEach(ring => {
        ctx.beginPath();
        ring.forEach(([lon, lat], idx) => {
          const x = ((180 + lon) / 360) * canvas.width;
          const y = ((90 - lat) / 180) * canvas.height;
          if (idx === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        });
        ctx.closePath();
        ctx.stroke();
      });
    }
    if (type === "MultiPolygon") {
      feature.geometry.coordinates.forEach(polygon => {
        polygon.forEach(ring => {
          ctx.beginPath();
          ring.forEach(([lon, lat], idx) => {
            const x = ((180 + lon) / 360) * canvas.width;
            const y = ((90 - lat) / 180) * canvas.height;
            if (idx === 0) ctx.moveTo(x, y);
            else ctx.lineTo(x, y);
          });
          ctx.closePath();
          ctx.stroke();
        });
      });
    }
  });

  return new THREE.CanvasTexture(canvas);
}

// ------------------ 初始化地球 ------------------
async function initEarth() {
  const loader = new THREE.TextureLoader();

  // 加载底图和高度图
  const [earthTexture, heightTexture] = await Promise.all([
    loader.loadAsync('/earth/2_no_clouds_8k.jpg'),
    loader.loadAsync('/earth/earthbump1k.jpg')
  ]);

  // 加载 GeoJSON
  const response = await fetch("/earth/china.json");
  const geojson = await response.json();

  // 创建叠加纹理
  const borderTexture = createBorderTexture(geojson, earthTexture.image);

  const material = new THREE.ShaderMaterial({
    uniforms: {
      earthTexture: { value: borderTexture },
      heightTexture: { value: heightTexture },
      displacementScale: { value: 0.1 }
    },
    vertexShader: `
      uniform sampler2D heightTexture;
      uniform float displacementScale;
      varying vec2 vUv;
      void main() {
        vUv = uv;
        float height = texture2D(heightTexture, uv).r;
        vec3 newPosition = position + normal * height * displacementScale;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(newPosition, 1.0);
      }
    `,
    fragmentShader: `
      uniform sampler2D earthTexture;
      varying vec2 vUv;
      void main() {
        vec3 color = texture2D(earthTexture, vUv).rgb;
        gl_FragColor = vec4(color, 1.0);
      }
    `
  });

  const geometry = new THREE.SphereGeometry(1, 128, 128);
  earth = new THREE.Mesh(geometry, material);

  group = new THREE.Group();
  group.add(earth);
  scene.add(group);

  loading.value = false; // 🌟 纹理和数据加载完成，关闭 loading
}

// ------------------ 初始化控制器 ------------------
function initControls() {
  controls = new OrbitControls(camera, renderer.domElement);
  controls.autoRotate = false;
  controls.enableDamping = true;
  controls.dampingFactor = 0.08;
  controls.enableRotate = true;
  controls.enableZoom = true;
  controls.enablePan = false;
  controls.minPolarAngle = 0.1;
  controls.maxPolarAngle = Math.PI - 0.1;
  controls.minDistance = 1.2;
  controls.maxDistance = 10;
  controls.target.copy(new THREE.Vector3(0, 0, 0));
  controls.update();
}

// ------------------ 初始化场景 ------------------
async function initScene() {
  const canvas = canvasRef.value;
  const width = canvas.clientWidth;
  const height = canvas.clientHeight;

  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 1000);
  camera.position.z = 3;

  renderer = new THREE.WebGLRenderer({ antialias: true, canvas });
  renderer.setSize(width, height);

  await initEarth();
  initControls();
}

// ------------------ 动画循环 ------------------
function animate() {
  requestAnimationFrame(animate);
  if (rotateStatus.value) {
    group.rotation.y += 0.002;
  } else {
    controls.update();
  }
  renderer.render(scene, camera);
}

onMounted(async () => {
  await initScene();
  animate();
});

onBeforeUnmount(() => {
  if (renderer) renderer.dispose();
});
</script>

<template>
  <NuxtLayout>
    <!-- 控制按钮 -->
    <div class="absolute z-10 space-x-2 p-4">
      <UButton color="primary" variant="ghost" @click="() => { rotateStatus = false }" :disabled="!rotateStatus"
        label="暂停旋转" size="lg" />
      <UButton color="primary" variant="ghost" @click="() => { rotateStatus = true }" :disabled="rotateStatus"
        label="开始旋转" size="lg" />
    </div>

    <!-- 🌟 Loading 状态 -->
    <div v-if="loading" class="flex items-center justify-center h-screen absolute top-0 left-0 right-0 bottom-0 z-100">
      <UProgress indeterminate color="primary" class="w-1/2" />
      <span class="ml-3 text-primary">地球加载中，请稍候...</span>
    </div>

    <!-- 地球渲染 -->
    <canvas ref="canvasRef" style="width:100%; height:100vh; display:block;"></canvas>
  </NuxtLayout>
</template>
