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

<style>
p {
    font-size: 24px;
    font-weight: bold;
}

.card-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
    justify-content: center;
    border: 2px solid black;
}

.image {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 10px;
}

.stats {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 20px;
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

button:disabled {
    background-color: #ccc;
    cursor: not-allowed;
    opacity: 0.6;
}
</style>