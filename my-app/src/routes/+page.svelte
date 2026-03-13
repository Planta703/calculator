<script lang="ts">
let count = $state('')

function increment(event: MouseEvent) {
    const buttonText = (event.target as HTMLButtonElement).textContent;
    count += buttonText
}

function solve() {
    count = eval(count)
}
</script>

<p class="text-center">Count: {count}</p>
<div class="grid grid-cols-4 gap-2 p-4">
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>1</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>2</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>3</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>4</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>5</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>6</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>7</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>8</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>9</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>0</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>+</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>-</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>*</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>/</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={solve}>=</button>
    <button class="hover:cursor-grab bg-green-500 text-white" onclick={increment}>C</button>
</div>