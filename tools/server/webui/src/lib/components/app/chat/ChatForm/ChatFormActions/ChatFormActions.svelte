<script lang="ts">
	import { Square } from '@lucide/svelte';
	import { Brain } from '@lucide/svelte';
	import { ChevronDown } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';
	import * as DropdownMenu from '$lib/components/ui/dropdown-menu';
	import { cn } from '$lib/components/ui/utils';
	import {
		ChatFormActionAttachmentsDropdown,
		ChatFormActionAttachmentsSheet,
		ChatFormActionRecord,
		ChatFormActionSubmit,
		McpServersSelector,
		ModelsSelector,
		ModelsSelectorSheet
	} from '$lib/components/app';
	import { DialogChatSettings } from '$lib/components/app/dialogs';
	import { SETTINGS_SECTION_TITLES, THINKING_BUDGET_OPTIONS } from '$lib/constants';
	import { mcpStore } from '$lib/stores/mcp.svelte';
	import { FileTypeCategory } from '$lib/enums';
	import { getFileTypeCategory } from '$lib/utils';
	import { config } from '$lib/stores/settings.svelte';
	import { modelsStore, modelOptions, selectedModelId } from '$lib/stores/models.svelte';
	import { isRouterMode, serverError } from '$lib/stores/server.svelte';
	import { chatStore } from '$lib/stores/chat.svelte';
	import { activeMessages, conversationsStore } from '$lib/stores/conversations.svelte';
	import { IsMobile } from '$lib/hooks/is-mobile.svelte';

	interface Props {
		canSend?: boolean;
		class?: string;
		disabled?: boolean;
		isLoading?: boolean;
		isRecording?: boolean;
		hasText?: boolean;
		uploadedFiles?: ChatUploadedFile[];
		enableThinking?: boolean;
		thinkingBudgetTokens?: number;
		onFileUpload?: () => void;
		onMicClick?: () => void;
		onStop?: () => void;
		onSystemPromptClick?: () => void;
		onMcpPromptClick?: () => void;
		onMcpResourcesClick?: () => void;
	}

	let {
		canSend = false,
		class: className = '',
		disabled = false,
		isLoading = false,
		isRecording = false,
		hasText = false,
		uploadedFiles = [],
		enableThinking = $bindable(true),
		thinkingBudgetTokens = $bindable(-1),
		onFileUpload,
		onMicClick,
		onStop,
		onSystemPromptClick,
		onMcpPromptClick,
		onMcpResourcesClick
	}: Props = $props();

	let currentConfig = $derived(config());
	let isRouter = $derived(isRouterMode());
	let isOffline = $derived(!!serverError());

	let conversationModel = $derived(
		chatStore.getConversationModel(activeMessages() as DatabaseMessage[])
	);

	$effect(() => {
		if (conversationModel) {
			modelsStore.selectModelByName(conversationModel);
		} else if (isRouter && modelsStore.loadedModelIds.length > 0) {
			const first = modelOptions().find((m) => modelsStore.loadedModelIds.includes(m.model));
			if (first) modelsStore.selectModelById(first.id);
		}
	});

	let activeModelId = $derived.by(() => {
		const options = modelOptions();

		if (!isRouter) {
			return options.length > 0 ? options[0].model : null;
		}

		const selectedId = selectedModelId();
		if (selectedId) {
			const model = options.find((m) => m.id === selectedId);
			if (model) return model.model;
		}

		if (conversationModel) {
			const model = options.find((m) => m.model === conversationModel);
			if (model) return model.model;
		}

		return null;
	});

	let modelPropsVersion = $state(0); // Used to trigger reactivity after fetch

	$effect(() => {
		if (activeModelId) {
			const cached = modelsStore.getModelProps(activeModelId);

			if (!cached) {
				modelsStore.fetchModelProps(activeModelId).then(() => {
					modelPropsVersion++;
				});
			}
		}
	});

	let hasAudioModality = $derived.by(() => {
		if (activeModelId) {
			void modelPropsVersion;

			return modelsStore.modelSupportsAudio(activeModelId);
		}

		return false;
	});

	let hasVisionModality = $derived.by(() => {
		if (activeModelId) {
			void modelPropsVersion;

			return modelsStore.modelSupportsVision(activeModelId);
		}

		return false;
	});

	let hasAudioAttachments = $derived(
		uploadedFiles.some((file) => getFileTypeCategory(file.type) === FileTypeCategory.AUDIO)
	);
	let shouldShowRecordButton = $derived(
		hasAudioModality && !hasText && !hasAudioAttachments && currentConfig.autoMicOnEmpty
	);

	let hasModelSelected = $derived(!isRouter || !!conversationModel || !!selectedModelId());

	let isSelectedModelInCache = $derived.by(() => {
		if (!isRouter) return true;

		if (conversationModel) {
			return modelOptions().some((option) => option.model === conversationModel);
		}

		const currentModelId = selectedModelId();
		if (!currentModelId) return false;

		return modelOptions().some((option) => option.id === currentModelId);
	});

	let submitTooltip = $derived.by(() => {
		if (!hasModelSelected) {
			return 'Please select a model first';
		}

		if (!isSelectedModelInCache) {
			return 'Selected model is not available, please select another';
		}

		return '';
	});

	let selectorModelRef: ModelsSelector | ModelsSelectorSheet | undefined = $state(undefined);
	let thinkingBudgetValue = $derived(String(thinkingBudgetTokens));
	let selectedThinkingBudgetLabel = $derived.by(() => {
		const selected = THINKING_BUDGET_OPTIONS.find((option) => Number(option.value) === thinkingBudgetTokens);
		return selected?.label ?? `${thinkingBudgetTokens} tokens`;
	});

	let isMobile = new IsMobile();

	export function openModelSelector() {
		selectorModelRef?.open();
	}

	export function getEnableThinking() {
		return enableThinking;
	}

	let showChatSettingsDialogWithMcpSection = $state(false);

	let hasMcpPromptsSupport = $derived.by(() => {
		const perChatOverrides = conversationsStore.getAllMcpServerOverrides();

		return mcpStore.hasPromptsCapability(perChatOverrides);
	});

	let hasMcpResourcesSupport = $derived.by(() => {
		const perChatOverrides = conversationsStore.getAllMcpServerOverrides();

		return mcpStore.hasResourcesCapability(perChatOverrides);
	});
</script>

<div class="flex w-full items-center gap-3 {className}" style="container-type: inline-size">
	<div class="mr-auto flex items-center gap-2">
		{#if isMobile.current}
			<ChatFormActionAttachmentsSheet
				{disabled}
				{hasAudioModality}
				{hasVisionModality}
				{hasMcpPromptsSupport}
				{hasMcpResourcesSupport}
				{onFileUpload}
				{onSystemPromptClick}
				{onMcpPromptClick}
				{onMcpResourcesClick}
				onMcpSettingsClick={() => (showChatSettingsDialogWithMcpSection = true)}
			/>
		{:else}
			<ChatFormActionAttachmentsDropdown
				{disabled}
				{hasAudioModality}
				{hasVisionModality}
				{hasMcpPromptsSupport}
				{hasMcpResourcesSupport}
				{onFileUpload}
				{onSystemPromptClick}
				{onMcpPromptClick}
				{onMcpResourcesClick}
				onMcpSettingsClick={() => (showChatSettingsDialogWithMcpSection = true)}
			/>
		{/if}

		<McpServersSelector
			{disabled}
			onSettingsClick={() => (showChatSettingsDialogWithMcpSection = true)}
		/>
	</div>

	<div class="ml-auto flex items-center gap-1.5">
		{#if isMobile.current}
			<ModelsSelectorSheet
				disabled={disabled || isOffline}
				bind:this={selectorModelRef}
				currentModel={conversationModel}
				forceForegroundText
				useGlobalSelection
			/>
		{:else}
			<ModelsSelector
				disabled={disabled || isOffline}
				bind:this={selectorModelRef}
				currentModel={conversationModel}
				forceForegroundText
				useGlobalSelection
			/>
		{/if}
	</div>

	{#if isLoading}
		<Button
			type="button"
			variant="secondary"
			onclick={onStop}
			class="group h-8 w-8 rounded-full p-0 hover:bg-destructive/10!"
		>
			<span class="sr-only">Stop</span>

			<Square
				class="h-8 w-8 fill-muted-foreground stroke-muted-foreground group-hover:fill-destructive group-hover:stroke-destructive hover:fill-destructive hover:stroke-destructive"
			/>
		</Button>
	{:else if shouldShowRecordButton}
		<ChatFormActionRecord {disabled} {hasAudioModality} {isLoading} {isRecording} {onMicClick} />
	{:else}
		<Button
			type="button"
			variant="ghost"
			size="sm"
			disabled={disabled || isLoading}
			onclick={() => (enableThinking = !enableThinking)}
			class={cn(
				'h-8 w-8 rounded-full p-0 transition-colors',
				enableThinking
					? 'bg-blue-500/20 text-blue-500 hover:bg-blue-500/30'
					: 'text-muted-foreground hover:bg-muted hover:text-foreground'
			)}
			title={enableThinking ? 'Thinking enabled' : 'Thinking disabled'}
		>
			<span class="sr-only">Toggle thinking</span>
			<Brain class="h-4 w-4" />
		</Button>

		<DropdownMenu.Root>
			<DropdownMenu.Trigger
				class={cn(
					'inline-flex h-8 items-center gap-1 rounded-full border px-2.5 text-xs transition-colors',
					disabled || isLoading
						? 'pointer-events-none opacity-50'
						: 'border-border bg-background hover:bg-muted'
				)}
				disabled={disabled || isLoading}
			>
				<span class="sr-only">Select thinking budget</span>
				<span>{selectedThinkingBudgetLabel}</span>
				<ChevronDown class="h-3 w-3" />
			</DropdownMenu.Trigger>
			<DropdownMenu.Content align="end" class="w-44">
				<DropdownMenu.Label>Thinking budget</DropdownMenu.Label>
				<DropdownMenu.Separator />
				<DropdownMenu.RadioGroup bind:value={thinkingBudgetValue}>
					{#each THINKING_BUDGET_OPTIONS as option (option.value)}
						<DropdownMenu.RadioItem
							value={option.value}
							onSelect={() => {
								thinkingBudgetTokens = Number(option.value);
							}}
						>
							{option.label}
						</DropdownMenu.RadioItem>
					{/each}
				</DropdownMenu.RadioGroup>
			</DropdownMenu.Content>
		</DropdownMenu.Root>

		<ChatFormActionSubmit
			canSend={canSend && hasModelSelected && isSelectedModelInCache}
			{disabled}
			{isLoading}
			tooltipLabel={submitTooltip}
			showErrorState={hasModelSelected && !isSelectedModelInCache}
		/>
	{/if}
</div>

<DialogChatSettings
	open={showChatSettingsDialogWithMcpSection}
	onOpenChange={(open) => (showChatSettingsDialogWithMcpSection = open)}
	initialSection={SETTINGS_SECTION_TITLES.MCP}
/>
