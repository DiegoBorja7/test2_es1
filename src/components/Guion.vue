<template>
    <div class="guion-container">
        <div v-if="puntaje >= 10" class="mensaje mensaje-victoria">
            <p>Alcanzaste {{ puntaje }} puntos</p>
            <p>Felicitaciones has ganado un premio de $1.000,00</p>
        </div>
        <div v-else-if="intento >= 5" class="mensaje mensaje-derrota">
            <p>Has alcanzado tus 5 intentos</p>
            <p>Puntaje final: {{ puntaje }}</p>
            <p>El juego ha terminado, intentalo nuevamente</p>
        </div>
        <button @click="$emit('reiniciar-juego')">Jugar de nuevo</button>
    </div>

</template>

<script>
export default {
    props: {
        puntaje: {
            type: Number,
            required: true
        },
        intento: {
            type: Number,
            required: true
        }
    }
}

</script>

<style>
.guion-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
    justify-content: center;
    border: 2px solid black;
    padding: 20px;
}

.mensaje {
    padding: 20px;
    border-radius: 10px;
}

.mensaje p {
    margin: 10px 0;
    font-size: 24px;
    font-weight: bold;
}

.mensaje-victoria {
    background-color: #a5cbff;
    border: 2px solid #3106cb;
    color: #2c1a6f;
}

.mensaje-derrota {
    background-color: #f8d7da;
    border: 2px solid #dc3545;
    color: #721c24;
}

button {
    background-color: white;
    color: black;
    padding: 10px 20px;
    border: 2px solid black;
    cursor: pointer;
    font-weight: bold;
    font-size: 20px;
}

button:hover {
    background-color: #f5f5f5;
}
</style>