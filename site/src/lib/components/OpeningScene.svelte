<script>
	import { base } from '$app/paths';
	import { onMount } from 'svelte';
	import { gsap } from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';
	gsap.registerPlugin(ScrollTrigger);
	ScrollTrigger.config({ ignoreMobileResize: true });

	let pinnedWrapper, contentContainer, captionBox;
	let map, areaMap, subdivisions, lots, parcels, roads, platMap, vintageMap;
	let title, subtitle, opening;
	let intro, cap1, cap2, cap3, cap4, cap5, cap6, cap7, cap8;

	onMount(() => {
		const tl = gsap.timeline({
			scrollTrigger: {
				trigger: pinnedWrapper,
				start: 'top top',
				end: () => '+=' + tl.duration() * window.innerHeight * 0.12,
				pin: true,
				scrub: 1,
				anticipatePin: 1,
				invalidateOnRefresh: true // use when a tween's values depend on viewport size
				// markers: true
			}
		});

		gsap.set(
			[
				cap1,
				cap2,
				cap3,
				cap4,
				cap5,
				cap6,
				cap7,
				cap8,
				areaMap,
				subdivisions,
				lots,
				parcels,
				roads,
				platMap,
				vintageMap
			],
			{ opacity: 0 }
		);
		gsap.set(intro, { opacity: 1 });

		tl.add('introIn', 0)
			// .to(intro, { opacity: 1, duration: 0 }, 'introIn')
			.to(intro, { opacity: 0, duration: 3 }, 'introIn+=3')
			.add('areamapIn', 'introIn+=7')
			.to(areaMap, { opacity: 1, duration: 3 }, 'areamapIn')
			.to(cap1, { opacity: 1, duration: 3 }, 'areamapIn')
			.add('subdivisionsIn', 'areamapIn+=9')
			.to(subdivisions, { opacity: 1, duration: 2 }, 'subdivisionsIn')
			.to(cap1, { opacity: 0, duration: 2 }, 'subdivisionsIn')
			.to(cap2, { opacity: 1, duration: 3 }, 'subdivisionsIn')
			.add('lotsIn', 'subdivisionsIn+=7')
			.to(lots, { opacity: 1, duration: 2 }, 'lotsIn')
			.to(cap2, { opacity: 0, duration: 2 }, 'lotsIn')
			.to(cap3, { opacity: 1, duration: 3 }, 'lotsIn')
			.add('parcelsIn', 'lotsIn+=7')
			.to(parcels, { opacity: 1, duration: 2 }, 'parcelsIn')
			.to(cap3, { opacity: 0, duration: 2 }, 'parcelsIn')
			.to(cap4, { opacity: 1, duration: 3 }, 'parcelsIn')
			.add('roadsIn', 'parcelsIn+=9')
			.to(roads, { opacity: 1, duration: 2 }, 'roadsIn')
			.to(subdivisions, { opacity: 0, duration: 2 }, 'roadsIn')
			.to(lots, { opacity: 0, duration: 2 }, 'roadsIn')
			.to(parcels, { opacity: 0, duration: 2 }, 'roadsIn')
			.to(cap4, { opacity: 0, duration: 2 }, 'roadsIn')
			.to(cap5, { opacity: 1, duration: 3 }, 'roadsIn')
			.add('preVintageFade', 'roadsIn+=9')
			.to(areaMap, { opacity: 0, duration: 3 }, 'preVintageFade')
			.to(roads, { opacity: 0, duration: 3 }, 'preVintageFade')
			.to(cap5, { opacity: 0, duration: 3 }, 'preVintageFade')
			.add('vintageIn', 'preVintageFade+=3')
			.to(vintageMap, { opacity: 1, duration: 6 }, 'vintageIn')
			.to(cap6, { opacity: 1, duration: 6 }, 'vintageIn')
			.add('vintageBeat2', 'vintageIn+=11')
			.to(cap6, { opacity: 0, duration: 2 }, 'vintageBeat2')
			.to(cap7, { opacity: 1, duration: 3 }, 'vintageBeat2')
			.add('vintageBeat3', 'vintageBeat2+=11')
			.to(cap7, { opacity: 0, duration: 2 }, 'vintageBeat3')
			.to(cap8, { opacity: 1, duration: 3 }, 'vintageBeat3')
			.add('contentRises', 'vintageBeat3+=11')
			.to(cap8, { opacity: 0, duration: 6 }, 'contentRises')
			.fromTo(
				opening,
				{ y: '200vh', xPercent: -50 },
				{ y: '-150vh', xPercent: -50, duration: 35, ease: 'power1.in' },
				'contentRises'
			)
			.to(map, { y: '-100vh', duration: 35, ease: 'power1.in' }, 'contentRises+=6')
			// .to(captionBox, { y: '-150vh', duration: 15, ease: 'power1.in' }, 'contentRises')
			.to(
				pinnedWrapper,
				{ backgroundColor: '#ffffff', duration: 5, ease: 'none' },
				'contentRises+=6'
			)
			.to(platMap, { opacity: 1, duration: 6 }, 'contentRises+=8')
			.to(vintageMap, { opacity: 0, duration: 6 }, 'contentRises+=8');
		// .fromTo(subtitle, { y: '60vh', xPercent: -50 } , { y: '-150vh', xPercent: -50, duration: 25, ease: 'power1.in' }, 'contentRises+=6');
		// .to(subtitle, { opacity: 1, duration: 6 }, 'contentRises+=25');

		// DEBUGGING OPACITY 1
		const t0 = performance.now();
		const log = (msg) => console.log(`${(performance.now() - t0).toFixed(0)}ms  ${msg}`);

		ScrollTrigger.addEventListener('refreshInit', () => log('refresh start'));
		ScrollTrigger.addEventListener('refresh', () => log('refresh end'));
		window.addEventListener('load', () => log('window load'));

		new MutationObserver(() => {
			if (cap1.style.opacity === '1') {
				log(`cap1 → 1 | scrollY ${Math.round(scrollY)} | progress ${tl.progress().toFixed(3)}`);
			}
		}).observe(cap1, { attributes: true, attributeFilter: ['style'] });

		return () => {
			tl.scrollTrigger.kill();
			tl.kill();
		};
	});
</script>

<div class="wrapper" bind:this={pinnedWrapper}>
	<div class="intro" bind:this={intro}>
		<p>This is a story about land ownership in the American Southwest.</p>
	</div>
	<div class="content-container" bind:this={contentContainer}>
		<div class="map" bind:this={map}>
			<img bind:this={areaMap} src={`${base}/images/opening/areamap.png`} alt="" class="layer" />
			<img
				bind:this={subdivisions}
				src={`${base}/images/opening/areamap-subdivisions.png`}
				alt=""
				class="layer"
			/>
			<img bind:this={lots} src={`${base}/images/opening/areamap-lots.png`} alt="" class="layer" />
			<img
				bind:this={parcels}
				src={`${base}/images/opening/areamap-parcels.png`}
				alt=""
				class="layer"
			/>
			<img
				bind:this={roads}
				src={`${base}/images/opening/areamap-roads.png`}
				alt=""
				class="layer"
			/>
			<img
				bind:this={vintageMap}
				src={`${base}/images/opening/vintagemap.png`}
				alt=""
				class="layer"
			/>
			<img bind:this={platMap} src={`${base}/images/opening/platmap.png`} alt="" class="layer" />
		</div>
		<div class="caption-box" bind:this={captionBox}>
			<p class="caption" bind:this={cap1}>
				In the 1960s, a company called the Horizon Corporation acquired a stretch of Chihuahuan
				desert east of El Paso, Texas.
			</p>
			<p class="caption" bind:this={cap2}>
				It split it into <span style="font-weight: 500">subdivisions</span>...
			</p>
			<p class="caption" bind:this={cap3}>
				split those into <span style="font-weight: 500">hundreds of units</span>...
			</p>
			<p class="caption" bind:this={cap4}>
				and those into <span style="font-weight: 500">thousands of lots</span>.
			</p>
			<p class="caption" bind:this={cap5}>
				It bulldozed an <span style="font-weight: 500"
					>entire network of streets and cul-de-sacs</span
				> into the desert scrub.
			</p>
			<p class="caption" bind:this={cap6}>
				Glossy ads pitched "Horizon City" as a wise investment: a chance to own profitable land in
				the booming Southwest.
			</p>
			<p class="caption" bind:this={cap7}>
				Sales reps went door-to-door and hosted dinner parties, targeting buyers who lived <span
					style="font-weight: 500">too far away to see for themselves</span
				>.
			</p>
			<p class="caption" bind:this={cap8}>
				Over 100,000 parcels were sold to nearly 40,000 people.
			</p>
		</div>
		<div class="opening" bind:this={opening}>
			<h1 bind:this={title}>Phantom<br />Plats</h1>
			<h2 bind:this={subtitle}>Who owns a slice of the desert?</h2>
		</div>
	</div>
</div>

<style>
	.wrapper {
		position: relative;
		height: 100vh;
		height: 100lvh;
		width: 100%;
		overflow: hidden;
		background-color: #fcf9f5;
	}

	.content-container {
		position: absolute;
		top: 25%;
		left: 50%;
		transform: translate(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		width: 100%;
		max-width: 100%;
		/* max-height: 70vh; */
		z-index: 0;
		/* border: 1px solid black; */
	}

	.map {
		position: relative;
		width: auto;
		height: min(60vh, 80vw);
		aspect-ratio: 5/4;
		max-width: 100%;
		z-index: 0;
		/* border: 1px solid red; */
	}

	.layer {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: contain;
		opacity: 0;
	}

	.caption-box {
		position: relative;
		width: clamp(325px, 70dvw, 750px);
		height: 7rem;
		z-index: 3;
		/* border: 1px solid blue; */
	}

	.caption {
		position: absolute;
		top: 0;
		left: 0;
		width: clamp(325px, 70dvw, 750px);
		font-family: 'Epilogue', 'Host Grotesk', serif;
		font-weight: 300;
		font-size: clamp(1rem, 1.7vh, 1.5rem);
		line-height: 1.4;
		text-align: center;
		text-wrap: balance;
		padding: 6px;
		z-index: 3;
		opacity: 0;
		/* border: 1px solid green; */
	}

	.intro {
		position: absolute;
		top: 10%;
		left: 50%;
		transform: translate(-50%);
		width: clamp(200px, 70dvw, 450px);
		font-family: 'Josefin Sans';
		font-style: italic;
		font-weight: 300;
		font-size: 1.5rem;
		text-align: center;
	}

	.opening {
		position: absolute;
		bottom: 0;
		left: 50%;
		width: fit-content;
		/* transform: translate(-50%); */
		z-index: 5;
	}

	h1 {
		font-family: 'Josefin Sans';
		font-style: italic;
		font-weight: 600;
		font-size: clamp(2rem, 20vw, 8rem);
		line-height: 1;
		color: white;
		-webkit-text-stroke: 2px black;
		paint-order: stroke fill;
		/* position: absolute;
		bottom: 0;
		left: 50%;
		width: fit-content; */
		/* transform: translate(-50%); */
		/* z-index: 5; */
	}

	h2 {
		font-family: 'Josefin Sans';
		font-style: italic;
		font-weight: 400;
		font-size: clamp(1.5rem, 10vw, 5rem);
		line-height: 1;
		color: white;
		-webkit-text-stroke: 2px black;
		paint-order: stroke fill;
		/* position: absolute;
		bottom: 0;
		left: 50%;
		width: fit-content; */
		/* transform: translate(-50%); */
		/* z-index: 5; */
		margin-top: 50rem;
	}
</style>
