<script setup lang="ts">
import Presentacion from './components/Presentacion.vue';

const props = defineProps({
    nombreBiblioteca: {
        type: String,
        required: true
    },
    cantidadInicial: {
        type: Number,
        required: true
    }
});
</script>
<template>
  <main class="contenedor">
    <Presentacion
      nombreBiblioteca="Biblioteca Municipal"
      :cantidadInicial="50"
    />
  </main>
</template>