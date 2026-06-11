
<script lang="ts">
	import { goto, afterNavigate } from '$app/navigation';
	import type { SortedSubject } from '$lib/subject-sorting';
	import { onMount } from 'svelte';

	interface Props {
		data: {
			user: any;
			waitlistedCount: number;
		};
	}

	let { data }: Props = $props();

	let loading = $state(false);
	let initialLoading = $state(true);
	let error = $state<string | null>(null);
	let multiColumnCategories = $state<string[]>([]);
	let result = $state<{
		ranking: Record<string, SortedSubject[]>;
		columns: Record<string, SortedSubject[]>;
		subjectNames: Record<string, string>;
	} | null>(null);

	let enrollLoading = $state(false);
	let enrollError = $state<string | null>(null);
	let enrollResult = $state<{
		count: number;
		enrollments: Array<{ student_id: string; subject_id: string; target_year: number; subject_type: string }>;
		subjectNames: Record<string, string>;
		studentNames: Record<string, string>;
		subjectColumns: Record<string, string>;
		multiColumnCategories: Record<string, string[]>;
	} | null>(null);

	const categoryLabels: Record<string, string> = {
		OSE_2: 'OSE – 2. ročník',
		OSE_3: 'OSE – 3. ročník',
		MVOP_3: 'MVOP – 3. ročník',
		OSE_4: 'OSE – 4. ročník'
	};

	function formatCategory(key: string): string {
		return categoryLabels[key] ?? key;
	}

	function formatColumn(key: string): string {
		const parts = key.split('_');
		const label = parts.pop()!;
		const category = parts.join('_');
		return `${formatCategory(category)} – sloupec ${label}`;
	}

	function name(id: string): string {
		return result?.subjectNames[id] ?? id;
	}

	async function loadSavedDivision() {
		try {
			const res = await fetch('/admin/division');
			const json = await res.json();
			if (res.ok && !json.empty && json.ranking) {
				result = json;
				multiColumnCategories = Object.keys(json.multiColumnCategories ?? {});
			}
		} catch {
		} finally {
			initialLoading = false;
		}
	}

	async function loadSavedEnrollment() {
		try {
			const res = await fetch('/admin/enrollment');
			const json = await res.json();
			if (res.ok && !json.empty && json.enrollments) {
				enrollResult = json;
			}
		} catch {}
	}

	onMount(() => {
		loadSavedDivision();
		loadSavedEnrollment();
	});

	afterNavigate(({ from }) => {
		if (from?.url.pathname.includes('division-table')) {
			loadSavedDivision();
		}
	});

	function enrollCategoryLabel(e: { subject_id: string; subject_type: string; target_year: number }): string {
		if (!enrollResult) return '';
		const cat = `${e.subject_type}_${e.target_year}`;
		const labels = enrollResult.multiColumnCategories[cat];
		if (!labels) return formatCategory(cat);
		const colLabel = enrollResult.subjectColumns[e.subject_id];
		return `${formatCategory(cat)} – ${labels.indexOf(colLabel) + 1}`;
	}

	async function runDivision() {
		loading = true;
		error = null;
		result = null;
		multiColumnCategories = [];
		try {
			const res = await fetch('/admin/division', { method: 'POST' });
			const json = await res.json();
			if (!res.ok) {
				error = json.error ?? 'Chyba při spouštění algoritmu';
				return;
			}
			result = json;
			multiColumnCategories = Object.keys(json.multiColumnCategories ?? {});
		} catch (e) {
			error = 'Nepodařilo se spojit se serverem';
		} finally {
			loading = false;
		}
	}

	async function runEnrollment() {
		enrollLoading = true;
		enrollError = null;
		enrollResult = null;
		try {
			const res = await fetch('/admin/enrollment', { method: 'POST' });
			const json = await res.json();
			if (!res.ok) {
				enrollError = json.error ?? 'Chyba při zařazování studentů';
				return;
			}
			enrollResult = json;
		} catch (e) {
			enrollError = 'Nepodařilo se spojit se serverem';
		} finally {
			enrollLoading = false;
		}
	}
</script>

<div class="max-w-6xl mx-auto px-6 py-10">
	<h1 class="font-heading text-4xl  text-gray-900 mb-1">Admin Dashboard</h1>
	<p class="text-gray-500 mb-8">Vítejte, {data.user?.email}</p>

	<div class="grid gap-5 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Správa předmětů</h2>
			<p class="text-gray-500 text-sm flex-1">Schvalování a zamítání předmětů zadaných učiteli.</p>
			{#if data.waitlistedCount > 0}
				<p class="text-amber-600 font-600 text-sm">{data.waitlistedCount} {data.waitlistedCount === 1 ? 'předmět čeká' : data.waitlistedCount < 5 ? 'předměty čekají' : 'předmětů čeká'} na vyřízení</p>
			{/if}
			<button onclick={() => goto('/admin/subjects')} class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit">
				Spravovat předměty
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Nahrát uživatele</h2>
			<p class="text-gray-500 text-sm flex-1">Hromadné nahrání uživatelů z CSV nebo Excel souboru.</p>
			<button onclick={() => goto('/admin/upload-users')} class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit">
				Přejít na nahrávání
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Správa uživatelů</h2>
			<p class="text-gray-500 text-sm flex-1">Zobrazit a upravit všechny uživatele v databázi.</p>
			<button onclick={() => goto('/admin/manage-users')} class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit">
				Upravit uživatele
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Časové okno pro odesílání předmětů</h2>
			<p class="text-gray-500 text-sm flex-1">Nastavte, kdy mohou učitelé odesílat předměty.</p>
			<button onclick={() => goto('/admin/submission-window')} class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit">
				Nastavit časové okno
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Časové okno pro hlasování</h2>
			<p class="text-gray-500 text-sm flex-1">Nastavte, kdy mohou studenti hlasovat (pro každý ročník zvlášť).</p>
			<button onclick={() => goto('/admin/voting-window')} class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit">
				Nastavit hlasovací okna
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Rozdělení předmětů podle popularity</h2>
			<p class="text-gray-500 text-sm flex-1">Spusťte algoritmus pro rozdělení předmětů do sloupců.</p>
			<button
				onclick={runDivision}
				disabled={loading}
				class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit disabled:opacity-50"
			>
				{loading ? 'Zpracovávání...' : 'Spustit rozdělení'}
			</button>
		</div>

		<div class="border border-gray-200 rounded-2xl p-6 flex flex-col gap-3">
			<h2 class="text-lg font-600 text-gray-900">Zařazení studentů do předmětů</h2>
			<p class="text-gray-500 text-sm flex-1">Přiřadí studentům předměty podle jejich preferencí a rozdělení do sloupců.</p>
			<button
				onclick={runEnrollment}
				disabled={enrollLoading}
				class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer w-fit disabled:opacity-50"
			>
				{enrollLoading ? 'Zpracovávání...' : 'Zařadit studenty'}
			</button>
		</div>

	</div>

	{#if error}
		<div class="mt-8 p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm">
			{error}
		</div>
	{/if}

	{#if result}
		<div class="mt-10">
			<h2 class="text-xl font-600 text-gray-900 mb-4">Pořadí předmětů podle oblíbenosti</h2>
			<div class="grid gap-5 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 mb-10">
				{#each Object.entries(result.ranking) as [category, subjects]}
					<div class="border border-gray-200 rounded-2xl overflow-hidden">
						<div class="bg-gray-50 px-4 py-3 font-600 text-gray-900 text-sm">{formatCategory(category)}</div>
						<table class="w-full border-collapse text-sm">
							<thead>
								<tr class="border-b border-gray-200 text-left text-gray-500">
									<th class="px-4 py-2 w-10">#</th>
									<th class="px-4 py-2">Předmět</th>
									<th class="px-4 py-2 text-right">Body</th>
								</tr>
							</thead>
							<tbody>
								{#each subjects as subject, i}
									<tr class="border-b border-gray-100">
										<td class="px-4 py-2 text-gray-400">{i + 1}</td>
										<td class="px-4 py-2 text-gray-900">{name(subject.subject_id)}</td>
										<td class="px-4 py-2 text-right font-mono text-gray-700">{subject.points}</td>
									</tr>
								{/each}
							</tbody>
						</table>
					</div>
				{/each}
			</div>

			<h2 class="text-xl font-600 text-gray-900 mb-4">Rozdělení do sloupců</h2>

			{#if multiColumnCategories.length > 0}
				<div class="flex gap-3 mb-4 flex-wrap">
					{#each multiColumnCategories as cat}
						<button
							onclick={() => goto(`/admin/division-table?category=${cat}`)}
							class="bg-violet-600 hover:bg-violet-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors cursor-pointer"
						>
							Editovat rozřazení – {formatCategory(cat)}
						</button>
					{/each}
				</div>
			{/if}

			<div class="grid gap-5 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">
				{#each Object.entries(result.columns) as [columnKey, subjects]}
					<div class="border border-violet-200 rounded-2xl overflow-hidden">
						<div class="bg-violet-50 px-4 py-3 font-600 text-violet-900 text-sm">{formatColumn(columnKey)}</div>
						<table class="w-full border-collapse text-sm">
							<thead>
								<tr class="border-b border-gray-200 text-left text-gray-500">
									<th class="px-4 py-2 w-10">#</th>
									<th class="px-4 py-2">Předmět</th>
									<th class="px-4 py-2 text-right">Body</th>
								</tr>
							</thead>
							<tbody>
								{#each subjects as subject, i}
									<tr class="border-b border-gray-100">
										<td class="px-4 py-2 text-gray-400">{i + 1}</td>
										<td class="px-4 py-2 text-gray-900">{name(subject.subject_id)}</td>
										<td class="px-4 py-2 text-right font-mono text-gray-700">{subject.points}</td>
									</tr>
								{/each}
							</tbody>
						</table>
					</div>
				{/each}
			</div>
		</div>
	{/if}

	{#if enrollError}
		<div class="mt-8 p-4 bg-red-50 border border-red-200 rounded-2xl text-red-600 text-sm">
			{enrollError}
		</div>
	{/if}

	{#if enrollResult}
		<div class="mt-10">
			<h2 class="text-xl font-600 text-gray-900 mb-2">Zařazení studentů</h2>
			<div class="flex items-center gap-4 mb-4">
				<p class="text-gray-500 text-sm">Celkem zařazeno: {enrollResult.count} přiřazení</p>
				
					href="/admin/enrollment/export"
					download
					class="bg-green-600 hover:bg-green-500 text-white rounded-full px-5 py-2 text-sm font-500 transition-colors no-underline"
				
					Stáhnout výsledky
				
			</div>
			<div class="border border-gray-200 rounded-2xl overflow-hidden">
				<table class="w-full border-collapse text-sm">
					<thead>
						<tr class="border-b border-gray-200 text-left bg-gray-50 text-gray-500">
							<th class="px-4 py-3">Student</th>
							<th class="px-4 py-3">Předmět</th>
							<th class="px-4 py-3">Kategorie</th>
						</tr>
					</thead>
					<tbody>
						{#each enrollResult.enrollments as e}
							<tr class="border-b border-gray-100">
								<td class="px-4 py-3 text-gray-900">{enrollResult.studentNames[e.student_id] ?? e.student_id}</td>
								<td class="px-4 py-3 text-gray-900">{enrollResult.subjectNames[e.subject_id] ?? e.subject_id}</td>
								<td class="px-4 py-3 text-gray-500">{enrollCategoryLabel(e)}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
		</div>
	{/if}
</div>