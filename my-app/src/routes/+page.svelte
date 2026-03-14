<script lang="ts">
    import { evaluate } from "mathjs";
    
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
    
    function solve() {
        try {
            equation = evaluate(equation)
            text = false
        } catch (error: any) {
            equation = error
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
<div class="flex justify-center items-center">
    <div class="inline-grid grid-cols-3 gap-5 p-4 justify-items-center">
        <button class="btn btn-lg btn-primary" onclick={type}>1</button>
        <button class="btn btn-lg btn-primary" onclick={type}>2</button>
        <button class="btn btn-lg btn-primary" onclick={type}>3</button>
        <button class="btn btn-lg btn-primary" onclick={type}>4</button>
        <button class="btn btn-lg btn-primary" onclick={type}>5</button>
        <button class="btn btn-lg btn-primary" onclick={type}>6</button>
        <button class="btn btn-lg btn-primary" onclick={type}>7</button>
        <button class="btn btn-lg btn-primary" onclick={type}>8</button>
        <button class="btn btn-lg btn-primary" onclick={type}>9</button>
        <button class="btn btn-lg btn-primary" onclick={type}>0</button>
        <button class="btn btn-lg bg-green-400" onclick={solve}>=</button>
        <button class="btn btn-lg bg-red-400" onclick={clear}>C</button>
    </div>
    <div class="inline-grid grid-cols-1 gap-5 p-4 justify-items-center">
        <button class="btn btn-lg btn-secondary" onclick={type}>+</button>
        <button class="btn btn-lg btn-secondary" onclick={type}>-</button>
        <button class="btn btn-lg btn-secondary" onclick={type}>*</button>
        <button class="btn btn-lg btn-secondary" onclick={type}>/</button>
    </div>
</div>