
<script lang="ts">
    import { enhance } from '$app/forms'
    import { onMount } from 'svelte'
    import type { ActionData } from './$types'
    import { error } from '@sveltejs/kit';

    export let form: ActionData

    let step: 'email' | 'otp' = 'email'
    let email = ''
    let token = ''
    let loading = false

    onMount(() => {
        try {
            const stored = localStorage.getItem('otp_email')
            if (stored) email = stored
        } catch (e) {}
    })
</script>

<article class="min-h-screen bg-white flex flex-col items-center justify-center px-4">

    <h1 class="font-heading text-4xl text-gray-900 mb-8 text-center">Přihlášení do systému výběru MVOP a OSE</h1>

    {#if step === 'email'}
        <form
            method="POST"
            action="?/sendOtp"
            use:enhance={() => {
                loading = true
                return async ({ result, update }) => {
                    loading = false
                    if (result.type === 'success'){
                        try { localStorage.setItem('otp_email', email) } catch (e) {}
                        step = 'otp'
                    }
                    await update();
                }
            }}
            class="w-full max-w-lg border border-gray-200 rounded-2xl p-10 flex flex-col gap-5"
        >
            <label for="email" class="flex flex-col gap-1 text-sm text-gray-700">
                Email:
                <input
                    id="email"
                    type="email"
                    name="email"
                    bind:value={email}
                    required
                    placeholder="xxxxx@skola.ssps.cz"
                    disabled={loading}
                    class="border border-gray-300 rounded-xl px-4 py-3 text-gray-900 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-violet-500 disabled:opacity-50"
                />
            </label>

            {#if form?.error}
                <p class="text-red-500 text-sm">{form.error}</p>
            {/if}

            <button
                type="submit"
                disabled={loading}
                class="bg-violet-600 text-white rounded-full px-8 py-3 text-lg hover:bg-violet-500 active:bg-violet-700 disabled:opacity-50 transition-colors mx-auto"
            >
                {loading ? 'Odesílám kód...' : 'Odeslat kód'}
            </button>
        </form>

    {:else}
        <div class="w-full max-w-lg border border-gray-200 rounded-2xl p-10 flex flex-col gap-5">
            <!--<p class="info text-sm text-gray-600">
                Kód byl odeslán na email: <strong class="text-gray-900">{email}</strong>
            </p>-->
            <form
                method="POST"
                action="?/verifyOtp"
                on:submit={() => {
                    try {
                        const hidden = document.querySelector('input[name="email"]') as HTMLInputElement
                        const stored = (email && email.trim()) || (localStorage.getItem('otp_email') || '')
                        if (hidden) hidden.value = stored
                    } catch (e) {}
                }}
                use:enhance={() => {
                    loading = true
                    return async ({ update }) => {
                        loading = false
                        await update();
                    }
                }}
                class="flex flex-col gap-5"
            >
                <input type="hidden" name="email" value={email}>

                <label class="flex flex-col gap-1 text-sm text-gray-700">
                    6místný kód:
                    <input
                        type="text"
                        name="token"
                        bind:value={token}
                        required
                        maxlength="6"
                        inputmode="numeric"
                        placeholder="123456"
                        disabled={loading}
                        autocomplete="one-time-code"
                        on:input={() => { token = token.replace(/\D/g, '').slice(0,6) }}
                        class="border border-gray-300 rounded-xl px-4 py-3 text-gray-900 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-violet-500 disabled:opacity-50 tracking-widest text-center text-xl"
                    />
                </label>

                {#if token && token.length !== 6}
                    <p class="text-red-500 text-sm">Kód musí obsahovat přesně 6 číslic.</p>
                {/if}
                {#if form?.error}
                    <p class="text-red-500 text-sm">{form.error}</p>
                {/if}

                <section class="button-group flex items-center gap-3">
                    <button
                        type="button"
                        on:click={() => { step = 'email'; form = null; token = ''; try { localStorage.removeItem('otp_email') } catch (e) {} }}
                        disabled={loading}
                        class="text-violet-600 hover:underline text-sm disabled:opacity-50"
                    >
                        ← Zpět
                    </button>

                    <button
                        type="submit"
                        disabled={loading || token.length !== 6}
                        class="ml-auto bg-violet-600 text-white rounded-full px-8 py-3 text-lg hover:bg-violet-500 active:bg-violet-700 disabled:opacity-50 transition-colors"
                    >
                        {loading ? 'Ověřuji...' : 'Přihlásit se'}
                    </button>
                </section>
            </form>
        </div>
    {/if}

</article>