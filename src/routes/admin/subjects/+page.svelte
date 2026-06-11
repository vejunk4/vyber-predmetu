
<script lang="ts">
	import { goto } from '$app/navigation';

	interface Subject {
		id: number;
		name: string;
		description: string;
		subject_type: string;
		target_grade: number;
		state: string;
		created_at: string;
		teacher_id: string;
	}

	interface Props {
		data: {
			user: any;
			subjects: Subject[];
			teacherEmails: Record<string, string>;
		};
	}

	let { data }: Props = $props();
	let subjects = $state(data.subjects);
	let filter = $state<'all' | 'waitlisted' | 'accepted' | 'rejected'>('all');
	let updating = $state<number | null>(null);
	let errorMsg = $state<string | null>(null);

	let filtered = $derived(
		filter === 'all' ? subjects : subjects.filter((s) => s.state === filter)
	);

	let waitlistedCount = $derived(subjects.filter((s) => s.state === 'waitlisted').length);

	function stateLabel(state: string): string {
		if (state === 'accepted') return 'Schváleno';
		if (state === 'rejected') return 'Zamítnuto';
		return 'Čeká na vyřízení';
	}

	function stateDot(state: string): string {
		if (state === 'accepted') return 'bg-green-500';
		if (state === 'rejected') return 'bg-red-500';
		return 'bg-amber-500';
	}

	async function updateState(subjectId: number, newState: string) {
		updating = subjectId;
		errorMsg = null;
		try {
			const res = await fetch('/admin/subjects', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ subject_id: subjectId, state: newState })
			});
			const json = await res.json();
			if (!res.ok) {
				errorMsg = json.error ?? 'Chyba při aktualizaci';
				return;
			}
			subjects = subjects.map((s) =>
				s.id === subjectId ? { ...s, state: newState } : s
			);
		} catch {
			errorMsg = 'Nepodařilo se spojit se serverem';
		} finally {
			updating = null;
		}
	}
</script>

<div class="max-w-6xl mx-auto px-6 py-10">

	<button
		onclick={() => goto('/admin')}
		class="text-violet-600 hover:underline text-sm mb-6 flex items-center gap-1"
	>
		← Zpět
	</button>

	<h1 class="text-4xl font-heading text-gray-900 mb-1">Správa předmětů</h1>
	<p class="text-gray-500 text-sm mb-6">Předměty ke schválení</p>

	{#if waitlistedCount > 0}
		<div class="px-4 py-3 bg-amber-50 border border-amber-200 rounded-xl mb-6 text-amber-800 text-sm font-500">
			{waitlistedCount} {waitlistedCount === 1 ? 'předmět čeká' : waitlistedCount < 5 ? 'předměty čekají' : 'předmětů čeká'} na vyřízení
		</div>
	{/if}

	<!-- Filter buttons -->
	<div class="flex gap-2 mb-6 flex-wrap">
		{#each [['all', 'Všechny', subjects.length], ['waitlisted', 'Čekající', subjects.filter(s => s.state === 'waitlisted').length], ['accepted', 'Schválené', subjects.filter(s => s.state === 'accepted').length], ['rejected', 'Zamítnuté', subjects.filter(s => s.state === 'rejected').length]] as [val, label, count]}
			<button
			
				class="px-4 py-2 rounded-full text-sm font-500 transition-colors cursor-pointer border {filter === val ? 'bg-violet-600 text-white border-violet-600' : 'bg-white text-gray-600 border-gray-200 hover:border-violet-400'}"
			>
				{label} ({count})
			</button>
		{/each}
	</div>

	{#if errorMsg}
		<div class="px-4 py-3 bg-red-50 border border-red-200 rounded-xl mb-4 text-red-600 text-sm">
			{errorMsg}
		</div>
	{/if}

	{#if filtered.length === 0}
		<p class="text-gray-400 text-sm">Žádné předměty v této kategorii.</p>
	{:else}
		<!-- Table header -->
		<div class="bg-violet-600 rounded-t-xl grid grid-cols-[2fr_1fr_1fr_auto] px-6 py-3">
			<span class="text-white font-600 text-sm">Jméno</span>
			<span class="text-white font-600 text-sm">Typ / Ročník</span>
			<span class="text-white font-600 text-sm">Status</span>
			<span class="text-white font-600 text-sm">Akce</span>
		</div>

		<!-- Table rows -->
		<div class="border border-t-0 border-gray-200 rounded-b-xl overflow-hidden">
			{#each filtered as subject, i (subject.id)}
				<div class="grid grid-cols-[2fr_1fr_1fr_auto] px-6 py-4 items-center gap-4 {i !== filtered.length - 1 ? 'border-b border-gray-100' : ''}">

					<div>
						<p class="font-600 text-gray-900 text-sm">{subject.name}</p>
						<p class="text-gray-400 text-xs mt-0.5">{data.teacherEmails[subject.teacher_id] ?? 'Neznámý učitel'}</p>
						{#if subject.description}
							<p class="text-gray-500 text-xs mt-1">{subject.description}</p>
						{/if}
					</div>

					<div class="text-sm text-gray-600">
						{subject.subject_type} · {subject.target_grade}. ročník
					</div>

					<div class="flex items-center gap-2">
						<span class="w-2 h-2 rounded-full {stateDot(subject.state)}"></span>
						<span class="text-sm text-gray-700">{stateLabel(subject.state)}</span>
					</div>

					<div class="flex gap-2 flex-wrap">
						{#if subject.state !== 'accepted'}
							<button
								onclick={() => updateState(subject.id, 'accepted')}
								disabled={updating === subject.id}
								class="px-3 py-1.5 bg-green-600 hover:bg-green-500 text-white text-xs font-500 rounded-lg cursor-pointer disabled:opacity-50 transition-colors"
							>
								{updating === subject.id ? '...' : 'Schválit'}
							</button>
						{/if}
						{#if subject.state !== 'rejected'}
							<button
								onclick={() => updateState(subject.id, 'rejected')}
								disabled={updating === subject.id}
								class="px-3 py-1.5 bg-red-500 hover:bg-red-400 text-white text-xs font-500 rounded-lg cursor-pointer disabled:opacity-50 transition-colors"
							>
								{updating === subject.id ? '...' : 'Zamítnout'}
							</button>
						{/if}
						{#if subject.state !== 'waitlisted'}
							<button
								onclick={() => updateState(subject.id, 'waitlisted')}
								disabled={updating === subject.id}
								class="px-3 py-1.5 bg-amber-500 hover:bg-amber-400 text-white text-xs font-500 rounded-lg cursor-pointer disabled:opacity-50 transition-colors"
							>
								{updating === subject.id ? '...' : 'Vrátit na čekání'}
							</button>
						{/if}
					</div>

				</div>
			{/each}
		</div>
	{/if}
</div>