<template>
    <div class="container-main">
        <Card v-if="!juegoTerminado" :key="gameKey" :puntaje="puntaje" :intento="intento"
            :juegoTerminado="juegoTerminado" @incrementar-puntaje="sumarPuntaje" @incrementar-intento="intento++" />
        <Guion v-if="juegoTerminado" :puntaje="puntaje" :intento="intento" @reiniciar-juego="reiniciarJuego" />
    </div>

</template>

<script>
import Card from '../components/Card.vue'
import Guion from '../components/Guion.vue'

export default {
    name: 'App',
    data() {
        return {
            puntaje: 0,
            intento: 0,
            gameKey: 0
        }
    },
    components: {
        Card,
        Guion
    },
    computed: {
        juegoTerminado() {
            return this.puntaje >= 10 || this.intento >= 5;
        }
    },
    methods: {
        sumarPuntaje(puntos) {
            this.puntaje += puntos;
        },
        reiniciarJuego() {
            this.puntaje = 0;
            this.intento = 0;
            this.gameKey++; // Fuerza re-montaje de Card
        }
    }
}

</script>

<style>
.container-main {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    max-width: 600px;
    margin: 0 auto;
}
</style>