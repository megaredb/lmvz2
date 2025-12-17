<script lang="ts">
	import { Check } from 'lucide-svelte';

	interface Mode {
		id: string;
		name: string;
		icon: string;
		color: string;
	}

	let selectedMode: Mode | null = null;
	let cooking = false;
	let showModal = false;

	const modes: Mode[] = [
		{
			id: 'soup',
			name: 'Soup',
			icon: '🍲',
			color: 'bg-orange-100 hover:bg-orange-200 border-orange-200'
		},
		{ id: 'fry', name: 'Fry', icon: '🍳', color: 'bg-red-100 hover:bg-red-200 border-red-200' },
		{
			id: 'bake',
			name: 'Bake',
			icon: '🍰',
			color: 'bg-yellow-100 hover:bg-yellow-200 border-yellow-200'
		},
		{
			id: 'steam',
			name: 'Steam',
			icon: '🥦',
			color: 'bg-green-100 hover:bg-green-200 border-green-200'
		},
		{
			id: 'yogurt',
			name: 'Yogurt',
			icon: '🥛',
			color: 'bg-blue-100 hover:bg-blue-200 border-blue-200'
		},
		{
			id: 'porridge',
			name: 'Porridge',
			icon: '🥣',
			color: 'bg-amber-100 hover:bg-amber-200 border-amber-200'
		}
	];

	function selectMode(mode: Mode) {
		selectedMode = mode;
	}

	function startCooking() {
		if (selectedMode) {
			cooking = true;
			setTimeout(() => {
				cooking = false;
				showModal = true;
			}, 600);
		}
	}

	function closeModal() {
		showModal = false;
		selectedMode = null;
	}
</script>

<div
	class="w-full h-full flex flex-col items-center justify-center p-4 bg-base-100 relative overflow-y-auto"
>
	<div class="text-center mb-6">
		<h2 class="text-2xl font-bold">Quick Mode</h2>
		<p class="text-sm opacity-60">Single click select</p>
	</div>

	<div class="grid grid-cols-2 gap-4 w-full max-w-md">
		{#each modes as mode}
			<button
				class="card shadow-sm flex flex-col items-center justify-center p-6 transition-transform active:scale-95 border-2 cursor-pointer
        {selectedMode?.id === mode.id
					? 'border-primary ring-2 ring-primary ring-offset-2'
					: 'border-transparent'} 
        {mode.color}"
				on:click={() => selectMode(mode)}
			>
				<span class="text-5xl mb-2 filter drop-shadow-sm">{mode.icon}</span>
				<span class="text-xl font-bold text-gray-800">{mode.name}</span>
			</button>
		{/each}
	</div>

	<div class="w-full max-w-md mt-8">
		<button
			class="btn btn-primary btn-lg w-full text-xl h-16 shadow-lg transition-all"
			disabled={!selectedMode}
			on:click={startCooking}
		>
			{#if cooking}
				<span class="loading loading-spinner"></span> Starting...
			{:else if selectedMode}
				Start {selectedMode.name}
			{:else}
				Select a Mode
			{/if}
		</button>
	</div>

	{#if showModal}
		<div class="modal modal-open">
			<div class="modal-box text-center">
				<h3 class="font-bold text-lg flex items-center justify-center gap-2 text-primary">
					<Check size={24} /> Cooking Started!
				</h3>
				<div class="py-6">
					<div class="text-6xl mb-4">{selectedMode?.icon}</div>
					<p class="text-lg font-medium">
						Mode: <span class="font-bold text-primary">{selectedMode?.name}</span>
					</p>
					<p class="text-sm opacity-70 mt-2">The device is heating up. Estimated time: 30m.</p>
				</div>
				<div class="modal-action justify-center">
					<button class="btn btn-primary w-full" on:click={closeModal}>OK</button>
				</div>
			</div>
		</div>
	{/if}
</div>
