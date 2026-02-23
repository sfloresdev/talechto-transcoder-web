<script>
    import ConversionModal from "./ConversionModal.svelte";
    import { fade } from 'svelte/transition';

    export let isPremium = false;
    
    let isOver = false;
    let file = null;
    let fileInput;
    let errorMessage = "";

    // Estado de la conversión
    let status = 'idle'; // idle | processing | done
    let showModal = false;
    let downloadUrl = null;

    const MAX_SIZE = isPremium ? 1024 * 1024 * 1024 : 50 * 1024 * 1024;

    // --- FUNCIONES DE VALIDACIÓN Y CARGA ---

    function validateAndSetFile(selectedFile) {
        errorMessage = "";
        if (!selectedFile) return;

        // Validación robusta: por tipo MIME o por extensión
        const isAudio = selectedFile.type.includes("audio") || 
                        /\.(mp3|wav|flac|m4a|ogg)$/i.test(selectedFile.name);

        if (!isAudio) {
            errorMessage = "Invalid format. Please select an audio file.";
            return;
        }

        if (selectedFile.size > MAX_SIZE) {
            errorMessage = isPremium 
                ? "File exceeds 1GB studio limit." 
                : "Free limit (50MB) exceeded. Go Premium for 1GB.";
            return;
        }

        file = selectedFile;
        status = 'idle'; 
        downloadUrl = null;
    }

    function handleDrop(e) {
        e.preventDefault();
        isOver = false;
        validateAndSetFile(e.dataTransfer.files[0]);
    }

    function handleFileSelect(e) {
        validateAndSetFile(e.target.files[0]);
    }

    function handleKeyDown(e) {
        if (e.key === "Enter" || e.key === " ") {
            fileInput.click();
        }
    }

    function handleConvertClick() {
        if (status === 'done' && downloadUrl) {
            const link = document.createElement('a');
            link.href = downloadUrl;
            link.download = `talechto_${file.name}`;
            link.click();
            return;
        }
        showModal = true;
    }

    async function startConversion(settings) {
        showModal = false;
        status = 'processing';
        
        console.log("Engine init with settings:", settings);

        // Dummy simulation FFmpeg (3 seconds)
        setTimeout(() => {
            status = 'done';
            downloadUrl = "#"; // Real download link
        }, 3000);
    }

    function reset() {
        file = null;
        status = 'idle';
        downloadUrl = null;
        errorMessage = "";
        if (fileInput) fileInput.value = '';
    }
</script>

<div class="w-full max-w-2xl mx-auto">
    <div
        role="button"
        tabindex="0"
        on:click={() => fileInput.click()}
        on:dragover|preventDefault={() => (isOver = true)}
        on:dragleave={() => (isOver = false)}
        on:drop={handleDrop}
        on:keydown={handleKeyDown}
        class={`
            relative border-2 border-dashed rounded-3xl p-12 transition-all duration-500
            flex flex-col items-center justify-center gap-4 cursor-pointer outline-none
            ${isOver ? "border-brand-white bg-white/5" : "border-border-subtle bg-transparent"}
            ${errorMessage ? "border-red-500/40 bg-red-500/5" : ""}
            ${status === 'processing' ? "opacity-50 pointer-events-none" : ""}
        `}
    >
        <input 
            type="file" 
            accept="audio/*" 
            class="hidden" 
            bind:this={fileInput} 
            on:change={handleFileSelect} 
        />

        <div class="w-16 h-16 rounded-2xl bg-brand-secondary flex items-center justify-center mb-2 shadow-2xl">
            <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="black" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><polyline points="17 8 12 3 7 8" /><line x1="12" x2="12" y1="3" y2="15" />
            </svg>
        </div>

        {#if !file}
            <div class="text-center">
                <h3 class="font-logo text-xl font-bold text-brand-white tracking-tight">
                    {isPremium ? 'Studio File Upload' : 'Click or drag audio file'}
                </h3>
                <p class="text-text-muted text-sm font-medium mt-1">
                    {#if errorMessage}
                        <span class="text-red-400">{errorMessage}</span>
                    {:else}
                        WAV, MP3, FLAC, M4A, OGG • Max <span class="text-brand-white">{isPremium ? '1GB' : '50MB'}</span>
                    {/if}
                </p>
            </div>
        {:else}
            <div class="text-center animate-in fade-in zoom-in duration-300">
                <p class="text-brand-white font-bold text-lg leading-tight">{file.name}</p>
                <p class="text-text-muted text-[10px] uppercase tracking-widest mt-2">
                    {(file.size / (1024 * 1024)).toFixed(2)} MB
                </p>
                {#if status !== 'processing'}
                    <button
                        type="button"
                        on:click|stopPropagation|preventDefault={reset}
                        class="mt-6 text-[10px] font-black uppercase tracking-[0.2em] text-brand-secondary/40 hover:text-brand-white transition-colors"
                    >
                        [ Remove file ]
                    </button>
                {/if}
            </div>
        {/if}
    </div>

    <button
        on:click={handleConvertClick}
        disabled={!file || status === 'processing'}
        class={`
            w-full mt-6 py-5 rounded-2xl font-logo font-black uppercase tracking-[0.2em] text-[11px] 
            transition-all duration-500
            ${file && status !== 'processing' 
                ? "bg-brand-white text-brand-primary animate-pulse-stealth cursor-pointer shadow-[0_10px_30px_rgba(255,255,255,0.05)]" 
                : "bg-surface-100 text-text-muted opacity-40 cursor-not-allowed"}
            ${status === 'done' ? "!bg-green-500 !text-white" : ""}
        `}
    >
        {#if status === 'processing'}
            Engine Transcoding...
        {:else if status === 'done'}
            Download Result
        {:else}
            {isPremium ? 'Start Studio Conversion' : 'Convert Now'}
        {/if}
    </button>

    {#if status === 'done'}
        <div transition:fade class="text-center mt-6">
            <button 
                on:click={reset}
                class="text-[10px] font-bold uppercase tracking-[0.2em] text-text-muted/40 hover:text-brand-white transition-colors"
            >
                — Convert another file —
            </button>
        </div>
    {/if}

    <ConversionModal 
        isOpen={showModal} 
        onClose={() => showModal = false} 
        onConvert={startConversion} 
    />
</div>