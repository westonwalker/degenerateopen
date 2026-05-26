<script setup>
import { ref } from "vue";
import SiteNav from "../components/SiteNav.vue";

const otherTeams = [
	{
		name: "Team David",
		place: "T-2nd",
		players: ["Reid", "Moz", "Brandon", "Nolan"],
		captain: "Reid",
		score: "-5",
	},
	{
		name: "Team Robertson",
		place: "T-2nd",
		players: ["Tommy", "Blake", "Cody", "Joe Worms"],
		captain: "Tommy",
		score: "-5",
	},
	{
		name: "Team Seitz",
		place: "4th",
		players: ["Jordan", "Jon", "Jason", "Carl"],
		captain: "Jordan",
		score: "-1",
	},
	{
		name: "Team Smith",
		place: "5th",
		players: ["Brady", "Kevin", "Joe Waters", "Sebastion"],
		captain: "Brady",
		score: "+1",
	},
];

const imageFileNames = [
	"image_123650291 (1).jpeg",
	"image_123650291 (2).jpeg",
	"image_123650291 (3).jpeg",
	"image_123650291 (4).jpeg",
	"image_50437121 (1) (1).jpg",
	"image_50444289.jpg",
	"image_50456577.jpeg",
	"image_50753281.jpeg",
	"image_50756609 (1) (1).jpg",
	"image_50769409.jpg",
	"image_6209779 (1).jpeg",
	"image_6209779 (2).jpeg",
	"image_6209779 (3).jpeg",
	"image_6209779 (4).jpeg",
	"image_6209779 (5).jpeg",
	"image_6209779 (6).jpeg",
	"image_6209779.jpeg",
	"image_67151361.jpeg",
	"image_67184641 (1) (1).jpg",
	"image_67213313.jpeg",
	"image_67217665.jpeg",
	"image_67220993.jpg",
	"image_67225857.jpeg",
	"image_67510785.jpeg",
];

const highlightImages = imageFileNames.map((fileName, index) => ({
	id: `highlight-${index + 1}`,
	alt: `2026 Degenerate Open highlight ${index + 1}`,
	url: `https://media.degenerateopen.com/${encodeURIComponent(fileName)}`,
}));

const selectedHighlight = ref(null);

function openHighlight(image) {
	selectedHighlight.value = image;
}

function closeHighlight() {
	selectedHighlight.value = null;
}
</script>

<template>
	<main class="app-shell">
		<SiteNav />

		<section class="home-content">
			<article class="champions-card" aria-labelledby="champions-title">
				<div class="champions-heading">
					<div>
						<p class="eyebrow champions-eyebrow">
							2026 Degenerate Open Champions
						</p>
						<div class="champions-title-row">
							<span class="trophy" aria-hidden="true">🏆</span>
							<h1 id="champions-title">Team Walker</h1>
						</div>
					</div>
				</div>

				<div class="champions-body">
					<ul class="champion-list" aria-label="Team Walker roster">
						<li>
							<span>Weston Walker</span>
							<span class="captain-badge" aria-label="Captain"
								>C</span
							>
						</li>
						<li>Nick Jefferson</li>
						<li>Trey David</li>
						<li>Bill David</li>
					</ul>

					<div class="winning-score">
						<span>Winning score</span>
						<strong>-6</strong>
					</div>
				</div>
			</article>

			<section class="results-section" aria-labelledby="results-title">
				<div class="results-grid">
					<article
						v-for="team in otherTeams"
						:key="team.name"
						class="result-card"
					>
						<div class="result-heading">
							<p class="eyebrow result-place">
								{{ team.place }} place
							</p>
							<h3>{{ team.name }}</h3>
						</div>

						<div class="result-body">
							<ul
								class="result-roster"
								:aria-label="`${team.name} roster`"
							>
								<li
									v-for="player in team.players"
									:key="player"
								>
									{{ player }}
									<span
										v-if="player === team.captain"
										class="captain-badge captain-badge-small"
										aria-label="Captain"
									>
										C
									</span>
								</li>
							</ul>

							<div class="result-score">
								<span>Final score</span>
								<strong>{{ team.score }}</strong>
							</div>
						</div>
					</article>
				</div>
			</section>

			<section
				class="highlights-section"
				aria-labelledby="highlights-title"
			>
				<h2 id="highlights-title">Highlights</h2>
				<div class="highlight-grid">
					<button
						v-for="image in highlightImages"
						:key="image.id"
						type="button"
						class="highlight-tile"
						@click="openHighlight(image)"
					>
						<img :src="image.url" :alt="image.alt" loading="lazy" />
					</button>
				</div>
			</section>
		</section>

		<div
			v-if="selectedHighlight"
			class="highlight-modal"
			role="dialog"
			aria-modal="true"
			:aria-label="selectedHighlight.alt"
			@click.self="closeHighlight"
		>
			<button
				type="button"
				class="modal-close"
				aria-label="Close highlight image"
				@click="closeHighlight"
			>
				Close
			</button>
			<img :src="selectedHighlight.url" :alt="selectedHighlight.alt" />
		</div>
	</main>
</template>
