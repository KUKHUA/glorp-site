<script>
    import { onMount } from "svelte";
    import Fact from '$lib/ui/facts/fact.svelte';

    const noSourceMessage = "Component /src/lib/ui/facts/facts.svelte expects a vaild URL in the jsonSource paramater.";

    const { jsonSource } = $props();
    if(!jsonSource) throw new Error(noSourceMessage);

    let jsonURL;
    let facts = $state([{
        "title": "Loading...",
        "description": "<i>Please wait...</i>",
    }])

    onMount(async () => {
        const response = await fetch(jsonSource);
        if(!response.ok){
            throw new Error(`${noSourceMessage} JSON file could not be retrivied: ${response.status} ${response.statusText}`)
        }

        facts = await response.json();
    })
</script>

{#if facts.length > 0}
    {#each facts as currentFact}
        <Fact title={currentFact.title} description={currentFact.description} />
    {/each}
{/if}