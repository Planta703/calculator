<script lang="ts">
	import { evaluate } from 'mathjs';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Delete } from '@lucide/svelte';

	let equation = $state('');
	let text = false;
	let answer = $state(false);
	const numbers = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0'];
	const ops = ['+', '-', '*', '/'];

	function type(event: MouseEvent) {
		const ButtonText = (event.target as HTMLButtonElement).textContent;
		if (text == true && (answer == false || !numbers.includes(ButtonText))) {
			equation += ButtonText;
			answer = false;
		} else {
			equation = ButtonText;
			answer = false;
		}
		text = true;
	}

	function solve() {
		try {
			equation = evaluate(equation);
			answer = true;
		} catch (error) {
			equation = String(error);
			text = false;
		}
	}

	function clear() {
		equation = '';
		text = false;
	}
</script>

<div
	class="mx-auto my-5 block h-auto w-1/2 border-b-0 border-none bg-transparent py-4 text-center text-8xl text-white outline-none"
	role="textbox"
	tabindex="-1"
>
	{equation || 'Enter Equation'}
</div>
<div class="flex justify-center">
	<div class="flex flex-col gap-2">
		<Button class="h-15 w-20" variant="outline"><Delete class="size-10" /></Button>
		<div class="grid grid-cols-3 gap-5">
			{#each numbers as number (number)}
				<Button class="size-20 text-3xl" variant="outline" onclick={type}>{number}</Button>
			{/each}
			<Button class="btn size-20 bg-green-400 text-3xl hover:bg-green-500" onclick={solve}>=</Button
			>
			<Button class="btn size-20 bg-red-400 text-3xl hover:bg-red-500" onclick={clear}>C</Button>
		</div>
	</div>
	<div class="w-fill ml-5 grid grid-cols-1 gap-5 self-end">
		{#each ops as op (op)}
			<Button class="size-20 w-full text-3xl" variant="secondary" onclick={type}>{op}</Button>
		{/each}
	</div>
</div>
