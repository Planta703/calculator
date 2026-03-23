<script lang="ts">
	import { evaluate } from 'mathjs';
	import { Button } from '$lib/components/ui/button/index.js';

	let equation = $state('');
	let text = false;
	const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 0];
	const ops = ['+', '-', '*', '/'];

	function type(event: MouseEvent) {
		const ButtonText = (event.target as HTMLButtonElement).textContent;
		if (text == true) {
			equation += ButtonText;
		} else {
			equation = ButtonText;
		}
		text = true;
	}

	function solve() {
		try {
			equation = evaluate(equation);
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
	class="mx-auto my-5 block h-auto w-1/2 border-b-0 border-none bg-transparent py-4 text-center text-2xl text-white outline-none"
	role="textbox"
	tabindex="-1"
>
	{equation || 'Enter Equation'}
</div>
<div class="flex items-center justify-center">
	<div class="grid grid-cols-3 justify-items-center gap-5">
		{#each numbers as number (number)}
			<Button variant="outline" onclick={type}>{number}</Button>
		{/each}
		<Button class="btn btn-lg bg-green-400 hover:bg-green-500" onclick={solve}>=</Button>
		<Button class="btn btn-lg bg-red-400 hover:bg-red-500" onclick={clear}>C</Button>
	</div>
	<div class="grid grid-cols-1 justify-items-center gap-5 p-4">
		{#each ops as op (op)}
			<Button variant="secondary" onclick={type}>{op}</Button>
		{/each}
	</div>
</div>
