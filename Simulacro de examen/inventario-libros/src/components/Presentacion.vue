
<script setup lang="ts">
import Inventario from './Inventario.vue';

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
    <section>
        <h1>{{ props.nombreBiblioteca }}</h1>

        <Inventario :cantidadInicial="props.cantidadInicial" />
    </section>
</template>
