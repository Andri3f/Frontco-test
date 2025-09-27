<template>
	<footer class="footer">
		<div class="footer__container">
			<span class="footer__brand">Frontco</span>
			<span class="footer__dot" aria-hidden="true">•</span>
			<span class="footer__muted">© {{ new Date().getFullYear() }}</span>
		</div>
	</footer>
</template>

<script setup></script>

<style lang="scss" scoped>
.footer {
	padding: 16px 0;
	border-top: 1px solid rgba(255, 255, 255, 0.08);
	background: linear-gradient(180deg, rgba(18, 20, 26, 0.4), rgba(18, 20, 26, 0.7));
	-webkit-backdrop-filter: saturate(140%) blur(10px);
	backdrop-filter: saturate(140%) blur(10px);
}
.footer__brand {
	font-weight: 800;
	letter-spacing: 0.3px;
	background: linear-gradient(90deg, var(--color-primary), var(--color-secondary) 60%, var(--color-accent));
	background-clip: text;
	color: transparent;
}
.footer__dot {
	margin: 0 8px;
	color: var(--color-text);
}
.footer__muted {
	color: var(--color-text);
}
</style>
