<script lang="ts">
    let equation = $state('Enter Equation')
    let input: HTMLParagraphElement
    let text = false
    
    function type(event: MouseEvent) {
        const buttonText = (event.target as HTMLButtonElement).textContent;
        
        if (text == true) {
            equation += buttonText
        } else {
            equation = buttonText 
        }
        text = true
        input.style.color = 'white'
    }
    
    function solve(event: MouseEvent) {
        if (text == true) {
            equation = eval(equation)
        } else {
            input.style.color = 'red'
        }
    }
    
    function clear() {
        input.style.color = 'white'
        equation = 'Enter Equation'
        text = false
    }
</script>

<p class="text-center text-3xl my-25" bind:this={input}>{equation}</p>
<div class="grid grid-cols-3 gap-2 p-4 justify-items-center w-sm mx-auto">
    <button class="btn" onclick={type}>1</button>
    <button class="btn" onclick={type}>2</button>
    <button class="btn" onclick={type}>3</button>
    <button class="btn" onclick={type}>4</button>
    <button class="btn" onclick={type}>5</button>
    <button class="btn" onclick={type}>6</button>
    <button class="btn" onclick={type}>7</button>
    <button class="btn" onclick={type}>8</button>
    <button class="btn" onclick={type}>9</button>
    <button class="btn" onclick={type}>0</button>
</div>
<div class="grid grid-cols-3 gap-2 p-4 justify-items-center w-sm mx-auto">
    <button class="btn" onclick={type}>+</button>
    <button class="btn" onclick={type}>-</button>
    <button class="btn" onclick={type}>*</button>
    <button class="btn" onclick={type}>/</button>
</div>
<div class="grid grid-cols-3 gap-2 p-4 justify-items-center w-sm mx-auto">
    <button class="btn" onclick={solve}>=</button>
    <button class="btn" onclick={clear}>C</button>
</div>