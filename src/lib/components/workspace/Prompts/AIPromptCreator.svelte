<script lang="ts">
	import { createEventDispatcher, getContext } from 'svelte';
	import { toast } from 'svelte-sonner';
	import { models, user } from '$lib/stores';
	import { generateCustomPrompt } from '$lib/apis';
	import { createNewPrompt } from '$lib/apis/prompts';
	import { slugify } from '$lib/utils';

	import Modal from '$lib/components/common/Modal.svelte';
	import Spinner from '$lib/components/common/Spinner.svelte';
	import Textarea from '$lib/components/common/Textarea.svelte';
	import XMark from '$lib/components/icons/XMark.svelte';
	import Plus from '$lib/components/icons/Plus.svelte';
	import GarbageBin from '$lib/components/icons/GarbageBin.svelte';
	import Sparkles from '$lib/components/icons/Sparkles.svelte';

	const i18n = getContext('i18n');
	const dispatch = createEventDispatcher();

	export let show = false;

	let loading = false;
	let generating = false;
	let description = '';
	let variables = [''];
	let generatedPrompt = null;
	let step = 'input'; // 'input', 'preview', 'generated'

	// Get the first available model for AI generation
	$: availableModels = $models.filter((model) => model && !model.external);
	$: selectedModel = availableModels.length > 0 ? availableModels[0].id : null;

	$: if (show) {
		// Reset form when modal opens
		description = '';
		variables = [''];
		generatedPrompt = null;
		step = 'input';
		loading = false;
		generating = false;
	}

	const addVariable = () => {
		variables = [...variables, ''];
	};

	const removeVariable = (index: number) => {
		if (variables.length > 1) {
			variables = variables.filter((_, i) => i !== index);
		}
	};

	const updateVariable = (index: number, value: string) => {
		variables[index] = value;
		variables = [...variables]; // Trigger reactivity
	};

	const generatePrompt = async () => {
		if (!description.trim()) {
			toast.error($i18n.t('Please provide a description of what you want the AI to do.'));
			return;
		}

		if (!selectedModel) {
			toast.error($i18n.t('No AI model available for prompt generation.'));
			return;
		}

		// Filter out empty variables
		const cleanVariables = variables.filter(v => v.trim() !== '');

		generating = true;
		try {
			generatedPrompt = await generateCustomPrompt(
				localStorage.token,
				selectedModel,
				description,
				cleanVariables
			);
			step = 'preview';
		} catch (error) {
			console.error('Error generating prompt:', error);
			toast.error($i18n.t('Failed to generate prompt. Please try again.'));
		} finally {
			generating = false;
		}
	};

	const savePrompt = async () => {
		if (!generatedPrompt) {
			toast.error($i18n.t('No prompt to save.'));
			return;
		}

		loading = true;
		try {
			// Create command from title
			const command = slugify(generatedPrompt.title);
			
			const promptData = {
				title: generatedPrompt.title,
				command: command,
				content: generatedPrompt.content,
				access_control: null
			};

			await createNewPrompt(localStorage.token, promptData);
			
			toast.success($i18n.t('AI-generated prompt created successfully!'));
			dispatch('created');
			show = false;
		} catch (error) {
			console.error('Error saving prompt:', error);
			toast.error($i18n.t('Failed to save prompt. Please try again.'));
		} finally {
			loading = false;
		}
	};

	const editPrompt = () => {
		// For now, just allow regeneration
		step = 'input';
		generatedPrompt = null;
	};

	const handleCancel = () => {
		show = false;
	};

	const handleKeyDown = (event: KeyboardEvent) => {
		if (event.key === 'Enter' && (event.metaKey || event.ctrlKey)) {
			if (step === 'input') {
				generatePrompt();
			} else if (step === 'preview') {
				savePrompt();
			}
		}
	};
</script>

<Modal bind:show size="lg">
	<div class="flex flex-col h-full max-h-[90vh]">
		<!-- Header -->
		<div class="flex items-center justify-between p-6 border-b border-gray-200 dark:border-gray-700">
			<div class="flex items-center space-x-3">
				<Sparkles className="size-6 text-blue-500" />
				<h2 class="text-xl font-semibold">
					{$i18n.t('Create Function with AI')}
				</h2>
			</div>
			<button
				class="p-1 hover:bg-gray-100 dark:hover:bg-gray-800 rounded-lg transition"
				on:click={handleCancel}
			>
				<XMark className="size-5" />
			</button>
		</div>

		<!-- Content -->
		<div class="flex-1 overflow-y-auto p-6" on:keydown={handleKeyDown}>
			{#if step === 'input'}
				<div class="space-y-6">
					<!-- Description -->
					<div>
						<label class="block text-sm font-medium mb-2">
							{$i18n.t('What do you want the AI to do?')}
						</label>
						<Textarea
							bind:value={description}
							placeholder={$i18n.t('Describe the task you want to create a custom prompt for. For example: "Summarize long articles", "Write engaging social media posts", "Review code for bugs"...')}
							rows="4"
							className="w-full"
						/>
					</div>

					<!-- Variables -->
					<div>
						<label class="block text-sm font-medium mb-2">
							{$i18n.t('Variables (optional)')}
						</label>
						<div class="text-sm text-gray-600 dark:text-gray-400 mb-3">
							{$i18n.t('Add variables that users can customize when using this prompt.')}
						</div>
						
						<div class="space-y-2">
							{#each variables as variable, index}
								<div class="flex items-center space-x-2">
									<input
										type="text"
										value={variable}
										on:input={(e) => updateVariable(index, e.target.value)}
										placeholder={$i18n.t('Variable name (e.g., "topic", "tone", "length")')}
										class="flex-1 px-3 py-2 bg-gray-50 dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
									/>
									{#if variables.length > 1}
										<button
											on:click={() => removeVariable(index)}
											class="p-2 hover:bg-gray-100 dark:hover:bg-gray-800 rounded-lg transition"
											type="button"
										>
											<GarbageBin className="size-4 text-red-500" />
										</button>
									{/if}
								</div>
							{/each}
						</div>

						<button
							on:click={addVariable}
							class="mt-3 flex items-center space-x-1 text-sm text-blue-600 dark:text-blue-400 hover:text-blue-700 dark:hover:text-blue-300 transition"
							type="button"
						>
							<Plus className="size-4" />
							<span>{$i18n.t('Add Variable')}</span>
						</button>
					</div>

					<!-- Model Info -->
					{#if selectedModel}
						<div class="text-xs text-gray-500 dark:text-gray-400">
							{$i18n.t('Using model')}: {selectedModel}
						</div>
					{/if}
				</div>
			{:else if step === 'preview' && generatedPrompt}
				<div class="space-y-6">
					<!-- Generated Prompt Preview -->
					<div>
						<h3 class="text-lg font-medium mb-4">{$i18n.t('Generated Prompt')}</h3>
						
						<div class="space-y-4">
							<!-- Title -->
							<div>
								<label class="block text-sm font-medium mb-1">
									{$i18n.t('Title')}
								</label>
								<div class="px-3 py-2 bg-gray-50 dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg">
									{generatedPrompt.title}
								</div>
							</div>

							<!-- Content -->
							<div>
								<label class="block text-sm font-medium mb-1">
									{$i18n.t('Prompt Content')}
								</label>
								<div class="px-3 py-2 bg-gray-50 dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg whitespace-pre-wrap text-sm">
									{generatedPrompt.content}
								</div>
							</div>

							<!-- Variables -->
							{#if generatedPrompt.variables && generatedPrompt.variables.length > 0}
								<div>
									<label class="block text-sm font-medium mb-1">
										{$i18n.t('Variables')}
									</label>
									<div class="space-y-2">
										{#each generatedPrompt.variables as variable}
											<div class="px-3 py-2 bg-gray-50 dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg">
												<div class="flex items-center justify-between">
													<span class="font-medium text-sm">{`{${variable.name}}`}</span>
													<span class="text-xs text-gray-500 capitalize">{variable.type}</span>
												</div>
												{#if variable.description}
													<div class="text-xs text-gray-600 dark:text-gray-400 mt-1">
														{variable.description}
													</div>
												{/if}
												{#if variable.options && variable.options.length > 0}
													<div class="text-xs text-gray-600 dark:text-gray-400 mt-1">
														Options: {variable.options.join(', ')}
													</div>
												{/if}
											</div>
										{/each}
									</div>
								</div>
							{/if}
						</div>
					</div>
				</div>
			{/if}
		</div>

		<!-- Footer -->
		<div class="flex items-center justify-between p-6 border-t border-gray-200 dark:border-gray-700">
			<div class="flex items-center space-x-2">
				{#if step === 'preview'}
					<button
						on:click={editPrompt}
						class="px-3 py-1.5 text-sm font-medium text-gray-600 dark:text-gray-400 hover:text-gray-800 dark:hover:text-gray-200 transition"
						disabled={loading}
					>
						{$i18n.t('Edit')}
					</button>
				{/if}
			</div>

			<div class="flex items-center space-x-2">
				<button
					on:click={handleCancel}
					class="px-3 py-1.5 text-sm font-medium text-gray-600 dark:text-gray-400 hover:text-gray-800 dark:hover:text-gray-200 transition"
					disabled={loading || generating}
				>
					{$i18n.t('Cancel')}
				</button>

				{#if step === 'input'}
					<button
						on:click={generatePrompt}
						class="px-4 py-1.5 text-sm font-medium bg-blue-600 hover:bg-blue-700 text-white transition rounded-lg flex items-center space-x-2 {generating ? 'cursor-not-allowed opacity-75' : ''}"
						disabled={generating || !description.trim() || !selectedModel}
					>
						{#if generating}
							<Spinner />
						{:else}
							<Sparkles className="size-4" />
						{/if}
						<span>{generating ? $i18n.t('Generating...') : $i18n.t('Generate')}</span>
					</button>
				{:else if step === 'preview'}
					<button
						on:click={savePrompt}
						class="px-4 py-1.5 text-sm font-medium bg-green-600 hover:bg-green-700 text-white transition rounded-lg flex items-center space-x-2 {loading ? 'cursor-not-allowed opacity-75' : ''}"
						disabled={loading}
					>
						{#if loading}
							<Spinner />
						{/if}
						<span>{loading ? $i18n.t('Saving...') : $i18n.t('Save Prompt')}</span>
					</button>
				{/if}
			</div>
		</div>
	</div>
</Modal>
