<script setup>
import { ref, watch, nextTick, onMounted } from 'vue'

// Área de texto que empieza con las filas indicadas y crece sola mientras se escribe (sin barra de desplazamiento).
// Es un campo de una sola línea que crece si el texto es largo: Enter no agrega saltos y los pegados se aplanan.
// Con `v-model.trim` se quitan los espacios de los extremos al salir del campo.
const [modelo, mods] = defineModel({ type: String, default: '', set: (v) => v.replace(/[\r\n]+/g, ' ') })
const props = defineProps({ filas: { type: Number, default: 1 } })
const area = ref(null)

function ajustar() {
  const el = area.value
  if (!el) return
  el.style.height = 'auto'
  el.style.height = `${el.scrollHeight + el.offsetHeight - el.clientHeight}px`
}
onMounted(ajustar)
watch(modelo, () => nextTick(ajustar))
</script>

<template>
  <textarea ref="area" v-model="modelo" :rows="props.filas" class="campo resize-none overflow-hidden leading-6" @keydown.enter.prevent @blur="mods.trim && (modelo = modelo.trim())" />
</template>
