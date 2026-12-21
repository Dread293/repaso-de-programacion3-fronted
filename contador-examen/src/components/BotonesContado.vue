
<!-- Props y Emits -->
<script setup lang="ts">
const props=defineProps({
    valorIncrementado:{
        type:Number,
        requiered:true
    },
    valorDecrementado:{
        type:Number,
        requiered:true
    }
})

const emit=defineEmits([
    'eventoIncremento',
    'eventoDecremento'
]);

function enviarIncremento():void {
    emit('eventoIncremento', props.valorIncrementado)
}
function enviarDecremento():void {
    emit('eventoDecremento',props.valorDecrementado)
}
</script>

<template>
    <section>
        <button @click="enviarIncremento">Incremento{{ props.valorIncrementado  }}</button>
        <button @click="enviarDecremento">decremento{{ props.valorDecrementado }} </button>
    </section>
</template>




<!-- Provide e Inject -->
<!-- <script setup lang="ts">
import { inject } from 'vue';
import type { Datamodel } from './Contador.vue';

// Recibir propiedades
const props = defineProps({
    valorIncremento: {
        type: Number,
        required: true
    },
    valorDecremento: {
        type: Number,
        required: true
    }
});

// Recibir información del componente proveedor
const informacion = inject<Datamodel>('informacion');

</script>

<template>
    <section>
        <button @click="informacion?.Incrementar(props.valorIncremento)">
            Incrementar (+{{ props.valorIncremento }})
        </button>

        <button @click="informacion?.Decrementar(props.valorDecremento)">
            Decrementar (-{{ props.valorDecremento }})
        </button>
    </section>
</template> -->
