<script lang="ts">
  import { onMount } from 'svelte';
  import { addDoc, collection, onSnapshot, orderBy, query, serverTimestamp } from 'firebase/firestore';
  import { db } from '$lib/firebase';
  import type { Concepto } from '$lib/types';

  const categorias = ['Ahorro', 'Inflación', 'Interés', 'Presupuesto', 'Inversión'];

  let titulo = '';
  let descripcion = '';
  let youtubeUrl = '';
  let categoria = categorias[0];
  let conceptos: Concepto[] = [];
  let loading = true;
  let error = '';

  const conceptosBase: Concepto[] = [
    {
      id: 'base-1',
      titulo: '¿Qué es la inflación?',
      descripcion:
        'La inflación es el aumento general de precios. Si sube, tu dinero compra menos bienes o servicios.',
      youtubeUrl: 'https://www.youtube.com/watch?v=J6d8f8xk6Q4',
      categoria: 'Inflación'
    },
    {
      id: 'base-2',
      titulo: 'Interés compuesto en lenguaje simple',
      descripcion:
        'Es el crecimiento de tu dinero cuando los intereses también generan intereses con el paso del tiempo.',
      youtubeUrl: 'https://www.youtube.com/watch?v=wf91rEGw88Q',
      categoria: 'Interés'
    }
  ];

  function isYoutubeUrl(url: string) {
    return /^(https?:\/\/)?(www\.)?(youtube\.com|youtu\.be)\//i.test(url.trim());
  }

  async function guardarConcepto() {
    error = '';

    if (!titulo.trim() || !descripcion.trim()) {
      error = 'El título y la descripción son obligatorios.';
      return;
    }

    if (!isYoutubeUrl(youtubeUrl)) {
      error = 'Añade un enlace válido de YouTube (youtube.com o youtu.be).';
      return;
    }

    try {
      await addDoc(collection(db, 'conceptos'), {
        titulo: titulo.trim(),
        descripcion: descripcion.trim(),
        youtubeUrl: youtubeUrl.trim(),
        categoria,
        createdAt: serverTimestamp()
      });

      titulo = '';
      descripcion = '';
      youtubeUrl = '';
      categoria = categorias[0];
    } catch {
      error = 'No fue posible guardar en Firebase. Revisa las variables del .env y las reglas.';
    }
  }

  onMount(() => {
    const q = query(collection(db, 'conceptos'), orderBy('createdAt', 'desc'));

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => {
        conceptos = snapshot.docs.map((doc) => ({
          id: doc.id,
          titulo: doc.data().titulo,
          descripcion: doc.data().descripcion,
          youtubeUrl: doc.data().youtubeUrl,
          categoria: doc.data().categoria
        }));
        loading = false;
      },
      () => {
        conceptos = conceptosBase;
        loading = false;
      }
    );

    return () => unsubscribe();
  });

  const schemaData = {
    '@context': 'https://schema.org',
    '@graph': [
      {
        '@type': 'WebSite',
        name: 'Economía Fácil para Principiantes',
        url: 'https://ejemplo.com/',
        inLanguage: 'es',
        potentialAction: {
          '@type': 'SearchAction',
          target: 'https://ejemplo.com/?q={search_term_string}',
          'query-input': 'required name=search_term_string'
        }
      },
      {
        '@type': 'LearningResource',
        name: 'Conceptos base de economía',
        educationalLevel: 'Beginner',
        learningResourceType: 'Article',
        teaches: ['Inflación', 'Ahorro', 'Interés compuesto', 'Presupuesto familiar']
      },
      {
        '@type': 'FAQPage',
        mainEntity: [
          {
            '@type': 'Question',
            name: '¿Qué debo aprender primero en economía?',
            acceptedAnswer: {
              '@type': 'Answer',
              text: 'Empieza con presupuesto, inflación y ahorro de emergencia para construir una base sólida.'
            }
          },
          {
            '@type': 'Question',
            name: '¿Cómo elijo buenos vídeos para aprender?',
            acceptedAnswer: {
              '@type': 'Answer',
              text: 'Busca vídeos con ejemplos cotidianos, datos actualizados y explicaciones sin jerga técnica.'
            }
          }
        ]
      }
    ]
  };
</script>

<svelte:head>
  <title>Economía Fácil | Aprende conceptos base sin tecnicismos</title>
  <meta
    name="description"
    content="Plataforma sencilla para aprender economía desde cero: inflación, ahorro, interés y presupuesto con textos claros y vídeos de YouTube."
  />
  <meta name="robots" content="index, follow, max-image-preview:large" />
  <meta name="author" content="Economía Fácil" />
  <meta property="og:type" content="website" />
  <meta property="og:locale" content="es_ES" />
  <meta property="og:title" content="Economía Fácil para Principiantes" />
  <meta
    property="og:description"
    content="Aprende economía de forma clara con conceptos base, ejemplos prácticos y vídeos explicativos."
  />
  <meta property="og:url" content="https://ejemplo.com/" />
  <meta property="og:site_name" content="Economía Fácil" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Economía Fácil para Principiantes" />
  <meta
    name="twitter:description"
    content="Guía de economía para personas sin conocimientos previos, con vídeos de YouTube y explicaciones paso a paso."
  />
  <link rel="canonical" href="https://ejemplo.com/" />
  <script type="application/ld+json">
    {JSON.stringify(schemaData)}
  </script>
</svelte:head>

<main class="container">
  <header class="hero">
    <p class="badge">Aprende desde cero</p>
    <h1>Economía fácil para tu día a día</h1>
    <p>
      Esta web está pensada para quienes empiezan de cero. Encontrarás conceptos básicos en lenguaje
      claro, ejemplos reales y vídeos para reforzar cada idea.
    </p>
  </header>

  <section class="layout" aria-label="contenidos principales">
    <article class="panel" aria-labelledby="form-title">
      <h2 id="form-title">Añadir nuevo concepto</h2>
      <p>Publica textos educativos y enlaces de YouTube para ampliar la biblioteca de aprendizaje.</p>

      <form
        on:submit|preventDefault={guardarConcepto}
        class="form-grid"
        aria-describedby="form-ayuda"
      >
        <label>
          Título
          <input bind:value={titulo} placeholder="Ej. ¿Qué es la deflación?" maxlength="90" required />
        </label>

        <label>
          Categoría
          <select bind:value={categoria}>
            {#each categorias as item}
              <option value={item}>{item}</option>
            {/each}
          </select>
        </label>

        <label>
          Descripción
          <textarea
            bind:value={descripcion}
            rows="4"
            placeholder="Explica el concepto en palabras sencillas..."
            required
          ></textarea>
        </label>

        <label>
          Vídeo de YouTube
          <input
            bind:value={youtubeUrl}
            type="url"
            inputmode="url"
            placeholder="https://www.youtube.com/watch?v=..."
            required
          />
        </label>

        <p id="form-ayuda" class="help-text">
          Consejo AEO: usa respuestas cortas, directas y orientadas a preguntas reales de usuarios.
        </p>

        {#if error}
          <p class="error" role="alert">{error}</p>
        {/if}

        <button type="submit">Guardar en Firebase</button>
      </form>
    </article>

    <article class="panel" aria-labelledby="list-title">
      <div class="title-row">
        <h2 id="list-title">Conceptos disponibles</h2>
        <p>{conceptos.length} publicados</p>
      </div>

      {#if loading}
        <p>Cargando contenidos...</p>
      {:else}
        <ul class="cards">
          {#each conceptos as concepto}
            <li>
              <article>
                <div class="title-row">
                  <h3>{concepto.titulo}</h3>
                  <span class="chip">{concepto.categoria}</span>
                </div>
                <p>{concepto.descripcion}</p>
                <a href={concepto.youtubeUrl} target="_blank" rel="noopener noreferrer">
                  Ver vídeo en YouTube
                </a>
              </article>
            </li>
          {/each}
        </ul>
      {/if}
    </article>
  </section>
</main>

<style>
  .container {
    width: min(var(--maxw), 92%);
    margin-inline: auto;
    padding-block: var(--space-4);
    display: grid;
    gap: var(--space-3);
  }

  .hero,
  .panel {
    background: var(--surface);
    border: 1px solid var(--surface-muted);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: var(--space-3);
  }

  .badge {
    width: max-content;
    background: color-mix(in srgb, var(--primary) 12%, white);
    color: var(--primary-dark);
    padding: 0.3rem 0.8rem;
    border-radius: 999px;
    font-weight: 600;
  }

  .layout {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: var(--space-3);
  }

  .form-grid {
    display: grid;
    gap: var(--space-2);
  }

  label {
    display: grid;
    gap: var(--space-1);
    color: var(--text-soft);
    font-weight: 600;
  }

  input,
  textarea,
  select,
  button {
    width: 100%;
    padding: 0.75rem;
    border-radius: 10px;
    border: 1px solid #cbd5e1;
    background: #fff;
  }

  button {
    background: var(--primary);
    border: 0;
    color: #fff;
    font-weight: 700;
    cursor: pointer;
  }

  button:hover {
    background: var(--primary-dark);
  }

  .title-row {
    display: flex;
    justify-content: space-between;
    gap: var(--space-2);
  }

  .cards {
    list-style: none;
    margin: 0;
    padding: 0;
    display: grid;
    gap: var(--space-2);
  }

  .cards li article {
    border: 1px solid var(--surface-muted);
    border-radius: 12px;
    padding: var(--space-2);
    background: #fff;
    display: grid;
    gap: var(--space-1);
  }

  .chip {
    width: max-content;
    border-radius: 999px;
    border: 1px solid #bae6fd;
    background: #f0f9ff;
    color: #0369a1;
    font-size: 0.8rem;
    padding: 0.25rem 0.7rem;
  }

  .help-text {
    margin: 0;
    font-size: 0.95rem;
    color: var(--text-soft);
  }

  .error {
    margin: 0;
    color: var(--danger);
    font-weight: 700;
  }
</style>
