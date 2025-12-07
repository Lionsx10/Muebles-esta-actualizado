<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import { useToast } from 'vue-toastification'
import api from '@/services/api'

const toast = useToast()
const loading = ref(true)
const quotes = ref([])
const pagination = reactive({ page: 1, limit: 10, total: 0 })
const filters = reactive({ search: '' })
const pages = computed(() =>
  Math.max(1, Math.ceil(pagination.total / pagination.limit)),
)

const formatPrice = p =>
  new Intl.NumberFormat('es-ES', {
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(p || 0)
const formatDate = d => {
  if (!d) return ''
  const date = new Date(d)
  return date.toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  })
}

const loadQuotes = async (page = 1) => {
  try {
    loading.value = true
    const params = { page, limit: pagination.limit, estado: 'en_cotizacion' }
    if (filters.search) params.buscar = filters.search
    const response = await api.get('/pedidos/xano', { params })
    quotes.value = response.data.pedidos || []
    const pag = response.data.pagination || {
      page,
      limit: pagination.limit,
      total: quotes.value.length,
    }
    pagination.page = pag.page || page
    pagination.limit = pag.limit || pagination.limit
    pagination.total = pag.total ?? quotes.value.length
  } catch (error) {
    toast.error('Error al cargar cotizaciones')
    quotes.value = []
    pagination.page = page
    pagination.total = 0
  } finally {
    loading.value = false
  }
}

onMounted(() => loadQuotes())
</script>

<template>
  <div class="container-custom section-padding">
    <div class="mb-6 flex items-center justify-between">
      <div>
        <h1 class="text-2xl font-bold text-gray-900">
          Cotizaciones Pendientes
        </h1>
        <p class="text-gray-600">Pedidos en estado de cotización</p>
      </div>
      <div class="flex gap-2">
        <input
          v-model="filters.search"
          type="text"
          placeholder="Buscar por #pedido o cliente"
          class="input-field w-64"
        />
        <button
class="btn-primary" @click="loadQuotes(1)">Buscar</button>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
      <div class="card">
        <div class="card-body">
          <div class="text-sm text-gray-600">Total pendientes</div>
          <div class="text-2xl font-bold">
            {{ pagination.total }}
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <div class="text-sm text-gray-600">Página</div>
          <div class="text-2xl font-bold">
            {{ pagination.page }}
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <div class="text-sm text-gray-600">Por página</div>
          <div class="text-2xl font-bold">
            {{ pagination.limit }}
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-body">
        <div
v-if="loading" class="py-8 text-center text-gray-600"
>
          Cargando...
        </div>
        <div v-else>
          <div
            v-if="quotes.length === 0"
            class="py-8 text-center text-gray-600"
          >
            No hay cotizaciones pendientes
          </div>
          <div
v-else class="overflow-x-auto"
>
            <table class="min-w-full">
              <thead>
                <tr class="text-left text-sm text-gray-600">
                  <th class="py-2 pr-4">Pedido</th>
                  <th class="py-2 pr-4">Cliente</th>
                  <th class="py-2 pr-4">Fecha</th>
                  <th class="py-2 pr-4">Total</th>
                  <th class="py-2 pr-4">Acciones</th>
                </tr>
              </thead>
              <tbody>
                <tr
v-for="q in quotes" :key="q.id"
class="border-t"
>
                  <td class="py-2 pr-4">#{{ q.id || q.numero_pedido }}</td>
                  <td class="py-2 pr-4">
                    {{ q.usuario?.nombre || q.cliente?.nombre || '—' }}
                  </td>
                  <td class="py-2 pr-4">
                    {{ formatDate(q.created_at || q.fecha_creacion) }}
                  </td>
                  <td class="py-2 pr-4">
                    ${{ formatPrice(q.total ?? q.total_estimado ?? 0) }}
                  </td>
                  <td class="py-2 pr-4">
                    <RouterLink
                      :to="`/pedidos/${q.id}`"
                      class="btn-primary btn-sm"
                    >
                      Ver
                    </RouterLink>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="mt-4 flex items-center justify-between">
            <div class="text-sm text-gray-600">
              Mostrando {{ quotes.length }} de {{ pagination.total }}
            </div>
            <div class="flex gap-2">
              <button
                class="btn-secondary btn-sm"
                :disabled="pagination.page <= 1"
                @click="loadQuotes(pagination.page - 1)"
              >
                Anterior
              </button>
              <button
                class="btn-secondary btn-sm"
                :disabled="pagination.page >= pages"
                @click="loadQuotes(pagination.page + 1)"
              >
                Siguiente
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
