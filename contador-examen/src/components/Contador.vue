<!-- Props y Emits -->
<script setup lang="ts">
import { ref, provide, type Ref } from 'vue';
import BotonesContado from './BotonesContado.vue';

const props=defineProps({
    valorInicial:{
        type:Number,
        required:true
    },
    valorIncrementado:{
        type:Number,
        required:true
    },
    valorDecrementado:{
        type:Number,
        required:true
    }
})
const numero=ref(props.valorInicial)

function Incrementar(valor:number):void {
    numero.value+=valor
}
function Decrementar(valor:number):void {
    numero.value-=valor
}


</script>

<template>
    <h2>contador {{ numero }}</h2>
    <BotonesContado
    :valorIncrementado="props.valorIncrementado"
    :valorDecrementado="props.valorDecrementado"
    @eventoIncremento="Incrementar"
    @eventoDecremento="Decrementar"
    ></BotonesContado>
</template>

<!-- Provide e Inject -->
<!-- <script setup lang="ts">
import { ref, provide, type Ref } from 'vue';
import BotonesContado from './BotonesContado.vue';

// Recibir propiedades
const props = defineProps({
    valorInicial: {
        type: Number,
        required: true
    },
    valorIncremento: {
        type: Number,
        required: true
    },
    valorDecremento: {
        type: Number,
        required: true
    }
});

// Crear variable reactiva
const numero = ref<number>(props.valorInicial);

// Función incrementar
function Incrementar(valor: number): void {
    numero.value += valor;
}

// Función decrementar
function Decrementar(valor: number): void {
    numero.value -= valor;
}

// Definir la estructura de la información compartida
export interface Datamodel {
    valor: Ref<number>;
    Incrementar: (valor: number) => void;
    Decrementar: (valor: number) => void;
}

// Compartir información con los componentes descendientes
provide('informacion', {
    valor: numero,
    Incrementar,
    Decrementar
} as Datamodel);

</script>

<template>
    <section>
        <h2>Contador: {{ numero }}</h2>

        <BotonesContado
            :valorIncremento="props.valorIncremento"
            :valorDecremento="props.valorDecremento"
        />
    </section>
</template> -->
