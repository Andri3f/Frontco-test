<template>
	<li class="item" :class="{ 'is-selected': selected }" @click="$emit('toggle', image)">
		<img class="item__img" :src="src" :alt="alt" loading="lazy" />
		<span class="item__vignette" aria-hidden="true"></span>
		<span class="item__badge" v-if="selected" aria-hidden="true">✓</span>
	</li>
</template>

<script setup>
import { computed } from "vue"

const props = defineProps({
	image: { type: Object, required: true },
	selected: { type: Boolean, default: false },
})
defineEmits(["toggle"])
const src = computed(() => props.image?.download_url || "")
const alt = computed(() => (props.image?.author ? `Photo by ${props.image.author}` : "Image"))
</script>

<style lang="scss" scoped>
.item {
	position: relative;
	padding-top: 66%;
	cursor: pointer;
	border-radius: 12px;
	overflow: hidden;
	background: linear-gradient(180deg, rgba(255, 255, 255, 0.06), rgba(255, 255, 255, 0.02));
	border: 1px solid rgba(255, 255, 255, 0.12);
	box-shadow: 0 10px 26px rgba(0, 0, 0, 0.28);
	transition: transform 260ms ease, box-shadow 260ms ease, filter 260ms ease;
	&:focus-visible {
		outline: 2px solid rgba(66, 184, 131, 0.55);
		outline-offset: 2px;
	}
	@media (any-hover: hover) {
		&:hover {
			transform: translateY(-2px) scale(1.01);
			box-shadow: 0 16px 36px rgba(0, 0, 0, 0.35);
			filter: saturate(1.05) contrast(1.02);
		}
	}
	/* subtle gradient border glow on hover */
	&::before {
		content: "";
		position: absolute;
		inset: 0;
		border-radius: 12px;
		background: linear-gradient(135deg, rgba(66, 184, 131, 0.35), rgba(66, 184, 131, 0) 40%), linear-gradient(315deg, rgba(47, 125, 244, 0.26), rgba(47, 125, 244, 0) 40%);
		-webkit-mask: radial-gradient(closest-side, transparent calc(100% - 2px), #000 0);
		mask: radial-gradient(closest-side, transparent calc(100% - 2px), #000 0);
		opacity: 0;
		transition: opacity 260ms ease;
		pointer-events: none;
	}
	@media (any-hover: hover) {
		&:hover::before {
			opacity: 1;
		}
	}
	&__img {
		position: absolute;
		width: 100%;
		height: 100%;
		top: 0;
		left: 0;
		object-fit: cover;
	}
	&__vignette {
		position: absolute;
		inset: 0;
		background: radial-gradient(120% 140% at 50% 10%, rgba(0, 0, 0, 0) 38%, rgba(0, 0, 0, 0.26));
		opacity: 0;
		transition: opacity 260ms ease;
		pointer-events: none;
	}
	&:hover .item__vignette {
		opacity: 1;
	}
	&__badge {
		position: absolute;
		top: 8px;
		right: 8px;
		width: 28px;
		height: 28px;
		border-radius: 999px;
		background: linear-gradient(180deg, #42b883, #2da66e);
		color: #0b0c10;
		display: grid;
		place-items: center;
		font-weight: 800;
		box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.25), 0 8px 18px rgba(0, 0, 0, 0.4);
		transform: scale(0.8);
		animation: pop 220ms ease forwards;
	}
}
.item::after {
	content: "";
	position: absolute;
	inset: 0;
	opacity: 0;
	border: 2px solid #42b883;
	border-radius: 12px;
	pointer-events: none;
	box-shadow: 0 0 0 0 rgba(66, 184, 131, 0);
	transform: scale(0.98);
	transition: opacity 220ms ease, transform 260ms cubic-bezier(0.2, 0.7, 0.2, 1), box-shadow 300ms ease;
}
.item.is-selected::after {
	opacity: 1;
	transform: scale(1);
	box-shadow: 0 0 0 6px rgba(66, 184, 131, 0.12);
}

@keyframes pop {
	0% {
		transform: scale(0.8);
		opacity: 0;
	}
	100% {
		transform: scale(1);
		opacity: 1;
	}
}
</style>
