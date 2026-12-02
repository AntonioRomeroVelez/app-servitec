<script setup>
import CampoTexto from '../components/CampoTexto.vue'
import PieFormulario from '../components/PieFormulario.vue'
import { reactive, ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'
import { BadgeCheck, Building2, CalendarDays, MessageSquareText, UserPlus } from 'lucide-vue-next'
import { call } from '../api'
import { useConfiguracion } from '../composables/useConfiguracion'
import { useSinGuardar } from '../composables/useSinGuardar'
import { ESTADOS_VISITA } from '../composables/useVisitas'
import { hoy, normalizar } from '../utils'

// `inicial` = edición de una visita; `prefill` = datos de un cliente registrado al agendar desde la pantalla Clientes
const props = defineProps({ inicial: Object, prefill: Object, cargando: Boolean, tecnicos: { type: Array, default: () => [] } })
const emit = defineEmits(['guardar', 'cancelar'])

const { nombresTipos, config } = useConfiguracion()
const enviarWhatsapp = ref(false) // solo al crear: tras guardar se abre la ventana de envío

const form = reactive({
  fecha: props.inicial?.fecha ?? hoy(),
  hora: props.inicial?.hora ?? '09:00',
  cliente: props.inicial?.cliente ?? props.prefill?.cliente ?? '',
  direccion: props.inicial?.direccion ?? props.prefill?.direccion ?? '',
  telefono: props.inicial?.telefono ?? props.prefill?.telefono ?? '',
  tipo: props.inicial?.tipo ?? nombresTipos.value[0],
  responsable: props.inicial?.responsable ?? '',
  estado: props.inicial?.estado ?? ESTADOS_VISITA[0],
  notas: props.inicial?.notas ?? '',
  ubicacion: props.inicial?.ubicacion ?? '', // punto del mapa "lat,lng" (opcional)
})

// Con la opción «Otro» se escribe el tipo a mano. Al editar, un tipo que ya no está en la lista se muestra como «Otro» con su texto.
const OTRO = 'Otro'
const hayOtro = computed(() => nombresTipos.value.includes(OTRO))
const tipoPropio = ref('')
if (hayOtro.value && form.tipo && !nombresTipos.value.includes(form.tipo)) {
  tipoPropio.value = form.tipo
  form.tipo = OTRO
}
const esOtro = computed(() => hayOtro.value && form.tipo === OTRO)

function guardar() {
  const datos = { ...form }
  if (esOtro.value && tipoPropio.value.trim()) datos.tipo = tipoPropio.value.trim()
  emit('guardar', datos, { enviarWhatsapp })
}


const original = JSON.stringify([form, tipoPropio.value])
const salir = useSinGuardar(() => JSON.stringify([form, tipoPropio.value]) !== original)
const cancelar = async () => (await salir()) && emit('cancelar')
defineExpose({ cancelar }) // la X y Escape de la ventana pasan por aquí

// Clientes ya registrados que coinciden con lo que se escribe (se buscan en el servidor mientras se escribe)
const sugerencias = ref([])
const buscado = ref('') // texto con el que se obtuvieron las sugerencias
let temporizador

watch(
  () => form.cliente,
  (texto) => {
    clearTimeout(temporizador)
    if (texto.trim().length < 2) {
      sugerencias.value = []
      buscado.value = ''
      return
    }
    temporizador = setTimeout(async () => {
      try {
        sugerencias.value = (await call('clientes_list', { q: texto.trim(), limit: 8 })).items
        buscado.value = texto
      } catch {
        sugerencias.value = [] // sin conexión o sin datos guardados: se escribe a mano
        buscado.value = ''
      }
    }, 250)
  },
  { immediate: true },
)
onBeforeUnmount(() => clearTimeout(temporizador))

// Si el tipo de la visita ya no está en la lista (el superadmin lo quitó), se conserva como opción para no perderlo
const opcionesTipo = computed(() => (form.tipo && !nombresTipos.value.includes(form.tipo) ? [...nombresTipos.value, form.tipo] : nombresTipos.value))

const registrado = computed(() => sugerencias.value.find((c) => normalizar(c.nombre) === normalizar(form.cliente)))

// Estado del cliente escrito: ya registrado / nuevo (se registra al guardar). Vacío mientras no se sepa.
const estadoCliente = computed(() => {
  if (!form.cliente.trim() || buscado.value !== form.cliente) return ''
  return registrado.value ? 'existente' : 'nuevo'
})

// Al elegir un cliente registrado se completan la dirección y el teléfono que estén vacíos
function elegirCliente(c) {
  form.cliente = c.nombre
  alEscribirCliente()
}
function alEscribirCliente() {
  nextTick(completarDelCliente)
}
function completarDelCliente() {
  const c = registrado.value
  if (!c) return
  if (!form.direccion) form.direccion = c.direccion
  if (!form.telefono) form.telefono = c.telefono
}
</script>

<template>
  <form class="flex flex-col gap-4" @submit.prevent="guardar">
    <div class="grid gap-4 lg:grid-cols-3 lg:items-start">
      <section class="tarjeta grid content-start gap-3.5">
        <h3 class="flex items-center gap-2 font-semibold text-brand-900"><Building2 :size="18" class="text-brand-600" aria-hidden="true" />Cliente</h3>
      <div class="grid gap-1.5">
        <label class="etiqueta">Cliente
          <CampoTexto v-model.trim="form.cliente" required maxlength="120" autocomplete="off" @update:model-value="alEscribirCliente" />
        </label>
        <ul v-if="sugerencias.length && buscado === form.cliente && !registrado" class="grid gap-1" aria-label="Clientes registrados">
          <li v-for="c in sugerencias" :key="c.id">
            <button type="button" class="btn-texto min-h-11 w-full justify-start text-left text-sm" @click="elegirCliente(c)">{{ c.nombre }}<span v-if="c.direccion" class="font-normal text-brand-700"> · {{ c.direccion }}</span></button>
          </li>
        </ul>
        <span v-if="estadoCliente === 'existente'" class="flex items-center gap-1.5 text-xs font-normal text-emerald-700">
          <BadgeCheck :size="14" aria-hidden="true" />
          Cliente registrado
        </span>
        <span v-else-if="estadoCliente === 'nuevo'" class="flex items-center gap-1.5 text-xs font-normal text-brand-700">
          <UserPlus :size="14" aria-hidden="true" />
          Cliente nuevo: se registrará al guardar la visita
        </span>
      </div>
      <label class="etiqueta">Teléfono
        <input v-model.trim="form.telefono" type="tel" inputmode="tel" class="campo" />
      </label>
      <div class="grid gap-1.5">
        <label class="etiqueta">Dirección
          <CampoTexto v-model.trim="form.direccion" class="campo" autocomplete="street-address" />
        </label>
      </div>
      </section>
      <section class="tarjeta grid content-start gap-3.5">
        <h3 class="flex items-center gap-2 font-semibold text-brand-900"><CalendarDays :size="18" class="text-brand-600" aria-hidden="true" />Cuándo y quién</h3>
      <div class="grid grid-cols-2 gap-3.5 [&>label]:grid-cols-1">
        <label class="etiqueta">Fecha
          <input v-model="form.fecha" type="date" class="campo" required />
        </label>
        <label class="etiqueta">Hora
          <input v-model="form.hora" type="time" class="campo" required />
        </label>
      </div>
      <div class="grid gap-3.5">
        <label class="etiqueta">Tipo de visita
          <select v-model="form.tipo" class="campo">
            <option v-for="t in opcionesTipo" :key="t">{{ t }}</option>
          </select>
        </label>
        <label v-if="esOtro" class="etiqueta">Otro tipo de visita
          <textarea v-model="tipoPropio" rows="1" class="campo resize-none" required maxlength="40" placeholder="Escribe el tipo de visita" />
        </label>
        <label class="etiqueta">Técnico asignado
          <select v-model="form.responsable" class="campo">
            <option value="">Sin asignar</option>
            <option v-for="t in tecnicos" :key="t.usuario" :value="t.usuario">{{ t.nombre }}<template v-if="t.rol === 'superadmin'"> (administrador)</template></option>
            <!-- valor previo que ya no es un técnico activo, para no perderlo al editar -->
            <option v-if="form.responsable && !tecnicos.some((t) => t.usuario === form.responsable)" :value="form.responsable">{{ form.responsable }}</option>
          </select>
        </label>
      </div>
      <label v-if="inicial" class="etiqueta">Estado
        <select v-model="form.estado" class="campo">
          <option v-for="e in ESTADOS_VISITA" :key="e">{{ e }}</option>
        </select>
      </label>
      </section>
      <section class="tarjeta grid content-start gap-3.5">
        <h3 class="flex items-center gap-2 font-semibold text-brand-900"><MessageSquareText :size="18" class="text-brand-600" aria-hidden="true" />Detalles</h3>
      <label class="etiqueta">Notas
        <textarea v-model="form.notas" rows="4" maxlength="2000" class="campo" placeholder="Motivo, accesos, materiales a llevar…" />
      </label>
      <label v-if="!inicial && config.whatsapp.activo" class="flex min-h-11 items-center gap-2.5 text-sm font-medium text-brand-900">
        <input v-model="enviarWhatsapp" type="checkbox" class="size-5 shrink-0 accent-brand-600" />
        Enviar confirmación por WhatsApp al cliente
      </label>
      </section>
    </div>

    <PieFormulario texto="Guardar visita" :cargando="cargando" @cancelar="cancelar" />
  </form>
</template>
