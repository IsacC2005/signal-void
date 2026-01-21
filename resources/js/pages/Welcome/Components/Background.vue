<template>

    <body class="circuit-bg ">

    </body>
</template>

<style scoped>
body {
    background-color: var(--mustard);
    font-family: 'Space+Grotesk', sans-serif;
    color: var(--black);
    overflow-x: hidden;
    margin: 0;
    padding: 0;
}

.circuit-bg {
    background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M10 10 H90 V90 H10 Z M20 20 V40 M20 60 V80 M80 20 V40 M80 60 V80 M40 20 H60 M40 80 H60' fill='none' stroke='black' stroke-width='0.5' opacity='0.2'/%3E%3Ccircle cx='20' cy='20' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='80' cy='20' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='20' cy='80' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='80' cy='80' r='1' fill='black' opacity='0.2'/%3E%3C/svg%3E");
}
</style>