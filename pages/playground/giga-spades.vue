<template>
  <main class="mx-auto flex max-w-5xl flex-col gap-8 px-8 pb-16">
    <header class="mt-8 flex flex-col gap-3">
      <h1 class="font-mono text-4xl font-bold text-yellow-600">
        <span @mouseenter="scrambler.scramble()">{{ scrambler.text }}</span>
      </h1>
      <SkillChips :skills="['Rust', 'Bevy', 'WebAssembly', 'WebGPU', 'WebTransport']" />
    </header>
    <p v-if="es" class="text-xl">
      En Giga Spades puedes defender una casa, abrir un túnel bajo sus cimientos o derribarla
      por completo. Es un juego de disparos multijugador que corre en el navegador.
    </p>
    <p v-else class="text-xl">
      In Giga Spades you can defend a house, dig a tunnel under it, or bring the whole thing
      down. It’s a multiplayer shooter you can play in your browser.
    </p>
    <a
      class="group relative block overflow-hidden rounded-lg shadow-lg focus-visible:ring-4 focus-visible:ring-yellow-600"
      href="https://giga-spades.bladedivy8.chatgpt.site/"
      target="_blank"
      rel="noopener noreferrer"
    >
      <img
        src="/playground/giga-spades.webp"
        width="1672"
        height="941"
        alt=""
        class="w-full transition-transform duration-500 motion-safe:group-hover:scale-[1.02]"
      />
      <span class="absolute bottom-4 left-4 rounded-full bg-yellow-400 px-5 py-2 text-lg font-bold text-black group-hover:bg-yellow-300 sm:bottom-8 sm:left-8 sm:text-xl">
        {{ es ? 'Jugar a Giga Spades' : 'Play Giga Spades' }} ↗
      </span>
    </a>
    <section class="flex max-w-3xl flex-col gap-4 text-xl">
      <h2 class="text-3xl font-medium">{{ es ? 'Una partida con amigos' : 'Play with friends' }}</h2>
      <p v-if="es">
        En una computadora, elige <strong>Fortress with Friends</strong> y comparte el enlace.
        Cada equipo tiene un minuto para levantar muros y rampas. Después hay que defender una
        zona que cambia de lugar, y el fuerte que construiste puede quedar del lado equivocado.
      </p>
      <p v-else>
        On desktop, choose <strong>Fortress with Friends</strong> and share the invite link.
        Each team gets a minute to build walls and ramps. Then the fight starts over a moving
        zone, and that fort you built might be on the wrong side of town.
      </p>
      <h2 class="pt-4 text-3xl font-medium">{{ es ? 'Cómo dibujo el mundo' : 'Drawing the world' }}</h2>
      <p v-if="es">
        Cada vez que alguien abre un agujero en una pared, hay que dibujar lo que queda detrás.
        En la versión de escritorio uso WebGPU para trazar un rayo por píxel. Primero agrupo los
        píxeles en bloques de 8 × 8 y calculo cuánto espacio vacío pueden saltar juntos los 64 rayos.
        Así evito recorrer el mismo tramo de aire 64 veces.
      </p>
      <p v-else>
        When someone blows a hole in a wall, you need to see what’s behind it. On desktop I use
        WebGPU to trace a ray for each pixel. First I group pixels into 8 × 8 tiles and work out
        how far all 64 rays can safely skip ahead. That saves tracing the same stretch of empty
        air 64 times.
      </p>
    </section>
  </main>
</template>

<script setup lang="ts">
const { es } = useLang();
const scrambler = useScrambler('Giga Spades');
useSeoMeta({ title: 'Giga Spades · Arthur Bianco', ogImage: '/playground/giga-spades.webp' });
</script>
