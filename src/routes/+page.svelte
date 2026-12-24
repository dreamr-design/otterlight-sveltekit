<script>
  import { resolve } from '$app/paths';
</script>

<main id="main">
  <section class="hero">
    <div class="wrap hero__grid">
      <div>
        <p class="kicker">Welcoming new patients</p>
        <h1>Dentistry that feels like a <span class="hl">deep breath.</span></h1>
        <p class="lede">A quiet studio on Alder Street where every visit starts with a plan you can read, a price you can see, and a hand you can raise to pause.</p>
        <div class="btn-row">
          <a class="btn btn--primary" href="{resolve('/contact/')}">Book your first visit</a>
          <a class="btn btn--soft" href="#plans">See how plans work</a>
        </div>
        <ul class="trust">
          <li><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M10 1.8l2.4 5 5.4.6-4 3.7 1.1 5.4L10 13.8l-4.9 2.7 1.1-5.4-4-3.7 5.4-.6z" fill="currentColor"/></svg>4.9 from 1,280 patient reviews</li>
          <li><svg viewBox="0 0 20 20" aria-hidden="true"><circle cx="10" cy="10" r="8" fill="none" stroke="currentColor" stroke-width="1.8"/><path d="M10 5.5V10l3 2" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>Open Saturdays and two late nights</li>
          <li><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M4 10.5l3.5 3.5L16 5.5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>Most PPO plans, claims filed for you</li>
        </ul>
      </div>

      <div class="hero__art">
        <div class="orb" aria-hidden="true"></div>
        <div class="orb orb--foam" aria-hidden="true"></div>
        <article class="plan-card" aria-label="Example treatment plan">
          <div class="plan-card__top">
            <p>Treatment plan for<strong>Priya S., age 34</strong></p>
            <span class="chip">Visit 2 of 3</span>
          </div>
          <div class="progress" role="img" aria-label="Plan about one third complete"><span></span></div>
          <ol class="visits">
            <li class="visit visit--done"><span class="visit__num" aria-hidden="true">1</span><div><b>Checkup, 3D scan and clean</b><small>Week 1, 60 minutes</small></div><span class="chip">Done</span></li>
            <li class="visit visit--next"><span class="visit__num" aria-hidden="true">2</span><div><b>Two small fillings</b><small>Week 4, 45 minutes, numbing gel first</small></div><span class="chip chip--warm">Next</span></li>
            <li class="visit"><span class="visit__num" aria-hidden="true">3</span><div><b>Night guard fitting</b><small>Week 8, 20 minutes</small></div><span class="chip">Planned</span></li>
          </ol>
          <div class="estimate">
            <div><span>Treatment total</span><span>$899.00</span></div>
            <div><span>Insurance estimate</span><span>&minus;$715.00</span></div>
            <div class="estimate__total"><span>You pay</span><span>$184.00</span></div>
            <p class="estimate__note">Or 3 payments of $61.33, no interest. Price locked for 90 days.</p>
          </div>
        </article>
        <p class="float-chip float-chip--calm" aria-hidden="true"><span class="float-chip__dot"></span>Headphones on</p>
        <p class="float-chip float-chip--breath"><span class="float-chip__dot" aria-hidden="true"></span>Breathe in for 4, out for 6</p>
      </div>
    </div>
  </section>

  <section class="section no-top" id="treatments" aria-labelledby="treatments-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Treatments</p>
        <h2 id="treatments-title">Everything a mouth needs, under one calm roof.</h2>
        <p>General, restorative and cosmetic care for grown-ups and kids, done at a pace that lets you ask every question.</p>
      </div>
      <ul class="services">
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" aria-hidden="true"><path d="M7 3.5c1.7-1 3.2-.3 5 .3 1.8-.6 3.3-1.3 5-.3 2 1.2 2 4 1.2 6.4-.6 1.8-1 3.3-1.3 5.3-.2 1.7-.7 3.3-1.7 3.3-1.2 0-1.4-1.8-1.7-3.3-.2-1.1-.6-2.1-1.5-2.1s-1.3 1-1.5 2.1c-.3 1.5-.5 3.3-1.7 3.3-1 0-1.5-1.6-1.7-3.3-.3-2-.7-3.5-1.3-5.3C5 7.5 5 4.7 7 3.5z"/></svg></span>
          <h3>Checkups and cleaning</h3>
          <p>A slow, thorough exam with a 3D scan you watch on the ceiling screen, then a gentle clean by a hygienist who narrates as they go.</p>
          <p class="service__price">From $119, or included with membership</p>
        </li>
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" aria-hidden="true"><path d="M4 8l4 3.5L12 5l4 6.5L20 8l-1.5 10h-13z"/><path d="M6 21h12"/></svg></span>
          <h3>Fillings and crowns</h3>
          <p>Tooth-colored fillings in one visit and same-day crowns milled in our lab, so you are not wearing a temporary for two weeks.</p>
          <p class="service__price">Fillings from $165</p>
        </li>
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><path d="M3 9c0 6 4 10 9 10s9-4 9-10"/><path d="M6.5 9.5c.5 4 2.8 6.5 5.5 6.5s5-2.5 5.5-6.5"/><path d="M3 9h3.5M17.5 9.5H21"/></svg></span>
          <h3>Clear aligners</h3>
          <p>Straighter teeth with removable trays, mapped from your scan so you see the planned smile before you commit to anything.</p>
          <p class="service__price">From $3,900, payment plans available</p>
        </li>
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2.5v3M12 18.5v3M2.5 12h3M18.5 12h3M5.3 5.3l2.1 2.1M16.6 16.6l2.1 2.1M5.3 18.7l2.1-2.1M16.6 7.4l2.1-2.1"/></svg></span>
          <h3>Whitening</h3>
          <p>Custom take-home trays with a sensitivity-friendly gel, or a single in-studio session with a podcast of your choosing.</p>
          <p class="service__price">From $295</p>
        </li>
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M8 14c1 1.6 2.4 2.4 4 2.4s3-.8 4-2.4"/><path d="M9 9.5h.01M15 9.5h.01" stroke-width="2.4"/></svg></span>
          <h3>Kids' dentistry</h3>
          <p>A kids' room with a reading nook, a tooth counting game, and a dentist who explains the tools before she picks one up.</p>
          <p class="service__price">From $89, or the Little Otters plan</p>
        </li>
        <li class="service reveal">
          <span class="service__icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3a9 9 0 1 0 9 9"/><path d="M12 7v5l3 2"/><path d="M17 3h4v4"/></svg></span>
          <h3>Same-day toothaches</h3>
          <p>Two emergency slots held open every weekday. Call before 11 and we will see you the same day, and start with the pain.</p>
          <p class="service__price">Emergency exam $95</p>
        </li>
      </ul>
    </div>
  </section>

  <section class="section band-foam" aria-labelledby="calm-title">
    <div class="wrap calm">
      <div class="reveal">
        <p class="kicker">The calm menu</p>
        <h2 id="calm-title">Pick your comforts before you walk in.</h2>
        <p class="lede">One in three adults dreads the dentist. We would rather you told us what helps than tried to be brave about it.</p>
        <ul class="ticks">
          <li>Your picks are on the chair before you sit down.</li>
          <li>Raise a hand and everything stops. No questions, no clock.</li>
          <li>Every comfort is free, for every patient, every visit.</li>
        </ul>
      </div>
      <fieldset class="calm__panel reveal">
        <legend>What would help you relax?</legend>
        <p class="calm__hint">Tap as many as you like, then tell us when you book.</p>
        <div class="comforts">
          <label class="comfort"><input type="checkbox" checked><span>Noise-cancelling headphones</span></label>
          <label class="comfort"><input type="checkbox"><span>Weighted blanket</span></label>
          <label class="comfort"><input type="checkbox" checked><span>Numbing gel before any needle</span></label>
          <label class="comfort"><input type="checkbox"><span>A show on the ceiling screen</span></label>
          <label class="comfort"><input type="checkbox"><span>Quiet visit, no small talk</span></label>
          <label class="comfort"><input type="checkbox" checked><span>Explain each step first</span></label>
          <label class="comfort"><input type="checkbox"><span>Sunglasses for the light</span></label>
          <label class="comfort"><input type="checkbox"><span>A warm towel after</span></label>
        </div>
        <p class="calm__count"><output aria-live="polite">3</output><span data-count-label>comforts picked for your first visit</span></p>
      </fieldset>
    </div>
  </section>

  <section class="section band-tide" id="plans" aria-labelledby="plans-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Treatment plans</p>
        <h2 id="plans-title">A plan you can actually read.</h2>
        <p>No clipboard of codes. You leave your first visit with a one-page plan in plain words, a price for every line, and a pace that suits your life.</p>
      </div>
      <ol class="steps">
        <li class="step reveal"><span class="step__num" aria-hidden="true">01</span><h3>See it</h3><p>We scan your mouth in 3D and walk through it together on a big screen, tooth by tooth, before anyone recommends a thing.</p></li>
        <li class="step reveal"><span class="step__num" aria-hidden="true">02</span><h3>Price it</h3><p>Every step gets a line and a number. We check your insurance first, so the estimate you take home is one you can plan around.</p></li>
        <li class="step reveal"><span class="step__num" aria-hidden="true">03</span><h3>Pace it</h3><p>Urgent first, the rest when you are ready. Split visits across months and pay over three or six with no interest.</p></li>
      </ol>
    </div>
  </section>

  <section class="section" aria-labelledby="reviews-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Patients</p>
        <h2 id="reviews-title">Kind words from nervous people.</h2>
      </div>
      <div class="rating reveal"><strong>4.9</strong><span>average from 1,280 reviews since 2014</span></div>
      <div class="quotes">
        <figure class="quote quote--big reveal">
          <div class="stars" role="img" aria-label="5 out of 5 stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
          <blockquote><p>I had not been to a dentist in eleven years. Dr. Okafor showed me my scan, told me nothing was urgent, and let me decide the order. I actually booked my next cleaning before I left.</p></blockquote>
          <figcaption><span class="avatar avatar--apricot" aria-hidden="true">DM</span><span><b>Dana M.</b>Patient since 2023</span></figcaption>
        </figure>
        <figure class="quote reveal">
          <div class="stars" role="img" aria-label="5 out of 5 stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
          <blockquote><p>The written plan had every price on it. My insurance estimate was off by four dollars.</p></blockquote>
          <figcaption><span class="avatar" aria-hidden="true">RK</span><span><b>Ravi K.</b>Two crowns, one visit each</span></figcaption>
        </figure>
        <figure class="quote reveal">
          <div class="stars" role="img" aria-label="5 out of 5 stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
          <blockquote><p>My son asked when he gets to go back. That has never happened before.</p></blockquote>
          <figcaption><span class="avatar avatar--lilac" aria-hidden="true">JB</span><span><b>Jess B.</b>Little Otters member</span></figcaption>
        </figure>
        <figure class="quote reveal">
          <div class="stars" role="img" aria-label="5 out of 5 stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
          <blockquote><p>I raised my hand three times during a filling. Nobody sighed once.</p></blockquote>
          <figcaption><span class="avatar avatar--sky" aria-hidden="true">TL</span><span><b>Tom L.</b>Patient since 2019</span></figcaption>
        </figure>
        <figure class="quote reveal">
          <div class="stars" role="img" aria-label="5 out of 5 stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
          <blockquote><p>Saturday morning appointment, warm towel, done by ten. Heaven.</p></blockquote>
          <figcaption><span class="avatar avatar--butter" aria-hidden="true">AO</span><span><b>Amara O.</b>Everyday member</span></figcaption>
        </figure>
      </div>
    </div>
  </section>

  <section class="section band-foam" aria-labelledby="first-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Your first visit</p>
        <h2 id="first-title">Sixty minutes, nothing rushed.</h2>
        <p>Here is exactly what happens, so there are no surprises in the chair.</p>
      </div>
      <ol class="visit-line">
        <li class="reveal"><time>0'</time><h3>Tea and a hello</h3><p>Paperwork is done online. You meet your hygienist, not a counter.</p></li>
        <li class="reveal"><time>10'</time><h3>A 3D scan</h3><p>No goopy molds. A small wand, two minutes, and your mouth on screen.</p></li>
        <li class="reveal"><time>20'</time><h3>Gentle clean</h3><p>Warm water, slow pace, and a pause any time you raise a hand.</p></li>
        <li class="reveal"><time>45'</time><h3>Talk it through</h3><p>The dentist walks the scan with you and answers every question.</p></li>
        <li class="reveal"><time>60'</time><h3>Your written plan</h3><p>You leave with a one-page plan, prices included, and no pressure.</p></li>
      </ol>
    </div>
  </section>

  <section class="section" id="book" aria-labelledby="book-title">
    <div class="wrap">
      <div class="cta reveal">
        <div>
          <h2 id="book-title">Your first visit is $149, plan included.</h2>
          <p>Scan, exam, clean and a written plan in one unhurried hour. Members pay nothing extra. Booking takes about two minutes.</p>
          <div class="btn-row">
            <a class="btn btn--primary" href="{resolve('/contact/')}">Book a first visit</a>
            <a class="btn btn--soft" href="tel:+18025550147">Call (802) 555-0147</a>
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
