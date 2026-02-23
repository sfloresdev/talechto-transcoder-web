<script>
  import { onMount, tick } from 'svelte'; // Import tick
  import { fade } from 'svelte/transition';

  let canvas;
  let ctx;
  let particles = [];
  let mouse = { x: null, y: null, radius: 150 };
  let isActive = false;

  const PARTICLE_COUNT = 100;
  const CONNECTION_DIST = 120;

  class Particle {
    constructor(w, h) {
      this.x = Math.random() * w;
      this.y = Math.random() * h;
      this.vx = (Math.random() - 0.5) * 0.5;
      this.vy = (Math.random() - 0.5) * 0.5;
      this.size = Math.random() * 2 + 1;
    }

    update(w, h, mouse) {
      this.x += this.vx;
      this.y += this.vy;
      if (this.x < 0 || this.x > w) this.vx *= -1;
      if (this.y < 0 || this.y > h) this.vy *= -1;

      if (mouse.x !== null) {
        let dx = mouse.x - this.x;
        let dy = mouse.y - this.y;
        let distance = Math.sqrt(dx * dx + dy * dy);
        if (distance < mouse.radius) {
          const force = (mouse.radius - distance) / mouse.radius;
          this.x -= (dx / distance) * force * 5;
          this.y -= (dy / distance) * force * 5;
        }
      }
    }

    draw() {
      ctx.fillStyle = 'rgba(242, 232, 222, 0.5)';
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
      ctx.fill();
    }
  }

  function init() {
    if (!canvas) return;
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
    particles = [];
    for (let i = 0; i < PARTICLE_COUNT; i++) {
      particles.push(new Particle(canvas.width, canvas.height));
    }
  }

  function animate() {
    if (!canvas || !isActive) return;
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    for (let i = 0; i < particles.length; i++) {
      particles[i].update(canvas.width, canvas.height, mouse);
      particles[i].draw();

      for (let j = i; j < particles.length; j++) {
        let dx = particles[i].x - particles[j].x;
        let dy = particles[i].y - particles[j].y;
        let dist = Math.sqrt(dx * dx + dy * dy);

        if (dist < CONNECTION_DIST) {
          ctx.strokeStyle = `rgba(242, 232, 222, ${1 - dist / CONNECTION_DIST - 0.7})`;
          ctx.lineWidth = 0.5;
          ctx.beginPath();
          ctx.moveTo(particles[i].x, particles[i].y);
          ctx.lineTo(particles[j].x, particles[j].y);
          ctx.stroke();
        }
      }
    }
    requestAnimationFrame(animate);
  }

  async function handleActivate() {
    if (!isActive) {
      isActive = true;
      
      await tick(); 
      

      ctx = canvas.getContext('2d');
      init();
      animate();
    }
  }

  onMount(() => {
    window.addEventListener('click', handleActivate);
    
    const handleResize = () => { if(isActive) init(); };
    window.addEventListener('resize', handleResize);
    
    const handleMouseMove = (e) => {
      mouse.x = e.x;
      mouse.y = e.y;
    };
    window.addEventListener('mousemove', handleMouseMove);

    return () => {
      window.removeEventListener('click', handleActivate);
      window.removeEventListener('resize', handleResize);
      window.removeEventListener('mousemove', handleMouseMove);
    };
  });
</script>

{#if isActive}
  <canvas 
    bind:this={canvas} 
    transition:fade={{ duration: 2000 }} 
    class="fixed top-0 left-0 w-full h-full -z-10 pointer-events-none opacity-30"
  ></canvas>
{/if}