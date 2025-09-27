<template>
	<div class="carousel" v-if="images && images.length" role="region" aria-label="Галерея зображень">
		<div class="carousel__container">
			<div class="carousel__viewport">
				<ul
					ref="trackRef"
					class="carousel__track"
					:class="containerClass"
					:style="trackStyle"
					@transitionend="onTransitionEnd"
					@keydown.left.prevent="goPrev"
					@keydown.right.prevent="goNext"
					tabindex="0"
				>
					<CarouselItem v-for="(img, idx) in renderList" :key="idx + '-' + img.id" :image="img" :selected="selectedUrls.has(img.download_url)" @toggle="toggleSelected" />
				</ul>
			</div>
			<div class="carousel__actions" v-if="!disabledNav">
				<button class="carousel__button is-prev" type="button" @click="goPrev" :disabled="isAnimating" aria-label="Попереднє">
					<span class="carousel__icon">‹</span>
				</button>
				<button class="carousel__button is-next" type="button" @click="goNext" :disabled="isAnimating" aria-label="Наступне">
					<span class="carousel__icon">›</span>
				</button>
			</div>
		</div>

		<SelectedUrls v-if="selectedList.length" :urls="selectedList" />
	</div>
	<p v-else class="empty">Немає зображень</p>
</template>

<script setup>
import { reactive, ref, computed, onMounted, onBeforeUnmount, nextTick, watch } from "vue"
import CarouselItem from "./CarouselItem.vue"
import SelectedUrls from "./SelectedUrls.vue"

const props = defineProps({
	images: { type: Array, required: true },
})
const breakpoints = reactive({ 0: 5, 1280: 4, 1024: 3, 768: 2, 320: 1 })
const perView = ref(1)

function computePerView() {
	const viewportWidth = window.innerWidth
	let slidesToShow = 1
	for (const key of Object.keys(breakpoints)) {
		const minWidth = Number(key)
		if (viewportWidth >= minWidth) {
			slidesToShow = breakpoints[minWidth]
		} else {
			break
		}
	}

	perView.value = slidesToShow
}
const loop = true
const animationMs = 300
const trackRef = ref(null)
const currentIndex = ref(0)
const isAnimating = ref(false)
const slideStepPx = ref(0)
const trackOffsetPx = ref(0)
const headTail = computed(() => (loop ? perView.value : 0))
const startIndex = computed(() => (loop ? headTail.value : 0))
const disabledNav = computed(() => props.images.length <= perView.value)
const renderList = computed(() => {
	if (!props.images?.length) return []
	if (!loop) return props.images
	const n = headTail.value
	return [...props.images.slice(-n), ...props.images, ...props.images.slice(0, n)]
})
const trackStyle = computed(() => ({
	transition: isAnimating.value ? `transform ${animationMs}ms ease` : "none",
	transform: `translate3d(${-trackOffsetPx.value}px, 0, 0)`,
}))
const selectedUrls = ref(new Set())
const selectedList = computed(() => Array.from(selectedUrls.value))
function toggleSelected(img) {
	const url = img?.download_url
	if (!url) return
	if (selectedUrls.value.has(url)) selectedUrls.value.delete(url)
	else selectedUrls.value.add(url)
}
function measureStep() {
	const el = trackRef.value
	if (!el || !el.children.length) return
	const firstChild = el.children[0]
	const itemWidth = firstChild.getBoundingClientRect().width
	const gap = parseFloat(getComputedStyle(el).columnGap || "0")
	slideStepPx.value = itemWidth + gap
	trackOffsetPx.value = currentIndex.value * slideStepPx.value
}
function goTo(newIndex, animate = true) {
	isAnimating.value = !!animate
	currentIndex.value = newIndex
	trackOffsetPx.value = currentIndex.value * slideStepPx.value
}
function goNext() {
	if (!isAnimating.value && !disabledNav.value) goTo(currentIndex.value + 1, true)
}
function goPrev() {
	if (!isAnimating.value && !disabledNav.value) goTo(currentIndex.value - 1, true)
}
function onTransitionEnd() {
	if (!loop) {
		isAnimating.value = false
		return
	}
	const n = headTail.value
	const len = props.images.length
	if (currentIndex.value >= n + len) goTo(n, false)
	else if (currentIndex.value < n) goTo(n + len - 1, false)
	isAnimating.value = false
}
async function handleResize() {
	computePerView()
	await nextTick()
	measureStep()
	goTo(startIndex.value, false)
}
onMounted(async () => {
	await handleResize()
	window.addEventListener("resize", handleResize)
	watch(
		() => renderList.value.length,
		async () => {
			await handleResize()
		}
	)
})
onBeforeUnmount(() => window.removeEventListener("resize", handleResize))
const containerClass = computed(() => `is-columns-${perView.value}`)
</script>
<style lang="scss" scoped>
.carousel {
	--gap: 20px;
	margin-top: 50px;
	overflow: hidden;
	position: relative;
	&__track {
		display: grid;
		grid-auto-flow: column;
		gap: var(--gap);
		list-style: none;
		padding: 0;
		margin: 0;
		grid-auto-columns: calc((100% - (var(--gap) * (var(--per-view) - 1))) / var(--per-view));
		will-change: transform;
		transform-style: preserve-3d;
	}
	&__viewport {
		padding: 20px 0;
		overflow: hidden;
		display: inline-block;
		width: 100%;
		border-radius: 12px;
		&:not(:last-child) {
			margin-bottom: 20px;
		}
	}
	&__actions {
		display: grid;
		grid-auto-flow: column;
		justify-content: center;
		gap: 14px;
		margin-bottom: 20px;
	}
	&__button {
		appearance: none;
		border: 1px solid rgba(255, 255, 255, 0.14);
		background: rgba(255, 255, 255, 0.07);
		box-shadow: 0 8px 18px rgba(0, 0, 0, 0.3);
		width: 48px;
		height: 48px;
		border-radius: 999px;
		cursor: pointer;
		display: grid;
		place-items: center;
		color: inherit;
		transition: transform 140ms ease, background-color 160ms ease, border-color 160ms ease, box-shadow 180ms ease;
		@media (any-hover: hover) {
			&:hover {
				transform: translateY(-1px);
				background: rgba(255, 255, 255, 0.12);
				border-color: rgba(255, 255, 255, 0.2);
				box-shadow: 0 12px 26px rgba(0, 0, 0, 0.38);
			}
		}
		&:active {
			transform: translateY(0);
		}
		&:disabled {
			opacity: 0.5;
			cursor: not-allowed;
		}
	}
	&__track.is-columns-1 {
		--per-view: 1;
	}
	&__track.is-columns-2 {
		--per-view: 2;
	}
	&__track.is-columns-3 {
		--per-view: 3;
	}
	&__track.is-columns-4 {
		--per-view: 4;
	}
	&__track.is-columns-5 {
		--per-view: 5;
	}
}
</style>
