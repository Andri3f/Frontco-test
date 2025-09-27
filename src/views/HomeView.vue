<template>
	<main-master-page>
		<section class="fetch-state" v-if="isLoading || error">
			<div v-if="isLoading" class="loader" role="status" aria-live="polite">
				<span class="loader__ring"></span>
				<span class="loader__text">Завантаження зображень…</span>
			</div>
			<div v-else class="error" role="alert">
				<p>Помилка: {{ error }}</p>
				<button class="error__btn" @click="reload">Спробувати ще раз</button>
			</div>
		</section>

		<carrousel id="carousel" v-else :images="images" />
	</main-master-page>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from "vue"
import Carrousel from "../components/home/carrousel/Carrousel.vue"
import MainMasterPage from "../masterPages/MainMasterPage.vue"

const images = ref([])
const isLoading = ref(false)
const error = ref("")
let controller = null

const API = {
	url: "https://picsum.photos/v2/list",
	params: { page: 1, limit: 30 },
}

async function fetchImages() {
	isLoading.value = true
	error.value = ""
	controller = new AbortController()
	const { signal } = controller

	const qs = new URLSearchParams(API.params).toString()
	const endpoint = `${API.url}?${qs}`

	try {
		const response = await fetch(endpoint, {
			signal,
			headers: { Accept: "application/json" },
		})
		if (!response.ok) {
			throw new Error(`HTTP ${response.status} ${response.statusText}`)
		}
		const data = await response.json()
		if (!Array.isArray(data)) {
			throw new Error("incorrect data")
		}
		images.value = data
	} catch (err) {
		if (err && err.name === "AbortError") return
		error.value = err?.message || "Невідома помилка мережі"
	} finally {
		isLoading.value = false
	}
}

function reload() {
	if (controller) controller.abort()
	fetchImages()
}

onMounted(fetchImages)
onBeforeUnmount(() => controller && controller.abort())
</script>
<style lang="scss" scoped>
.fetch-state {
	padding: 16px;
}
.error {
	display: flex;
	gap: 12px;
	align-items: center;
	padding: 14px 16px;
	&__btn {
		appearance: none;
		border: 1px solid rgba(255, 255, 255, 0.14);
		padding: 8px 12px;
		border-radius: 10px;
		cursor: pointer;
		background: linear-gradient(180deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.06));
		color: var(--color-text);
		box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.12), 0 10px 20px rgba(0, 0, 0, 0.32);
		transition: transform 120ms ease, box-shadow 160ms ease;
		@media (any-hover: hover) {
			&:hover {
				transform: translateY(-1px);
				box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 16px 28px rgba(0, 0, 0, 0.38);
			}
		}
	}
}
.loader {
	display: grid;
	justify-items: center;
	gap: 12px;
	padding: 24px 10px;
}
.loader__ring {
	width: 46px;
	height: 46px;
	border-radius: 50%;
	border: 3px solid rgba(255, 255, 255, 0.16);
	border-top-color: var(--color-primary);
	animation: spin 900ms linear infinite;
}
.loader__text {
	color: var(--color-text);
}
@keyframes spin {
	0% {
		transform: rotate(0);
	}
	100% {
		transform: rotate(360deg);
	}
}
</style>
