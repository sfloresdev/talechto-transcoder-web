<script>
  import { fade, scale } from 'svelte/transition';
  export let isOpen = false;
  export let onClose;
  export let onConvert;

  let targetFormat = 'mp3';
  let bitrate = '320';

  const formats = ["mp3", "wav", "flac", "m4a", "ogg"];
  const bitrates = ['128', '192', '256', '320'];

  // Formatos que permiten elegir bitrate (Lossy)
  $: isLossy = ['mp3', 'm4a', 'ogg'].includes(targetFormat);

  function handleStart() {
    onConvert({ targetFormat, bitrate: isLossy ? bitrate : 'original' });
  }
</script>

{#if isOpen}
  <div class="fixed inset-0 z-[150] flex items-center justify-center p-6">
    <div 
      transition:fade={{duration: 200}} 
      on:click={onClose}
      class="absolute inset-0 bg-brand-primary/90 backdrop-blur-md"
    ></div>

    <div 
      transition:scale={{duration: 400, start: 0.9, cubicBezier: [0.23, 1, 0.32, 1]}}
      class="relative w-full max-w-md bg-surface-100 border border-border-subtle rounded-[2.5rem] p-10 shadow-2xl"
    >
      <h2 class="font-logo text-2xl font-bold text-brand-white uppercase transform scale-y-90 origin-left mb-8 tracking-tighter">
        Export Settings<span class="text-brand-white/30">.</span>
      </h2>

      <div class="space-y-8">
        <div>
          <label class="text-[10px] font-black uppercase tracking-[0.2em] text-text-muted mb-4 block">Target Format</label>
          <div class="grid grid-cols-3 gap-3">
            {#each formats as fmt}
              <button 
                on:click={() => targetFormat = fmt}
                class={`py-3 rounded-2xl border text-[11px] font-bold uppercase transition-all duration-300
                  ${targetFormat === fmt ? 'border-brand-white bg-white text-brand-primary' : 'border-border-subtle text-text-muted hover:border-brand-white/40'}`}
              >
                {fmt}
              </button>
            {/each}
          </div>
        </div>

        {#if isLossy}
          <div transition:fade>
            <label class="text-[10px] font-black uppercase tracking-[0.2em] text-text-muted mb-4 block">Quality (kbps)</label>
            <div class="grid grid-cols-4 gap-2">
              {#each bitrates as br}
                <button 
                  on:click={() => bitrate = br}
                  class={`py-2 rounded-xl border text-[10px] font-bold transition-all duration-300
                    ${bitrate === br ? 'border-brand-white bg-brand-white/10 text-brand-white' : 'border-border-subtle text-text-muted hover:text-brand-white/20'}`}
                >
                  {br}
                </button>
              {/each}
            </div>
          </div>
        {:else}
          <div class="p-4 rounded-2xl bg-white/5 border border-dashed border-border-subtle">
            <p class="text-[10px] text-text-muted uppercase font-medium tracking-widest text-center">
              Lossless encoding selected. Bitrate is fixed to maximum fidelity.
            </p>
          </div>
        {/if}
      </div>

      <div class="mt-12 flex flex-col gap-3">
        <button 
          on:click={handleStart}
          class="w-full py-5 bg-brand-white text-brand-primary rounded-2xl text-[11px] font-black uppercase tracking-[0.2em] hover:scale-[1.02] active:scale-95 transition-all"
        >
          Process Audio
        </button>
        <button 
          on:click={onClose}
          class="w-full py-2 text-[9px] font-bold uppercase tracking-[0.2em] text-text-muted/40 hover:text-text-muted transition-colors"
        >
          Cancel
        </button>
      </div>
    </div>
  </div>
{/if}