<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="icon" href="{asset('assets/img/favicon.svg')}" type="image/svg+xml">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lexend:wght@300;400;500;600&family=Young+Serif&display=swap" rel="stylesheet">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip" href="#main">Skip to content</a>

<header class="site-header">
  <div class="wrap site-header__inner">
    <a class="brand" href="{resolve('/')}" aria-label="Otterlight Dental Studio, home">
      <svg class="brand__mark" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="19" fill="#e4efec"/><path d="M13 11.2c2.5-1.6 4.6-.6 7 .3 2.4-.9 4.5-1.9 7-.3 2.6 1.7 2.6 5.6 1.6 8.8-.8 2.5-1.3 4.5-1.7 7.2-.3 2.2-.9 3.8-2.1 3.8-1.5 0-1.8-2.2-2.2-4.3-.3-1.6-.9-2.9-2.6-2.9s-2.3 1.3-2.6 2.9c-.4 2.1-.7 4.3-2.2 4.3-1.2 0-1.8-1.6-2.1-3.8-.4-2.7-.9-4.7-1.7-7.2-1-3.2-1-7.1 1.6-8.8z" fill="currentColor"/><circle cx="31" cy="9" r="3.2" fill="#f4ae88"/></svg>
      <span class="brand__word">Otterlight<small>Dental Studio</small></span>
    </a>
    <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav"><span class="nav-toggle__bars" aria-hidden="true"></span>Menu</button>
    <nav class="site-nav" id="site-nav" aria-label="Main">
      <ul>
        <li><a href="{resolve('/')}" aria-current={page.route.id === '/' ? 'page' : undefined}>Home</a></li>
        <li><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Pricing</a></li>
        <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>About</a></li>
        <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Blog</a></li>
        <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
      </ul>
      <a class="btn btn--primary" href="{resolve('/contact/')}">Book a visit</a>
    </nav>
  </div>
</header>
{@render children()}
<footer class="site-footer">
  <div class="wrap">
    <div class="footer__grid">
      <div>
        <a class="brand" href="{resolve('/')}" aria-label="Otterlight Dental Studio, home">
          <svg class="brand__mark" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="19" fill="#e4efec"/><path d="M13 11.2c2.5-1.6 4.6-.6 7 .3 2.4-.9 4.5-1.9 7-.3 2.6 1.7 2.6 5.6 1.6 8.8-.8 2.5-1.3 4.5-1.7 7.2-.3 2.2-.9 3.8-2.1 3.8-1.5 0-1.8-2.2-2.2-4.3-.3-1.6-.9-2.9-2.6-2.9s-2.3 1.3-2.6 2.9c-.4 2.1-.7 4.3-2.2 4.3-1.2 0-1.8-1.6-2.1-3.8-.4-2.7-.9-4.7-1.7-7.2-1-3.2-1-7.1 1.6-8.8z" fill="#0e4f4b"/><circle cx="31" cy="9" r="3.2" fill="#f4ae88"/></svg>
          <span class="brand__word">Otterlight<small>Dental Studio</small></span>
        </a>
        <p class="footer__blurb">A calm, independent dental studio in Burlington, Vermont. Plans you can read, prices you can see, and a pause whenever you need one.</p>
      </div>
      <div>
        <p class="footer__title">Visit</p>
        <ul class="footer__list">
          <li><a href="{resolve('/')}">Home</a></li>
          <li><a href="{resolve('/pricing/')}">Pricing and plans</a></li>
          <li><a href="{resolve('/about/')}">About the studio</a></li>
          <li><a href="{resolve('/blog/')}">The journal</a></li>
          <li><a href="{resolve('/contact/')}">Contact and booking</a></li>
          <li><a href="{resolve('/pricing/')}#faq">Questions</a></li>
        </ul>
      </div>
      <div>
        <p class="footer__title">Care</p>
        <ul class="footer__list">
          <li><a href="{resolve('/')}#treatments">Treatments</a></li>
          <li><a href="{resolve('/')}#plans">Treatment plans</a></li>
          <li><a href="{resolve('/pricing/')}#compare">Membership</a></li>
          <li><a href="{resolve('/about/')}#team">Our team</a></li>
        </ul>
      </div>
      <div>
        <p class="footer__title">Find us</p>
        <ul class="footer__list">
          <li>214 Alder Street, Burlington, VT 05401</li>
          <li><a href="tel:+18025550147">(802) 555-0147</a></li>
          <li><a href="mailto:support@dreamrdesign.com">support@dreamrdesign.com</a></li>
        </ul>
      </div>
    </div>
    <div class="footer__base">
      <p>&copy; {new Date().getFullYear()} Otterlight Dental Studio. All rights reserved.</p>
      <p>Free parking behind the building, and a ramp at the side door.</p>
    </div>
    <p class="theme-credit">Free theme by <a href="https://dreamrdesign.com" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
  </div>
</footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#0e4f4b" data-button-text-color="#FFFFFF"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}
