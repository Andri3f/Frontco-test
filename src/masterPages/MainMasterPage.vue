<template>
	<Header />
	<main class="main">
		<div class="wrapper">
			<slot></slot>
		</div>
	</main>
	<Footer />
</template>

<script setup>
import Header from "../components/header/Header.vue"
import Footer from "../components/footer/Footer.vue"
</script>

<style lang="scss" scoped></style>
