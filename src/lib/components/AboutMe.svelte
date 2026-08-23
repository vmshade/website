<script>
	import { onMount } from 'svelte';
	let ageElement = $state();

	onMount(() => {
		const birthday = new Date('2011-06-17');
		const msInYear = 365.25 * 24 * 60 * 60 * 1000;
		let displayedAge = (Date.now() - birthday.getTime()) / msInYear;

		function updateAgeSmooth() {
			const age = (Date.now() - birthday.getTime()) / msInYear;
			displayedAge += (age - displayedAge) * 0.1;
			ageElement.textContent = displayedAge.toFixed(3);
			requestAnimationFrame(updateAgeSmooth);
		}
		updateAgeSmooth();
	});
</script>

<p>
	A <span bind:this={ageElement}></span> year old Developer and Hardware Engineer
</p>

<p>I use <a id="fedora">Fedora</a> with <a id="niri">Niri</a> and the <a id="umbra">Umbra</a> theme</p>

<style>
	p {
		font-size: 16px;
		color: var(--text-color);
		margin-top: 10px;
		margin-bottom: 10px;
	}

	#fedora {
		color: #4D8BC9
	}

	#niri {
		background: linear-gradient(to right, #D8525B, #D87150, #D87150, #D8824A);
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
		-webkit-text-fill-color: transparent;
	}
	
	#umbra {
		background: linear-gradient(to right, #f5f5f5, #8a8a8a);
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}
</style>
