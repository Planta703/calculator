<script lang="ts">
    import { evaluate } from "mathjs";
    import { Button } from "$lib/components/ui/button/index.js"
    
    let equation = $state('Enter Equation')
    let input: HTMLParagraphElement
    let text = false
    
    function type(event: MouseEvent) {
        const ButtonText = (event.target as HTMLButtonElement).textContent;
        if (text == true) {
            equation += ButtonText
        } else {
            equation = ButtonText 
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

<p class="text-center text-3xl my-25 text-white" bind:this={input}>{equation}</p>
<div class="flex justify-center items-center">
    <div class="inline-grid grid-cols-3 gap-5 p-4 justify-items-center">
        <Button class="btn btn-lg btn-primary" onclick={type}>1</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>2</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>3</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>4</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>5</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>6</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>7</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>8</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>9</Button>
        <Button class="btn btn-lg btn-primary" onclick={type}>0</Button>
        <Button class="btn btn-lg bg-green-400" onclick={solve}>=</Button>
        <Button class="btn btn-lg bg-red-400" onclick={clear}>C</Button>
    </div>
    <div class="inline-grid grid-cols-1 gap-5 p-4 justify-items-center">
        <Button class="btn btn-lg btn-secondary" onclick={type}>+</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>-</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>*</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>/</Button>
    </div>
</div>