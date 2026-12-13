<script>
	import OpeningScene from '$lib/components/OpeningScene.svelte';
	import ClusterScene from '$lib/components/ClusterScene.svelte';
	import ZoomSection from '$lib/components/ZoomSection.svelte';
	import RevealScene from '$lib/components/RevealScene.svelte';

	import { onMount } from 'svelte';
	import { gsap } from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';

	gsap.registerPlugin(ScrollTrigger);
	ScrollTrigger.config({ ignoreMobileResize: true });

	onMount(() => {
		ScrollTrigger.refresh();

		let timer;
		const onResize = () => {
			if (window.scrollY > 10) return;
			clearTimeout(timer);
			timer = setTimeout(() => ScrollTrigger.refresh(), 150);
		};
		window.addEventListener('resize', onResize);

		return () => {
			window.removeEventListener('resize', onResize);
			clearTimeout(timer);
		};
	});
</script>

<OpeningScene />

<ClusterScene />

<ZoomSection />

<RevealScene />
