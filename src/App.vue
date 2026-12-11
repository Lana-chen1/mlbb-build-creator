<template>
  <div id="app">


    <div v-if="currentPage === 'home'" class="home-page">
      <header>
        <h1>⚔️ MLBB BUILD CREATOR</h1>
        <p>Create and save your Mobile Legends builds!</p>
      </header>

      <div class="home-content">
        <h2>WELCOME, PLAYER!</h2>
        <p>
          Create your own Mobile Legends builds.
          Choose your hero, Battle Spell and items
          to prepare your strategy!
        </p>

        <button class="start-button" @click="currentPage = 'creator'">
          CREATE BUILD
        </button>
      </div>

      <footer>
        MLBB Build Creator | Vue.js Project
      </footer>
    </div>


    <div v-else>
      <header>
        <h1>⚔️ MLBB BUILD CREATOR</h1>
        <p>Create and save your Mobile Legends builds!</p>
        <button class="home-button" @click="currentPage = 'home'">
          ← Home
        </button>
      </header>

      <main>
        <section class="card">
          <h2>Create Your Build</h2>

          <label>Build Name</label>
          <input
            v-model="buildName"
            type="text"
            placeholder="Enter your build name"
          >

          <label>Select Hero</label>
          <select v-model="selectedHero">
            <option v-for="hero in heroes" :key="hero">
              {{ hero }}
            </option>
          </select>

          <label>Select Battle Spell</label>
          <select v-model="selectedSpell">
            <option v-for="spell in spells" :key="spell">
              {{ spell }}
            </option>
          </select>

          <label>Select Items (Maximum 3)</label>

          <div class="items">
            <button
              v-for="item in items"
              :key="item"
              @click="selectItem(item)"
              :class="{ selected: selectedItems.includes(item) }"
            >
              {{ selectedItems.includes(item) ? '✓ ' : '+ ' }}
              {{ item }}
            </button>
          </div>

          <p class="message" v-if="message">
            {{ message }}
          </p>

          <button class="save-button" @click="saveBuild">
            Save Build
          </button>
        </section>

        <section class="card">
          <h2>My Saved Builds</h2>

          <p v-if="savedBuilds.length === 0">
            No builds saved yet.
          </p>

          <div
            class="build"
            v-for="build in savedBuilds"
            :key="build.id"
          >
            <h3>{{ build.name }}</h3>

            <p><strong>Hero:</strong> {{ build.hero }}</p>
            <p><strong>Battle Spell:</strong> {{ build.spell }}</p>
            <p><strong>Items:</strong> {{ build.items.join(', ') || 'None' }}</p>

            <button class="delete-button" @click="deleteBuild(build.id)">
              Delete Build
            </button>
          </div>
        </section>
      </main>

      <footer>
        MLBB Build Creator | Vue.js Project
      </footer>
    </div>

  </div>
</template>

<script>
export default {
  name: 'App',

  data() {
    return {
      currentPage: 'home',

      buildName: '',
      selectedHero: 'Layla',
      selectedSpell: 'Flicker',
      selectedItems: [],
      message: '',

      heroes: [
        'Layla',
        'Miya',
        'Tigreal',
        'Angela',
        'Eudora',
        'Nana',
        'Chou',
        'Lesley'
      ],

      spells: [
        'Flicker',
        'Retribution',
        'Purify',
        'Sprint',
        'Inspire',
        'Flameshot'
      ],

      items: [
        'Warrior Boots',
        'Magic Shoes',
        'Blade of Despair',
        'Holy Crystal',
        'Immortality',
        'Athena Shield'
      ],

      savedBuilds: []
    }
  },

  mounted() {
    var builds = localStorage.getItem('mlbb-builds')

    if (builds) {
      try {
        this.savedBuilds = JSON.parse(builds)
      } catch (error) {
        this.savedBuilds = []
      }
    }
  },

  methods: {
    selectItem(item) {
      var index = this.selectedItems.indexOf(item)

      if (index !== -1) {
        this.selectedItems.splice(index, 1)
      } else if (this.selectedItems.length < 3) {
        this.selectedItems.push(item)
      } else {
        this.message = 'You can select only 3 items!'
        return
      }

      this.message = ''
    },

    saveBuild() {
      if (!this.buildName.trim()) {
        this.message = 'Please enter a build name!'
        return
      }

      var newBuild = {
        id: Date.now(),
        name: this.buildName,
        hero: this.selectedHero,
        spell: this.selectedSpell,
        items: this.selectedItems.slice()
      }

      this.savedBuilds.unshift(newBuild)

      localStorage.setItem(
        'mlbb-builds',
        JSON.stringify(this.savedBuilds)
      )

      this.buildName = ''
      this.selectedItems = []
      this.message = 'Build saved successfully!'
    },

    deleteBuild(id) {
      this.savedBuilds = this.savedBuilds.filter(function(build) {
        return build.id !== id
      })

      localStorage.setItem(
        'mlbb-builds',
        JSON.stringify(this.savedBuilds)
      )

      this.message = 'Build deleted!'
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b1220;
  color: white;
}

header {
  text-align: center;
  padding: 30px 15px;
  background: #17243a;
  border-bottom: 2px solid #eab308;
}

header h1 {
  color: #facc15;
  margin: 0 0 10px;
}

header p {
  color: #cbd5e1;
}

/* HOME PAGE */

.home-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.home-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 40px 20px;
}

.home-content h2 {
  color: #facc15;
  font-size: 36px;
  margin-bottom: 15px;
}

.home-content p {
  color: #cbd5e1;
  max-width: 550px;
  line-height: 1.7;
  margin-bottom: 30px;
}

.start-button {
  padding: 16px 40px;
  background: #eab308;
  color: #172033;
  font-size: 17px;
  border-radius: 8px;
  transition: 0.3s;
}

.start-button:hover {
  background: #facc15;
  transform: scale(1.05);
}

.home-button {
  margin-top: 15px;
  background: #293950;
  color: white;
  border: 1px solid #475569;
}

/* BUILD CREATOR */

main {
  width: 90%;
  max-width: 1000px;
  margin: 30px auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.card {
  background: #17243a;
  padding: 22px;
  border-radius: 12px;
  border: 1px solid #334155;
}

h2 {
  color: #facc15;
  margin-top: 0;
}

label {
  display: block;
  margin: 15px 0 7px;
  color: #cbd5e1;
}

input,
select {
  width: 100%;
  padding: 12px;
  border-radius: 7px;
  border: 1px solid #475569;
  background: #0b1220;
  color: white;
}

.items {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-top: 10px;
}

button {
  cursor: pointer;
  border: none;
  padding: 11px;
  border-radius: 7px;
  font-weight: bold;
}

.items button {
  background: #293950;
  color: white;
  border: 1px solid #475569;
}

.items button.selected {
  background: #854d0e;
  border-color: #facc15;
}

.save-button {
  width: 100%;
  margin-top: 18px;
  background: #eab308;
  color: #172033;
}

.build {
  background: #24344c;
  padding: 15px;
  margin-top: 12px;
  border-radius: 8px;
  overflow-wrap: anywhere;
}

.build h3 {
  color: #facc15;
}

.delete-button {
  background: #991b1b;
  color: white;
}

.message {
  color: #86efac;
  font-size: 14px;
}

footer {
  text-align: center;
  padding: 20px;
  color: #94a3b8;
}

@media (max-width: 700px) {
  main {
    grid-template-columns: 1fr;
  }

  .home-content h2 {
    font-size: 28px;
  }
}
</style>
