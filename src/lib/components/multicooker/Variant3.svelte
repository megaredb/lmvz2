<script lang="ts">
	import {
		Utensils,
		MoreHorizontal,
		ChevronRight,
		Settings,
		Thermometer,
		Timer,
		Flame
	} from 'lucide-svelte';

	interface ModeItem {
		id: number;
		name: string;
		time: string;
		defaultTemp: number;
	}

	let selectedMode: number | null = null;
	let showStartModal = false;
	let showSettingsModal = false;

	let temp = 100;
	let delay = 0;

	const allModes: ModeItem[] = [
		{ id: 1, name: 'White Rice', time: '25m', defaultTemp: 100 },
		{ id: 2, name: 'Brown Rice', time: '40m', defaultTemp: 100 },
		{ id: 3, name: 'Quick Cook', time: '15m', defaultTemp: 110 },
		{ id: 4, name: 'Steam', time: '20m', defaultTemp: 95 },
		{ id: 5, name: 'Soup', time: '60m', defaultTemp: 98 },
		{ id: 6, name: 'Porridge', time: '45m', defaultTemp: 95 },
		{ id: 7, name: 'Stew', time: '90m', defaultTemp: 90 },
		{ id: 8, name: 'Yogurt', time: '8h', defaultTemp: 40 },
		{ id: 9, name: 'Cake', time: '50m', defaultTemp: 160 },
		{ id: 10, name: 'Fry', time: '15m', defaultTemp: 160 },
		{ id: 11, name: 'Reheat', time: '10m', defaultTemp: 80 },
		{ id: 12, name: 'Self Clean', time: '30m', defaultTemp: 100 },
		{ id: 13, name: 'Beans', time: '50m', defaultTemp: 100 },
		{ id: 14, name: 'Oatmeal', time: '15m', defaultTemp: 95 }
	];

	function toggleMode(id: number) {
		if (selectedMode !== id) {
			selectedMode = id;
			const mode = allModes.find((m) => m.id === id);
			if (mode) {
				temp = mode.defaultTemp;
				delay = 0;
			}
		} else {
			selectedMode = null;
		}
	}

	function getActiveMode() {
		return allModes.find((m) => m.id === selectedMode);
	}
</script>

<div class="w-full h-full bg-base-200 flex flex-col relative overflow-hidden">
	<div class="navbar bg-base-100 shadow-sm z-10 px-4">
		<div class="flex-1">
			<button class="btn btn-ghost text-xl normal-case gap-2">
				<Utensils size={20} /> Menu
			</button>
		</div>
	</div>

	<div class="overflow-y-auto flex-1 p-4">
		<div class="text-xs text-center opacity-50 mb-2 uppercase tracking-widest">
			Scroll to find mode
		</div>
		<ul class="menu bg-base-100 w-full rounded-box shadow-sm p-0">
			<li class="menu-title px-4 py-2">
				<span>All Programs</span>
			</li>

			{#each allModes as mode}
				<li class="border-b border-base-200 last:border-none list-none">
					<div class="flex flex-col p-0 gap-0 active:bg-transparent">
						<button
							class="flex justify-between w-full items-center py-4 px-4 hover:bg-base-200 active:bg-base-300 cursor-pointer"
							on:click|preventDefault={() => toggleMode(mode.id)}
						>
							<span class="font-medium text-lg">{mode.name}</span>
							<div class="flex items-center gap-2">
								<span class="badge badge-ghost badge-sm">{mode.time}</span>
								<ChevronRight
									size={16}
									class="transition-transform {selectedMode === mode.id ? 'rotate-90' : ''}"
								/>
							</div>
						</button>

						{#if selectedMode === mode.id}
							<div class="w-full p-4 bg-base-200/50 cursor-default">
								<p class="text-sm opacity-70 mb-4 flex gap-2 items-center">
									<Settings size={14} />
									Standard program for {mode.name.toLowerCase()}.
								</p>
								<div class="flex justify-end gap-2">
									<button
										class="btn btn-lg btn-secondary gap-1"
										on:click={() => (showSettingsModal = true)}
									>
										Settings
									</button>
									<button class="btn btn-lg btn-primary" on:click={() => (showStartModal = true)}>
										Start
									</button>
								</div>
							</div>
						{/if}
					</div>
				</li>
			{/each}
		</ul>
		<div class="h-20"></div>
	</div>

	{#if showStartModal}
		<div class="modal modal-open">
			<div class="modal-box">
				<h3 class="font-bold text-lg flex items-center gap-2 text-primary">
					<Flame /> Started!
				</h3>
				<div class="py-4 text-center space-y-3">
					<div class="font-bold text-xl">{getActiveMode()?.name}</div>
					<div class="divider my-1"></div>
					<div class="grid grid-cols-2 gap-2 text-sm">
						<div class="bg-base-200 p-2 rounded">
							<div class="opacity-50 text-xs">Temp</div>
							<div class="font-bold">{temp}°C</div>
						</div>
						<div class="bg-base-200 p-2 rounded">
							<div class="opacity-50 text-xs">Delay</div>
							<div class="font-bold">{delay === 0 ? 'None' : `${delay}h`}</div>
						</div>
					</div>
				</div>
				<div class="modal-action">
					<button class="btn btn-primary w-full" on:click={() => (showStartModal = false)}
						>Okay</button
					>
				</div>
			</div>
		</div>
	{/if}

	{#if showSettingsModal}
		<div class="modal modal-open">
			<div class="modal-box">
				<div class="flex justify-between items-center mb-4">
					<h3 class="font-bold text-lg flex items-center gap-2">
						<Settings size={20} /> Mode Settings
					</h3>
					<button
						class="btn btn-sm btn-circle btn-ghost"
						on:click={() => (showSettingsModal = false)}>✕</button
					>
				</div>

				<div class="space-y-6">
					<div class="space-y-2">
						<div class="flex justify-between items-center">
							<label class="flex items-center gap-2 text-sm font-bold"
								><Thermometer size={16} /> Temperature</label
							>
							<span class="badge badge-neutral">{temp}°C</span>
						</div>
						<input
							type="range"
							min="40"
							max="180"
							step="5"
							bind:value={temp}
							class="range range-xs range-primary"
						/>
						<div class="flex justify-between w-full text-[10px] px-1 opacity-50">
							<span>40°</span>
							<span>180°</span>
						</div>
					</div>

					<div class="space-y-2">
						<div class="flex justify-between items-center">
							<label class="flex items-center gap-2 text-sm font-bold"
								><Timer size={16} /> Delay Start</label
							>
							<span class="badge badge-neutral">{delay} hr</span>
						</div>
						<input
							type="range"
							min="0"
							max="24"
							step="1"
							bind:value={delay}
							class="range range-xs range-secondary"
						/>
						<div class="flex justify-between w-full text-[10px] px-1 opacity-50">
							<span>Now</span>
							<span>24h</span>
						</div>
					</div>

					<div class="modal-action">
						<button class="btn btn-primary w-full" on:click={() => (showSettingsModal = false)}
							>Save Settings</button
						>
					</div>
				</div>
			</div>
		</div>
	{/if}
</div>
