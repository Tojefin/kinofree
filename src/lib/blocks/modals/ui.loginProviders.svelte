<script>
	import { goto } from '$app/navigation';
	import { isTauri } from '@tauri-apps/api/core';
	import { openUrl } from '@tauri-apps/plugin-opener';
	import pb from '$lib/shared/pocketbase';
	import { ModalBox } from '$lib/elements/mobalBox';

	export let isShow;

	async function auth() {
		/** @type {{ provider: string, urlCallback?: (url: string) => Promise<void> }} */
		const options = { provider: 'google' };

		if (isTauri()) {
			// В WebView popup через window.open не работает —
			// открываем системный браузер, а код вернётся через realtime (@oauth2)
			options.urlCallback = (url) => openUrl(url);
		}

		await pb.collection('users').authWithOAuth2(options);
		goto('');
	}
</script>

<ModalBox bind:isShow>
	<h2 slot="title">Вход в Kinofree</h2>
	<section slot="content">
		<span>Войдите через удобный вам сервис</span>
		<ul>
			<button on:click={auth}><img src="/icons/google.svg" alt="google" /></button>
		</ul>
	</section>
</ModalBox>

<style lang="scss">
	section {
		display: flex;
		flex-direction: column;
		gap: 24px;
	}
	button {
		background: none;
		border: none;
	}
	h2 {
		width: max-content;
	}
</style>
