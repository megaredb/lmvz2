<script lang="ts">
	import Variant1 from '$lib/components/multicooker/Variant1.svelte';
	import Variant2 from '$lib/components/multicooker/Variant2.svelte';
	import Variant3 from '$lib/components/multicooker/Variant3.svelte';

	type Tab = 'v1' | 'v2' | 'v3';
	let activeTab: Tab = 'v1';
</script>

<div class="flex flex-col h-screen font-sans">
	<div class="shadow-sm p-4 z-20">
		<div class="flex justify-center">
			<div class="tabs tabs-boxed p-1">
				<button
					class="tab tab-lg transition-all duration-200 {activeTab === 'v1'
						? 'tab-active shadow-sm text-primary'
						: ''}"
					on:click={() => (activeTab = 'v1')}
				>
					Variant 1
				</button>
				<button
					class="tab tab-lg transition-all duration-200 {activeTab === 'v2'
						? 'tab-active shadow-sm text-secondary'
						: ''}"
					on:click={() => (activeTab = 'v2')}
				>
					Variant 2
				</button>
				<button
					class="tab tab-lg transition-all duration-200 {activeTab === 'v3'
						? 'tab-active shadow-sm'
						: ''}"
					on:click={() => (activeTab = 'v3')}
				>
					Variant 3
				</button>
			</div>
		</div>
	</div>

	<div class="flex-1 overflow-hidden relative">
		<div class="absolute inset-0 flex justify-center">
			<div
				class="w-full max-w-lg h-full shadow-2xl overflow-hidden flex flex-col border-x border-gray-200 relative"
			>
				{#if activeTab === 'v1'}
					<Variant1 />
				{:else if activeTab === 'v2'}
					<Variant2 />
				{:else if activeTab === 'v3'}
					<Variant3 />
				{/if}
			</div>
		</div>
	</div>
</div>
