<svelte:head>
  <title>Kontakt | Luljeta Art</title>
</svelte:head>

<section class="max-w-7xl mx-auto px-6 py-10">
  <h2 class="text-5xl font-display text-center mb-10">Kontakt</h2>

  <div class="grid md:grid-cols-1 gap-16 w-[520px] mx-auto">
    
    <div class="border border-foreground/10 p-8">
      <h3 class="text-3xl font-display mb-8">Schreib uns</h3>
      <form class="space-y-6">
        <div>
          <label for="name" class="block text-sm uppercase tracking-wider mb-2">Name</label>
          <input type="text" id="name" class="w-full border border-foreground/20 bg-transparent p-3" required>
        </div>
        <div>
          <label for="email" class="block text-sm uppercase tracking-wider mb-2">E-Mail</label>
          <input type="email" id="email" class="w-full border border-foreground/20 bg-transparent p-3" required>
        </div>
        <div>
          <label for="service" class="block text-sm uppercase tracking-wider mb-2">Dienstleistung</label>
          <select id="service" class="w-full border border-foreground/20 bg-background p-3">
            <option>Hairstyle</option>
            <option>Makeup</option>
            <option>Paket</option>
          </select>
        </div>
        <div>
          <label for="message" class="block text-sm uppercase tracking-wider mb-2">Nachricht</label>
          <textarea id="message" rows="4" class="w-full border border-foreground/20 bg-transparent p-3"></textarea>
        </div>
        <button type="submit" class="w-full bg-foreground text-background p-3 uppercase tracking-wider hover:bg-foreground/80 transition-colors">
          Absenden
        </button>
      </form>
    </div>

    <!-- <div class="space-y-12">
      <div>
        <h3 class="text-3xl font-display mb-6">Finde uns</h3>
        <p class="text-lg">
          Musterstraße 123<br>
          12345 Beispielstadt
        </p>
      </div>
      
      <div>
        <h3 class="text-3xl font-display mb-6">Öffnungszeiten</h3>
        <p class="text-lg">
          Di - Fr: 10:00 - 18:00 Uhr<br>
          Sa: 09:00 - 14:00 Uhr<br>
          Mo & So: Geschlossen
        </p>
      </div>

      <div class="w-full h-64 bg-gray-300 flex items-center justify-center text-foreground/50">
        [Google Map einbinden]
      </div>
    </div> -->
  </div>
</section>