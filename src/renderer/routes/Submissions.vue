<style lang="css" scoped>
.submissions {
	padding: 18px 22px;
	max-width: 1100px;
}
.submissions h2 {
	color: #3c3a4d;
	font-size: 19px;
	margin: 6px 0 10px;
}
.submissions .intro {
	color: #66637a;
	margin: 0 0 16px;
}

/* featured */
.featured {
	background: linear-gradient(110deg, #ff8a1f 0%, #f26d00 55%, #c95600 100%);
	border-radius: 10px;
	box-shadow: 0 3px 10px #0002;
	color: #fff;
	display: flex;
	align-items: center;
	gap: 18px;
	margin-bottom: 26px;
	padding: 16px 20px;
}
.featured .avatar {
	background: #fff;
	border-radius: 50%;
	color: #f26d00;
	flex-shrink: 0;
	font-size: 34px;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
	width: 84px;
	height: 84px;
}
.featured .badge {
	background: #0003;
	border-radius: 3px;
	font-size: 11px;
	font-weight: bold;
	letter-spacing: 0.5px;
	padding: 2px 6px;
	text-transform: uppercase;
}
.featured h3 {
	font-size: 24px;
	margin: 6px 0 4px;
}
.featured p {
	margin: 0;
	opacity: 0.95;
}

/* toolbar */
.toolbar {
	display: flex;
	align-items: center;
	gap: 8px;
	margin-bottom: 14px;
}
.toolbar .author_input {
	border: 1px solid hsl(255 12% 73% / 1);
	border-radius: 3px;
	padding: 5px 6px;
}
.toolbar select {
	border: 1px solid hsl(255 12% 73% / 1);
	border-radius: 3px;
	padding: 5px 6px;
	min-width: 240px;
}

/* grid */
.grid {
	display: grid;
	grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
	gap: 14px;
}
.card {
	background: #fff;
	border: 1px solid hsl(255 12% 82% / 1);
	border-radius: 8px;
	overflow: hidden;
	display: flex;
	flex-direction: column;
}
.card .thumb {
	background: #222;
	cursor: pointer;
	object-fit: cover;
	width: 100%;
	aspect-ratio: 16 / 9;
}
.card .thumb.placeholder {
	background: linear-gradient(135deg, #ff8a1f, #c95600);
	color: #fff;
	font-size: 28px;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
}
.card .info {
	padding: 8px 10px;
	flex-grow: 1;
}
.card .title {
	color: #2f2d3d;
	font-weight: bold;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
}
.card .meta {
	color: #7a778c;
	font-size: 12px;
	margin-top: 2px;
}
.card .actions {
	border-top: 1px solid hsl(255 12% 88% / 1);
	display: flex;
	justify-content: space-between;
	padding: 6px 8px;
}
.card .actions button {
	background: none;
	border: none;
	border-radius: 3px;
	color: #4a4760;
	cursor: pointer;
	padding: 3px 6px;
}
.card .actions button:hover {
	background: hsl(338deg 37% 88%);
}
.empty {
	color: #7a778c;
	padding: 20px 0;
}

/* dark mode */
html.dark .submissions h2 { color: #ddd; }
html.dark .submissions .intro,
html.dark .empty { color: #aaa; }
html.dark .card {
	background: hsl(250 9% 20% / 1);
	border-color: hsl(250 9% 28% / 1);
}
html.dark .card .title { color: #e4e4e4; }
html.dark .card .actions { border-color: hsl(250 9% 28% / 1); }
html.dark .card .actions button { color: #ccc; }
html.dark .card .actions button:hover { background: hsl(328 21% 26% / 1); }
html.dark .toolbar .author_input,
html.dark .toolbar select {
	background: hsl(250 9% 16% / 1);
	border-color: hsl(250 9% 28% / 1);
	color: #ddd;
}
</style>

<script setup lang="ts">
import { apiServer } from "../utils/AppInit";
import Button from "../components/controls/Button.vue";
import { computed, onMounted, ref } from "vue";
import type { Movie } from "../interfaces/Movie";
import Navbar from "../components/Navbar.vue";
import openPlayerWindow from "../utils/openPlayerWindow";

/**
 * a submission is a video from the user's library that they
 * have submitted to the submissions board
 */
interface Submission {
	movieId: string,
	title: string,
	author: string,
	submittedAt: string,
}

/** the featured submission shown at the top of the page */
const featured = {
	name: "Caillou Perkyshitz",
	author: "GoAnimate Revived",
	description: "The submission that started it all! Caillou Perkyshitz is back on the Submissions board, just like the old days.",
};

const STORAGE_KEY = "goanimate_revived_submissions";

const navbarEntries = [{ path: "/submissions", title: "Submissions" }];
const submissions = ref<Submission[]>([]);
const userMovies = ref<Movie[]>([]);
const selectedMovie = ref("");
const authorName = ref(localStorage.getItem(STORAGE_KEY + "_author") || "");

/** movies that haven't been submitted yet */
const submittable = computed(() => userMovies.value.filter(
	(m) => !submissions.value.some((s) => s.movieId == m.id)
));

function load() {
	try {
		submissions.value = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
	} catch {
		submissions.value = [];
	}
}
function save() {
	localStorage.setItem(STORAGE_KEY, JSON.stringify(submissions.value));
	localStorage.setItem(STORAGE_KEY + "_author", authorName.value);
}

async function loadUserMovies() {
	try {
		const res = await fetch(`${apiServer}/api/movie/list?type=movie`);
		const json = await res.json();
		userMovies.value = json.movies || [];
	} catch (e) {
		console.error("Failed to load the video list.", e);
	}
}

/**
 * submits the selected video
 */
function submit() {
	const movie = userMovies.value.find((m) => m.id == selectedMovie.value);
	if (!movie) {
		return;
	}
	submissions.value.unshift({
		movieId: movie.id,
		title: movie.title || "Untitled",
		author: authorName.value.trim() || "Anonymous",
		submittedAt: new Date().toISOString(),
	});
	selectedMovie.value = "";
	save();
}

/**
 * removes a submission from the board (the video itself is kept)
 */
function unsubmit(movieId:string) {
	submissions.value = submissions.value.filter((s) => s.movieId != movieId);
	save();
}

function formatDate(iso:string) {
	return new Date(iso).toLocaleDateString();
}

onMounted(() => {
	load();
	loadUserMovies();
});
</script>

<template>
	<div>
		<Navbar :entries="navbarEntries" :count="submissions.length + 1"/>
		<div class="page_contents">
			<div class="submissions">
				<div class="featured">
					<div class="avatar">CP</div>
					<div>
						<span class="badge">Featured submission</span>
						<h3>{{ featured.name }}</h3>
						<p>{{ featured.description }}</p>
						<p><small>Submitted by {{ featured.author }}</small></p>
					</div>
				</div>

				<h2>Submit a video</h2>
				<p class="intro">Pick one of your videos to show it on the Submissions board.</p>
				<div class="toolbar">
					<select v-model="selectedMovie">
						<option value="" disabled>
							{{ submittable.length ? "Choose a video..." : "No videos left to submit" }}
						</option>
						<option v-for="movie in submittable" :key="movie.id" :value="movie.id">
							{{ movie.title || "Untitled" }}
						</option>
					</select>
					<input
						v-model="authorName"
						class="author_input"
						type="text"
						placeholder="Your name"/>
					<Button primary @click="submit">Submit</Button>
				</div>

				<h2>Submissions</h2>
				<div class="grid">
					<div class="card">
						<div class="thumb placeholder">CP</div>
						<div class="info">
							<div class="title">{{ featured.name }}</div>
							<div class="meta">by {{ featured.author }} &bull; Featured</div>
						</div>
					</div>
					<div v-for="sub in submissions" :key="sub.movieId" class="card">
						<img
							class="thumb"
							:src="`${apiServer}/file/movie/thumb/${sub.movieId}`"
							:alt="sub.title"
							@click="openPlayerWindow(sub.movieId)"/>
						<div class="info">
							<div class="title" :title="sub.title">{{ sub.title }}</div>
							<div class="meta">by {{ sub.author }} &bull; {{ formatDate(sub.submittedAt) }}</div>
						</div>
						<div class="actions">
							<button @click="openPlayerWindow(sub.movieId)"><i class="ico play"></i> Play</button>
							<button @click="unsubmit(sub.movieId)" title="Remove from Submissions"><i class="ico trash"></i></button>
						</div>
					</div>
				</div>
				<p v-if="submissions.length == 0" class="empty">
					No one else has submitted a video yet. Be the first!
				</p>
			</div>
		</div>
	</div>
</template>
