<script lang="ts">
	import { Dialog } from 'bits-ui';
	import { fly } from 'svelte/transition';
	import Button from '$lib/components/ui-interactive/Button.svelte';
	import Text from '$lib/components/ui/Text.svelte';

	const PHONE_NUMBER = '07590 382 981';
	const PHONE_NUMBER_RAW = '07590382981';

	type Props = {
		buttonContent: string;
		treatmentTitle: string;
	};

	let { buttonContent, treatmentTitle }: Props = $props();

	let copied = $state(false);
	let open = $state(false);

	async function copyToClipboard() {
		try {
			await navigator.clipboard.writeText(PHONE_NUMBER_RAW);
			copied = true;
			setTimeout(() => {
				copied = false;
			}, 2000);
		} catch (err) {
			console.error('Failed to copy:', err);
		}
	}
</script>

<Dialog.Root bind:open>
	<Dialog.Trigger
		class="button font-ui btnOutline flex w-full cursor-pointer flex-row items-center justify-center gap-2.5 rounded-xl border !bg-white px-4 py-2 text-lg outline-2 outline-offset-3 outline-transparent transition-all duration-300 hover:!bg-neutral-200 not-disabled:active:scale-95 disabled:cursor-not-allowed disabled:opacity-50 dark:!border-neutral-800 dark:!bg-neutral-950 dark:hover:!bg-neutral-900"
	>
		{buttonContent}
	</Dialog.Trigger>
	<Dialog.Portal>
		<Dialog.Overlay
			class="data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 fixed inset-0 z-50 bg-black/80"
		/>
		<Dialog.Content
			class="data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 fixed top-[50%] left-[50%] z-50 w-full max-w-[calc(100%-2rem)] translate-x-[-50%] translate-y-[-50%] rounded-xl border border-neutral-200 bg-neutral-50 p-6 shadow-lg outline-hidden sm:max-w-md dark:border-neutral-700 dark:bg-neutral-800/95"
		>
			<Dialog.Close
				class="absolute top-4 right-4 rounded-md p-1 text-neutral-500 transition-colors hover:bg-neutral-200 hover:text-neutral-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-neutral-500 dark:text-neutral-400 dark:hover:bg-neutral-700 dark:hover:text-neutral-200"
			>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="20"
					height="20"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				>
					<path d="M18 6 6 18" />
					<path d="m6 6 12 12" />
				</svg>
				<span class="sr-only">Close</span>
			</Dialog.Close>

			<Dialog.Title class="pr-8 text-lg font-semibold text-neutral-900 dark:text-neutral-100">
				Book {treatmentTitle}
			</Dialog.Title>

			<Dialog.Description class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">
				Choose how you'd like to get in touch
			</Dialog.Description>

			<div class="mt-6 flex flex-col gap-4">
				<!-- Phone Section -->
				<div
					class="flex flex-col gap-3 rounded-lg border border-neutral-200 bg-white p-4 dark:border-neutral-700 dark:bg-neutral-800/50"
				>
					<Text type="span" style="paraBase" class="text-sm text-neutral-600 dark:text-neutral-400">
						Call or text:
					</Text>
					<Text
						type="p"
						style="paraBase"
						class="text-xl font-medium tracking-wide text-neutral-900 dark:text-neutral-100"
					>
						{PHONE_NUMBER}
					</Text>
					<button
						onclick={copyToClipboard}
						class="mt-1 grid w-full cursor-pointer rounded-lg border border-neutral-200 bg-neutral-100 px-4 py-2 text-sm font-medium text-neutral-700 transition-colors hover:bg-neutral-200 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-neutral-500 active:scale-[0.98] dark:border-neutral-600 dark:bg-neutral-700 dark:text-neutral-200 dark:hover:bg-neutral-600"
					>
						{#key copied}
							<span class="col-start-1 row-start-1" in:fly={{ y: 10, duration: 200 }}>
								{copied ? 'Number Copied' : 'Copy Number'}
							</span>
						{/key}
					</button>
				</div>

				<!-- Divider -->
				<div class="flex items-center gap-3">
					<div class="h-px flex-1 bg-neutral-200 dark:bg-neutral-700"></div>
					<span class="text-sm text-neutral-500 dark:text-neutral-400">or</span>
					<div class="h-px flex-1 bg-neutral-200 dark:bg-neutral-700"></div>
				</div>

				<!-- Contact Form Button -->
				<Button
					type="primary"
					size={4}
					href="/contact"
					ariaLabel="Go to contact form"
					class="w-full"
				>
					Send a Message
				</Button>
			</div>
		</Dialog.Content>
	</Dialog.Portal>
</Dialog.Root>

<style>
	@reference "../../../../app.css";

	:global(.btnOutline) {
		--bg-default: transparent;
		--bg-hover: var(--color-neutral-100);
		--border-default: var(--color-neutral-200);
		--outline-col: var(--color-primary-500);
		--text-default: var(--color-neutral-600);
		--text-hover: var(--color-neutral-800);

		--bg-default_dark: transparent;
		--bg-hover_dark: var(--color-neutral-900);
		--border-default_dark: var(--color-neutral-500);
		--outline-col_dark: var(--color-neutral-500);
		--text-default_dark: var(--color-neutral-300);
		--text-hover_dark: var(--color-neutral-200);
	}

	:global(.button) {
		@apply border-(--border-default) bg-(--bg-default) text-(--text-default) not-disabled:hover:bg-(--bg-hover) not-disabled:hover:text-(--text-hover) not-disabled:not-active:focus-visible:outline-(--outline-col) dark:border-(--border-default_dark) dark:bg-(--bg-default_dark) dark:text-(--text-default_dark) dark:not-disabled:hover:bg-(--bg-hover_dark) dark:not-disabled:hover:text-(--text-hover_dark) dark:not-disabled:not-active:focus-visible:outline-(--outline-col_dark);
	}
</style>
