<template>
  <div>
    <h1>Actividad 13</h1>
    
    <p>Escribe el nombre de un pokemon:</p>
    <input type="text" v-model="buscar">
    <button @click="traerPokemon">Cargar</button>

    <br><br>

    <div v-if="error">
      <b>Error: No se encontro nada</b>
    </div>

    <div v-if="datos">
      <h2>{{ datos.name }}</h2>
      
      <img :src="datos.sprites.other['official-artwork'].front_default" width="200">
      
      <p>Audio del pokemon:</p>
      <audio controls :src="datos.cries.latest"></audio>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';

const buscar = ref('');
const datos = ref(null);
const error = ref(false);

function traerPokemon() {
  error.value = false;
  datos.value = null;

  axios.get('https://pokeapi.co/api/v2/pokemon/' + buscar.value.toLowerCase())
    .then(res => {
      datos.value = res.data;
    })
    .catch(err => {
      error.value = true;
      console.log(err);
    });
}
</script>

<style>


h1 {
  text-decoration: underline;
}
</style>