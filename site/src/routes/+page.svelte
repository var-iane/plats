<script>
	import OpeningScene from '$lib/components/OpeningScene.svelte';
	import ClusterScene from '$lib/components/ClusterScene.svelte';
	import ZoomSection from '$lib/components/ZoomSection.svelte';
	import RevealScene from '$lib/components/RevealScene.svelte';

	import { onMount } from 'svelte';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';

	onMount(() => {
		ScrollTrigger.refresh();
	});
</script>

<OpeningScene />

<ClusterScene />

<ZoomSection />

<RevealScene />
