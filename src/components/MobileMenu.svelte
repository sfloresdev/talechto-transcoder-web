<script>
  import { fade, fly } from 'svelte/transition';
  let isOpen = false;

  const toggle = () => {
    isOpen = !isOpen;
  };
</script>

<button 
  on:click={toggle}
  class="group relative z-[110] flex h-10 w-10 items-center justify-center outline-none"
  aria-label="Toggle Menu"
>
  <div class="relative flex h-full w-full items-center justify-center">
    <svg 
      xmlns="http://www.w3.org/2000/svg" 
      width="24" height="24" viewBox="0 0 24 24" 
      fill="none" stroke="currentColor" stroke-width="2.5" 
      stroke-linecap="round" stroke-linejoin="round" 
      class="text-brand-white transition-all duration-700 ease-in-out"
      class:is-open={isOpen}
    >
      <path d="M2 10v3" class="line-1" class:open={isOpen}/>
      <path d="M6 6v11" class="line-2" class:open={isOpen}/>
      <path d="M10 3v18" class="line-3" class:open={isOpen}/>
      <path d="M14 8v7" class="line-4" class:open={isOpen}/>
      <path d="M18 5v13" class="line-5" class:open={isOpen}/>
      <path d="M22 10v3" class="line-6" class:open={isOpen}/>
    </svg>
  </div>
</button>

{#if isOpen}
  <div 
    transition:fade={{ duration: 300 }}
    on:click={toggle}
    class="fixed inset-0 bg-brand-primary/40 backdrop-blur-xl z-[100] md:hidden"
  ></div>

  <aside 
    transition:fly={{ x: -window.innerWidth, duration: 600, easing: (t) => t === 1 ? 1 : 1 - Math.pow(2, -10 * t) }}
    class="fixed top-0 left-0 w-full sm:w-[400px] h-[100dvh] bg-brand-primary border-r border-border-subtle z-[105] flex flex-col md:hidden shadow-2xl"
  >
    <div class="flex-1 flex flex-col justify-center px-10 gap-12">
      <nav class="flex flex-col gap-6">
        <span class="text-[10px] font-black uppercase tracking-[0.4em] text-brand-secondary/30 mb-4 italic">Navigation</span>
        <a href="#converter" on:click={toggle} class="font-logo text-5xl font-bold uppercase transform scale-y-90 origin-left text-brand-white tracking-tighter hover:text-brand-secondary transition-colors">
          Converter
        </a>
        <a href="#pricing" on:click={toggle} class="font-logo text-5xl font-bold uppercase transform scale-y-90 origin-left text-brand-white tracking-tighter hover:text-brand-secondary transition-colors">
          Pricing
        </a>
        <a href="#about" on:click={toggle} class="font-logo text-5xl font-bold uppercase transform scale-y-90 origin-left text-brand-white tracking-tighter hover:text-brand-secondary transition-colors">
          About
        </a>
      </nav>
    </div>

    <div class="p-10 space-y-6">
        <div class="h-[1px] w-full bg-border-subtle"></div>
        <div class="flex justify-between items-center">
            <p class="text-[10px] font-black uppercase tracking-[0.3em] text-text-muted/40">Talechto Audio v1.0</p>
            <div class="flex gap-4">
                <div class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></div>
                <span class="text-[10px] font-bold text-text-muted/60 uppercase tracking-widest">Systems Operational</span>
            </div>
        </div>
    </div>
  </aside>
{/if}

<style>
  /* --- DESKTOP: Animación Original --- */
  @media (min-width: 768px) {
    .group:hover .line-1 { animation: equalize 0.8s infinite; }
    .group:hover .line-2 { animation: equalize 1.2s infinite; }
    .group:hover .line-3 { animation: equalize 0.7s infinite; }
    .group:hover .line-4 { animation: equalize 1.4s infinite; }
    .group:hover .line-5 { animation: equalize 1.0s infinite; }
    .group:hover .line-6 { animation: equalize 0.6s infinite; }
  }

  /* --- MOBILE: Morphing a Hamburguesa --- */
  @media (max-width: 767px) {
    svg {
        transform: rotate(180deg); /* Las ondas se vuelven barras horizontales */
    }

    svg.is-open {
        transform: rotate(225deg); /* Giro extra para formar la X desde la posición tumbada */
    }
    
    /* Reposicionamos las líneas para que parezcan una hamburguesa de 3 barras */
    /* Bar 1 */
    .line-1, .line-2 { transform: translateY(-6px); d: path("M2 12h20") !important; opacity: 1; }
    /* Bar 2 */
    .line-3, .line-4 { transform: translateY(0px); d: path("M2 12h20") !important; opacity: 1; }
    /* Bar 3 */
    .line-5, .line-6 { transform: translateY(6px); d: path("M2 12h20") !important; opacity: 1; }

    /* --- ESTADO OPEN (Transformación a X) --- */
    .line-1.open, .line-2.open { transform: rotate(45deg) translate(0, 0); d: path("M4 12h16") !important; }
    .line-3.open, .line-4.open { opacity: 0; }
    .line-5.open, .line-6.open { transform: rotate(-45deg) translate(0, 0); d: path("M4 12h16") !important; }
  }

  @keyframes equalize {
    0%, 100% { transform: scaleY(1); }
    50% { transform: scaleY(0.4); }
  }

  path {
    transform-origin: center;
    transition: all 0.6s cubic-bezier(0.68, -0.6, 0.32, 1.6);
  }
</style>