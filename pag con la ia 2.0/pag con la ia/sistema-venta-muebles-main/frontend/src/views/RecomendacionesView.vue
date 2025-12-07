<script setup>
import { ref, reactive, onMounted, watch } from 'vue'
import { nextTick } from 'vue'
import { useRouter } from 'vue-router'
import { useToast } from 'vue-toastification'
import api from '@/services/api'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { useAuthStore } from '@/stores/auth'

const router = useRouter()
const toast = useToast()
const authStore = useAuthStore()

// Estado del formulario
const form = reactive({
  tipoEspacio: '',
  dimensiones: {
    largo: null,
    ancho: null,
    altura: null,
  },
  estilo: '',
  presupuesto: '',
  colores: [],
  materiales: [],
  descripcion: '',
  especificaciones: {
    puertas: 0,
    cajones: 0,
    bisagra: 'estandar',
    corredera: 'simple',
    acabado: 'mate',
  },
  presupuestoMaximo: null,
})

// Estado de la UI
const isGenerating = ref(false)
const isSaving = ref(false)
const isLoadingHistory = ref(true)

// Errores
const errors = reactive({
  tipoEspacio: '',
  estilo: '',
  presupuesto: '',
  general: '',
})

// Datos
const currentRecommendation = ref(null)
const recommendationHistory = ref([])

// Opciones disponibles
const coloresDisponibles = [
  { value: 'blanco', label: 'Blanco', hex: '#FFFFFF' },
  { value: 'negro', label: 'Negro', hex: '#000000' },
  { value: 'gris', label: 'Gris', hex: '#6B7280' },
  { value: 'beige', label: 'Beige', hex: '#F5F5DC' },
  { value: 'marron', label: 'Marrón', hex: '#8B4513' },
  { value: 'azul', label: 'Azul', hex: '#3B82F6' },
  { value: 'verde', label: 'Verde', hex: '#10B981' },
  { value: 'rojo', label: 'Rojo', hex: '#EF4444' },
]

const materialesDisponibles = [
  'Madera',
  'Metal',
  'Vidrio',
  'Cuero',
  'Tela',
  'Plástico',
  'Mármol',
  'Cerámica',
]

// Opciones de herrajes y acabado
const opcionesBisagra = [
  { value: 'estandar', label: 'Estándar' },
  { value: 'cierre_suave', label: 'Cierre suave' },
  { value: 'oculta', label: 'Oculta' },
]
const opcionesCorredera = [
  { value: 'simple', label: 'Simple' },
  { value: 'telescopica', label: 'Telescópica' },
  { value: 'cierre_suave', label: 'Cierre suave' },
]
const opcionesAcabado = [
  { value: 'mate', label: 'Mate' },
  { value: 'brillante', label: 'Brillante' },
  { value: 'texturizado', label: 'Texturizado' },
]

// Validar formulario
const validateForm = () => {
  // Limpiar errores
  Object.keys(errors).forEach(key => {
    errors[key] = ''
  })

  let isValid = true

  if (!form.tipoEspacio) {
    errors.tipoEspacio = 'El tipo de espacio es requerido'
    isValid = false
  }

  if (!form.estilo) {
    errors.estilo = 'El estilo es requerido'
    isValid = false
  }

  if (!form.presupuesto) {
    errors.presupuesto = 'El presupuesto es requerido'
    isValid = false
  }

  // Validaciones para nuevos campos
  const p = Number(form.especificaciones.puertas || 0)
  const c = Number(form.especificaciones.cajones || 0)
  if (p < 0 || c < 0) {
    errors.general = 'Puertas y cajones deben ser números positivos'
    isValid = false
  }

  return isValid
}

// Generar recomendación
// Adaptar datos del formulario al endpoint /recomendaciones/generar
const mapFormToIARequest = () => {
  const dimensiones = {
    largo: Number(form.dimensiones.largo || 0),
    ancho: Number(form.dimensiones.ancho || 0),
    altura: Number(form.dimensiones.altura || 0),
  }

  // Estilo tal cual selecciona el usuario (minúsculas como opciones)
  const estilo = (form.estilo || '').trim()

  // Presupuesto etiqueta (bajo|medio|alto|premium)
  const presupuesto = form.presupuesto || ''

  // Usar arreglos como espera el backend
  const colores =
    form.colores && form.colores.length > 0 ? form.colores : ['blanco']
  const materiales =
    form.materiales && form.materiales.length > 0 ? form.materiales : ['Madera']

  return {
    tipoEspacio: form.tipoEspacio || '',
    dimensiones,
    estilo,
    presupuesto,
    colores,
    materiales,
    descripcion: form.descripcion || '',
    especificaciones: {
      puertas: Number(form.especificaciones.puertas || 0),
      cajones: Number(form.especificaciones.cajones || 0),
      bisagra: form.especificaciones.bisagra || 'estandar',
      corredera: form.especificaciones.corredera || 'simple',
      acabado: form.especificaciones.acabado || 'mate',
    },
    presupuesto_maximo: form.presupuestoMaximo
      ? Number(form.presupuestoMaximo)
      : null,
  }
}

const generateRecommendation = async () => {
  if (!validateForm()) {
    return
  }

  isGenerating.value = true
  errors.general = ''

  try {
    const payload = mapFormToIARequest()
    const response = await api.post('/recomendaciones/generar', payload)
    currentRecommendation.value = response.data

    // Intentar generar un modelo 3D externo (GLTF) si hay proveedor disponible
    const materialPrimario =
      payload.materiales && payload.materiales[0]
        ? payload.materiales[0]
        : 'Madera'
    const colorPrimario =
      payload.colores && payload.colores[0] ? payload.colores[0] : 'Blanco'
    const medidasCm = {
      largo: Number(payload.dimensiones.largo || 0) * 100,
      ancho: Number(payload.dimensiones.ancho || 0) * 100,
      alto: Number(payload.dimensiones.altura || 0) * 100,
      unidad: 'cm',
    }
    const modeloPayload = {
      tipoEspacio: payload.tipoEspacio,
      medidas: medidasCm,
      material: materialPrimario,
      color: colorPrimario,
      estilo: payload.estilo,
      especificaciones: payload.especificaciones,
      presupuesto_maximo: payload.presupuesto_maximo || null,
      descripcion: payload.descripcion || '',
    }
    try {
      const modeloResp = await api.post('/modelos/generar', modeloPayload)
      if (
        modeloResp.data?.success &&
        modeloResp.data?.modelo_3d?.tipo === 'gltf_url'
      ) {
        currentRecommendation.value.modelo_3d = modeloResp.data.modelo_3d
      }
    } catch (e) {
      // Si no hay proveedor externo o falla, seguimos con el modelo paramétrico de la recomendación
      console.warn('Generación GLTF externa no disponible:', e?.message || e)
    }
    // Asegurar que el contenedor exista antes de inicializar Three.js
    await nextTick()
    if (currentRecommendation.value?.modelo_3d) {
      initThreeViewer(currentRecommendation.value.modelo_3d)
    }
    toast.success('¡Recomendación generada exitosamente!')

    // Recargar historial
    // loadRecommendationHistory() // Deshabilitado temporalmente hasta alinear endpoints
  } catch (error) {
    console.error('Error generando recomendación:', error)

    if (error.response?.status === 422) {
      const serverErrors = error.response.data.errors || {}
      Object.keys(serverErrors).forEach(field => {
        if (errors.hasOwnProperty(field)) {
          errors[field] = Array.isArray(serverErrors[field])
            ? serverErrors[field][0]
            : serverErrors[field]
        }
      })
    } else {
      errors.general =
        'Error al generar la recomendación. Por favor, inténtalo de nuevo.'
    }
  } finally {
    isGenerating.value = false
  }
}

// Guardar recomendación
const saveRecommendation = async () => {
  if (!currentRecommendation.value) return

  isSaving.value = true

  try {
    await api.post('/recomendaciones/guardar', {
      recomendacion_id: currentRecommendation.value.id,
    })
    toast.success('Recomendación guardada exitosamente')
    loadRecommendationHistory()
  } catch (error) {
    console.error('Error guardando recomendación:', error)
    toast.error('Error al guardar la recomendación')
  } finally {
    isSaving.value = false
  }
}

// Crear pedido
const createOrder = () => {
  if (!currentRecommendation.value) return

  router.push({
    name: 'NuevoPedido',
    query: { recomendacion_id: currentRecommendation.value.id },
  })
}

// Compartir recomendación
const shareRecommendation = async () => {
  if (!currentRecommendation.value) return

  try {
    if (navigator.share) {
      await navigator.share({
        title: currentRecommendation.value.titulo,
        text: currentRecommendation.value.descripcion,
        url: window.location.href,
      })
    } else {
      // Fallback: copiar al portapapeles
      await navigator.clipboard.writeText(window.location.href)
      toast.success('Enlace copiado al portapapeles')
    }
  } catch (error) {
    console.error('Error compartiendo:', error)
    toast.error('Error al compartir la recomendación')
  }
}

// Cargar historial de recomendaciones
const loadRecommendationHistory = async () => {
  try {
    isLoadingHistory.value = true
    const response = await api.get('/recomendaciones')
    recommendationHistory.value = response.data.data || response.data
  } catch (error) {
    console.error('Error cargando historial:', error)
    if (error.response?.status === 401 || error.response?.status === 403) {
      // No mostrar error rojo si no hay sesión; dar aviso informativo
      toast.info('Inicia sesión para ver tu historial de recomendaciones')
    } else {
      toast.error('Error al cargar el historial de recomendaciones')
    }
  } finally {
    isLoadingHistory.value = false
  }
}

// Cargar recomendación específica
const loadRecommendation = async recommendation => {
  try {
    const response = await api.get(`/recomendaciones/${recommendation.id}`)
    currentRecommendation.value = response.data
    // Inicializar el visor 3D tras renderizar el contenedor
    await nextTick()
    if (currentRecommendation.value?.modelo_3d) {
      initThreeViewer(currentRecommendation.value.modelo_3d)
    }
  } catch (error) {
    console.error('Error cargando recomendación:', error)
    toast.error('Error al cargar la recomendación')
  }
}

// Eliminar recomendación
const deleteRecommendation = async id => {
  if (!confirm('¿Estás seguro de que quieres eliminar esta recomendación?')) {
    return
  }

  try {
    await api.delete(`/recomendaciones/${id}`)
    toast.success('Recomendación eliminada')
    loadRecommendationHistory()

    // Si es la recomendación actual, limpiarla
    if (currentRecommendation.value?.id === id) {
      currentRecommendation.value = null
    }
  } catch (error) {
    console.error('Error eliminando recomendación:', error)
    toast.error('Error al eliminar la recomendación')
  }
}

// Ir a producto
const goToProduct = productId => {
  router.push(`/catalogo/${productId}`)
}

// Formatear precio
const formatPrice = price => {
  return new Intl.NumberFormat('es-ES', {
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(price)
}

// Formatear fecha
const formatDate = dateString => {
  const date = new Date(dateString)
  return date.toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })
}

// Cargar datos al montar
onMounted(() => {
  // Cargar historial solo si el usuario está autenticado
  if (authStore.isAuthenticated) {
    loadRecommendationHistory()
  } else {
    isLoadingHistory.value = false
  }
})

// --- THREE.JS VIEWER ---
const threeContainer = ref(null)
let renderer, scene, camera, cube
let meshes = []

const disposeThree = () => {
  if (renderer) {
    renderer.dispose()
    renderer = null
  }
  // Limpiar geometrías y materiales
  if (scene) {
    meshes.forEach(m => {
      if (m.geometry) m.geometry.dispose()
      if (m.material) m.material.dispose()
      scene.remove(m)
    })
    meshes = []
    // Eliminar cualquier hijo restante
    while (scene.children?.length) {
      scene.remove(scene.children[0])
    }
  }
  scene = null
  camera = null
  cube = null
}

const initThreeViewer = modelo3d => {
  if (!threeContainer.value || !modelo3d) return

  // Limpiar instancia previa
  disposeThree()

  const width = threeContainer.value.clientWidth || 600
  const height = threeContainer.value.clientHeight || 300

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(60, width / height, 0.1, 100)
  camera.position.set(2, 2, 3)
  // Asegurar que la cámara apunte al origen donde colocamos las geometrías
  camera.lookAt(new THREE.Vector3(0, 0, 0))

  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.setClearColor(0xf8fafc, 1) // fondo claro para contraste con grid
  threeContainer.value.innerHTML = ''
  threeContainer.value.appendChild(renderer.domElement)

  const dims = modelo3d.dimensiones_cm || {}
  const sx = Math.max(0.01, (dims.largo_cm || 50) / 100)
  const sy = Math.max(0.01, (dims.alto_cm || 50) / 100)
  const sz = Math.max(0.01, (dims.ancho_cm || 50) / 100)

  // Si viene un modelo externo GLTF, cargarlo y salir
  const isGLTF =
    modelo3d.tipo === 'gltf_url' && (modelo3d.gltf_url || modelo3d.url)
  if (isGLTF) {
    const loader = new GLTFLoader()
    const url = modelo3d.gltf_url || modelo3d.url
    loader.load(
      url,
      gltf => {
        const root = gltf.scene || gltf.scenes?.[0]
        if (root) {
          scene.add(root)
          meshes.push(root)
        }
        const ambient = new THREE.AmbientLight(0xffffff, 0.6)
        scene.add(ambient)
        const directional = new THREE.DirectionalLight(0xffffff, 0.8)
        directional.position.set(5, 10, 7)
        scene.add(directional)
        renderer.render(scene, camera)
      },
      undefined,
      err => {
        console.error('Error cargando GLTF:', err)
        // Fallback: render simple box con dimensiones
        const geometry = new THREE.BoxGeometry(sx, sy, sz)
        const material = new THREE.MeshStandardMaterial({
          color: modelo3d.color_hex || '#888888',
        })
        const box = new THREE.Mesh(geometry, material)
        scene.add(box)
        meshes.push(box)
        const ambient = new THREE.AmbientLight(0xffffff, 0.6)
        scene.add(ambient)
        const directional = new THREE.DirectionalLight(0xffffff, 0.8)
        directional.position.set(5, 10, 7)
        scene.add(directional)
        renderer.render(scene, camera)
      }
    )
    return
  }

  // Utilidad: crear mesh según tipo de componente
  const createMeshForComponent = (cmp, defaultColor) => {
    const mw = Math.max(0.01, (cmp.ancho_cm || 60) / 100)
    const mh = Math.max(0.01, (cmp.alto_cm || 90) / 100)
    const md = Math.max(0.01, (cmp.fondo_cm || 60) / 100)
    const color = cmp.color_hex || defaultColor || '#888888'
    let geometry
    let material

    if (cmp.tipo === 'barra_colgar') {
      // Cilindro horizontal
      const radius = Math.max(0.005, md / 2)
      geometry = new THREE.CylinderGeometry(radius, radius, mw, 16)
      material = new THREE.MeshStandardMaterial({
        color,
        metalness: 0.8,
        roughness: 0.2,
      })
      const mesh = new THREE.Mesh(geometry, material)
      // Rotar para que quede horizontal (eje X)
      mesh.rotation.z = Math.PI / 2
      return mesh
    }

    // Puerta fina, repisa fina: box con profundidad/alto delgados
    if (cmp.tipo === 'puerta') {
      geometry = new THREE.BoxGeometry(mw, mh, Math.min(md, 0.04))
    } else if (cmp.tipo === 'repisa') {
      geometry = new THREE.BoxGeometry(mw, Math.min(mh, 0.03), md)
    } else if (
      cmp.tipo === 'panel_lateral_izquierdo' ||
      cmp.tipo === 'panel_lateral_derecho' ||
      cmp.tipo === 'divisor_central'
    ) {
      geometry = new THREE.BoxGeometry(Math.min(mw, 0.05), mh, md)
    } else {
      // cajón y otros por defecto
      geometry = new THREE.BoxGeometry(mw, mh, md)
    }
    material = new THREE.MeshStandardMaterial({ color })
    return new THREE.Mesh(geometry, material)
  }

  // Soporte para sets de cocina con múltiples módulos
  if (
    modelo3d.tipo === 'kitchen_set' &&
    Array.isArray(modelo3d.modules) &&
    modelo3d.modules.length
  ) {
    const defaultColor = modelo3d.color_hex || '#888888'
    modelo3d.modules.forEach(mod => {
      const mw = Math.max(0.01, (mod.ancho_cm || 60) / 100)
      const mh = Math.max(0.01, (mod.alto_cm || 90) / 100)
      const md = Math.max(0.01, (mod.fondo_cm || 60) / 100)
      const geometry = new THREE.BoxGeometry(mw, mh, md)
      const mesh = new THREE.Mesh(
        geometry,
        new THREE.MeshStandardMaterial({ color: mod.color_hex || defaultColor })
      )
      const px = (mod.posicion_cm?.x || 0) / 100
      const py = (mod.posicion_cm?.y || mh / 2) / 100
      const pz = (mod.posicion_cm?.z || 0) / 100
      mesh.position.set(px - sx / 2, py - sy / 2, pz)
      scene.add(mesh)
      meshes.push(mesh)
    })

    // Renderizar componentes adicionales del conjunto (puertas/cajones)
    if (Array.isArray(modelo3d.components)) {
      modelo3d.components.forEach(cmp => {
        const mesh = createMeshForComponent(cmp, defaultColor)
        const px = (cmp.posicion_cm?.x || 0) / 100
        const py = (cmp.posicion_cm?.y || 0) / 100
        const pz = (cmp.posicion_cm?.z || 0) / 100
        mesh.position.set(px - sx / 2, py - sy / 2, pz)
        scene.add(mesh)
        meshes.push(mesh)
      })
    }
  } else if (
    modelo3d.tipo === 'component_set' &&
    Array.isArray(modelo3d.components) &&
    modelo3d.components.length
  ) {
    const defaultColor = modelo3d.color_hex || '#888888'
    modelo3d.components.forEach(cmp => {
      const mesh = createMeshForComponent(cmp, defaultColor)
      const px = (cmp.posicion_cm?.x || 0) / 100
      const py = (cmp.posicion_cm?.y || 0) / 100
      const pz = (cmp.posicion_cm?.z || 0) / 100
      mesh.position.set(px - sx / 2, py - sy / 2, pz)
      scene.add(mesh)
      meshes.push(mesh)
    })
  } else {
    const geometry = new THREE.BoxGeometry(sx, sy, sz)
    const material = new THREE.MeshStandardMaterial({
      color: modelo3d.color_hex || '#888888',
    })
    cube = new THREE.Mesh(geometry, material)
    scene.add(cube)
    meshes.push(cube)
  }

  const ambient = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambient)
  const directional = new THREE.DirectionalLight(0xffffff, 0.8)
  directional.position.set(5, 10, 7)
  scene.add(directional)

  const grid = new THREE.GridHelper(4, 8)
  scene.add(grid)

  const animate = () => {
    if (!renderer) return
    // Animar suavemente todos los meshes
    meshes.forEach(m => {
      m.rotation.y += 0.01
    })
    renderer.render(scene, camera)
    requestAnimationFrame(animate)
  }

  animate()

  // Redimensionar el lienzo al tamaño del contenedor
  const onResize = () => {
    if (!threeContainer.value || !renderer || !camera) return
    const w = threeContainer.value.clientWidth || width
    const h = threeContainer.value.clientHeight || height
    renderer.setSize(w, h)
    camera.aspect = w / h
    camera.updateProjectionMatrix()
  }
  window.addEventListener('resize', onResize)
}

watch(
  () => currentRecommendation.value?.modelo_3d,
  modelo => {
    if (modelo) {
      // Ejecutar tras el ciclo de render para asegurar que el ref exista
      nextTick(() => initThreeViewer(modelo))
    } else {
      disposeThree()
    }
  },
  { flush: 'post' }
)
</script>

<template>
  <div class="container-custom section-padding">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-gray-900">Recomendaciones de IA</h1>
      <p class="mt-2 text-gray-600">
        Obtén recomendaciones personalizadas de muebles basadas en tus
        necesidades y preferencias
      </p>
    </div>

    <!-- Formulario de recomendación -->
    <div class="card mb-8">
      <div class="card-header">
        <h2 class="text-xl font-semibold text-gray-900">Nueva Recomendación</h2>
        <p class="text-sm text-gray-600 mt-1">
          Describe tus necesidades y preferencias para obtener recomendaciones
          personalizadas
        </p>
      </div>

      <div class="card-body">
        <form
class="space-y-6" @submit.prevent="generateRecommendation"
>
          <!-- Tipo de espacio -->
          <div class="form-group">
            <label
for="tipoEspacio" class="input-label"
>
              Tipo de espacio *
            </label>
            <select
              id="tipoEspacio"
              v-model="form.tipoEspacio"
              required
              class="form-select"
              :class="{
                'border-red-300 focus:ring-red-500': errors.tipoEspacio,
              }"
            >
              <option value="">Selecciona el tipo de espacio</option>
              <option value="cocina">Cocina</option>
              <option value="closet">Closet</option>
            </select>
            <p
v-if="errors.tipoEspacio" class="input-error"
>
              {{ errors.tipoEspacio }}
            </p>
          </div>

          <!-- Dimensiones del espacio -->
          <div class="form-group">
            <label class="input-label">Dimensiones del espacio</label>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div>
                <label
for="largo" class="block text-sm text-gray-600 mb-1"
                  >Largo (metros)</label
                >
                <input
                  id="largo"
                  v-model.number="form.dimensiones.largo"
                  type="number"
                  step="0.1"
                  min="0"
                  class="input-field"
                  placeholder="3.5"
                />
              </div>
              <div>
                <label
for="ancho" class="block text-sm text-gray-600 mb-1"
                  >Ancho (metros)</label
                >
                <input
                  id="ancho"
                  v-model.number="form.dimensiones.ancho"
                  type="number"
                  step="0.1"
                  min="0"
                  class="input-field"
                  placeholder="2.8"
                />
              </div>
              <div>
                <label
for="altura" class="block text-sm text-gray-600 mb-1"
                  >Altura (metros)</label
                >
                <input
                  id="altura"
                  v-model.number="form.dimensiones.altura"
                  type="number"
                  step="0.1"
                  min="0"
                  class="input-field"
                  placeholder="2.5"
                />
              </div>
            </div>
          </div>

          <!-- Estilo preferido -->
          <div class="form-group">
            <label
for="estilo" class="input-label"
> Estilo preferido * </label>
            <select
              id="estilo"
              v-model="form.estilo"
              required
              class="form-select"
              :class="{ 'border-red-300 focus:ring-red-500': errors.estilo }"
            >
              <option value="">Selecciona un estilo</option>
              <option value="moderno">Moderno</option>
              <option value="contemporaneo">Contemporáneo</option>
              <option value="minimalista">Minimalista</option>
              <option value="industrial">Industrial</option>
              <option value="escandinavo">Escandinavo</option>
              <option value="rustico">Rústico</option>
              <option value="clasico">Clásico</option>
              <option value="vintage">Vintage</option>
              <option value="bohemio">Bohemio</option>
            </select>
            <p
v-if="errors.estilo" class="input-error"
>
              {{ errors.estilo }}
            </p>
          </div>

          <!-- Presupuesto -->
          <div class="form-group">
            <label
for="presupuesto" class="input-label"
>
              Presupuesto aproximado *
            </label>
            <select
              id="presupuesto"
              v-model="form.presupuesto"
              required
              class="form-select"
              :class="{
                'border-red-300 focus:ring-red-500': errors.presupuesto,
              }"
            >
              <option value="">Selecciona tu presupuesto</option>
              <option value="bajo">Hasta $50,000</option>
              <option value="medio">$50,000 - $150,000</option>
              <option value="alto">$150,000 - $300,000</option>
              <option value="premium">Más de $300,000</option>
            </select>
            <p
v-if="errors.presupuesto" class="input-error"
>
              {{ errors.presupuesto }}
            </p>
          </div>

          <!-- Colores preferidos -->
          <div class="form-group">
            <label class="input-label">Colores preferidos</label>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
              <label
                v-for="color in coloresDisponibles"
                :key="color.value"
                class="flex items-center p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-colors"
                :class="
                  form.colores.includes(color.value)
                    ? 'border-primary-500 bg-primary-50'
                    : 'border-gray-300'
                "
              >
                <input
                  v-model="form.colores"
                  type="checkbox"
                  :value="color.value"
                  class="sr-only"
                />
                <div
                  class="w-4 h-4 rounded-full mr-2 border border-gray-300"
                  :style="{ backgroundColor: color.hex }"
                />
                <span class="text-sm">{{ color.label }}</span>
              </label>
            </div>
          </div>

          <!-- Materiales preferidos -->
          <div class="form-group">
            <label class="input-label">Materiales preferidos</label>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
              <label
                v-for="material in materialesDisponibles"
                :key="material"
                class="flex items-center p-3 border rounded-lg cursor-pointer hover:bg-gray-50 transition-colors"
                :class="
                  form.materiales.includes(material)
                    ? 'border-primary-500 bg-primary-50'
                    : 'border-gray-300'
                "
              >
                <input
                  v-model="form.materiales"
                  type="checkbox"
                  :value="material"
                  class="sr-only"
                />
                <span class="text-sm">{{ material }}</span>
              </label>
            </div>
          </div>

          <!-- Especificaciones del mueble -->
          <div class="form-group">
            <label class="input-label">Especificaciones del mueble</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label
for="puertas" class="block text-sm text-gray-600 mb-1"
                  >Número de puertas</label
                >
                <input
                  id="puertas"
                  v-model.number="form.especificaciones.puertas"
                  type="number"
                  min="0"
                  class="input-field"
                  placeholder="2"
                />
              </div>
              <div>
                <label
for="cajones" class="block text-sm text-gray-600 mb-1"
                  >Número de cajones</label
                >
                <input
                  id="cajones"
                  v-model.number="form.especificaciones.cajones"
                  type="number"
                  min="0"
                  class="input-field"
                  placeholder="3"
                />
              </div>
              <div>
                <label
for="bisagra" class="block text-sm text-gray-600 mb-1"
                  >Tipo de bisagra</label
                >
                <select
                  id="bisagra"
                  v-model="form.especificaciones.bisagra"
                  class="form-select"
                >
                  <option
                    v-for="opt in opcionesBisagra"
                    :key="opt.value"
                    :value="opt.value"
                  >
                    {{ opt.label }}
                  </option>
                </select>
              </div>
              <div>
                <label
for="corredera" class="block text-sm text-gray-600 mb-1"
                  >Tipo de corredera</label
                >
                <select
                  id="corredera"
                  v-model="form.especificaciones.corredera"
                  class="form-select"
                >
                  <option
                    v-for="opt in opcionesCorredera"
                    :key="opt.value"
                    :value="opt.value"
                  >
                    {{ opt.label }}
                  </option>
                </select>
              </div>
              <div>
                <label
for="acabado" class="block text-sm text-gray-600 mb-1"
                  >Acabado</label
                >
                <select
                  id="acabado"
                  v-model="form.especificaciones.acabado"
                  class="form-select"
                >
                  <option
                    v-for="opt in opcionesAcabado"
                    :key="opt.value"
                    :value="opt.value"
                  >
                    {{ opt.label }}
                  </option>
                </select>
              </div>
              <div>
                <label
                  for="presupuestoMaximo"
                  class="block text-sm text-gray-600 mb-1"
                  >Presupuesto máximo ($)</label
                >
                <input
                  id="presupuestoMaximo"
                  v-model.number="form.presupuestoMaximo"
                  type="number"
                  min="0"
                  step="1000"
                  class="input-field"
                  placeholder="200000"
                />
              </div>
            </div>
          </div>

          <!-- Descripción adicional -->
          <div class="form-group">
            <label
for="descripcion" class="input-label"
>
              Descripción adicional
            </label>
            <textarea
              id="descripcion"
              v-model="form.descripcion"
              rows="4"
              class="form-textarea"
              placeholder="Describe cualquier requerimiento específico, funcionalidades especiales, o detalles adicionales sobre lo que buscas..."
            />
            <p class="input-help">
              Ejemplo: "Necesito un sofá cómodo para 4 personas, con
              almacenamiento, que combine con mi mesa de centro de madera"
            </p>
          </div>

          <!-- Botón de envío -->
          <div class="flex justify-end">
            <button
              type="submit"
              :disabled="isGenerating"
              class="btn-primary px-8 py-3"
              :class="{ 'opacity-50 cursor-not-allowed': isGenerating }"
            >
              <svg
                v-if="isGenerating"
                class="animate-spin -ml-1 mr-3 h-5 w-5 text-white"
                fill="none"
                viewBox="0 0 24 24"
              >
                <circle
                  class="opacity-25"
                  cx="12"
                  cy="12"
                  r="10"
                  stroke="currentColor"
                  stroke-width="4"
                />
                <path
                  class="opacity-75"
                  fill="currentColor"
                  d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                />
              </svg>
              {{
                isGenerating
                  ? 'Generando recomendación...'
                  : 'Generar Recomendación'
              }}
            </button>
          </div>

          <!-- Error general -->
          <div
v-if="errors.general" class="alert-error"
>
            <div class="flex">
              <div class="flex-shrink-0">
                <svg
                  class="h-5 w-5 text-red-400"
                  fill="currentColor"
                  viewBox="0 0 20 20"
                >
                  <path
                    fill-rule="evenodd"
                    d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z"
                    clip-rule="evenodd"
                  />
                </svg>
              </div>
              <div class="ml-3">
                <p class="text-sm">
                  {{ errors.general }}
                </p>
              </div>
            </div>
          </div>
        </form>
      </div>
    </div>

    <!-- Resultado de la recomendación -->
    <div
v-if="currentRecommendation" class="card mb-8"
>
      <div class="card-header">
        <div class="flex items-center justify-between">
          <h2 class="text-xl font-semibold text-gray-900">
            Tu Recomendación Personalizada
          </h2>
          <span class="badge-success">Generada por IA</span>
        </div>
      </div>

      <div class="card-body">
        <!-- Información general -->
        <div class="mb-6">
          <h3 class="text-lg font-medium text-gray-900 mb-2">
            Detalle de la Recomendación
          </h3>
          <p class="text-gray-600 whitespace-pre-line">
            {{ currentRecommendation.texto_recomendacion }}
          </p>
        </div>

        <!-- Productos recomendados -->
        <div
          v-if="
            currentRecommendation.productos_sugeridos &&
            currentRecommendation.productos_sugeridos.length > 0
          "
          class="mb-6"
        >
          <h4 class="text-md font-medium text-gray-900 mb-4">
            Productos Recomendados
          </h4>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div
              v-for="producto in currentRecommendation.productos_sugeridos"
              :key="producto.id"
              class="border border-gray-200 rounded-lg p-4 hover:shadow-md transition-shadow cursor-pointer"
              @click="goToProduct(producto.id)"
            >
              <img
                :src="producto.imagen_url || '/images/muebles/img1.jpg'"
                :alt="producto.nombre"
                class="w-full h-32 object-cover rounded-lg mb-3"
              />
              <h5 class="font-medium text-gray-900">
                {{ producto.nombre }}
              </h5>
              <p class="text-lg font-semibold text-primary-600 mt-2">
                ${{ formatPrice(producto.precio_base) }}
              </p>
            </div>
          </div>
        </div>

        <!-- Imagen generada -->
        <div
          v-if="
            currentRecommendation.imagen_generada_url ||
            currentRecommendation.imagen_url
          "
          class="mb-6"
        >
          <h4 class="text-md font-medium text-gray-900 mb-4">
            Visualización del Espacio
          </h4>
          <div class="rounded-lg overflow-hidden">
            <img
              :src="
                currentRecommendation.imagen_generada_url ||
                currentRecommendation.imagen_url ||
                'https://via.placeholder.com/600x400/cccccc/000000?text=Vista+IA'
              "
              alt="Visualización del espacio recomendado"
              class="w-full h-64 object-cover"
            />
          </div>
        </div>

        <!-- Visor 3D -->
        <div
v-if="currentRecommendation.modelo_3d" class="mb-6"
>
          <h4 class="text-md font-medium text-gray-900 mb-4">
            Modelo 3D (prototipo)
          </h4>
          <div
            ref="threeContainer"
            class="w-full h-64 border border-gray-200 rounded-lg overflow-hidden"
          />
          <p class="text-xs text-gray-500 mt-2">
            Dimensiones (cm):
            {{ currentRecommendation.modelo_3d.dimensiones_cm.largo_cm }} x
            {{ currentRecommendation.modelo_3d.dimensiones_cm.ancho_cm }} x
            {{ currentRecommendation.modelo_3d.dimensiones_cm.alto_cm }}
          </p>
        </div>

        <!-- Detalles adicionales -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div v-if="currentRecommendation.tiempo_estimado">
            <h5 class="font-medium text-gray-900 mb-2">Tiempo de Producción</h5>
            <p class="text-gray-600">
              {{ currentRecommendation.tiempo_estimado.dias_promedio }} días ({{
                currentRecommendation.tiempo_estimado.dias_minimo
              }}-{{ currentRecommendation.tiempo_estimado.dias_maximo }})
            </p>
          </div>

          <div v-if="currentRecommendation.estimacion_precio">
            <h5 class="font-medium text-gray-900 mb-2">
              Precio Estimado Total
            </h5>
            <p class="text-2xl font-semibold text-primary-600">
              ${{
                formatPrice(currentRecommendation.estimacion_precio.promedio)
              }}
            </p>
            <p class="text-sm text-gray-600">
              Rango: ${{
                formatPrice(currentRecommendation.estimacion_precio.minimo)
              }}
              - ${{
                formatPrice(currentRecommendation.estimacion_precio.maximo)
              }}
            </p>
          </div>
        </div>

        <!-- Acciones -->
        <div class="mt-6 flex flex-wrap gap-3">
          <button
            class="btn-primary"
            :disabled="isSaving"
            @click="saveRecommendation"
          >
            <svg
              v-if="isSaving"
              class="animate-spin -ml-1 mr-2 h-4 w-4"
              fill="none"
              viewBox="0 0 24 24"
            >
              <circle
                class="opacity-25"
                cx="12"
                cy="12"
                r="10"
                stroke="currentColor"
                stroke-width="4"
              />
              <path
                class="opacity-75"
                fill="currentColor"
                d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
              />
            </svg>
            {{ isSaving ? 'Guardando...' : 'Guardar Recomendación' }}
          </button>

          <button
class="btn-success" @click="createOrder">Crear Pedido</button>

          <button
class="btn-secondary" @click="shareRecommendation"
>
            Compartir
          </button>
        </div>
      </div>
    </div>

    <!-- Historial de recomendaciones -->
    <div class="card">
      <div class="card-header">
        <h2 class="text-xl font-semibold text-gray-900">
          Historial de Recomendaciones
        </h2>
      </div>

      <div class="card-body">
        <div
v-if="isLoadingHistory" class="space-y-4"
>
          <div
v-for="i in 3" :key="i"
class="animate-pulse"
>
            <div class="flex space-x-4">
              <div class="bg-gray-200 h-20 w-20 rounded-lg" />
              <div class="flex-1 space-y-2">
                <div class="h-4 bg-gray-200 rounded w-3/4" />
                <div class="h-4 bg-gray-200 rounded w-1/2" />
                <div class="h-4 bg-gray-200 rounded w-1/4" />
              </div>
            </div>
          </div>
        </div>

        <div
          v-else-if="recommendationHistory.length === 0"
          class="text-center py-8"
        >
          <svg
            class="mx-auto h-12 w-12 text-gray-400"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"
            />
          </svg>
          <h3 class="mt-2 text-sm font-medium text-gray-900">
            No hay recomendaciones anteriores
          </h3>
          <p class="mt-1 text-sm text-gray-500">
            Genera tu primera recomendación usando el formulario de arriba.
          </p>
        </div>

        <div
v-else class="space-y-4"
>
          <div
            v-for="recommendation in recommendationHistory"
            :key="recommendation.id"
            class="flex items-start space-x-4 p-4 border border-gray-200 rounded-lg hover:bg-gray-50 transition-colors cursor-pointer"
            @click="loadRecommendation(recommendation)"
          >
            <div class="flex-shrink-0">
              <img
                :src="recommendation.imagen_url || '/placeholder-furniture.jpg'"
                :alt="recommendation.titulo"
                class="h-16 w-16 object-cover rounded-lg"
              />
            </div>

            <div class="flex-1 min-w-0">
              <h4 class="text-sm font-medium text-gray-900">
                {{ recommendation.titulo }}
              </h4>
              <p class="text-sm text-gray-600 mt-1 line-clamp-2">
                {{ recommendation.descripcion }}
              </p>
              <div
                class="mt-2 flex items-center space-x-4 text-xs text-gray-500"
              >
                <span>{{ formatDate(recommendation.created_at) }}</span>
                <span v-if="recommendation.precio_estimado">
                  ${{ formatPrice(recommendation.precio_estimado) }}
                </span>
                <span v-if="recommendation.productos_count">
                  {{ recommendation.productos_count }} productos
                </span>
              </div>
            </div>

            <div class="flex-shrink-0">
              <button
                class="p-2 text-gray-400 hover:text-red-500 transition-colors"
                @click.stop="deleteRecommendation(recommendation.id)"
              >
                <svg
                  class="h-4 w-4"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"
                  />
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
