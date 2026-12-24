<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
  const post = $derived(data.post);
</script>

<main id="main">
  <article class="post" aria-labelledby="post-title">
    <div class="page-hero post-head">
      <div class="wrap">
        <p class="kicker">From the chair</p>
        <h1 id="post-title">{post.title}</h1>
        <p class="lede">{post.description}</p>
        <p class="post-meta"><span class="avatar avatar--apricot" aria-hidden="true">OL</span><span>The Otterlight journal</span><span>{post.date}</span></p>
      </div>
    </div>

    <div class="wrap">
      <figure class="post-lead">
        <img src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="1200" height="750">
      </figure>

      <div class="post-body">
        <post.component />
      </div>

      <p class="post-back"><a href="{resolve('/blog/')}">&larr; Back to the journal</a></p>
    </div>
  </article>

  <section class="section" aria-labelledby="book-title">
    <div class="wrap">
      <div class="cta reveal">
        <div>
          <h2 id="book-title">Ready when you are.</h2>
          <p>Write to the front desk and tell us what would help. Sam replies within one working day with a quiet slot and a price in writing.</p>
          <div class="btn-row">
            <a class="btn btn--primary" href="{resolve('/contact/')}">Book a first visit</a>
            <a class="btn btn--soft" href="{resolve('/pricing/')}">See pricing</a>
          </div>
        </div>
        <div class="hours">
          <h3>Studio hours</h3>
          <dl>
            <dt>Mon, Wed, Fri</dt><dd>8:00 to 5:00</dd>
            <dt>Tue, Thu</dt><dd>10:00 to 7:30</dd>
            <dt>Saturday</dt><dd>8:00 to 1:00</dd>
            <dt>Sunday</dt><dd>Closed</dd>
          </dl>
          <span class="chip">214 Alder Street, Burlington, VT</span>
        </div>
      </div>
    </div>
  </section>
</main>
