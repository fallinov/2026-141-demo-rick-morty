<template>
  <v-container>
    <h1 class="text-h4 my-4">Personnages Rick & Morty</h1>

    <!-- Chargement (skeleton) -->
    <v-row v-if="loading">
      <v-col v-for="n in 8" :key="n" cols="12" sm="6" md="4" lg="3">
        <v-skeleton-loader type="image, heading, text, text" />
      </v-col>
    </v-row>

    <!-- Erreur -->
    <v-alert v-else-if="error" type="error" class="my-4">
      {{ error }}
    </v-alert>

    <!-- TODO : Liste des personnages -->
    <v-row v-else>
      <v-col
          v-for="character in characters"
          :key="character.id"
          cols="12" sm="6" md="4" lg="3"
      >
        <v-card class="h-100">
          <v-img :src="character.image" :alt="character.name" height="200" cover />
          <v-card-title>{{ character.name }}</v-card-title>
          <v-card-text>
            <v-chip
                :color="statusColor(character.status)"
                size="small"
                class="mr-4"
            >
              {{ character.status }}
            </v-chip>
            <v-chip size="small">
              {{ character.species }}
            </v-chip>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>


  </v-container>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// État réactif
const characters = ref([])
const loading = ref(true)
const error = ref(null)

// Fonctions

/**
 * Retourne la couleur correspondante au status
 * @param status - Status de personnage : Alive, Dead, unknow
 * @returns {*|string} - Retourne la couleur du status, gris par défaut
 */
function statusColor(status) {
  const colors = { Alive: 'green', Dead: 'red', unknown: 'grey' }
  return colors[status] || 'grey'
}

// TODO : Charger les personnages depuis l'API Rick and Morty
// URL : https://rickandmortyapi.com/api/character
// La réponse contient { info: {...}, results: [...] }
onMounted(async () => {
  try {
    // TODO : fetch + vérification response.ok + extraction des résultats
    const response = await fetch('https://rickandmortyapi.com/api/character')
    // console.log(response)
    if (!response.ok) {
      throw new Error(`Erreur HTTP ${response.status}`)
    }

    const data = await response.json() // Transforme la réponse JSON en JavaScipt
    // console.log(data)
    characters.value = data.results

  } catch (err) {
    error.value = `Impossible de charger les personnages : ${err.message}`
  } finally {
    loading.value = false
  }
})
</script>
