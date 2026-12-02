<script setup>
import Cargando from './Cargando.vue'
import Vacio from './Vacio.vue'
import Avatar from './Avatar.vue'
import Dato from './Dato.vue'
import Paginador from './Paginador.vue'
import { ref, reactive, computed, onMounted, watch } from 'vue'
import { Activity, Camera, CalendarCheck, CalendarDays, Clock, FileText, History, LogIn, Users, Wallet, X } from 'lucide-vue-next'
import { call } from '../api'
import { useToast } from '../composables/useToast'
import { useSinGuardar } from '../composables/useSinGuardar'
import { haceDias, hoy, fechaCorta } from '../utils'
import { ETIQUETA_ROL, CLASE_ROL } from '../estados'

// Uso de los administradores y técnicos de una empresa en un período: quién ingresa y qué hace. Lo ve el superadmin de la
// empresa (sin precios) y el root (`empresaId`), que además fija los precios, ve el costo y revisa los movimientos.
const props = defineProps({ empresaId: { type: String, default: '' } })
const esRoot = computed(() => !!props.empresaId)
const toast = useToast()

const periodo = reactive({ desde: haceDias(29), hasta: hoy() })
const uso = ref(null)
const cargando = ref(false)
const error = ref('')

const ATAJOS = [
  { dias: 7, texto: '7 días' },
  { dias: 30, texto: '30 días' },
  { dias: 90, texto: '90 días' },
]
const atajo = (dias) => Object.assign(periodo, { desde: haceDias(dias - 1), hasta: hoy() })

async function cargar() {
  if (!periodo.desde || !periodo.hasta) return
  cargando.value = true
  error.value = ''
  try {
    uso.value = esRoot.value ? await call('empresas_uso', { id: props.empresaId, ...periodo }) : await call('uso_list', { ...periodo })
    if (esRoot.value) ponerPrecios(uso.value.precios)
  } catch (e) {
    error.value = e.message
  } finally {
    cargando.value = false
  }
}

// ---------- Precios (root) ----------
const precios = reactive({ precioBase: '', precioAdmin: '', precioTecnico: '' })
let preciosOriginal = ''
function ponerPrecios(p) {
  Object.assign(precios, { precioBase: String(p.precioBase), precioAdmin: String(p.precioAdmin), precioTecnico: String(p.precioTecnico) })
  preciosOriginal = JSON.stringify(precios)
}
const salir = useSinGuardar(() => esRoot.value && JSON.stringify(precios) !== preciosOriginal, () => uso.value && ponerPrecios(uso.value.precios))
defineExpose({ salir })

const guardando = ref(false)
async function guardarPrecios() {
  guardando.value = true
  try {
    await call('empresas_precios', { id: props.empresaId, data: { ...precios } })
    toast.exito('Precios guardados.')
    await cargar()
  } catch (e) {
    toast.error(e.message)
  } finally {
    guardando.value = false
  }
}

const dinero = (n) => new Intl.NumberFormat('es-EC', { style: 'currency', currency: 'USD' }).format(n || 0)

// ---------- Movimientos (root) ----------
const LIMITE = 20
const mov = reactive({ items: [], total: 0, offset: 0, usuario: '', cargando: false, error: '' })
async function cargarMovimientos(offset = 0) {
  if (!esRoot.value) return
  mov.cargando = true
  mov.error = ''
  try {
    const r = await call('empresas_movimientos', { id: props.empresaId, ...periodo, usuario: mov.usuario, limit: LIMITE, offset })
    Object.assign(mov, { items: r.items, total: r.total, offset })
  } catch (e) {
    mov.error = e.message
  } finally {
    mov.cargando = false
  }
}
const verMovimientos = (u) => {
  mov.usuario = u
  cargarMovimientos(0)
  document.getElementById('movimientos-uso')?.scrollIntoView({ behavior: 'smooth' })
}

const cuando = (marca) => {
  if (!marca) return 'Sin registro'
  const [f, h] = marca.split(' ')
  return `${fechaCorta(f)} ${h || ''}`.trim()
}

onMounted(() => {
  cargar()
  cargarMovimientos(0)
})
watch(periodo, () => {
  cargar()
  cargarMovimientos(0)
})
</script>

<template>
  <section class="grid gap-4">
    <div class="tarjeta grid gap-3">
      <h3 class="flex items-center gap-2 font-semibold text-brand-900"><CalendarDays :size="18" class="text-brand-600" aria-hidden="true" />Período</h3>
      <div class="grid gap-3 sm:grid-cols-[1fr_1fr_auto] sm:items-end">
        <label class="etiqueta">Desde
          <input v-model="periodo.desde" type="date" class="campo" :max="periodo.hasta" required />
        </label>
        <label class="etiqueta">Hasta
          <input v-model="periodo.hasta" type="date" class="campo" :min="periodo.desde" :max="hoy()" required />
        </label>
        <div class="flex flex-wrap gap-2">
          <button v-for="a in ATAJOS" :key="a.dias" type="button" class="btn-borde min-h-11 text-sm" @click="atajo(a.dias)">{{ a.texto }}</button>
        </div>
      </div>
    </div>

    <p v-if="error" class="aviso-error">{{ error }}</p>
    <Cargando v-if="cargando && !uso" />

    <template v-if="uso">
      <div class="grid grid-cols-2 gap-2.5 lg:grid-cols-5">
        <div class="tarjeta grid gap-0.5">
          <span class="flex items-center gap-1.5 text-sm text-brand-700"><Users :size="15" aria-hidden="true" />En uso</span>
          <b class="text-2xl text-brand-900">{{ uso.resumen.total.enUso }}<span class="text-base font-normal text-brand-700"> de {{ uso.resumen.total.total }}</span></b>
          <span class="text-xs text-brand-700">{{ uso.resumen.admins.enUso }} de {{ uso.resumen.admins.total }} administradores · {{ uso.resumen.tecnicos.enUso }} de {{ uso.resumen.tecnicos.total }} técnicos</span>
        </div>
        <div class="tarjeta grid gap-0.5">
          <span class="flex items-center gap-1.5 text-sm text-brand-700"><LogIn :size="15" aria-hidden="true" />Ingresos</span>
          <b class="text-2xl text-brand-900">{{ uso.resumen.ingresos }}</b>
        </div>
        <div class="tarjeta grid gap-0.5">
          <span class="flex items-center gap-1.5 text-sm text-brand-700"><CalendarCheck :size="15" aria-hidden="true" />Movimientos de visitas</span>
          <b class="text-2xl text-brand-900">{{ uso.resumen.visitas }}</b>
        </div>
        <div class="tarjeta grid gap-0.5">
          <span class="flex items-center gap-1.5 text-sm text-brand-700"><FileText :size="15" aria-hidden="true" />Movimientos de informes</span>
          <b class="text-2xl text-brand-900">{{ uso.resumen.informes }}</b>
        </div>
        <div class="tarjeta grid gap-0.5">
          <span class="flex items-center gap-1.5 text-sm text-brand-700"><Camera :size="15" aria-hidden="true" />Fotos subidas</span>
          <b class="text-2xl text-brand-900">{{ uso.resumen.fotos }}</b>
        </div>
      </div>

      <form v-if="esRoot" class="tarjeta grid gap-3.5" @submit.prevent="guardarPrecios">
        <h3 class="flex items-center gap-2 font-semibold text-brand-900"><Wallet :size="18" class="text-brand-600" aria-hidden="true" />Precios y costo (USD al mes)</h3>
        <div class="grid gap-3.5 sm:grid-cols-3">
          <label class="etiqueta">Precio base
            <input v-model.trim="precios.precioBase" class="campo" inputmode="decimal" required maxlength="9" />
          </label>
          <label class="etiqueta">Por administrador en uso
            <input v-model.trim="precios.precioAdmin" class="campo" inputmode="decimal" required maxlength="9" />
          </label>
          <label class="etiqueta">Por técnico en uso
            <input v-model.trim="precios.precioTecnico" class="campo" inputmode="decimal" required maxlength="9" />
          </label>
        </div>
        <div class="grid gap-1 rounded-xl bg-brand-50/70 p-3 text-sm text-brand-800 sm:grid-cols-3">
          <span>Base: <b>{{ dinero(uso.costos.detalle.base) }}</b></span>
          <span>Administradores: <b>{{ dinero(uso.costos.detalle.admins) }}</b></span>
          <span>Técnicos: <b>{{ dinero(uso.costos.detalle.tecnicos) }}</b></span>
        </div>
        <p class="text-lg text-brand-900">Costo del período por uso: <b>{{ dinero(uso.costos.porUso) }}</b>
          <span class="block text-sm font-normal text-brand-700">Si se cobrara a todos los usuarios registrados: {{ dinero(uso.costos.porUsuarios) }}</span>
        </p>
        <p class="text-xs text-brand-700">«En uso» es quien ingresó o hizo algo en el período elegido. El cálculo es mensual: usa un período de un mes para cobrar.</p>
        <div class="flex justify-end">
          <button class="btn min-h-11" :disabled="guardando">{{ guardando ? 'Guardando…' : 'Guardar precios' }}</button>
        </div>
      </form>

      <Vacio v-if="!uso.usuarios.length" :icono="Users" texto="Esta empresa todavía no tiene administradores ni técnicos." />
      <ul class="grid grid-cols-1 gap-2.5 lg:grid-cols-[repeat(auto-fit,minmax(24rem,1fr))]">
        <li v-for="u in uso.usuarios" :key="u.usuario" class="tarjeta grid gap-2.5 border-l-4" :class="u.enUso ? 'border-l-emerald-500' : 'border-l-brand-200'">
          <div class="flex items-start gap-3">
            <Avatar :nombre="u.nombre" :inactivo="!u.activo" />
            <div class="grid min-w-0 flex-1 gap-0.5">
              <strong class="text-base leading-snug wrap-anywhere text-brand-900">{{ u.nombre }}</strong>
              <p class="text-sm text-brand-700">@{{ u.usuario }}</p>
            </div>
            <span class="flex shrink-0 flex-col items-end gap-1">
              <span class="rounded-full px-2.5 py-0.5 text-xs font-semibold" :class="CLASE_ROL[u.rol]">{{ ETIQUETA_ROL[u.rol] }}</span>
              <span class="rounded-full px-2.5 py-0.5 text-xs font-semibold" :class="u.enUso ? 'bg-emerald-100 text-emerald-800' : 'bg-brand-100 text-brand-700'">{{ u.enUso ? 'En uso' : 'Sin uso' }}</span>
              <span v-if="!u.activo" class="rounded-full bg-red-100 px-2.5 py-0.5 text-xs font-semibold text-red-800">Inactivo</span>
            </span>
          </div>
          <div class="grid gap-1 rounded-xl bg-brand-50/70 p-2.5 sm:grid-cols-2">
            <Dato :icono="LogIn" etiqueta="Ingresos">{{ u.ingresos }} {{ u.ingresos === 1 ? 'ingreso' : 'ingresos' }}</Dato>
            <Dato :icono="Activity" etiqueta="Acciones">{{ u.acciones }} {{ u.acciones === 1 ? 'acción' : 'acciones' }}</Dato>
            <Dato :icono="CalendarCheck" etiqueta="Visitas">{{ u.visitas }} en visitas</Dato>
            <Dato :icono="FileText" etiqueta="Informes">{{ u.informes }} en informes</Dato>
            <Dato :icono="Camera" etiqueta="Fotos">{{ u.fotos }} {{ u.fotos === 1 ? 'foto' : 'fotos' }}</Dato>
            <Dato v-if="u.rol === 'tecnico'" :icono="CalendarDays" etiqueta="Visitas asignadas">{{ u.visitasRealizadas }} de {{ u.visitasAsignadas }} visitas realizadas</Dato>
            <Dato :icono="Clock" etiqueta="Último ingreso" ajustar>Último ingreso: {{ cuando(u.ultimoIngreso) }}</Dato>
            <Dato :icono="Clock" etiqueta="Última actividad" ajustar>Última actividad: {{ cuando(u.ultimaActividad) }}</Dato>
          </div>
          <div v-if="esRoot">
            <button type="button" class="btn-borde min-h-11 text-sm" @click="verMovimientos(u.usuario)"><History :size="16" aria-hidden="true" />Ver sus movimientos</button>
          </div>
        </li>
      </ul>

      <section v-if="esRoot" id="movimientos-uso" class="tarjeta grid gap-3">
        <div class="flex flex-wrap items-center gap-2">
          <h3 class="flex items-center gap-2 font-semibold text-brand-900"><History :size="18" class="text-brand-600" aria-hidden="true" />Movimientos del equipo</h3>
          <button v-if="mov.usuario" type="button" class="btn-texto ml-auto flex items-center gap-1 text-sm" @click="verMovimientos('')"><X :size="14" aria-hidden="true" />Quitar el filtro de @{{ mov.usuario }}</button>
        </div>
        <p v-if="mov.error" class="aviso-error">{{ mov.error }}</p>
        <Cargando v-if="mov.cargando && !mov.items.length" />
        <Vacio v-else-if="!mov.items.length" :icono="History" texto="No hay movimientos en este período." />
        <ul v-else class="grid gap-1.5">
          <li v-for="(m, i) in mov.items" :key="i" class="grid gap-0.5 rounded-xl bg-brand-50/70 px-3 py-2 text-sm">
            <span class="flex flex-wrap items-center gap-x-2 gap-y-0.5">
              <b class="text-brand-900">{{ m.accion }}</b>
              <span class="rounded-full px-2 py-0.5 text-xs font-semibold" :class="CLASE_ROL[m.rol]">{{ m.nombre }} · {{ ETIQUETA_ROL[m.rol] }}</span>
              <span class="text-xs text-brand-700 sm:ml-auto">{{ fechaCorta(m.fecha) }} {{ m.hora }}</span>
            </span>
            <span v-if="m.detalle" class="text-brand-800 wrap-anywhere">{{ m.detalle }}</span>
          </li>
        </ul>
        <Paginador :total="mov.total" :offset="mov.offset" :limite="LIMITE" :cargando="mov.cargando" @ir="cargarMovimientos" />
      </section>
    </template>
  </section>
</template>
