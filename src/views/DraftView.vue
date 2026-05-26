<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'

const captains = [
  {
    id: 'reid-david',
    name: 'Reid David',
    callSign: 'Captain 3-Putt',
    strengths: 'Sometimes maybe good',
    weaknesses: 'Sometimes maybe shit',
  },
  {
    id: 'brady-smith',
    name: 'Brady Smith',
    callSign: 'Short Grass',
    strengths: "Nice clubs, doesn't drink while playing",
    weaknesses: 'Extremely suspect rangefinder',
  },
  {
    id: 'tommy-robertson',
    name: 'Tommy Robertson',
    callSign: 'Bucket Hat',
    strengths: 'Solid player, left-handed',
    weaknesses: '34 surgeries; drafts players like the Cleveland Browns',
  },
  {
    id: 'jordan-seitz',
    name: 'Jordan Seitz',
    callSign: 'Club Hoarder',
    strengths: 'Good music, cool gadgets, occasional clutch putts',
    weaknesses: 'Will lose most of his money on dice',
  },
  {
    id: 'wes-walker',
    name: 'Wes Walker',
    callSign: 'Leave It In',
    strengths: 'Solid golfer, solid stick work',
    weaknesses: 'Knows nobody; slightly awkward',
  },
]

const draftClass = [
  {
    id: 'kevin-rose',
    name: 'Kevin Rose',
    handicap: '20',
    callSign: 'Softest Hands in the Midwest',
    strengths: 'Solid player, carries 23 cigars, will sink at least one 59-foot putt',
    weaknesses: "Doesn't drive the cart",
  },
  {
    id: 'nick-jefferson',
    name: 'Nick Jefferson',
    handicap: '18',
    callSign: 'Hook & Hope',
    strengths: 'Can play great golf, has some swag',
    weaknesses: "Can also play like it's his first round ever",
  },
  {
    id: 'blake-rynearson',
    name: 'Blake Rynearson',
    handicap: '20',
    callSign: 'Receipt',
    strengths: "Massive truck, allegedly has Livvy Dunne's digits",
    weaknesses: 'Possible jet lag',
  },
  {
    id: 'nolan-rynearson',
    name: 'Nolan Rynearson',
    handicap: '20',
    callSign: 'Sunscreen',
    strengths: 'Occasional 2005 Tiger Woods shots',
    weaknesses: 'Pulls driver on par 3s; never knows where his ball is',
  },
  {
    id: 'cody-cunningham',
    name: 'Cody Cunningham',
    handicap: '20',
    callSign: 'Chody Cuminhand',
    strengths: 'Still full of creatine; will invite you to his wedding',
    weaknesses: "Can't load a dishwasher; unclear if from Peoria or Chicago",
  },
  {
    id: 'jon-rham',
    name: 'Jon Rham',
    handicap: '17',
    callSign: 'Jon Rham',
    strengths: 'Might actually be Jon Rahm',
    weaknesses: 'Might not be Jon Rahm',
  },
  {
    id: 'joe-waters',
    name: 'Joe Waters',
    handicap: '20',
    callSign: 'Step Daddy',
    strengths: 'Will caddy even when playing like trash',
    weaknesses: 'Will fuck your mom',
  },
  {
    id: 'trey-david',
    name: 'Trey David',
    handicap: '400',
    callSign: 'Epipen',
    strengths: 'Will hit some shots; keeps the group stocked with Coors Light',
    weaknesses: "Can't eat steak; talks shit even to teammates",
  },
  {
    id: 'joe-worms',
    name: 'Joe Worms',
    handicap: '18',
    callSign: '401K',
    strengths: 'Fun guy; will help your retirement plans',
    weaknesses: 'Hungover and underslept',
  },
  {
    id: 'sebastian-estes',
    name: 'Sebastian Estes',
    handicap: '23',
    callSign: 'Fake ID',
    strengths: 'Ball goes straight',
    weaknesses: 'Bad influence; convinces you that you can carry water 260 yards',
  },
  {
    id: 'kris-mozdale',
    name: 'Kris Mozdale',
    handicap: '16',
    callSign: 'The Tiller',
    strengths: 'Clutch player; David Ortiz vibes',
    weaknesses: 'Possible jet lag; may tase you',
  },
  {
    id: 'jason-sloman',
    name: 'Jason Sloman',
    handicap: '25',
    callSign: 'Forearm',
    strengths: 'Reigning champion; elite at 3D printing',
    weaknesses: 'Probably lost money on dice',
  },
  {
    id: 'brandon-howard',
    name: 'Brandon Howard',
    handicap: '18',
    callSign: 'Phone Call',
    strengths: 'Can sell anything; great putter',
    weaknesses: 'One-handed swings due to phone usage',
  },
  {
    id: 'bill-david',
    name: 'Bill David',
    handicap: 'Unknown',
    callSign: 'What Club Should I Use',
    strengths: 'Sneaky good shots; plays from the gold tees',
    weaknesses: 'Carries too much cash',
  },
  {
    id: 'carl-keehn',
    name: 'Carl Keehn',
    handicap: '21',
    callSign: 'Abercrombie',
    strengths: 'Gives good putting lines; classy watch',
    weaknesses: "Too nice; won't talk shit",
  },
]

const rounds = 3
const mode = ref('snake')
const screen = ref('home')
const captainOrder = ref([...captains])
const picks = ref([])
const draggedPlayerId = ref(null)
const draftGridEl = ref(null)
const draftGridHeight = ref(null)
const router = useRouter()
let draftGridObserver

const draftSlots = computed(() => {
  return Array.from({ length: rounds }, (_, roundIndex) => {
    const order =
      mode.value === 'snake' && roundIndex % 2 === 1
        ? [...captainOrder.value].reverse()
        : [...captainOrder.value]

    return order.map((captain, pickIndex) => ({
      id: `round-${roundIndex + 1}-pick-${pickIndex + 1}`,
      round: roundIndex + 1,
      captain,
      overall: roundIndex * captains.length + pickIndex + 1,
    }))
  }).flat()
})

const currentSlot = computed(() => draftSlots.value[picks.value.length])
const draftedIds = computed(() => new Set(picks.value.map((pick) => pick.player.id)))
const availablePlayers = computed(() => draftClass.filter((player) => !draftedIds.value.has(player.id)))
const completed = computed(() => picks.value.length === draftSlots.value.length)

const teams = computed(() => {
  return captainOrder.value.map((captain) => ({
    captain,
    players: picks.value
      .filter((pick) => pick.slot.captain.id === captain.id)
      .map((pick) => pick.player),
  }))
})

function shuffleCaptains() {
  const shuffled = [...captains]
  for (let i = shuffled.length - 1; i > 0; i -= 1) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]]
  }
  captainOrder.value = shuffled
}

function startDraft() {
  picks.value = []
  screen.value = 'board'
}

function moveCaptain(index, direction) {
  const nextIndex = index + direction
  if (nextIndex < 0 || nextIndex >= captainOrder.value.length) return

  const updated = [...captainOrder.value]
  ;[updated[index], updated[nextIndex]] = [updated[nextIndex], updated[index]]
  captainOrder.value = updated
}

function resetDraft() {
  picks.value = []
}

function backHome() {
  resetDraft()
  router.push('/')
}

function onDragStart(event, playerId) {
  draggedPlayerId.value = playerId
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.setData('text/plain', playerId)
}

function onDrop(event, slot) {
  if (!currentSlot.value || slot.id !== currentSlot.value.id) return
  const playerId = draggedPlayerId.value || event.dataTransfer.getData('text/plain')
  draftPlayer(playerId)
  draggedPlayerId.value = null
}

function draftPlayer(playerId) {
  if (!playerId || completed.value || draftedIds.value.has(playerId)) return
  const player = draftClass.find((candidate) => candidate.id === playerId)
  if (!player) return

  picks.value = [
    ...picks.value,
    {
      slot: currentSlot.value,
      player,
    },
  ]
}

function undoPick() {
  picks.value = picks.value.slice(0, -1)
}

function pickForSlot(slotId) {
  return picks.value.find((pick) => pick.slot.id === slotId)
}

function syncDraftGridHeight() {
  if (!draftGridEl.value) {
    draftGridHeight.value = null
    return
  }

  draftGridHeight.value = `${draftGridEl.value.offsetHeight}px`
}

async function observeDraftGrid() {
  await nextTick()
  draftGridObserver?.disconnect()

  if (!draftGridEl.value) {
    draftGridHeight.value = null
    return
  }

  syncDraftGridHeight()
  draftGridObserver = new ResizeObserver(syncDraftGridHeight)
  draftGridObserver.observe(draftGridEl.value)
}

onMounted(observeDraftGrid)

watch(screen, observeDraftGrid)

onBeforeUnmount(() => {
  draftGridObserver?.disconnect()
})
</script>

<template>
  <main class="app-shell">
    <section v-if="screen === 'home'" class="home-screen">
      <div class="home-copy">
        <p class="eyebrow">Saturday, May 23, 2026 - TPC Deere Run</p>
        <h1>Degenerate Open Draft Board</h1>
        <p class="lede">
          Five captains draft three players each for the Saturday four-man scramble.
        </p>

        <div class="draft-setting" aria-label="Draft order setting">
          <span>Draft format</span>
          <div class="segmented-control">
            <button :class="{ active: mode === 'snake' }" @click="mode = 'snake'">
              Snake
            </button>
            <button :class="{ active: mode === 'standard' }" @click="mode = 'standard'">
              Standard
            </button>
          </div>
        </div>

        <div class="home-actions">
          <button class="secondary-action" @click="shuffleCaptains">
            Randomize Draft Order
          </button>
          <button class="primary-action" @click="startDraft">
            Start Draft
          </button>
        </div>
      </div>

      <div class="captain-panel" aria-label="Manual draft order">
        <div class="panel-header">
          <span>Draft order</span>
          <small>Move captains into position</small>
        </div>
        <article v-for="(captain, index) in captainOrder" :key="captain.id" class="captain-card">
          <span class="order-number">{{ index + 1 }}</span>
          <div class="captain-info">
            <div>
              <h2>{{ captain.name }}</h2>
              <p>{{ captain.callSign }}</p>
            </div>
            <span class="captain-token">{{ captain.id.split('-')[0] }}</span>
          </div>
          <div class="captain-move-controls">
            <button
              class="move-button"
              :disabled="index === 0"
              :aria-label="`Move ${captain.name} up`"
              @click="moveCaptain(index, -1)"
            >
              Up
            </button>
            <button
              class="move-button"
              :disabled="index === captainOrder.length - 1"
              :aria-label="`Move ${captain.name} down`"
              @click="moveCaptain(index, 1)"
            >
              Down
            </button>
          </div>
        </article>
      </div>
    </section>

    <section v-else class="board-screen">
      <header class="board-header">
        <div>
          <p class="eyebrow">{{ mode }} draft - 3 rounds</p>
          <h1>Draft Board</h1>
        </div>
        <div class="board-actions">
          <button class="secondary-action" @click="undoPick" :disabled="picks.length === 0">
            Undo
          </button>
          <button class="secondary-action" @click="resetDraft">Reset</button>
          <button class="secondary-action" @click="backHome">Home</button>
        </div>
      </header>

      <section class="current-pick" :class="{ complete: completed }">
        <template v-if="!completed">
          <span>On the clock</span>
          <strong>Pick {{ currentSlot.overall }}: {{ currentSlot.captain.name }}</strong>
          <small>Drag a player card into the highlighted slot, or use Draft on a card.</small>
        </template>
        <template v-else>
          <span>Draft complete</span>
          <strong>All teams are locked.</strong>
          <small>Undo or reset if the clubhouse has objections.</small>
        </template>
      </section>

      <div class="board-layout">
        <section ref="draftGridEl" class="draft-grid" aria-label="Draft picks">
          <div
            v-for="slot in draftSlots"
            :key="slot.id"
            class="draft-slot"
            :data-testid="`slot-${slot.overall}`"
            :data-current="currentSlot?.id === slot.id"
            :class="{
              current: currentSlot?.id === slot.id,
              filled: pickForSlot(slot.id),
            }"
            @dragover.prevent
            @drop="onDrop($event, slot)"
          >
            <div class="slot-meta">
              <span>Pick {{ slot.overall }}</span>
              <strong>Round {{ slot.round }}</strong>
            </div>
            <h2>{{ slot.captain.name }}</h2>
            <div v-if="pickForSlot(slot.id)" class="selected-player">
              <span>{{ pickForSlot(slot.id).player.name }}</span>
              <small>HC {{ pickForSlot(slot.id).player.handicap }}</small>
            </div>
            <div v-else class="empty-slot">
              Drop player here
            </div>
          </div>
        </section>

        <aside
          class="player-pool"
          :style="{ '--draft-grid-height': draftGridHeight }"
          aria-label="Available draft class"
        >
          <div class="pool-header">
            <div>
              <span>Draft class</span>
              <strong>{{ availablePlayers.length }} available</strong>
            </div>
            <small>{{ picks.length }} / {{ draftSlots.length }} drafted</small>
          </div>

          <div class="player-list">
            <article
              v-for="player in availablePlayers"
              :key="player.id"
              class="player-card"
              :data-testid="`player-${player.id}`"
              draggable="true"
              @dragstart="onDragStart($event, player.id)"
            >
              <div class="player-topline">
                <div>
                  <h2>{{ player.name }}</h2>
                  <p>{{ player.callSign }}</p>
                </div>
                <span>HC {{ player.handicap }}</span>
              </div>
              <dl>
                <div>
                  <dt>Strength</dt>
                  <dd>{{ player.strengths }}</dd>
                </div>
                <div>
                  <dt>Concern</dt>
                  <dd>{{ player.weaknesses }}</dd>
                </div>
              </dl>
              <button class="draft-button" @click="draftPlayer(player.id)" :disabled="completed">
                Draft
              </button>
            </article>
          </div>
        </aside>
      </div>

      <section class="team-summary" aria-label="Team summary">
        <article v-for="team in teams" :key="team.captain.id">
          <h2>{{ team.captain.name }}</h2>
          <ol>
            <li v-for="player in team.players" :key="player.id">
              {{ player.name }} <span>HC {{ player.handicap }}</span>
            </li>
          </ol>
        </article>
      </section>
    </section>
  </main>
</template>
