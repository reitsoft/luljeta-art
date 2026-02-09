<script>
	import './app.css';
	import favicon from '$lib/assets/favicon.svg';
  import Footer from "$lib/components/footer.svelte"

	import { page } from '$app/stores'; // Benötigt für die Pfaderkennung

  // Funktion, um zu prüfen, ob der Link aktiv ist
  function isActive(path) {
    return $page.url.pathname === path;
  }

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div class="min-h-screen bg-background text-foreground font-serif">
  <nav class="p-6 flex justify-between items-center">
    <a href="/" class="text-4xl font-display">Luljeta art</a>
    
    <div class="space-x-8 text-sm uppercase tracking-widest">
      <a href="/" class="hover:underline {isActive('/') ? 'font-bold' : ''}">Home</a>
      <a href="/services" class="hover:underline {isActive('/services') ? 'font-bold' : ''}">Services</a>
      <a href="/references" class="hover:underline {isActive('/references') ? 'font-bold' : ''}">References</a>
      <a href="/contact" class="hover:underline {isActive('/contact') ? 'font-bold' : ''}">Contact</a>
    </div>
  </nav>

  <main>
    {@render children()}
  </main>

  <Footer />
</div>
