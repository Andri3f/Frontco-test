<template>
	<section class="selected" role="region" aria-label="Вибрані URL">
		<div class="selected__container">
			<div class="selected__card">
				<Transition name="sel" appear>
					<h3 v-if="urls && urls.length" class="selected__title">Вибрані URL</h3>
				</Transition>
				<TransitionGroup name="sel" appear tag="ul" class="selected__list">
					<li v-for="u in urls" :key="u" class="selected__item">
						<span class="selected__bullet" aria-hidden="true"></span>
						<a class="selected__link" :href="u" target="_blank" rel="noopener">{{ u }}</a>
					</li>
				</TransitionGroup>
			</div>
		</div>
	</section>
</template>

<script setup>
defineProps({ urls: { type: Array, required: true } })
</script>

<style lang="scss" scoped>
.selected__card {
	border-radius: 12px;
	background: linear-gradient(180deg, rgba(255, 255, 255, 0.06), rgba(255, 255, 255, 0.02));
	border: 1px solid rgba(255, 255, 255, 0.12);
	box-shadow: 0 10px 26px rgba(0, 0, 0, 0.28);
	padding: 14px 16px 12px;
}
.selected__title {
	&:not(:last-child) {
		margin-bottom: 20px;
	}
	font-size: 14px;
	font-weight: 700;
	letter-spacing: 0.2px;
	position: relative;
}
.selected__title::after {
	content: "";
	display: inline-block;
	margin-left: 8px;
	width: 32px;
	height: 6px;
	border-radius: 999px;
	background: linear-gradient(90deg, #42b883, #2f7df4 70%, #9b6cff);
	opacity: 0.8;
}
.selected__list {
	display: grid;
	gap: 10px;
	margin: 0;
	padding: 0;
	list-style: none;
}
.selected__item {
	display: grid;
	grid-template-columns: 10px 1fr;
	align-items: baseline;
	gap: 8px;
}
.selected__bullet {
	width: 6px;
	height: 6px;
	border-radius: 999px;
	background: linear-gradient(180deg, #42b883, #2da66e);
	box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.078);
}
.selected__link {
	color: inherit;
	text-decoration: none;
	word-break: break-word;
	transition: color 160ms ease;
	@media (any-hover: hover) {
		&:hover {
			color: #d7f7e6;
		}
	}
}
.sel-enter-from,
.sel-leave-to {
	opacity: 0;
	transform: translateY(-4px);
}
.sel-enter-active,
.sel-leave-active {
	transition: all 180ms ease;
}
.sel-move {
	transition: transform 180ms ease;
}
</style>
