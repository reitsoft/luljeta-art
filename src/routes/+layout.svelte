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
      <a href="/leistungen" class="hover:underline {isActive('/leistungen') ? 'font-bold' : ''}">Leistungen</a>
      <a href="/referenzen" class="hover:underline {isActive('/referenzen') ? 'font-bold' : ''}">Referenzen</a>
      <a href="/kontakt" class="hover:underline {isActive('/kontakt') ? 'font-bold' : ''}">Kontakt</a>
    </div>
  </nav>

  <main>
    {@render children()}
  </main>

  <Footer />
</div>
