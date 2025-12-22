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

<style scoped>
.guion-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 40px;
    padding: 50px 40px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
    animation: slideIn 0.5s ease-out;
    width: 100%;
    max-width: 950px;
    justify-content: center;
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.mensaje {
    padding: 32px;
    border-radius: 12px;
    width: 100%;
    text-align: center;
    animation: fadeIn 0.6s ease-out 0.2s backwards;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: scale(0.95);
    }

    to {
        opacity: 1;
        transform: scale(1);
    }
}

.mensaje p {
    margin: 12px 0;
    font-size: 22px;
    font-weight: 600;
    line-height: 1.6;
}

.mensaje p:first-child {
    font-size: 26px;
    font-weight: 700;
}

.mensaje-victoria {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    box-shadow: 0 8px 24px rgba(102, 126, 234, 0.4);
}

.mensaje-derrota {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    color: white;
    box-shadow: 0 8px 24px rgba(245, 87, 108, 0.4);
}

button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 14px 32px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    font-size: 18px;
    letter-spacing: 0.5px;
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
    transition: all 0.3s ease;
    text-transform: uppercase;
}

button:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(102, 126, 234, 0.6);
}

button:active {
    transform: translateY(0);
    box-shadow: 0 2px 8px rgba(102, 126, 234, 0.4);
}
</style>