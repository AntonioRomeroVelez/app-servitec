<script setup>
import { reactive, computed, ref, watch } from 'vue'
import { CalendarClock, Phone, Power, Wallet } from 'lucide-vue-next'
import { call } from '../api'
import { useToast } from '../composables/useToast'
import { useSinGuardar } from '../composables/useSinGuardar'
import { fechaCorta } from '../utils'

// Pagos de una empresa (solo el root): fecha de pago, hasta cuándo ha pagado y, si hace falta, un número de contacto propio.
// Los administradores de la empresa reciben un aviso con la fecha y el número cuando el pago se acerca o venció.
// Activar o desactivar la empresa sigue siendo una decisión manual del root.
const props = defineProps({ empresa: { type: Object, required: true } })
const emit = defineEmits(['guardado', 'alternar'])
const toast = useToast()

const desdeEmpresa = (p) => ({ fechaPago: p.fechaPago || '', pagadoHasta: p.pagadoHasta || '', contactoPago: p.contactoPago || '' })
const form = reactive(desdeEmpresa(props.empresa.pagos))
let original = JSON.stringify(form)
const restablecer = () => {
  Object.assign(form, desdeEmpresa(props.empresa.pagos))
  original = JSON.stringify(form)
}
// Si el root recarga la lista (por ejemplo, tras guardar), el formulario muestra lo guardado
watch(() => props.empresa.pagos, restablecer)
const salir = useSinGuardar(() => JSON.stringify(form) !== original, restablecer)
defineExpose({ salir })

// Al registrar un pago, la próxima fecha de pago es el día siguiente al último día pagado
const diaSiguiente = (f) => {
  const d = new Date(`${f}T00:00:00`)
  d.setDate(d.getDate() + 1)
  return [d.getFullYear(), String(d.getMonth() + 1).padStart(2, '0'), String(d.getDate()).padStart(2, '0')].join('-')
}
const alCambiarPagadoHasta = () => {
  if (form.pagadoHasta && (!form.fechaPago || form.fechaPago <= form.pagadoHasta)) form.fechaPago = diaSiguiente(form.pagadoHasta)
}

const ESTADOS = {
  sin_fecha: { texto: 'Sin fecha de pago', clase: 'bg-brand-100 text-brand-800' },
  al_dia: { texto: 'Pago al día', clase: 'bg-emerald-100 text-emerald-800' },
  por_vencer: { texto: 'Pago próximo a vencer', clase: 'bg-amber-100 text-amber-900' },
  vencido: { texto: 'Pago vencido', clase: 'bg-red-100 text-red-800' },
}
const estado = computed(() => ESTADOS[props.empresa.pagos.estado] || ESTADOS.sin_fecha)
const dias = computed(() => {
  const n = props.empresa.pagos.dias
  if (n === null || n === undefined) return ''
  if (n < 0) return `venció hace ${-n} ${-n === 1 ? 'día' : 'días'}`
  return n === 0 ? 'vence hoy' : `faltan ${n} ${n === 1 ? 'día' : 'días'}`
})

const guardando = ref(false)
async function guardar() {
  guardando.value = true
  try {
    await call('empresas_pagos', { id: props.empresa.id, data: { ...form } })
    toast.exito('Pagos guardados.')
    original = JSON.stringify(form)
    emit('guardado')
  } catch (e) {
    toast.error(e.message)
  } finally {
    guardando.value = false
  }
}
</script>

<template>
  <form class="tarjeta grid gap-3.5" @submit.prevent="guardar">
    <h3 class="flex flex-wrap items-center gap-2 font-semibold text-brand-900">
      <Wallet :size="18" class="text-brand-600" aria-hidden="true" />Pagos
      <span class="rounded-full px-2.5 py-0.5 text-xs font-semibold" :class="estado.clase">{{ estado.texto }}</span>
      <span v-if="dias" class="text-sm font-normal text-brand-700">{{ dias }}</span>
    </h3>
    <div class="grid gap-3.5 sm:grid-cols-3">
      <label class="etiqueta">Fecha de pago
        <input v-model="form.fechaPago" type="date" class="campo" />
      </label>
      <label class="etiqueta">Ha pagado hasta
        <input v-model="form.pagadoHasta" type="date" class="campo" @change="alCambiarPagadoHasta" />
      </label>
      <label class="etiqueta">Teléfono de contacto de esta empresa (opcional)
        <input v-model.trim="form.contactoPago" type="tel" inputmode="tel" class="campo" maxlength="40" placeholder="Opcional" />
        <span class="text-xs font-normal text-brand-700">Si se deja vacío, se usa el de todas las empresas.</span>
      </label>
    </div>
    <p class="flex items-start gap-1.5 text-xs text-brand-700">
      <CalendarClock :size="14" class="mt-0.5 shrink-0" aria-hidden="true" />
      Los administradores reciben un aviso desde 7 días antes de la fecha de pago y mientras esté vencido, salvo que «ha pagado hasta» cubra esa fecha.
      Al indicar hasta cuándo pagó, la próxima fecha de pago se propone para el día siguiente.
    </p>
    <p v-if="empresa.pagos.contacto.telefono" class="flex items-center gap-1.5 text-sm text-brand-800">
      <Phone :size="15" aria-hidden="true" />Contacto que verán: <b>{{ empresa.pagos.contacto.nombre ? empresa.pagos.contacto.nombre + ' · ' : '' }}{{ empresa.pagos.contacto.telefono }}</b>
    </p>
    <p v-else class="text-sm text-amber-900">Todavía no hay un número de contacto para pagos: configúralo en «Contacto para pagos» de la lista de empresas.</p>
    <div class="flex flex-wrap items-center justify-between gap-2">
      <button type="button" class="btn-borde min-h-11 text-sm" :class="empresa.activa ? '' : '!border-emerald-600 !text-emerald-700'" @click="emit('alternar', empresa)">
        <Power :size="16" aria-hidden="true" />{{ empresa.activa ? 'Desactivar la empresa' : 'Activar la empresa' }}
      </button>
      <button class="btn min-h-11" :disabled="guardando">{{ guardando ? 'Guardando…' : 'Guardar pagos' }}</button>
    </div>
  </form>
</template>
