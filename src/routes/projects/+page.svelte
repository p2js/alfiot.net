<script>
    import Project from "./Project.svelte";
    import { projects } from "./projects";

    const categories = new Set(projects.map((p) => p.category));
    const languages = new Set(projects.map((p) => p.language));

    let { data } = $props();

    let showProjects = $derived(
        projects.filter(
            (project) =>
                !data.filter ||
                data.filter === project.category ||
                data.filter === project.language,
        ),
    );
</script>

<h1>Projects</h1>

<p>
    This is a selection of personal projects I've made.
    <br />
    You can find more on my
    <a href="https://github.com/p2js" rel="noreferrer" target="_blank">
        GitHub
    </a>.
</p>

<p>
    <span class="filter-label">Filter by type:</span>
    <a href="?">All</a>{#each categories as category},
        <a href={`?filter=${category}`}>{category}</a>
    {/each}
</p>
<p>
    <span class="filter-label">Or by language:</span>
    <a href="?">All</a>{#each languages as language},
        <a href={`?filter=${language}`}>{language}</a>
    {/each}
</p>

<main id="main-content">
    {#each showProjects as project}
        <Project {...project} />
    {/each}
</main>

<style>
    main {
        margin: auto;
        display: grid;
        grid-template-columns: 1fr 1fr;
        column-gap: 2em;
        row-gap: 1em;
    }

    @media only screen and (max-width: 800px) {
        br {
            display: none;
        }
        main {
            margin-top: -0.5em;
            grid-template-columns: 1fr;
            row-gap: 0.25em;
        }
        .filter-label {
            display: block;
        }
    }
</style>
