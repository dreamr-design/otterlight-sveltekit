<script>
  import { site } from '#lib/site.js';
</script>

<main id="main">
  <section class="page-hero">
    <div class="wrap">
      <p class="kicker">Contact and booking</p>
      <h1>Write to the front desk. <span class="hl">No rush.</span></h1>
      <p class="lede">Book a first visit, ask about a plan, or tell us you are nervous. Sam reads every message and replies within one working day, usually by lunch.</p>
    </div>
  </section>

  <section class="section no-top" aria-labelledby="write-title">
    <div class="wrap contact">
      <form class="request reveal" aria-labelledby="write-title" data-slapform-success="Thank you, it is with Sam now. Take a slow breath; we will write back within one working day with a time that suits you." action="{site.slapform_form_id ? `https://api.slapform.com/${site.slapform_form_id}` : ''}" method="POST" data-slapform>
<input class="slap-honey" type="text" name="slap_honey" tabindex="-1" autocomplete="off" aria-hidden="true">
        <div class="request__top">
          <h2 id="write-title">Your visit request</h2>
          <span class="chip">Replies in 1 working day</span>
        </div>
        <p class="request__hint">Three boxes, about two minutes. Nothing is booked until you say yes to a time.</p>
        <div class="field">
          <label for="contact-name">Your name</label>
          <input id="contact-name" name="name" type="text" autocomplete="name" required>
        </div>
        <div class="field">
          <label for="contact-email">Your email</label>
          <input id="contact-email" name="email" type="email" autocomplete="email" required placeholder="you@example.com">
        </div>
        <div class="field">
          <label for="contact-message">What can we help with?</label>
          <textarea id="contact-message" name="message" rows="6" required placeholder="I have not been in a few years and would like a quiet first visit, ideally a Tuesday evening."></textarea>
        </div>
        <button class="btn btn--primary btn--block" type="submit">Send to the front desk</button>
        <p class="request__status" role="status"></p>
      </form>

      <div class="contact__side">
        <div class="hours reveal">
          <h3>Studio hours</h3>
          <dl>
            <dt>Mon, Wed, Fri</dt><dd>8:00 to 5:00</dd>
            <dt>Tue, Thu</dt><dd>10:00 to 7:30</dd>
            <dt>Saturday</dt><dd>8:00 to 1:00</dd>
            <dt>Sunday</dt><dd>Closed</dd>
          </dl>
          <span class="chip">214 Alder Street, Burlington, VT 05401</span>
        </div>
        <div class="note reveal">
          <h3>Toothache today?</h3>
          <p>Please call rather than write. We hold two emergency slots open every weekday, and if you call before 11 we will see you the same day.</p>
          <p class="note__line"><a href="tel:+18025550147">(802) 555-0147</a></p>
        </div>
        <ul class="ticks reveal">
          <li><span>Email us directly at <a href="mailto:support@dreamrdesign.com">support@dreamrdesign.com</a>.</span></li>
          <li>Free parking behind the building, and a ramp at the side door.</li>
          <li>Bus routes 2 and 6 stop at Alder and Pine, one minute away.</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="section band-tide" aria-labelledby="next-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">After you write</p>
        <h2 id="next-title">What happens next, in order.</h2>
        <p>No call center and no hold music. The same three steps for every new patient.</p>
      </div>
      <ol class="steps">
        <li class="step reveal"><span class="step__num" aria-hidden="true">01</span><h3>Sam writes back</h3><p>Within one working day, with two or three times that fit what you told us, and the longest slot of the day if you asked for a quiet visit.</p></li>
        <li class="step reveal"><span class="step__num" aria-hidden="true">02</span><h3>We check your coverage</h3><p>Send your insurance card or pick a membership plan, and we confirm your first visit price in writing before you arrive.</p></li>
        <li class="step reveal"><span class="step__num" aria-hidden="true">03</span><h3>Pick your comforts</h3><p>A short form online covers your history and your calm menu picks, so the chair is ready and nothing is asked twice.</p></li>
      </ol>
    </div>
  </section>
</main>
