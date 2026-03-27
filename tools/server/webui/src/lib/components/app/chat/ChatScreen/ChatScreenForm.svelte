<script lang="ts">
	import { afterNavigate } from '$app/navigation';
	import { ChatFormHelperText, ChatForm } from '$lib/components/app';
	import { onMount } from 'svelte';

	interface Props {
		class?: string;
		disabled?: boolean;
		enableThinking?: boolean;
		initialMessage?: string;
		isLoading?: boolean;
		onEnableThinkingChange?: (enabled: boolean) => void;
		thinkingBudgetTokens?: number;
		onThinkingBudgetTokensChange?: (tokens: number) => void;
		onFileRemove?: (fileId: string) => void;
		onFileUpload?: (files: File[]) => void;
		onSend?: (message: string, files?: ChatUploadedFile[], options?: { enableThinking?: boolean; thinkingBudgetTokens?: number }) => Promise<boolean>;
		onStop?: () => void;
		onSystemPromptAdd?: (draft: { message: string; files: ChatUploadedFile[] }) => void;
		showHelperText?: boolean;
		uploadedFiles?: ChatUploadedFile[];
	}

	let {
		class: className,
		disabled = false,
		enableThinking = $bindable(true),
		initialMessage = '',
		isLoading = false,
		onEnableThinkingChange,
		thinkingBudgetTokens = $bindable(-1),
		onThinkingBudgetTokensChange,
		onFileRemove,
		onFileUpload,
		onSend,
		onStop,
		onSystemPromptAdd,
		showHelperText = true,
		uploadedFiles = $bindable([])
	}: Props = $props();

	let chatFormRef: ChatForm | undefined = $state(undefined);
	let message = $derived(initialMessage);
	let previousEnableThinking = $state(enableThinking);
	let previousThinkingBudgetTokens = $state(thinkingBudgetTokens);
	let previousIsLoading = $derived(isLoading);
	let previousInitialMessage = $derived(initialMessage);

	// Sync message when initialMessage prop changes (e.g., after draft restoration)
	$effect(() => {
		if (initialMessage !== previousInitialMessage) {
			message = initialMessage;
			previousInitialMessage = initialMessage;
		}
	});

	$effect(() => {
		if (enableThinking !== previousEnableThinking) {
			onEnableThinkingChange?.(enableThinking);
			previousEnableThinking = enableThinking;
		}
	});

	$effect(() => {
		if (thinkingBudgetTokens !== previousThinkingBudgetTokens) {
			onThinkingBudgetTokensChange?.(thinkingBudgetTokens);
			previousThinkingBudgetTokens = thinkingBudgetTokens;
		}
	});

	function handleSystemPromptClick() {
		onSystemPromptAdd?.({ message, files: uploadedFiles });
	}

	let hasLoadingAttachments = $derived(uploadedFiles.some((f) => f.isLoading));

	async function handleSubmit() {
		if (
			(!message.trim() && uploadedFiles.length === 0) ||
			disabled ||
			isLoading ||
			hasLoadingAttachments
		)
			return;

		if (!chatFormRef?.checkModelSelected()) return;

		const messageToSend = message.trim();
		const filesToSend = [...uploadedFiles];

		message = '';
		uploadedFiles = [];

		chatFormRef?.resetTextareaHeight();

		const success = await onSend?.(messageToSend, filesToSend, {
			enableThinking,
			thinkingBudgetTokens
		});

		if (!success) {
			message = messageToSend;
			uploadedFiles = filesToSend;
		}
	}

	function handleFilesAdd(files: File[]) {
		onFileUpload?.(files);
	}

	function handleUploadedFileRemove(fileId: string) {
		onFileRemove?.(fileId);
	}

	onMount(() => {
		setTimeout(() => chatFormRef?.focus(), 10);
	});

	afterNavigate(() => {
		setTimeout(() => chatFormRef?.focus(), 10);
	});

	$effect(() => {
		if (previousIsLoading && !isLoading) {
			setTimeout(() => chatFormRef?.focus(), 10);
		}

		previousIsLoading = isLoading;
	});
</script>

<div class="relative mx-auto max-w-[48rem]">
	<ChatForm
		bind:this={chatFormRef}
		bind:value={message}
		bind:uploadedFiles
		bind:enableThinking
		bind:thinkingBudgetTokens
		class={className}
		{disabled}
		{isLoading}
		showMcpPromptButton
		onFilesAdd={handleFilesAdd}
		{onStop}
		onSubmit={handleSubmit}
		onSystemPromptClick={handleSystemPromptClick}
		onUploadedFileRemove={handleUploadedFileRemove}
	/>
</div>

<ChatFormHelperText show={showHelperText} />
