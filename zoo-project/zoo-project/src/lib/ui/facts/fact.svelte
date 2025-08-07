<script>
    const { title, description } = $props();
    const missingMessage = "Component /src/lib/ui/facts/fact.svelte expects a vaild string in the"

    if(!title) throw new Error(`${missingMessage} title paramater.`);
    if(!description) throw new Error(`${missingMessage} description paramater.`);
</script>

<article>
  <h3>{title}</h3>
  {@html description}
</article> 

<style>
    article {
        padding: 0.5em;
        text-align: center;
        border: 1px;
        border-color: black;
        border-style: dashed;
        width: 50vw;
        margin-top: 0.5em
    }
</style>
