<script>
  import { resolve } from '$app/paths';
</script>

<main id="main">
  <section class="page-hero">
    <div class="wrap">
      <p class="kicker">Pricing</p>
      <h1>Clear prices, <span class="hl">before</span> anything starts.</h1>
      <p class="lede">No insurance? Our membership covers your checkups, cleanings and X-rays for a flat fee, and takes at least 20 percent off fillings, crowns and guards.</p>
      <div class="billing" role="group" aria-label="Billing cycle">
        <button type="button" data-billing="monthly" aria-pressed="true">Monthly</button>
        <button type="button" data-billing="yearly" aria-pressed="false">Yearly <em>save over 10%</em></button>
      </div>
    </div>
  </section>

  <section class="section no-top" aria-labelledby="plans-title">
    <div class="wrap">
      <h2 class="visually-hidden" id="plans-title">Membership plans</h2>
      <div class="plans">
        <article class="plan reveal">
          <h3>Little Otters</h3>
          <p class="plan__for">For kids up to 13, with the sealants and fluoride they need.</p>
          <p class="plan__price"><span class="price" data-monthly="$15" data-yearly="$159">$15</span><span class="per" data-monthly="/ month" data-yearly="/ year">/ month</span></p>
          <ul class="ticks">
            <li>2 checkups and cleanings</li>
            <li>X-rays and 3D scans</li>
            <li>Fluoride and sealants</li>
            <li>1 emergency exam</li>
            <li>20% off fillings, crowns, guards</li>
          </ul>
          <a class="btn btn--soft btn--block" href="{resolve('/contact/')}">Choose Little Otters</a>
        </article>
        <article class="plan plan--featured reveal">
          <span class="plan__badge">Most chosen</span>
          <h3>Everyday</h3>
          <p class="plan__for">For grown-ups who want the basics covered and no surprises.</p>
          <p class="plan__price"><span class="price" data-monthly="$29" data-yearly="$309">$29</span><span class="per" data-monthly="/ month" data-yearly="/ year">/ month</span></p>
          <ul class="ticks">
            <li>2 checkups and cleanings</li>
            <li>X-rays and 3D scans</li>
            <li>1 emergency exam</li>
            <li>20% off fillings, crowns, guards</li>
            <li>Whitening trays for $99</li>
          </ul>
          <a class="btn btn--light btn--block" href="{resolve('/contact/')}">Choose Everyday</a>
        </article>
        <article class="plan reveal">
          <h3>Gum Care</h3>
          <p class="plan__for">For gums that need a closer eye, with four deep maintenance visits.</p>
          <p class="plan__price"><span class="price" data-monthly="$42" data-yearly="$449">$42</span><span class="per" data-monthly="/ month" data-yearly="/ year">/ month</span></p>
          <ul class="ticks">
            <li>4 checkups and gum cleanings</li>
            <li>X-rays and 3D scans</li>
            <li>2 emergency exams</li>
            <li>25% off fillings, crowns, guards</li>
            <li>Whitening trays for $99</li>
          </ul>
          <a class="btn btn--soft btn--block" href="{resolve('/contact/')}">Choose Gum Care</a>
        </article>
        <article class="plan reveal">
          <h3>Household</h3>
          <p class="plan__for">Up to four people under one roof, any mix of ages.</p>
          <p class="plan__price"><span class="price" data-monthly="$69" data-yearly="$739">$69</span><span class="per" data-monthly="/ month" data-yearly="/ year">/ month</span></p>
          <ul class="ticks">
            <li>Everyday for each adult</li>
            <li>Little Otters for each kid</li>
            <li>1 emergency exam each</li>
            <li>20% off fillings, crowns, guards</li>
            <li>One family booking slot</li>
          </ul>
          <a class="btn btn--soft btn--block" href="{resolve('/contact/')}">Choose Household</a>
        </article>
      </div>
      <p class="fine">Monthly plans run for at least three months, then cancel any time. Yearly plans are refunded for the months you have not used, minus discounts already received.</p>
    </div>
  </section>

  <section class="section band-foam" id="compare" aria-labelledby="compare-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Compare</p>
        <h2 id="compare-title">What each plan covers.</h2>
        <p>Every plan includes the full calm menu and a written treatment plan. The differences are below.</p>
      </div>
      <div class="table-wrap reveal" tabindex="0" role="region" aria-labelledby="compare-title">
        <table class="table--compare">
          <thead>
            <tr><th scope="col">Per member, per year</th><th scope="col">Little Otters</th><th scope="col" class="col-featured">Everyday</th><th scope="col">Gum Care</th><th scope="col">Household</th></tr>
          </thead>
          <tbody>
            <tr><th scope="row">Checkups and exams</th><td>2</td><td class="col-featured">2</td><td>4</td><td>2 each</td></tr>
            <tr><th scope="row">Professional cleanings</th><td>2</td><td class="col-featured">2</td><td>4 gum cleanings</td><td>2 each</td></tr>
            <tr><th scope="row">X-rays and 3D scans</th><td class="yes">Included</td><td class="col-featured yes">Included</td><td class="yes">Included</td><td class="yes">Included</td></tr>
            <tr><th scope="row">Emergency exams</th><td>1</td><td class="col-featured">1</td><td>2</td><td>1 each</td></tr>
            <tr><th scope="row">Fluoride and sealants</th><td class="yes">Included</td><td class="col-featured no">Fluoride only</td><td class="no">Fluoride only</td><td class="yes">Kids included</td></tr>
            <tr><th scope="row">Off fillings, crowns, guards</th><td>20%</td><td class="col-featured">20%</td><td>25%</td><td>20%</td></tr>
            <tr><th scope="row">Whitening trays</th><td class="no">Not offered</td><td class="col-featured">$99</td><td>$99</td><td>$99 per adult</td></tr>
            <tr><th scope="row">Clear aligners</th><td class="no">Not offered</td><td class="col-featured">$500 off</td><td>$500 off</td><td>$500 off</td></tr>
            <tr><th scope="row">Calm menu and written plan</th><td class="yes">Included</td><td class="col-featured yes">Included</td><td class="yes">Included</td><td class="yes">Included</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <section class="section" aria-labelledby="list-title">
    <div class="wrap">
      <div class="section-head reveal">
        <p class="kicker">Price list</p>
        <h2 id="list-title">The whole menu, in writing.</h2>
        <p>Standard prices for patients paying directly, and what Everyday members pay. With insurance, we send you an estimate before booking.</p>
      </div>
      <div class="table-wrap reveal" tabindex="0" role="region" aria-labelledby="list-title">
        <table class="table--prices">
          <thead>
            <tr><th scope="col">Treatment</th><th scope="col">Standard</th><th scope="col">Everyday member</th></tr>
          </thead>
          <tbody>
            <tr><th scope="row">First visit: exam, 3D scan, clean and written plan</th><td>$149</td><td>Included</td></tr>
            <tr><th scope="row">Checkup and cleaning</th><td>$119</td><td>Included</td></tr>
            <tr><th scope="row">Kids' visit, up to 13</th><td>$89</td><td>$89, or included with Little Otters</td></tr>
            <tr><th scope="row">Emergency exam</th><td>$95</td><td>Included once a year</td></tr>
            <tr><th scope="row">Tooth-colored filling</th><td>from $165</td><td>from $132</td></tr>
            <tr><th scope="row">Same-day ceramic crown</th><td>$1,180</td><td>$944</td></tr>
            <tr><th scope="row">Custom night guard</th><td>$420</td><td>$336</td></tr>
            <tr><th scope="row">Take-home whitening trays</th><td>$295</td><td>$99</td></tr>
            <tr><th scope="row">Clear aligners, full course</th><td>from $3,900</td><td>from $3,400</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <section class="section band-foam" id="faq" aria-labelledby="faq-title">
    <div class="wrap">
      <div class="section-head section-head--center reveal">
        <p class="kicker">Questions</p>
        <h2 id="faq-title">Good questions, plain answers.</h2>
      </div>
      <div class="faq">
        <details class="reveal"><summary>Do I need a membership if I have insurance?</summary><p>No. We are in network with most PPO plans and file every claim for you. Membership is built for people without dental insurance, or with a plan so thin it barely helps.</p></details>
        <details class="reveal"><summary>What happens if I need treatment the plan does not cover?</summary><p>You get a written plan with every price on it before anything starts, with your member discount already taken off. Nothing is done on the day unless you say yes to it.</p></details>
        <details class="reveal"><summary>Can I spread the cost of bigger treatment?</summary><p>Yes. Any share over $300 can be split into three or six monthly payments with no interest and no credit check. We set it up at the front desk in about five minutes.</p></details>
        <details class="reveal"><summary>How do I cancel?</summary><p>Monthly plans run for three months, then you can cancel any time by email or phone. Yearly plans are refunded for the months you have not used, minus any discounts you already received.</p></details>
        <details class="reveal"><summary>I am really anxious about the dentist. Will that be a problem?</summary><p>Not at all, it is most of our patients. Tell us when you book and we will give you the longest slot of the day, go over the calm menu with you, and never start without a clear yes.</p></details>
        <details class="reveal"><summary>From what age do you see kids?</summary><p>From the first tooth, and by the first birthday. Early visits are short and mostly about getting comfortable in the chair, with a sticker at the end.</p></details>
      </div>
    </div>
  </section>

  <section class="section" id="book" aria-labelledby="book-title">
    <div class="wrap">
      <div class="cta reveal">
        <div>
          <h2 id="book-title">Start with one calm hour.</h2>
          <p>Book a $149 first visit, or join a plan and it is included. Either way you leave with a written plan and nothing booked you did not ask for.</p>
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
