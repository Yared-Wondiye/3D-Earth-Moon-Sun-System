<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Habesha Calendar • 3D Earth-Moon-Sun System</title>

<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    overflow: hidden;
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: #000000;
  }

  #info-panel {
    position: fixed;
    bottom: 20px;
    left: 20px;
    right: 20px;
    background: rgba(0,0,0,0.75);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 15px 20px;
    z-index: 100;
    border: 1px solid rgba(255,215,0,0.3);
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    font-family: monospace;
    pointer-events: none;
  }

  .title {
    color: #FFD700;
    font-size: 1.2rem;
    font-weight: bold;
  }

  .stats {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
  }

  .stat {
    background: rgba(0,0,0,0.5);
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 0.8rem;
    color: #FFD700;
  }

  .controls-hint {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: rgba(0,0,0,0.5);
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 0.7rem;
    color: #aaa;
    z-index: 100;
    pointer-events: none;
  }

  @media (max-width: 700px) {
    #info-panel { flex-direction: column; text-align: center; }
    .title { font-size: 1rem; }
    .stat { font-size: 0.7rem; }
  }
</style>
</head>
<body>

<div id="info-panel">
  <div class="title">🌍 ፀሐይ • ምድር • ጨረቃ | Real-time 3D Orrery</div>
  <div class="stats">
    <div class="stat">🌍 Earth Orbit: <span id="orbit-deg">0</span>°</div>
    <div class="stat">🌙 Moon Phase: <span id="moon-phase">0</span>%</div>
    <div class="stat">📅 Day of Year: <span id="day-of-year">0</span></div>
  </div>
</div>
<div class="controls-hint">🖱️ Drag to rotate | Scroll to zoom</div>

<script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
      "three/addons/": "https://unpkg.com/three@0.128.0/examples/jsm/"
    }
  }
</script>

<script type="module">
  import * as THREE from 'three';
  import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
  import { CSS2DRenderer, CSS2DObject } from 'three/addons/renderers/CSS2DRenderer.js';

  // --- Setup Scene ---
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x020210);
  scene.fog = new THREE.FogExp2(0x020210, 0.0005);

  // --- Camera - Positioned for BEST VIEW of Earth ---
  const camera = new THREE.PerspectiveCamera(35, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.set(8, 5, 12);
  camera.lookAt(5, 0, 0);

  // --- Renderers ---
  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  renderer.setPixelRatio(window.devicePixelRatio);
  document.body.appendChild(renderer.domElement);

  // CSS2D Renderer for labels
  const labelRenderer = new CSS2DRenderer();
  labelRenderer.setSize(window.innerWidth, window.innerHeight);
  labelRenderer.domElement.style.position = 'absolute';
  labelRenderer.domElement.style.top = '0px';
  labelRenderer.domElement.style.left = '0px';
  labelRenderer.domElement.style.pointerEvents = 'none';
  document.body.appendChild(labelRenderer.domElement);

  // --- Controls ---
  const controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.05;
  controls.autoRotate = false;
  controls.enableZoom = true;
  controls.zoomSpeed = 1.5;
  controls.rotateSpeed = 1.0;
  controls.target.set(5, 0, 0);

  // --- Lighting ---
  // Ambient light
  const ambientLight = new THREE.AmbientLight(0x111122);
  scene.add(ambientLight);
  
  // Sun Light (positioned at Sun center)
  const sunLight = new THREE.PointLight(0xffaa66, 1.8, 30);
  sunLight.position.set(0, 0, 0);
  sunLight.castShadow = true;
  sunLight.shadow.mapSize.width = 1024;
  sunLight.shadow.mapSize.height = 1024;
  scene.add(sunLight);
  
  // Fill light
  const fillLight = new THREE.DirectionalLight(0x5577aa, 0.3);
  fillLight.position.set(2, 3, 4);
  scene.add(fillLight);
  
  // Back rim light
  const rimLight = new THREE.DirectionalLight(0xffaa88, 0.2);
  rimLight.position.set(-2, 1, -3);
  scene.add(rimLight);

  // --- Starfield (Static, not moving - so you don't see "things moving") ---
  const starCount = 3000;
  const starGeometry = new THREE.BufferGeometry();
  const starPositions = new Float32Array(starCount * 3);
  for (let i = 0; i < starCount; i++) {
    starPositions[i*3] = (Math.random() - 0.5) * 400;
    starPositions[i*3+1] = (Math.random() - 0.5) * 300;
    starPositions[i*3+2] = (Math.random() - 0.5) * 200 - 80;
  }
  starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
  const starMaterial = new THREE.PointsMaterial({ color: 0xffffff, size: 0.12, transparent: true, opacity: 0.7 });
  const stars = new THREE.Points(starGeometry, starMaterial);
  scene.add(stars);

  // --- THE SUN (smaller to keep scale reasonable) ---
  const sunGeometry = new THREE.SphereGeometry(0.9, 64, 64);
  const sunMaterial = new THREE.MeshStandardMaterial({
    color: 0xffaa55,
    emissive: 0xff4411,
    emissiveIntensity: 0.7,
    metalness: 0.1,
    roughness: 0.3
  });
  const sunMesh = new THREE.Mesh(sunGeometry, sunMaterial);
  sunMesh.position.set(0, 0, 0);
  sunMesh.castShadow = false;
  scene.add(sunMesh);
  
  // Sun glow
  const sunGlowGeometry = new THREE.SphereGeometry(1.05, 32, 32);
  const sunGlowMaterial = new THREE.MeshBasicMaterial({
    color: 0xff8844,
    transparent: true,
    opacity: 0.2,
    side: THREE.BackSide
  });
  const sunGlow = new THREE.Mesh(sunGlowGeometry, sunGlowMaterial);
  scene.add(sunGlow);
  
  // Sun label
  const sunDiv = document.createElement('div');
  sunDiv.textContent = '☀️ SUN';
  sunDiv.style.color = '#ffaa66';
  sunDiv.style.fontSize = '14px';
  sunDiv.style.fontWeight = 'bold';
  sunDiv.style.textShadow = '0 0 10px orange';
  sunDiv.style.background = 'rgba(0,0,0,0.4)';
  sunDiv.style.padding = '2px 10px';
  sunDiv.style.borderRadius = '20px';
  const sunLabel = new CSS2DObject(sunDiv);
  sunLabel.position.set(0, 1.2, 0);
  scene.add(sunLabel);

  // --- EARTH (larger, more visible) ---
  const earthGeometry = new THREE.SphereGeometry(0.55, 128, 128);
  const textureLoader = new THREE.TextureLoader();
  
  const earthMap = textureLoader.load('https://threejs.org/examples/textures/planets/earth_atmos_2048.jpg');
  const earthSpecularMap = textureLoader.load('https://threejs.org/examples/textures/planets/earth_specular_2048.jpg');
  const earthNormalMap = textureLoader.load('https://threejs.org/examples/textures/planets/earth_normal_2048.jpg');
  const cloudMap = textureLoader.load('https://threejs.org/examples/textures/planets/earth_clouds_1024.png');
  
  const earthMaterial = new THREE.MeshPhongMaterial({
    map: earthMap,
    specularMap: earthSpecularMap,
    specular: new THREE.Color('grey'),
    shininess: 5,
    normalMap: earthNormalMap
  });
  
  const earthMesh = new THREE.Mesh(earthGeometry, earthMaterial);
  earthMesh.castShadow = true;
  
  // Clouds layer
  const cloudGeometry = new THREE.SphereGeometry(0.555, 128, 128);
  const cloudMaterial = new THREE.MeshPhongMaterial({
    map: cloudMap,
    transparent: true,
    opacity: 0.12,
    blending: THREE.AdditiveBlending
  });
  const clouds = new THREE.Mesh(cloudGeometry, cloudMaterial);
  earthMesh.add(clouds);
  
  scene.add(earthMesh);
  
  // Earth label
  const earthDiv = document.createElement('div');
  earthDiv.textContent = '🌍 EARTH • 23.5° Axial Tilt';
  earthDiv.style.color = '#88aaff';
  earthDiv.style.fontSize = '11px';
  earthDiv.style.background = 'rgba(0,0,0,0.5)';
  earthDiv.style.padding = '2px 8px';
  earthDiv.style.borderRadius = '20px';
  const earthLabel = new CSS2DObject(earthDiv);
  earthMesh.add(earthLabel);
  earthLabel.position.set(0, 0.9, 0);
  
  // Earth orbit ring (visible path)
  const orbitPoints = [];
  const orbitRadius = 4.2;
  for (let i = 0; i <= 360; i++) {
    const angle = (i / 360) * Math.PI * 2;
    orbitPoints.push(new THREE.Vector3(orbitRadius * Math.cos(angle), 0, orbitRadius * Math.sin(angle)));
  }
  const orbitGeometry = new THREE.BufferGeometry().setFromPoints(orbitPoints);
  const orbitMaterial = new THREE.LineBasicMaterial({ color: 0x4488aa, transparent: true, opacity: 0.35 });
  const earthOrbit = new THREE.LineLoop(orbitGeometry, orbitMaterial);
  scene.add(earthOrbit);

  // --- THE MOON (clearly visible, good size) ---
  const moonGeometry = new THREE.SphereGeometry(0.16, 64, 64);
  
  // Create crater texture
  const moonCanvas = document.createElement('canvas');
  moonCanvas.width = 512;
  moonCanvas.height = 512;
  const moonCtx = moonCanvas.getContext('2d');
  moonCtx.fillStyle = '#b8b8c8';
  moonCtx.fillRect(0, 0, 512, 512);
  for (let i = 0; i < 400; i++) {
    moonCtx.beginPath();
    const x = Math.random() * 512;
    const y = Math.random() * 512;
    const r = 4 + Math.random() * 15;
    moonCtx.arc(x, y, r, 0, Math.PI * 2);
    moonCtx.fillStyle = `rgba(70, 65, 55, ${0.3 + Math.random() * 0.5})`;
    moonCtx.fill();
    if (Math.random() > 0.8) {
      moonCtx.beginPath();
      moonCtx.arc(x - r * 0.3, y - r * 0.3, r * 0.25, 0, Math.PI * 2);
      moonCtx.fillStyle = `rgba(45, 40, 35, 0.9)`;
      moonCtx.fill();
    }
  }
  const moonTexture = new THREE.CanvasTexture(moonCanvas);
  
  const moonMaterial = new THREE.MeshStandardMaterial({
    map: moonTexture,
    color: 0xccccdd,
    roughness: 0.85,
    metalness: 0.05
  });
  const moonMesh = new THREE.Mesh(moonGeometry, moonMaterial);
  moonMesh.castShadow = true;
  scene.add(moonMesh);
  
  // Moon label
  const moonDiv = document.createElement('div');
  moonDiv.textContent = '🌙 MOON';
  moonDiv.style.color = '#ccccdd';
  moonDiv.style.fontSize = '10px';
  moonDiv.style.background = 'rgba(0,0,0,0.4)';
  moonDiv.style.padding = '1px 6px';
  moonDiv.style.borderRadius = '15px';
  const moonLabel = new CSS2DObject(moonDiv);
  moonMesh.add(moonLabel);
  moonLabel.position.set(0, 0.3, 0);
  
  // Moon orbit ring (around Earth)
  const moonOrbitPoints = [];
  const moonOrbitRadius = 1.05;
  for (let i = 0; i <= 360; i++) {
    const angle = (i / 360) * Math.PI * 2;
    moonOrbitPoints.push(new THREE.Vector3(moonOrbitRadius * Math.cos(angle), 0, moonOrbitRadius * Math.sin(angle)));
  }
  const moonOrbitGeometry = new THREE.BufferGeometry().setFromPoints(moonOrbitPoints);
  const moonOrbitMaterial = new THREE.LineBasicMaterial({ color: 0x88aaff, transparent: true, opacity: 0.25 });
  const moonOrbitLine = new THREE.LineLoop(moonOrbitGeometry, moonOrbitMaterial);
  scene.add(moonOrbitLine);

  // --- Animation State ---
  let earthAngle = 0;
  let moonAngle = 0;
  let earthRotationAngle = 0;
  let cloudRotationAngle = 0;

  function animate() {
    requestAnimationFrame(animate);
    
    const now = new Date();
    const startOfYear = new Date(now.getFullYear(), 0, 0);
    const dayOfYear = (now - startOfYear) / 86400000;
    const yearProgress = dayOfYear / 365.25;
    
    // Earth orbit angle (0 to 2π over 1 year)
    earthAngle = yearProgress * Math.PI * 2;
    
    // Moon orbit angle (13.37 cycles per year)
    moonAngle = (yearProgress * 13.37) * Math.PI * 2;
    
    // Earth rotation
    const secondsInDay = now.getHours() * 3600 + now.getMinutes() * 60 + now.getSeconds();
    earthRotationAngle = (secondsInDay / 86400) * Math.PI * 2;
    cloudRotationAngle = earthRotationAngle * 0.98;
    
    // Position Earth orbiting Sun
    const earthX = orbitRadius * Math.cos(earthAngle);
    const earthZ = orbitRadius * Math.sin(earthAngle);
    earthMesh.position.set(earthX, 0, earthZ);
    
    // Position Moon orbiting Earth
    const moonOffsetX = moonOrbitRadius * Math.cos(moonAngle);
    const moonOffsetZ = moonOrbitRadius * Math.sin(moonAngle);
    moonMesh.position.set(earthX + moonOffsetX, 0, earthZ + moonOffsetZ);
    
    // Earth axial tilt (23.5 degrees = 0.41 radians)
    earthMesh.rotation.x = 0.41;
    earthMesh.rotation.y = earthRotationAngle;
    
    // Rotate clouds
    if (earthMesh.children[0]) {
      earthMesh.children[0].rotation.y = cloudRotationAngle;
    }
    
    // Moon tidally locked (always faces Earth)
    const moonToEarthDir = Math.atan2(-moonOffsetX, -moonOffsetZ);
    moonMesh.rotation.y = moonToEarthDir;
    
    // Update UI
    document.getElementById('orbit-deg').textContent = Math.floor(earthAngle * 57.3);
    const moonPhaseValue = (1 + Math.cos(moonAngle - earthAngle)) / 2;
    document.getElementById('moon-phase').textContent = Math.floor(moonPhaseValue * 100);
    document.getElementById('day-of-year').textContent = Math.floor(dayOfYear) + 1;
    
    // Pulsing sun effect
    const intensity = 1.2 + Math.sin(Date.now() * 0.002) * 0.15;
    sunLight.intensity = intensity;
    sunGlowMaterial.opacity = 0.15 + Math.sin(Date.now() * 0.003) * 0.05;
    
    // Update controls and render
    controls.update();
    renderer.render(scene, camera);
    labelRenderer.render(scene, camera);
  }
  
  // Handle resize
  window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
    labelRenderer.setSize(window.innerWidth, window.innerHeight);
  });
  
  animate();
  
  console.log('3D Orrery initialized - Earth and Moon clearly visible');
</script>
</body>
</html>
