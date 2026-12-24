<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
</script>

<main id="main">
  <section class="page-hero">
    <div class="wrap">
      <p class="kicker">The journal</p>
      <h1>Notes from the chair, <span class="hl">in plain words.</span></h1>
      <p class="lede">Short, honest answers to the questions patients ask us most, written by the people in the room. Never a sales pitch.</p>
    </div>
  </section>

  <section class="section no-top" aria-label="Latest posts">
    <div class="wrap">
      <div class="post-list">
        {#each data.posts as post}
          <article class="post-card reveal">
            <img class="post-card__img" src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="1200" height="750" loading="lazy">
            <div class="post-card__body">
              <p class="post-card__meta"><span class="chip">From the chair</span></p>
              <h2><a href="{resolve(post.url)}">{post.title}</a></h2>
              <p class="post-card__excerpt">{post.description}</p>
              <p class="post-card__by"><span class="avatar avatar--apricot" aria-hidden="true">OL</span><span><b>The Otterlight team</b>{post.date}</span></p>
            </div>
          </article>
        {/each}
      </div>

      <nav class="pagination" aria-label="Blog pages">
        {#if data.paginator.prev}<a class="pagination__step" href="{resolve(data.paginator.prev)}">&larr; Newer</a>{/if}
        {#if data.paginator.next}<a class="pagination__step" href="{resolve(data.paginator.next)}">Older &rarr;</a>{/if}
      </nav>
    </div>
  </section>
</main>
