<template>
	<header class="header">
		<div class="header__container">
			<router-link :to="{ name: 'home' }" class="header__logo">Frontco</router-link>
		</div>
	</header>
</template>

<script setup></script>

<style lang="scss" scoped>
.header {
	position: sticky;
	top: 0;
	background: linear-gradient(180deg, rgba(18, 20, 26, 0.7), rgba(18, 20, 26, 0.4));
	-webkit-backdrop-filter: saturate(140%) blur(10px);
	backdrop-filter: saturate(140%) blur(10px);
	border-bottom: 1px solid rgba(255, 255, 255, 0.08);
	box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
	z-index: 50;
	&__container {
		padding: 12px 15px;
		display: grid;
		grid-template-columns: 1fr auto 1fr;
		align-items: center;
		gap: 16px;
	}
}

.header__logo {
	font-weight: 800;
	letter-spacing: 0.3px;
	background: linear-gradient(90deg, #42b883, #2f7df4 60%, #9b6cff);
	background-clip: text;
	color: transparent;
	user-select: none;
	transform: translateZ(0);
	background-size: 200% 100%;
	transition: background-position 300ms ease;
	@media (any-hover: hover) {
		&:hover {
			background-position: 100% 0;
		}
	}
}
</style>
