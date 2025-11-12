<script lang="ts">
	import { onMount } from 'svelte';

	interface UnitData {
		name: string;
		code: string;
		prerequisites?: Array<Array<UnitData | string>>; // first level is AND, second level is OR
	}

	const BASE_URL = 'https://www.qut.edu.au/study/unit?unitCode=';

	let output = $state<UnitData | string | null>(null);
	let input = $state<string>('');
	let loading = $state<boolean>(false);
	let error = $state<string | null>(null);
	let recursiveSearch = $state<boolean>(false);

	const getUnitData = async (code: string) => {
		loading = true;
		error = null;
		code = code.toLowerCase().trim();
		const res = await fetch(`${BASE_URL}${code}`);
		let rawData = await res.text();
		// console.log(rawData);

		// Return undefined if unit not found
		if (rawData.includes(`not-found?unitCode=${code}`)) {
			loading = false;
			error = `Unit code ${code} not found.`;
			return null;
		}

		// Extract unit name
		const nameStart =
			rawData.toLocaleLowerCase().indexOf(`qut - unit - ${code}`) +
			`qut - unit - ${code}`.length +
			1;
		const nameEnd = rawData.indexOf('"', nameStart);

		let data: UnitData = {
			name: rawData.slice(nameStart, nameEnd).trim(),
			code: code
		};

		// Find prerequisites section
		const i = rawData.indexOf('<dt class="col-sm-6 col-md-4 col-lg-3">Prerequisites</dt>');
		if (i !== -1) {
			rawData = rawData.slice(i);
			// Find the information we want
			const start = rawData.indexOf('<dd ');
			const end = rawData.indexOf('</dd>');
			rawData = rawData.slice(start, end);

			// Remove HTML tags and barackets, then split by 'and'
			const prerequisites = rawData
				.replace(/<[^>]*>/g, '')
				.replace(/\(|\)/g, '')
				.split('.')[0]
				.split('and')
				.map((p) => {
					return p.split('or');
				});
			data.prerequisites = prerequisites.map((group) => {
				return group.map((prerequisite) => ({ name: 'Unknown', code: prerequisite.trim() }));
			});
		}

		loading = false;
		return data;
	};

	$inspect(output);

	const updatePrerequisites = async (unit: UnitData) => {
		// Recursively fetch prerequisite data
		for (let i = 0; i < unit.prerequisites!.length; i++) {
			for (let j = 0; j < unit.prerequisites![i].length; j++) {
				const prerequisite = unit.prerequisites![i][j];
				if (typeof prerequisite !== 'string') {
					const prereqData = await getUnitData(prerequisite.code);
					if (unit && typeof unit !== 'string' && unit.prerequisites) {
						if (prereqData) {
							if (prereqData.prerequisites) await updatePrerequisites(prereqData);
							unit.prerequisites[i][j] = prereqData;
						} else {
							unit.prerequisites[i][j] = prerequisite.code; // keep as code if not found
						}
					}
				}
			}
		}
	};

	const search = (e?: Event) => {
		e?.preventDefault();
		output = null;
		if (input.length >= 1) {
			getUnitData(input).then(async (data) => {
				if (data) {
					output = data;
					if (output.prerequisites && recursiveSearch) {
						updatePrerequisites(output);
					}
				}
			});
		}
	};
</script>

{#snippet unit(data: UnitData)}
	<div>
		<p>
			<strong>{data.name}</strong>
			<a href={`${BASE_URL}${data.code}`}>({data.code.toUpperCase()})</a>
		</p>
		{#if data.prerequisites && data.prerequisites.length > 0}
			<p>Prerequisites:</p>
			{#each data.prerequisites as prerequisite, index}
				<ul class="unit">
					{#each prerequisite as u}
						{#if typeof u === 'string'}
							<li>{u}</li>
						{:else}
							<li>{@render unit(u)}</li>
						{/if}
					{/each}
				</ul>
				{#if index !== data.prerequisites.length - 1}
					<p>AND</p>
				{/if}
			{/each}
		{/if}
	</div>
{/snippet}

<form>
	<h3>Select a unit</h3>
	<input type="text" bind:value={input} placeholder="Unit code (e.g., EGB320)" />
	<button onclick={search} type="submit" disabled={loading}>Search</button>
	<br />
	<input type="checkbox" bind:checked={recursiveSearch} /> Recursively fetch prerequisites
</form>

{#if loading}
	<p>Loading...</p>
{/if}

{#if error}
	<p style="color: red;">{error}</p>
{/if}

{#if output}
	{#if typeof output === 'string'}
		<p>{output}</p>
	{:else}
		{@render unit(output)}
	{/if}
{/if}

<style>
	.unit {
		background-color: rgba(36, 68, 154, 0.15);
		padding: 2px 20px;
		border-radius: 5px;
		margin-bottom: 5px;
	}
</style>
