<template>
    <div class="card-container">
        <div class="stats">
            <p>Puntaje: {{ puntaje }}</p>
            <p>Intento: {{ intento }}</p>
        </div>

        <div class="image">
            <Image v-for="(img, index) in imagenes" :key="index" :src="img.imagen" :texto="img.texto" />
        </div>

        <button @click="jugar" type="button" :disabled="juegoTerminado">Jugar</button>
    </div>
</template>

<script>
import Image from './Image.vue'
import YesNoAPI from '../clients/YesNoApi.js'

export default {
    components: {
        Image
    },
    data() {
        return {
            imagenes: [
                {
                    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/1.svg',
                    texto: 'XXXXXXXXXXXXXXXXX'
                },
                {
                    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/2.svg',
                    texto: 'XXXXXXXXXXXXXXXXX'
                },
                {
                    imagen: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/dream-world/3.svg',
                    texto: 'XXXXXXXXXXXXXXXXX'
                }
            ]
        }
    },
    props: {
        puntaje: {
            type: Number,
            required: true
        },
        intento: {
            type: Number,
            required: true
        },
        juegoTerminado: {
            type: Boolean,
            required: true
        }
    },
    methods: {
        async jugar() {
            this.$emit('incrementar-intento');
            for (let i = 0; i < this.imagenes.length; i++) {
                const respuesta = await YesNoAPI();
                this.imagenes[i].imagen = respuesta.image;
                this.imagenes[i].texto = respuesta.answer.toUpperCase();
            }
            this.calcularPuntaje();
        },
        calcularPuntaje() {
            const contadorYes = this.imagenes.filter(img => img.texto === 'YES').length;

            let puntos = 0;
            if (contadorYes === 3) {
                puntos = 5;
            } else if (contadorYes === 2) {
                puntos = 2;
            } else if (contadorYes === 1) {
                puntos = 1;
            }

            if (puntos > 0) {
                this.$emit('incrementar-puntaje', puntos);
            }
        }
    }
}

</script>

<style scoped>
.card-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 40px;
    padding: 50px 40px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    width: 100%;
    max-width: 950px;
}

.card-container:hover {
    transform: translateY(-4px);
    box-shadow: 0 15px 50px rgba(0, 0, 0, 0.2);
}

.stats {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 24px;
    width: 100%;
    justify-content: center;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 16px 24px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.stats p {
    font-size: 20px;
    font-weight: 600;
    color: white;
    margin: 0;
    letter-spacing: 0.5px;
}

.image {
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: space-evenly;
    gap: 20px;
    padding: 30px 20px;
    background: #f8f9fa;
    border-radius: 12px;
    width: 100%;
    box-sizing: border-box;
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

button:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(102, 126, 234, 0.6);
}

button:active:not(:disabled) {
    transform: translateY(0);
    box-shadow: 0 2px 8px rgba(102, 126, 234, 0.4);
}

button:disabled {
    background: #cbd5e0;
    cursor: not-allowed;
    opacity: 0.6;
    box-shadow: none;
}
</style>