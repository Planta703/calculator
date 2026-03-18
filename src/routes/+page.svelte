<script lang="ts">
    import { evaluate } from "mathjs";
    import { Button } from "$lib/components/ui/button/index.js"
    import { Input } from "$lib/components/ui/input/index.js";
    
    let equation = $state('')
    let text = false
    
    function type(event: MouseEvent) {
        const ButtonText = (event.target as HTMLButtonElement).textContent;
        if (text == true) {
            equation += ButtonText
        } else {
            equation = ButtonText 
        }
        text = true
    }
    
    function solve() {
        try {
            equation = evaluate(equation)
        } catch (error: any) {
            equation = error
            text=false
        }
    }
    
    function clear() {
        equation = ''
        text = false
    }
</script>

<div class="block mx-auto text-2xl text-center my-5 text-white w-1/2 h-auto py-4 border-none border-b-0 outline-none bg-transparent" role="textbox" tabindex="-1">{equation || 'Enter Equation'}</div>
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
        <Button class="btn btn-lg bg-green-400 hover:bg-green-500" onclick={solve}>=</Button>
        <Button class="btn btn-lg bg-red-400 hover:bg-red-500" onclick={clear}>C</Button>
    </div>
    <div class="inline-grid grid-cols-1 gap-5 p-4 justify-items-center">
        <Button class="btn btn-lg btn-secondary" onclick={type}>+</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>-</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>*</Button>
        <Button class="btn btn-lg btn-secondary" onclick={type}>/</Button>
    </div>
</div>