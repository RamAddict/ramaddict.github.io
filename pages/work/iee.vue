<template>
  <main class="mx-auto flex max-w-5xl flex-col gap-8 px-8 pb-16">
    <header class="mt-8 flex flex-col gap-3">
      <p class="font-mono text-sm">{{ es ? 'Mayo de 2026 – actualidad' : 'May 2026 – present' }}</p>
      <h1 class="font-mono text-4xl font-bold text-yellow-600">
        <span @mouseenter="scrambler.scramble()">{{ scrambler.text }}</span>
      </h1>
      <SkillChips :skills="['Next.js', 'FastAPI', 'Google Cloud', 'LLMs']" />
    </header>

    <section class="flex max-w-3xl flex-col gap-4 text-xl">
      <h2 class="text-3xl font-medium">
        {{ es ? 'Luma, un asistente para docentes' : 'Luma, an assistant for teachers' }}
      </h2>
      <p v-if="es">
        En Impact Early Education trabajo en Luma, una herramienta para docentes de educación inicial.
        Cuando un niño se frustra en clase, ¿qué puede hacer el docente en ese momento?
      </p>
      <p v-else>
        At Impact Early Education I work on Luma, a tool for early childhood educators.
        When a child gets frustrated in class, what can their teacher try right then?
      </p>
      <p v-if="es">
        Luma usa modelos de lenguaje para sugerir estrategias al docente. La interfaz está hecha
        con Next.js y se conecta a una API en FastAPI que corre en Google Cloud.
      </p>
      <p v-else>
        Luma uses language models to suggest strategies teachers can try. The Next.js interface
        talks to a FastAPI backend running on Google Cloud.
      </p>
    </section>

    <a
      class="link w-fit text-xl hover:text-yellow-600"
      href="https://impactearlyed.com/luma/"
      target="_blank"
      rel="noopener noreferrer"
    >{{ es ? 'Conoce Luma' : 'Explore Luma' }} &rarr;</a>
  </main>
</template>

<script setup lang="ts">
const { es } = useLang();
const scrambler = useScrambler('Impact Early Education');
useSeoMeta({ title: 'Impact Early Education · Arthur Bianco' });
</script>
