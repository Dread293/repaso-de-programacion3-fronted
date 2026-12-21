
<script setup lang="ts">
import { ref } from 'vue';
import BotonesInventario from './BotonesInventario.vue';

// Recibimos la cantidad inicial
const props = defineProps({
    cantidadInicial: {
        type: Number,
        required: true
    }
});

// Creamos una variable reactiva
const cantidad = ref(props.cantidadInicial);

// Función para aumentar los libros
function Incrementar(valor: number): void {
    cantidad.value += valor;
}

// Función para disminuir los libros
function Decrementar(valor: number): void {
    cantidad.value -= valor;

    if (cantidad.value < 0) {
        cantidad.value = 0;
    }
}
</script>

<template>
    <section>
        <h2>Inventario de libros</h2>

        <h3>Cantidad actual: {{ cantidad }}</h3>

        <BotonesInventario
            :valorIncremento="2"
            :valorDecremento="3"
            @eventoIncremento="Incrementar"
            @eventoDecremento="Decrementar"
        />
    </section>
</template>
