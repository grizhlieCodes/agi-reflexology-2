<script lang="ts">
	import Button from '$lib/components/ui-interactive/Button.svelte';
	import BookingDialog from './BookingDialog.svelte';

	type Props = {
		button: {
			content: string;
			icon: unknown;
			href?: string;
		};
		title: string;
	};

	let { button, title }: Props = $props();
</script>

<footer
	class="mt-2 flex w-full grow items-end supports-[display:grid]:grid supports-[display:grid]:place-items-end"
>
	{#if button.href}
		<!-- External link (e.g., Reflexions) -->
		<Button
			type="outline"
			size={5}
			ariaLabel="Go to the fresha page with this treatment"
			href={button.href}
			class="w-full rounded-lg !bg-white hover:!bg-neutral-200 dark:!border-neutral-800 dark:!bg-neutral-950 dark:hover:!bg-neutral-900"
		>
			{button.content}
		</Button>
	{:else}
		<!-- Booking dialog -->
		<BookingDialog buttonContent={button.content} treatmentTitle={title} />
	{/if}
</footer>
