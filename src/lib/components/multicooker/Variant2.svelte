<script lang="ts">
	import { fade, slide } from 'svelte/transition';
	import { Droplets, Flame, Clock, ChevronLeft, Check } from 'lucide-svelte';

	let step = 1;
	let selectedCategory = '';
	let selectedMode = '';
	let selectedTime = 30;
	let showModal = false;

	const categories = [
		{ id: 'wet', name: 'Boil & Steam', icon: Droplets },
		{ id: 'dry', name: 'Fry & Bake', icon: Flame },
		{ id: 'slow', name: 'Slow Cook', icon: Clock }
	];

	const modes: Record<string, { id: string; name: string }[]> = {
		wet: [
			{ id: 'soup', name: 'Soup' },
			{ id: 'steam', name: 'Steam' },
			{ id: 'porridge', name: 'Porridge' }
		],
		dry: [
			{ id: 'fry', name: 'Fry' },
			{ id: 'bake', name: 'Bake' },
			{ id: 'crust', name: 'Crust' }
		],
		slow: [
			{ id: 'yogurt', name: 'Yogurt' },
			{ id: 'stew', name: 'Stew' },
			{ id: 'jam', name: 'Jam' }
		]
	};

	function handleStart() {
		showModal = true;
	}

	function closeModal() {
		showModal = false;
		step = 1;
		selectedCategory = '';
		selectedMode = '';
		selectedTime = 30;
	}
</script>

<div class="w-full h-full flex flex-col items-center p-4 bg-base-100 relative">
	<ul class="steps w-full max-w-lg mb-8">
		<li class="step {step >= 1 ? 'step-primary' : ''}">Type</li>
		<li class="step {step >= 2 ? 'step-primary' : ''}">Mode</li>
		<li class="step {step >= 3 ? 'step-primary' : ''}">Time</li>
	</ul>

	<div class="card bg-base-200 w-full max-w-md shadow-xl min-h-[450px]">
		<div class="card-body">
			{#if step === 1}
				<div in:fade={{ duration: 300 }} class="flex flex-col gap-4">
					<h2 class="card-title justify-center">Cooking Method?</h2>
					{#each categories as cat}
						<button
							class="btn btn-outline btn-lg h-24 flex flex-col gap-1 hover:btn-primary"
							on:click={() => {
								selectedCategory = cat.id;
								step = 2;
							}}
						>
							<svelte:component this={cat.icon} size={32} />
							<span>{cat.name}</span>
						</button>
					{/each}
				</div>
			{:else if step === 2}
				<div in:slide={{ duration: 300, axis: 'x' }} class="flex flex-col gap-4">
					<h2 class="card-title justify-center">Which Dish?</h2>
					<p class="text-center text-sm opacity-70 mb-2">
						Category: {categories.find((c) => c.id === selectedCategory)?.name}
					</p>

					{#each modes[selectedCategory] as mode}
						<button
							class="btn btn-secondary btn-lg shadow-sm"
							on:click={() => {
								selectedMode = mode.name;
								step = 3;
							}}
						>
							{mode.name}
						</button>
					{/each}

					<div class="mt-4">
						<button
							class="btn btn-ghost btn-lg gap-2 btn-primary btn-outline"
							on:click={() => (step = 1)}
						>
							<ChevronLeft size={16} /> Back
						</button>
					</div>
				</div>
			{:else if step === 3}
				<div in:fade={{ duration: 300 }} class="flex flex-col gap-6 items-center">
					<h2 class="card-title">Confirm Duration</h2>
					<div class="text-center py-4">
						<div class="text-7xl font-mono font-bold text-primary">{selectedTime}</div>
						<div class="text-sm uppercase tracking-wide opacity-70 font-bold mt-1">Minutes</div>
					</div>

					<input
						type="range"
						min="5"
						max="120"
						step="5"
						bind:value={selectedTime}
						class="range range-primary w-full"
					/>
					<div class="flex justify-between w-full text-xs px-1 opacity-50">
						<span>| 5m</span>
						<span>| 60m</span>
						<span>| 120m</span>
					</div>

					<div class="card-actions w-full justify-between mt-auto pt-8">
						<button
							class="btn btn-ghost btn-lg gap-2 btn-primary btn-outline"
							on:click={() => (step = 2)}>Back</button
						>
						<button class="btn btn-primary px-8" on:click={handleStart}>Start Cooking</button>
					</div>
				</div>
			{/if}
		</div>
	</div>

	{#if showModal}
		<div class="modal modal-open">
			<div class="modal-box">
				<h3 class="font-bold text-lg flex items-center gap-2 text-success">
					<Check /> Program Started
				</h3>
				<div class="py-4 space-y-4">
					<div class="alert bg-base-200 shadow-sm border-l-4 border-primary">
						<div>
							<h3 class="font-bold">{selectedMode}</h3>
							<div class="text-xs opacity-70">
								Category: {categories.find((c) => c.id === selectedCategory)?.name}
							</div>
						</div>
					</div>
					<div class="flex items-center justify-between p-3 bg-base-200 rounded-lg">
						<span class="flex items-center gap-2 font-medium"><Clock size={18} /> Duration</span>
						<span class="text-xl font-bold font-mono">{selectedTime}:00</span>
					</div>
				</div>
				<div class="modal-action">
					<button class="btn btn-primary w-full" on:click={closeModal}>Done</button>
				</div>
			</div>
		</div>
	{/if}
</div>
