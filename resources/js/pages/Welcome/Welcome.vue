<template>
    <div class="min-h-screen circuit-bg selection:bg-black selection:text-pink-500">
        <div class="marquee mono text-xs uppercase font-bold">
            <div class="marquee-content">
                {{ marqueeText }} {{ marqueeText }}
            </div>
        </div>

        <div class="max-w-7xl mx-auto p-6 md:p-12">

            <header class="mb-16 flex flex-col md:flex-row justify-between items-start md:items-end gap-6">
                <div class="relative">
                    <h1 class="text-6xl md:text-8xl uppercase leading-none spray-bg">
                        SIGNAL<br>VOID.v1
                    </h1>
                    <p class="mono text-sm mt-4 bg-black text-white inline-block px-2">
                        ACCESS_LEVEL: {{ accessLevel }}
                    </p>
                </div>

                <div class="industrial-border bg-white p-4 max-w-xs mono text-xs">
                    <div v-for="stat in systemStats" :key="stat.label"
                        class="flex justify-between border-b-2 border-black pb-1 mb-2">
                        <span>{{ stat.label }}</span>
                        <span>{{ stat.value }}</span>
                    </div>
                    <div class="text-right">
                        <span class="animate-pulse text-red-600">●</span> LIVE_FEED
                    </div>
                </div>
            </header>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">

                <nav class="lg:col-span-3 space-y-4">
                    <button v-for="item in menuItems" :key="item.id" @click="activeMenu = item.label"
                        :class="['btn-brutal w-full text-left flex justify-between', { 'bg-pink-500 !text-black border-2 border-black': activeMenu === item.label }]">
                        <span>{{ item.label }}</span>
                        <span>[{{ item.id }}]</span>
                    </button>

                    <div class="industrial-border p-4 bg-black text-[#E1AD01] mt-8">
                        <h3 class="text-lg mb-2 uppercase">Network_Load</h3>
                        <div class="h-4 bg-gray-800 w-full mb-2">
                            <div class="h-full bg-pink-500 transition-all duration-1000"
                                :style="{ width: networkLoad + '%' }"></div>
                        </div>
                        <p class="mono text-[10px]">ENCRYPTING_PACKETS... {{ networkLoad }}%</p>
                    </div>
                </nav>

                <main class="lg:col-span-9">
                    <div class="flex items-center gap-4 mb-8">
                        <h2 class="text-4xl uppercase industrial-border bg-black text-white px-4 py-1">Archives_Grid
                        </h2>
                        <div class="h-1 flex-grow bg-black"></div>
                    </div>

                    <div class="grid grid-cols-2 md:grid-cols-3 gap-6">
                        <div v-for="card in archiveCards" :key="card.id"
                            class="glitch-container industrial-border bg-black group">
                            <img :src="card.image" :alt="card.title"
                                class="glitch-img opacity-80 group-hover:opacity-100">
                            <div class="glitch-overlay"></div>
                            <div class="absolute bottom-0 left-0 w-full p-2 bg-black text-white mono text-[10px]">
                                ID: {{ card.code }}
                            </div>
                        </div>

                        <div
                            class="industrial-border border-dashed border-4 border-black flex items-center justify-center min-h-[250px] group cursor-pointer hover:bg-black transition-colors">
                            <span
                                class="text-6xl group-hover:text-white transition-transform group-hover:rotate-90">+</span>
                        </div>
                    </div>

                    <footer
                        class="mt-16 p-8 industrial-border bg-black text-white flex flex-col md:flex-row justify-between items-center gap-4">
                        <div class="mono text-xs">
                            &copy; {{ currentYear }} NEURAL_LINK_LABS. ALL RIGHTS RESERVED.
                        </div>
                        <div class="flex gap-4">
                            <div class="w-8 h-8 bg-white industrial-border"></div>
                            <div class="w-8 h-8 bg-pink-500 industrial-border"></div>
                            <div class="w-8 h-8 bg-yellow-500 industrial-border"></div>
                        </div>
                    </footer>
                </main>
            </div>
        </div>

        <div class="fixed top-0 right-0 w-64 h-64 opacity-10 pointer-events-none">
            <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
                <path fill="black"
                    d="M44.7,-76.4C58.3,-69.2,70.1,-57.4,77.6,-43.3C85.1,-29.2,88.3,-12.9,86.2,2.8C84.1,18.5,76.7,33.6,66.8,46.1C56.9,58.6,44.5,68.4,30.5,74.1C16.5,79.8,0.9,81.4,-14.8,78.8C-30.5,76.1,-46.3,69.2,-59.1,58.4C-71.9,47.6,-81.7,32.9,-85.4,17.1C-89.1,1.3,-86.7,-15.6,-79.8,-30.5C-72.9,-45.4,-61.5,-58.3,-48.1,-65.7C-34.7,-73.1,-19.3,-75,-2.7,-70.3C13.9,-65.6,27.8,-54.3,44.7,-76.4Z"
                    transform="translate(100 100)" />
            </svg>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// --- Data & State ---
const currentYear = new Date().getFullYear();
const accessLevel = ref('ADMIN_01');
const activeMenu = ref('Active_Nodes');
const networkLoad = ref(74);

const marqueeText = "SYSTEM STATUS: OPERATIONAL // CONNECTION: ENCRYPTED // PROTOCOL: CYBER-BRUTAL // USER: GHOST_IN_THE_SHELL // ";

const systemStats = ref([
    { label: 'LATENCY', value: '14ms' },
    { label: 'UPTIME', value: '104:12:09' }
]);

const menuItems = [
    { id: '01', label: 'Terminal' },
    { id: '02', label: 'Archives' },
    { id: '03', label: 'Active_Nodes' },
    { id: '*', label: 'Settings' }
];

const archiveCards = [
    { id: 1, code: '99x_CYBER_PUNK', image: 'https://images.unsplash.com/photo-1578632292335-df3abbb0d586?q=80&w=400&h=500&fit=crop', title: 'Anime Art' },
    { id: 2, code: '02k_NEON_VOID', image: 'https://images.unsplash.com/photo-1614728263952-84ea206f99b6?q=80&w=400&h=500&fit=crop', title: 'Cyberpunk City' },
    { id: 3, code: '44z_MECHA_UNIT', image: 'https://images.unsplash.com/photo-1541562232579-512a21360020?q=80&w=400&h=500&fit=crop', title: 'Mecha' },
    { id: 4, code: '88r_GHOST_CODE', image: 'https://images.unsplash.com/photo-1560972550-aba3456b5564?q=80&w=400&h=500&fit=crop', title: 'Glitch Face' },
    { id: 5, code: '12m_SYNTH_WAVE', image: 'https://images.unsplash.com/photo-1550684848-fac1c5b4e853?q=80&w=400&h=500&fit=crop', title: 'Abstract' },
];

// --- Simulation Logic ---
onMounted(() => {
    setInterval(() => {
        // Simular fluctuación de carga de red
        const fluctuation = Math.floor(Math.random() * 5) - 2;
        networkLoad.value = Math.min(Math.max(networkLoad.value + fluctuation, 10), 99);
    }, 3000);
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@700&family=IBM+Plex+Mono:wght@400;700&display=swap');

:root {
    --mustard: #E1AD01;
    --black: #000000;
    --pink: #FF69B4;
}

.circuit-bg {
    background-color: #E1AD01;
    font-family: 'Space Grotesk', sans-serif;
    color: #000000;
    background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M10 10 H90 V90 H10 Z M20 20 V40 M20 60 V80 M80 20 V40 M80 60 V80 M40 20 H60 M40 80 H60' fill='none' stroke='black' stroke-width='0.5' opacity='0.2'/%3E%3Ccircle cx='20' cy='20' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='80' cy='20' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='20' cy='80' r='1' fill='black' opacity='0.2'/%3E%3Ccircle cx='80' cy='80' r='1' fill='black' opacity='0.2'/%3E%3C/svg%3E");
}

.industrial-border {
    border: 4px solid black;
    box-shadow: 8px 8px 0px 0px black;
}

.mono {
    font-family: 'IBM Plex Mono', monospace;
}

.spray-bg {
    position: relative;
    z-index: 1;
}

.spray-bg::before {
    content: "";
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) rotate(-5deg);
    width: 120%;
    height: 140%;
    background: radial-gradient(circle, #FF69B4 0%, transparent 70%);
    opacity: 0.4;
    filter: blur(15px);
    z-index: -1;
    pointer-events: none;
}

.glitch-container {
    position: relative;
    overflow: hidden;
    border: 3px solid black;
}

.glitch-img {
    display: block;
    width: 100%;
    transition: transform 0.2s ease;
}

.glitch-container:hover .glitch-img {
    transform: scale(1.05);
    filter: contrast(1.5) brightness(1.2);
}

.glitch-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: repeating-linear-gradient(0deg, rgba(0, 0, 0, 0.1) 0px, rgba(0, 0, 0, 0.1) 1px, transparent 1px, transparent 2px);
    pointer-events: none;
    opacity: 0;
}

.glitch-container:hover .glitch-overlay {
    opacity: 1;
    animation: glitch-anim 0.2s infinite;
}

@keyframes glitch-anim {
    0% {
        transform: translate(0);
    }

    20% {
        transform: translate(-2px, 2px);
    }

    40% {
        transform: translate(-2px, -2px);
    }

    60% {
        transform: translate(2px, 2px);
    }

    80% {
        transform: translate(2px, -2px);
    }

    100% {
        transform: translate(0);
    }
}

.marquee {
    background: black;
    color: #E1AD01;
    padding: 5px 0;
    white-space: nowrap;
    overflow: hidden;
    border-bottom: 4px solid black;
}

.marquee-content {
    display: inline-block;
    animation: marquee 20s linear infinite;
}

@keyframes marquee {
    0% {
        transform: translateX(0);
    }

    100% {
        transform: translateX(-50%);
    }
}

.btn-brutal {
    background: black;
    color: white;
    padding: 10px 20px;
    text-transform: uppercase;
    font-weight: bold;
    transition: all 0.1s;
    cursor: pointer;
}

.btn-brutal:hover {
    background: #FF69B4;
    color: black;
    transform: translate(-2px, -2px);
    box-shadow: 4px 4px 0px 0px black;
}
</style>