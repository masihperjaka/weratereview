<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>weRate Review</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Mono:wght@300;400;500&family=Libre+Baskerville:ital@0;1&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jsbarcode/3.11.5/JsBarcode.all.min.js"></script>
<style>
  :root {
    --cream: #F5F0E8;
    --ink: #1A1410;
    --espresso: #2C1810;
    --amber: #C8853A;
    --gold: #D4A853;
    --sage: #6B7C5E;
    --rust: #A84B2F;
    --paper: #FAF7F2;
    --shadow: rgba(26,20,16,0.15);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background-color: var(--cream);
    color: var(--ink);
    font-family: 'DM Mono', monospace;
    min-height: 100vh;
    background-image: 
      radial-gradient(ellipse at 20% 10%, rgba(200,133,58,0.08) 0%, transparent 50%),
      radial-gradient(ellipse at 80% 90%, rgba(107,124,94,0.08) 0%, transparent 50%),
      url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='4' height='4'%3E%3Ccircle cx='1' cy='1' r='0.5' fill='%231A1410' opacity='0.04'/%3E%3C/svg%3E");
  }

  header {
    text-align: center;
    padding: 48px 24px 32px;
    border-bottom: 1px solid rgba(26,20,16,0.12);
    position: relative;
  }

  header::before {
    content: '◆ ◆ ◆';
    display: block;
    font-size: 10px;
    letter-spacing: 8px;
    color: var(--amber);
    margin-bottom: 16px;
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 700;
    letter-spacing: -1px;
    line-height: 1.1;
  }

  h1 span {
    font-style: italic;
    color: var(--amber);
  }

  .subtitle {
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--sage);
    margin-top: 10px;
  }

  .container {
    max-width: 780px;
    margin: 0 auto;
    padding: 40px 24px 80px;
  }

  .card {
    background: var(--paper);
    border: 1px solid rgba(26,20,16,0.1);
    border-radius: 2px;
    padding: 32px;
    margin-bottom: 24px;
    box-shadow: 4px 4px 0 rgba(26,20,16,0.06);
  }

  .section-label {
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--sage);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: rgba(26,20,16,0.1);
  }

  .field-group {
    margin-bottom: 20px;
  }

  label {
    display: block;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--espresso);
    margin-bottom: 8px;
    font-weight: 500;
  }

  input, select {
    width: 100%;
    padding: 12px 16px;
    background: var(--cream);
    border: 1px solid rgba(26,20,16,0.2);
    border-radius: 1px;
    font-family: 'DM Mono', monospace;
    font-size: 14px;
    color: var(--ink);
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    -webkit-appearance: none;
  }

  input:focus, select:focus {
    border-color: var(--amber);
    box-shadow: 0 0 0 3px rgba(200,133,58,0.12);
  }

  input::placeholder { color: rgba(26,20,16,0.3); }

  .mode-toggle {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 24px;
  }

  .mode-btn {
    padding: 16px;
    border: 1.5px solid rgba(26,20,16,0.2);
    background: var(--cream);
    cursor: pointer;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--ink);
    transition: all 0.2s;
    border-radius: 1px;
    text-align: center;
  }

  .mode-btn.active {
    background: var(--espresso);
    border-color: var(--espresso);
    color: var(--cream);
  }

  .mode-btn:hover:not(.active) {
    border-color: var(--amber);
    color: var(--amber);
  }

  .mode-btn .icon { font-size: 20px; display: block; margin-bottom: 6px; }

  .category-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .cat-chip {
    padding: 8px 14px;
    border: 1.5px solid rgba(26,20,16,0.18);
    background: var(--cream);
    border-radius: 20px;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    color: var(--ink);
    cursor: pointer;
    transition: all 0.15s;
    white-space: nowrap;
  }

  .cat-chip:hover {
    border-color: var(--amber);
    color: var(--amber);
    background: rgba(200,133,58,0.06);
  }

  .cat-chip.selected {
    background: var(--espresso);
    border-color: var(--espresso);
    color: var(--cream);
  }

  
  .receipt-fields { display: none; }
  .receipt-fields.show { display: block; }

  .time-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 12px;
  }

  .generate-btn {
    width: 100%;
    padding: 18px;
    background: var(--espresso);
    color: var(--cream);
    border: none;
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    font-style: italic;
    cursor: pointer;
    letter-spacing: 1px;
    transition: all 0.2s;
    position: relative;
    overflow: hidden;
    border-radius: 1px;
  }

  .generate-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, transparent, rgba(212,168,83,0.2), transparent);
    transform: translateX(-100%);
    transition: transform 0.4s;
  }

  .generate-btn:hover { background: var(--rust); }
  .generate-btn:hover::before { transform: translateX(100%); }
  .generate-btn:active { transform: scale(0.99); }

  /* Output area */
  #output { display: none; }
  #output.show { display: block; }

  /* Review output */
  .review-card {
    background: var(--paper);
    border: 1px solid rgba(26,20,16,0.1);
    padding: 32px;
    position: relative;
    box-shadow: 4px 4px 0 rgba(26,20,16,0.06);
  }

  .review-card::before {
    content: '"';
    font-family: 'Playfair Display', serif;
    font-size: 80px;
    color: var(--amber);
    opacity: 0.3;
    position: absolute;
    top: 8px;
    left: 16px;
    line-height: 1;
  }

  .review-meta {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 20px;
    padding-bottom: 16px;
    border-bottom: 1px solid rgba(26,20,16,0.08);
  }

  .review-venue-name {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    font-weight: 700;
  }

  .review-category {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--amber);
    margin-top: 4px;
  }

  .review-stars { color: var(--gold); font-size: 18px; }

  .review-text {
    font-family: 'Libre Baskerville', serif;
    font-size: 15px;
    line-height: 1.8;
    color: var(--ink);
    padding: 0 8px;
  }

  .review-footer {
    margin-top: 20px;
    padding-top: 16px;
    border-top: 1px solid rgba(26,20,16,0.08);
    display: flex;
    justify-content: space-between;
    font-size: 11px;
    color: var(--sage);
  }

  /* Receipt output */
  .receipt-wrap {
    display: flex;
    justify-content: center;
  }

  .receipt {
    background: white;
    width: 100%;
    max-width: 380px;
    padding: 0;
    font-family: 'DM Mono', monospace;
    box-shadow: 0 8px 32px rgba(26,20,16,0.15);
    position: relative;
  }

  .receipt-top-edge {
    width: 100%;
    height: 12px;
    background: 
      repeating-linear-gradient(90deg, white 0px, white 8px, transparent 8px, transparent 16px),
      linear-gradient(white, var(--cream) 50%);
    background-size: 16px 12px, 100% 100%;
  }

  .receipt-bottom-edge {
    width: 100%;
    height: 12px;
    background: 
      repeating-linear-gradient(90deg, white 0px, white 8px, transparent 8px, transparent 16px),
      linear-gradient(var(--cream), white 50%);
    background-size: 16px 12px, 100% 100%;
    transform: scaleY(-1);
  }

  .receipt-body { padding: 8px 28px 20px; }

  .receipt-header {
    text-align: center;
    padding-bottom: 16px;
    border-bottom: 1px dashed rgba(0,0,0,0.2);
    margin-bottom: 14px;
  }

  .receipt-logo {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    letter-spacing: -0.5px;
  }

  .receipt-venue {
    font-size: 13px;
    font-weight: 500;
    margin-top: 2px;
  }

  .receipt-location {
    font-size: 10px;
    color: #666;
    margin-top: 2px;
  }

  .receipt-datetime {
    font-size: 10px;
    color: #555;
    margin-top: 6px;
  }

  .receipt-line {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    margin-bottom: 6px;
    align-items: baseline;
  }

  .receipt-line .item { flex: 1; }
  .receipt-line .dots {
    flex: 1;
    border-bottom: 1px dotted #ccc;
    margin: 0 6px 3px;
  }
  .receipt-line .price { font-weight: 500; }

  .receipt-divider {
    border: none;
    border-top: 1px dashed rgba(0,0,0,0.2);
    margin: 12px 0;
  }

  .receipt-total-line {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    font-weight: 500;
    margin-bottom: 4px;
  }

  .receipt-grand {
    display: flex;
    justify-content: space-between;
    font-size: 15px;
    font-weight: 700;
    margin-top: 6px;
    padding-top: 6px;
    border-top: 2px solid #000;
  }

  .receipt-barcode {
    text-align: center;
    margin-top: 18px;
    padding-top: 16px;
    border-top: 1px dashed rgba(0,0,0,0.2);
  }

  .receipt-barcode svg { max-width: 100%; }

  .receipt-barcode-num {
    font-size: 10px;
    color: #555;
    letter-spacing: 3px;
    margin-top: 4px;
  }

  .receipt-footer-text {
    text-align: center;
    font-size: 10px;
    color: #888;
    margin-top: 12px;
    line-height: 1.6;
  }

  .receipt-payment {
    font-size: 11px;
    color: #555;
    margin-top: 10px;
  }

  /* Action buttons */
  .action-row {
    display: flex;
    gap: 12px;
    margin-top: 20px;
  }

  .action-btn {
    flex: 1;
    padding: 12px;
    border: 1.5px solid var(--espresso);
    background: transparent;
    color: var(--espresso);
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.2s;
    border-radius: 1px;
  }

  .action-btn:hover {
    background: var(--espresso);
    color: var(--cream);
  }

  .template-badge {
    display: inline-block;
    font-size: 9px;
    letter-spacing: 2px;
    text-transform: uppercase;
    background: rgba(200,133,58,0.15);
    color: var(--amber);
    padding: 3px 8px;
    border-radius: 1px;
    margin-bottom: 12px;
  }

  @media print {
    body { background: white; }
    .container > *:not(#output) { display: none; }
    #output { display: block !important; }
    .action-row { display: none; }
    header { display: none; }
  }

  @keyframes fadeSlide {
    from { opacity: 0; transform: translateY(16px); }
    to { opacity: 1; transform: translateY(0); }
  }

  #output.show { animation: fadeSlide 0.35s ease; }
</style>
</head>
<body>

<header>
  <h1>weRate <span>Review</span></h1>
  <p class="subtitle">weratereview.com · Review &amp; Receipt Generator</p>
</header>

<div class="container">

  <div class="card">
    <div class="section-label">Venue Info</div>

    <div class="field-group">
      <label>Venue Name</label>
      <input type="text" id="venueName" placeholder="e.g. The Blue Orchid Café" />
    </div>

    <div class="field-group">
      <label>Location</label>
      <input type="text" id="venueLocation" placeholder="e.g. Brooklyn, New York" />
    </div>

    <div class="field-group">
      <label>Venue Category</label>
      <input type="hidden" id="venueCategory" value="" />
      <div class="category-grid" id="categoryGrid">
        <button type="button" class="cat-chip" onclick="selectCat(this,'Venue')">🏛️ Venue</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Cafe')">☕ Cafe</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Restaurant')">🍽️ Restaurant</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Hotel')">🏨 Hotel</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Spa')">💆 Spa</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Gym')">💪 Gym</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Bar / Lounge Bar')">🍸 Bar / Lounge Bar</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Food Court')">🥡 Food Court</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Fast Food')">🍔 Fast Food</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Park / Culture Center')">🌿 Park / Culture Center</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Beauty Salon')">💅 Beauty Salon</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Bakery / Pastry')">🥐 Bakery / Pastry</button>
        <button type="button" class="cat-chip" onclick="selectCat(this,'Club')">🎵 Club</button>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="section-label">Output Mode</div>

    <div class="mode-toggle">
      <button class="mode-btn active" id="btnReview" onclick="setMode('review')">
        <span class="icon">✍️</span>Generate Review
      </button>
      <button class="mode-btn" id="btnReceipt" onclick="setMode('receipt')">
        <span class="icon">🧾</span>Generate Receipt
      </button>
    </div>

    <!-- Receipt-specific fields -->
    <div class="receipt-fields" id="receiptFields">
      <div class="section-label">Receipt Options</div>

      <div class="field-group">
        <label>Date</label>
        <input type="date" id="receiptDate" />
      </div>

      <div class="field-group">
        <label>Time</label>
        <div class="time-grid">
          <div>
            <select id="timeHour"></select>
          </div>
          <div>
            <select id="timeMin"></select>
          </div>
          <div>
            <select id="timeAmPm">
              <option>AM</option>
              <option>PM</option>
            </select>
          </div>
        </div>
      </div>

      <div class="field-group">
        <label>Number of Items</label>
        <select id="numItems">
          <option value="2">2 items</option>
          <option value="3" selected>3 items</option>
          <option value="4">4 items</option>
          <option value="5">5 items</option>
          <option value="6">6 items</option>
        </select>
      </div>

      <div class="field-group">
        <label>Payment Method</label>
        <select id="paymentMethod">
          <option>Visa •••• 4291</option>
          <option>Mastercard •••• 7834</option>
          <option>Cash</option>
          <option>Amex •••• 3012</option>
          <option>Apple Pay</option>
          <option>Google Pay</option>
        </select>
      </div>
    </div>

    <button class="generate-btn" onclick="generate()">✦ Generate Now ✦</button>
  </div>

  <!-- Output -->
  <div id="output">
    <div id="reviewOutput"></div>
    <div id="receiptOutput"></div>
  </div>

</div>

<script>
let currentMode = 'review';

function setMode(mode) {
  currentMode = mode;
  document.getElementById('btnReview').classList.toggle('active', mode === 'review');
  document.getElementById('btnReceipt').classList.toggle('active', mode === 'receipt');
  document.getElementById('receiptFields').classList.toggle('show', mode === 'receipt');
}

// Fill time selects
(function() {
  const h = document.getElementById('timeHour');
  const m = document.getElementById('timeMin');
  for (let i = 1; i <= 12; i++) {
    const o = document.createElement('option');
    o.value = i; o.text = String(i).padStart(2,'0');
    h.appendChild(o);
  }
  for (let i = 0; i < 60; i += 5) {
    const o = document.createElement('option');
    o.value = i; o.text = String(i).padStart(2,'0');
    m.appendChild(o);
  }
  // Set defaults to now
  const now = new Date();
  document.getElementById('receiptDate').value = now.toISOString().split('T')[0];
  let hr = now.getHours();
  document.getElementById('timeAmPm').value = hr >= 12 ? 'PM' : 'AM';
  hr = hr % 12 || 12;
  h.value = hr;
})();

// ─── 100 REVIEW TEMPLATES ───────────────────────────────────────────────────
const reviewTemplates = [
  (v,l,c) => `Visited ${v} in ${l} last week and honestly couldn't stop thinking about it since. The moment you step inside, there's this warm, unhurried energy that makes you want to linger. For a ${c}, the attention to detail here is remarkable — from the thoughtfully curated space to the way staff anticipate your needs before you even ask. Every element feels deliberate and considered. Truly a standout spot.`,
  (v,l,c) => `${v} has quietly become one of my favorite places in ${l}. As a ${c}, it sets the bar high — the kind of place you bring visitors to show off what the city has to offer. The quality is consistent every single time I've been, which honestly feels rare these days. If you're looking for somewhere that will leave a lasting impression, look no further.`,
  (v,l,c) => `I've been to many ${c} spots across ${l}, but there's something different about ${v}. It has that rare combination of authenticity and polish. Nothing feels overdone or forced. The vibe is exactly what it promises to be, and the execution is flawless. I've already recommended it to more people than I can count.`,
  (v,l,c) => `What sets ${v} apart from every other ${c} in ${l} is the soul behind it. You can genuinely feel the passion in every detail. Staff here are friendly without being performative, which is refreshing. The overall experience was seamlessly enjoyable from start to finish. This is the kind of place that becomes a personal landmark.`,
  (v,l,c) => `Stumbled upon ${v} on a quiet afternoon in ${l} and it completely turned my day around. For a ${c}, the energy here is warm and welcoming without being loud about it. Everything I experienced surpassed expectations. The price-to-quality ratio is genuinely impressive. Will absolutely be returning, and soon.`,
  (v,l,c) => `${v} is the sort of ${c} in ${l} that earns its reputation through consistency rather than hype. Every visit delivers the same high-quality experience, and there's something deeply reassuring about that. The team clearly takes pride in what they do, and it shows in every interaction. A reliable favorite that never disappoints.`,
  (v,l,c) => `Took a chance on ${v} based on a friend's recommendation and I'm so glad I did. This ${c} in ${l} is the real deal — no pretension, just quality and care. The atmosphere strikes the perfect balance between comfortable and elevated. It's the kind of place you discover and immediately feel protective of, like a secret you want to keep but can't help sharing.`,
  (v,l,c) => `There's a particular magic to ${v} that's hard to put into words. As a ${c} in ${l}, it manages to feel both accessible and special at the same time. The experience flows so naturally that you almost forget how much craft goes into making it look effortless. Left feeling genuinely satisfied and already planning my next visit.`,
  (v,l,c) => `${v} in ${l} is everything a great ${c} should be. The space is inviting, the service is attentive, and the overall quality exceeds what you'd expect at this price point. I've visited multiple times now and each experience has been consistently excellent. It has officially earned a permanent spot on my regular rotation.`,
  (v,l,c) => `Sometimes a place just clicks, and ${v} is exactly that kind of ${c}. Located in ${l}, it manages to deliver an experience that feels both effortless and exceptional. Nothing about the visit felt rushed or transactional — it felt personal, which is increasingly rare. Walked out happier than when I walked in. What more can you ask for?`,
  (v,l,c) => `Revisited ${v} recently and it continues to impress. This ${c} in ${l} has found a groove that works beautifully. The ambiance is perfectly calibrated — enough energy to feel alive, enough calm to feel relaxed. Quality hasn't dipped even slightly. It's the kind of consistency that makes loyal regulars out of first-time visitors.`,
  (v,l,c) => `Few places in ${l} make you feel as at ease as ${v}. The ${c} atmosphere is exactly right — comfortable but never careless, stylish without being intimidating. It's the kind of spot where you lose track of time in the best possible way. Every visit adds another layer of appreciation for what they've created here.`,
  (v,l,c) => `Visiting ${v} in ${l} felt like being let in on a well-kept secret. For a ${c} of this caliber, it operates with a refreshing sense of humility — the focus is entirely on the guest experience, not on being seen. Left feeling both satisfied and impressed. A rare combination that keeps me coming back.`,
  (v,l,c) => `${v} is exactly what ${l} needed — a ${c} that respects its guests enough to do things properly. Every detail, from the overall design to the smallest finishing touch, is carefully considered. The result is an experience that feels genuinely premium without ever feeling cold or unapproachable. This is how it should be done.`,
  (v,l,c) => `Took my time exploring ${v} during a recent visit to ${l}, and I left thoroughly impressed. As a ${c}, it brings a level of curation and care that goes beyond the average. The experience feels thoughtful at every turn. It's not just good — it's memorable, which is the real benchmark for any great venue.`,
  (v,l,c) => `${v} has become something of a ritual during my time in ${l}. This ${c} delivers a consistently great experience that I find myself craving. The staff have a genuine warmth that makes the place feel welcoming without being fussy. It occupies that rare sweet spot between reliable and exciting. Highly recommended without reservation.`,
  (v,l,c) => `Had an exceptional time at ${v} in ${l}. What makes this ${c} stand out is the clear commitment to the guest experience over everything else. Nothing feels like an afterthought. The quality is high and the value is undeniable. Whether it's your first visit or your tenth, the experience remains fresh and enjoyable.`,
  (v,l,c) => `${v} delivers something increasingly difficult to find in ${l}: a ${c} experience that genuinely exceeds expectations. The atmosphere has a distinctly personal quality, as if it was designed with a specific person in mind — and somehow that person turns out to be you. I've seldom left a place feeling more content.`,
  (v,l,c) => `Great discovery in ${l} — ${v} is a ${c} that earns every bit of its positive reputation. The combination of quality, ambiance, and service is rare and noteworthy. There's no single element that overwhelms the others; everything works in harmony. It's a place that respects your time and delivers on every level.`,
  (v,l,c) => `${v} in ${l} is the kind of ${c} experience that reminds you why you seek these places out in the first place. It's not about novelty or spectacle — it's about craft and intention. Every aspect of the visit felt considered. Left feeling the quiet satisfaction of having spent time somewhere genuinely worthwhile.`,
  (v,l,c) => `This ${c} in ${l} called ${v} is simply superb. The kind of place where you sit down, look around, and think "yes, this is exactly right." Staff are professional without being stiff. The vibe is welcoming without being overwhelming. I keep returning and I keep being impressed. That's the highest recommendation I can give.`,
  (v,l,c) => `After visiting ${v} in ${l}, I finally understand the hype. This ${c} earns its praise through genuine quality rather than clever marketing. There's a directness to the experience — no padding, no filler, just good solid craft at every turn. It's a refreshing change of pace in a world where places too often prioritize appearance over substance.`,
  (v,l,c) => `${v} redefines what a ${c} in ${l} can be. From the moment you arrive, the attention to atmosphere is evident. The details that most places overlook are precisely the details that ${v} gets right. It creates an experience that lingers with you long after you've left — the mark of somewhere truly special.`,
  (v,l,c) => `A recent visit to ${v} confirmed why this ${c} has such strong word-of-mouth in ${l}. There's a genuine warmth to the place that's hard to manufacture and impossible to fake. The quality is consistently high and the staff clearly care about the experience they're delivering. The kind of place you champion to anyone who'll listen.`,
  (v,l,c) => `${v} may be one of the finest ${c} experiences ${l} has to offer. The space itself is beautifully conceived, but it's the day-to-day execution that truly sets it apart. Nothing slips, nothing disappoints. After multiple visits, my appreciation has only grown. This is a place that rewards loyalty and deserves your attention.`,
  (v,l,c) => `I didn't expect much when I first walked into ${v}, but this ${c} in ${l} surprised me in the best way. The experience was smooth, considered, and quietly impressive. Nothing screamed for attention — everything simply worked. That kind of understated excellence is genuinely rare and incredibly satisfying when you encounter it.`,
  (v,l,c) => `${v} has been on my list for a while, and finally visiting made it immediately clear why. This ${c} in ${l} operates at a consistently high level that most comparable venues only aspire to. Everything from the surroundings to the service felt like it had been thought through carefully. Left wishing I'd come sooner.`,
  (v,l,c) => `One thing that strikes you immediately at ${v} is how comfortable the whole experience feels. This ${c} in ${l} has mastered the art of making guests feel genuinely welcome rather than just tolerated. The quality across the board justifies the visit many times over. There's a reason people keep coming back here.`,
  (v,l,c) => `${v} sits comfortably at the top of my list of favorite ${c} spots in ${l}. The experience is elevated in every sense — better ambiance, better service, better overall execution than most of the competition. And yet it never feels out of reach or pretentious. It manages to be excellent without making you feel unworthy of it.`,
  (v,l,c) => `A long overdue visit to ${v} in ${l} turned into one of the more enjoyable afternoons I've had recently. The ${c} atmosphere is perfectly judged — energetic enough to feel lively, restrained enough to feel classy. Quality is evident at every turn. Already thinking about my return visit, which says everything.`,
  (v,l,c) => `There's a rhythm to ${v} that feels effortless. This ${c} in ${l} seems to have figured out exactly what it wants to be and executes on that vision with remarkable consistency. It's a place defined by quiet confidence — no need to oversell itself, because the experience speaks clearly on its own behalf.`,
  (v,l,c) => `${v} in ${l} hits all the right notes for a premium ${c} experience. The location is convenient, the atmosphere is inviting, and the quality of service is a genuine step above. What really impressed me, though, was the consistency. Three visits in and the experience hasn't dipped once. That takes real commitment.`,
  (v,l,c) => `Every now and then you find a place that just gets it right, and ${v} is that kind of ${c} in ${l}. Nothing is overdone, nothing is lacking. There's a maturity to the overall experience that reflects years of refinement. It's the sort of place that becomes a touchstone — a standard against which you measure other venues.`,
  (v,l,c) => `I'd heard good things about ${v} from several people, but the reality turned out to be even better than the word-of-mouth suggested. This ${c} in ${l} is polished and professional without sacrificing personality. The visit was smooth from start to finish. The kind of experience that restores your faith in hospitality.`,
  (v,l,c) => `${v} is living proof that a great ${c} in ${l} can be both accessible and exceptional. There's no barrier to entry here — you're welcomed genuinely and the quality speaks immediately for itself. I've brought various friends and family here at different points and every single visit has been a success.`,
  (v,l,c) => `My experience at ${v} was a reminder of what thoughtful, well-executed hospitality looks like. This ${c} in ${l} has a clear philosophy that runs through every detail of the experience. Staff are genuinely engaged, the quality is reliably high, and the atmosphere invites you to stay longer than planned. Exactly what a great venue should feel like.`,
  (v,l,c) => `Visiting ${v} in ${l} requires no special occasion — it creates its own. This ${c} has a way of making any visit feel like an event worth remembering. The standards are high but never oppressive. You leave feeling looked after, and that feeling of genuine care is what keeps drawing people back.`,
  (v,l,c) => `${v} continues to be one of the most reliable ${c} destinations in ${l}. Consistency is arguably the hardest thing to achieve in hospitality, and they've mastered it. Every visit delivers the same impressive experience: excellent quality, attentive service, and an atmosphere that makes you glad you came. Unreservedly recommended.`,
  (v,l,c) => `I've made ${v} a regular stop whenever I'm in ${l}, and it has earned that status completely. This ${c} does everything right — nothing too loud, nothing too quiet, nothing mishandled. It's a masterclass in understated excellence. The kind of place that doesn't need to advertise because satisfied guests do the work.`,
  (v,l,c) => `What a gem ${v} is. This ${c} in ${l} operates with a level of care and precision that puts many comparable places to shame. From the physical environment to the quality of service, everything is considered. I walked away having had an experience that exceeded the price point considerably. Exceptional value, exceptional visit.`,
  (v,l,c) => `${v} rewards repeat visits in a way that few ${c} spots in ${l} manage. Each time I return I notice something new, some small detail that makes the overall picture richer. It's thoughtfully constructed and passionately maintained. A credit to the local scene and a genuine pleasure to spend time in.`,
  (v,l,c) => `Brought a group of colleagues to ${v} in ${l} for a casual outing and it was unanimously loved. This ${c} has the rare ability to please a diverse crowd without compromising on what makes it unique. The space accommodated us perfectly and the quality was, as always, consistent. An ideal venue for groups and solo visits alike.`,
  (v,l,c) => `${v} offers a ${c} experience in ${l} that stands confidently apart from the competition. There's a richness to every aspect of the visit — the atmosphere, the service, the overall feel — that signals real investment and genuine intent. You don't feel processed here; you feel welcomed. A distinction that matters enormously.`,
  (v,l,c) => `I keep coming back to ${v} because it keeps delivering. This ${c} in ${l} has an impressive track record of consistent quality. The team seems genuinely invested in making each visit memorable, and that investment is evident in every interaction. It sits firmly at the top of my local recommendations for a reason.`,
  (v,l,c) => `${v} is a testament to how much can be achieved when a ${c} in ${l} simply focuses on getting things right. No gimmicks, no shortcuts — just excellent execution of a clear and considered vision. The experience is honest and high quality in equal measure. Exactly the kind of place I love to discover and share.`,
  (v,l,c) => `The first time I visited ${v} in ${l}, I was impressed. The second time, I was convinced. This ${c} operates at a level that most places in the area simply don't match. The experience is consistently excellent and the attention to detail is second to none. It has rightfully become one of my most frequented spots.`,
  (v,l,c) => `${v} makes a strong case for being the best ${c} in ${l}. The atmosphere alone is worth the visit — carefully crafted and completely absorbing. Add in the quality of service and the overall experience, and you have something genuinely special. This is a place that gets talked about for good reasons.`,
  (v,l,c) => `Spent a wonderful few hours at ${v} recently and left thoroughly impressed with what this ${c} in ${l} has achieved. The balance of atmosphere, service, and quality is just right. Nothing jars, nothing disappoints. It's the kind of refined experience that makes you feel like you've made an excellent choice in every sense.`,
  (v,l,c) => `${v} consistently delivers one of the most satisfying ${c} experiences in ${l}. There's an ease and confidence to the whole operation that speaks to real experience and genuine care. The environment is well-considered, the service attentive without being intrusive, and the quality reliably excellent. A place I recommend with confidence.`,
  (v,l,c) => `Everything about ${v} feels intentional. This ${c} in ${l} wasn't designed by accident — you can feel the thought behind every element. The result is an experience that flows naturally and feels premium from start to finish. The kind of place that makes you want to return immediately after leaving.`,
  (v,l,c) => `${v} in ${l} is a ${c} experience that deserves every positive review it receives. The quality is genuinely impressive, the atmosphere is well-calibrated, and the service is warm and professional. It checks every important box and then adds a few more. A clear standout in a competitive local scene.`,
  (v,l,c) => `Rarely do I leave a ${c} feeling as satisfied as I did after visiting ${v} in ${l}. The visit exceeded expectations in ways both large and small. The atmosphere, the service, the overall quality — all landed above the mark. It's the kind of experience that recalibrates your standards and makes you hungry to return.`,
  (v,l,c) => `${v} has that indefinable quality that separates great ${c} venues from merely good ones. Located in ${l}, it delivers an experience defined by care, quality, and consistency. The team here understands hospitality in its truest sense — making guests feel at home while delivering something genuinely special. An outstanding venue.`,
  (v,l,c) => `My visit to ${v} in ${l} was a pleasant reminder that exceptional ${c} experiences still exist. The standard here is genuinely high — not in a pretentious way, but in a way that reflects real care for the guest. Every detail was considered and every interaction was pleasant. A completely satisfying experience.`,
  (v,l,c) => `${v} ranks among the best ${c} spots I've visited in ${l}. The combination of thoughtful design, high-quality service, and consistent execution puts it in a category of its own. Whether you're a first-timer or a regular, the experience is reliably excellent. I continue to recommend it to anyone who will listen.`,
  (v,l,c) => `Visiting ${v} is one of the highlights of being in ${l}. This ${c} has found the perfect tone — welcoming but refined, energetic but composed. It never feels like it's trying too hard, which is perhaps the highest compliment. The quality is there quietly, doing its work, letting the experience speak for itself.`,
  (v,l,c) => `${v} achieves something genuinely difficult: it's a ${c} in ${l} that feels both accessible and aspirational. You can bring anyone here and they'll be impressed, whether they're a connoisseur or a casual visitor. That kind of broad appeal, maintained without compromise, is a significant achievement.`,
  (v,l,c) => `I walked into ${v} in ${l} with moderate expectations and walked out a convert. This ${c} exceeded every benchmark I had in mind. The quality of the experience was immediately evident, and it only improved as the visit progressed. By the end, I was already scheming my return. That says it all, really.`,
  (v,l,c) => `${v} represents the best of what ${l}'s ${c} scene has to offer. There's a generosity to the experience — in the space, in the service, in the quality — that feels rare and deeply appreciated. It's not the cheapest option, but the value is undeniable. Every dollar spent here feels like money well invested.`,
  (v,l,c) => `I've tested many ${c} spots in ${l} over the years, and ${v} sits consistently near the top of my personal ranking. The place has an identity that feels authentic and evolved rather than imposed. The result is an atmosphere that's genuinely distinct. Paired with high-quality service, it makes for a memorable visit every time.`,
  (v,l,c) => `${v} in ${l} does justice to what a great ${c} should be. The experience is thorough and considered — you feel the attention behind it. The staff understand that true hospitality is about anticipating needs, not just responding to them. That philosophy shows in every aspect of the visit. An excellent place.`,
  (v,l,c) => `Finding a ${c} in ${l} that delivers this consistently is genuinely exciting. ${v} has what so many venues aspire to but few achieve: a seamless experience driven by real quality and genuine care. From the space itself to the people who run it, everything works together beautifully. My highest recommendation.`,
  (v,l,c) => `${v} earns its place as a must-visit ${c} in ${l}. The experience is complete — nothing is underdeveloped, nothing is exaggerated. You get exactly what the place promises, delivered at a level that impresses without fail. If you haven't been, you're missing out on one of the genuinely good spots the city has to offer.`,
  (v,l,c) => `There's a precision to ${v} that I find compelling. This ${c} in ${l} operates with the kind of quiet confidence that comes from knowing exactly what it wants to be. No excess, no shortcuts. Just a clear, well-executed vision realized at a consistently high standard. I am a committed regular and fully intend to remain one.`,
  (v,l,c) => `${v} has cemented itself as my go-to ${c} recommendation for visitors to ${l}. It captures everything you'd want to show off about the city's hospitality — quality, atmosphere, service, and that indefinable sense of being somewhere genuinely worthwhile. Several people I've sent here have come back to thank me. That's the test.`,
  (v,l,c) => `Long after my visit to ${v} in ${l}, I found myself still thinking about it. That's the mark of a truly excellent ${c} experience. The quality lingers, as does the sense of having been somewhere that takes its craft seriously. I'll be back, and I'll be bringing people with me. Highly, sincerely recommended.`,
  (v,l,c) => `${v} in ${l} deserves every bit of its reputation. This ${c} brings genuine heart to everything it does, and the guests feel that. There's nothing hollow about the experience — it's real, considered, and consistently excellent. A place that continues to exceed expectations, visit after visit.`,
  (v,l,c) => `Visiting ${v} is always a good decision. This ${c} in ${l} has refined its offering to near perfection — not flashy, just very, very good. The environment is comfortable, the service is warm and efficient, and the quality gives you no reason to complain. Exactly the kind of reliable excellence that keeps a place thriving.`,
  (v,l,c) => `${v} has a personality that's entirely its own. This ${c} in ${l} doesn't try to be everything to everyone — it knows what it is and it executes brilliantly. That clarity of identity translates into a guest experience that's coherent, satisfying, and memorable. A place I'm glad exists and even gladder to frequent.`,
  (v,l,c) => `What I appreciate most about ${v} is the consistency. This ${c} in ${l} delivers the same high standard every single time, which is harder to achieve than most people realize. There's a real professionalism here, underpinned by genuine enthusiasm. The combination makes for an experience that's hard to fault and easy to love.`,
  (v,l,c) => `${v} is the best argument for visiting ${l} that I can think of. This ${c} is everything you'd hope for: atmosphere, service, quality, and that indefinable sense of somewhere that really cares. I've been many times and I'll go many more. Recommending it feels less like sharing a tip and more like sharing a treasure.`,
  (v,l,c) => `Left ${v} in ${l} feeling genuinely content. This ${c} delivers a complete experience — from the moment you arrive to the moment you leave, everything is handled with care and executed with skill. It occupies a rare space in the local scene: the place you default to when only the best will do.`,
  (v,l,c) => `${v} in ${l} is the kind of ${c} that earns its place as a local institution. The longevity here isn't accidental — it's the result of sustained commitment to quality and a genuine understanding of what makes a guest experience exceptional. Every visit reinforces why this place has such a devoted following.`,
  (v,l,c) => `A beautifully executed ${c} experience at ${v} in ${l}. The whole visit felt like it had been choreographed for satisfaction — each element landing exactly as it should. Service was warm, the atmosphere was right, and the quality spoke clearly for itself. I came with modest expectations and left thoroughly impressed.`,
  (v,l,c) => `${v} is the answer to the question of where to go in ${l} for a dependably excellent ${c} experience. It doesn't surprise you with unexpected twists — it reliably delivers the highest quality in every area that matters. That dependability is its own kind of excellence, and one that I deeply appreciate.`,
  (v,l,c) => `There are places you visit once and forget, and then there are places like ${v}. This ${c} in ${l} creates the kind of impression that stays with you. The quality is real, the ambiance is thoughtfully crafted, and the experience is seamlessly satisfying. A place worth seeking out and, once found, worth returning to.`,
  (v,l,c) => `Took a spontaneous detour to ${v} in ${l} and ended up spending far more time there than planned — happily so. This ${c} has an atmosphere that makes you want to stay. The quality matched the ambiance perfectly. Sometimes the best discoveries are the unplanned ones, and this was certainly that.`,
  (v,l,c) => `${v} occupies a special place in my mental map of ${l}. This ${c} is where I go when I want to treat myself without feeling excessive about it. The quality justifies the visit, the atmosphere makes you feel special, and the service treats you like you belong. A genuinely balanced and excellent experience.`,
  (v,l,c) => `Every detail at ${v} tells you that the people behind this ${c} in ${l} genuinely care. That care translates directly into a guest experience that's warm, high-quality, and consistently satisfying. It's not trying to be the most talked-about place in the city — it's just trying to be excellent, and it succeeds fully.`,
  (v,l,c) => `${v} in ${l} is the answer whenever someone asks me for a solid ${c} recommendation. It never lets you down, never phones it in, and never loses sight of what makes a guest experience worth having. A place of genuine quality run by people who understand that excellence is a practice, not a status.`,
  (v,l,c) => `My latest visit to ${v} reminded me why this ${c} in ${l} keeps a special place on my go-to list. There's a refinement here that isn't showy — it expresses itself through care and quality rather than spectacle. The experience is grounded and excellent. The kind of place that quietly accumulates your loyalty.`,
  (v,l,c) => `${v} delivers a ${c} experience in ${l} that rewards you for seeking it out. The space feels considered, the service feels genuine, and the overall quality of the experience feels earned rather than manufactured. You leave satisfied in a complete, unhurried way. That's the highest compliment I can offer any venue.`,
  (v,l,c) => `The consistency of ${v} as a ${c} in ${l} is its most impressive quality. I've been in varying moods, at varying times, and the experience has matched or exceeded expectations every single time. That reliable excellence is rare and valuable. A cornerstone of the local hospitality scene and fully deserving of its reputation.`,
  (v,l,c) => `${v} in ${l} hits that elusive sweet spot for a ${c}: welcoming but refined, busy but never chaotic, quality-conscious but not intimidating. The overall experience is polished and easy, which is harder to achieve than it looks. I've never had a bad visit and I don't expect that to change. Genuinely excellent.`,
  (v,l,c) => `Visited ${v} on a recommendation and immediately understood what all the enthusiasm was about. This ${c} in ${l} has an identity that's hard to pin down but impossible to miss — there's simply something right about the whole place. Quality was exceptional, service was warm, atmosphere was exactly what you'd hope for.`,
  (v,l,c) => `${v} in ${l} is a ${c} that takes what it does seriously, and the results reflect that seriousness. Nothing here is accidental or approximated — every element has been thought through and refined. The experience is immaculately executed and consistently impressive. Exactly the kind of place that defines a city's hospitality scene.`,
  (v,l,c) => `There's no ceremony needed to enjoy ${v}. This ${c} in ${l} has that wonderful quality of being excellent without making you work for it. The experience unfolds naturally and satisfyingly. You get the sense that a lot of thought and care has gone into making things feel easy, which is the best kind of effort.`,
  (v,l,c) => `${v} continues to set the standard for what a ${c} in ${l} should aspire to be. The atmosphere is carefully cultivated, the service is genuinely attentive, and the overall quality of the experience is consistently impressive. A visit here doesn't just satisfy — it reminds you what genuinely excellent hospitality feels like.`,
  (v,l,c) => `Took a first-time visitor to ${l} straight to ${v} and watched their reaction — that told me everything I needed to know. This ${c} makes an immediate and lasting impression. Quality is evident across every aspect of the experience. It represents exactly what ${l} has to offer at its very best.`,
  (v,l,c) => `${v} is a ${c} in ${l} that has mastered the balance between comfort and excellence. It never feels clinical or cold — it feels like a place that genuinely enjoys hosting you. That warmth, combined with consistent high quality, creates an experience that's not just satisfying but genuinely joyful. A rare and wonderful place.`,
  (v,l,c) => `Returning to ${v} after some time away, I was pleased to find it exactly as I remembered — excellent. This ${c} in ${l} has maintained its standards beautifully. The consistency over time is a real testament to how the place is run. Nothing fades, nothing slips. Just the same high-quality experience, reliably delivered.`,
  (v,l,c) => `${v} is my personal benchmark for what a ${c} in ${l} should look and feel like. From the moment you arrive, the experience is calibrated correctly — not overly formal, not too casual, exactly right. Quality is never in question, service never falters. If every venue operated at this level, hospitality would be in very good shape indeed.`
];

// ─── MENU ITEMS PER CATEGORY ─────────────────────────────────────────────────
const menuItems = {
  "Venue": [
    {name:"Event Space Rental",price:250.00},{name:"AV Equipment Package",price:120.00},
    {name:"Catering Per Head",price:38.00},{name:"Security Staff (4hr)",price:150.00},
    {name:"Floral Arrangement",price:180.00},{name:"Parking Pass",price:15.00}
  ],
  "Cafe": [
    {name:"Flat White",price:6.50},{name:"Avocado Toast",price:14.00},
    {name:"Croissant",price:4.50},{name:"Eggs Benedict",price:16.00},
    {name:"Cold Brew",price:7.00},{name:"Granola Bowl",price:12.00}
  ],
  "Restaurant": [
    {name:"Grilled Sea Bass",price:34.00},{name:"Beef Tenderloin",price:45.00},
    {name:"Truffle Risotto",price:28.00},{name:"Caesar Salad",price:14.00},
    {name:"Lamb Rack",price:52.00},{name:"Lobster Bisque",price:22.00}
  ],
  "Hotel": [
    {name:"Room Service (Dinner)",price:48.00},{name:"Mini Bar Refresh",price:28.00},
    {name:"Spa Treatment",price:95.00},{name:"Laundry Service",price:18.00},
    {name:"Airport Transfer",price:65.00},{name:"Breakfast Buffet",price:32.00}
  ],
  "Spa": [
    {name:"Swedish Massage (60min)",price:95.00},{name:"Deep Tissue Massage",price:110.00},
    {name:"Facial Treatment",price:85.00},{name:"Body Scrub",price:75.00},
    {name:"Hot Stone Therapy",price:120.00},{name:"Aromatherapy",price:90.00}
  ],
  "Gym": [
    {name:"Day Pass",price:25.00},{name:"Personal Training (1hr)",price:65.00},
    {name:"Group Class",price:20.00},{name:"Locker Rental",price:5.00},
    {name:"Protein Shake",price:8.50},{name:"Towel Service",price:3.00}
  ],
  "Bar / Lounge Bar": [
    {name:"Old Fashioned",price:16.00},{name:"Aperol Spritz",price:14.00},
    {name:"Craft IPA",price:10.00},{name:"Cheese Board",price:24.00},
    {name:"Negroni",price:15.00},{name:"Truffle Fries",price:13.00}
  ],
  "Food Court": [
    {name:"Rice Bowl",price:9.50},{name:"Noodle Soup",price:8.50},
    {name:"Grilled Chicken Set",price:11.00},{name:"Fresh Juice",price:5.50},
    {name:"Fried Snack Platter",price:7.50},{name:"Dessert Cup",price:6.00}
  ],
  "Fast Food": [
    {name:"Classic Burger",price:9.50},{name:"Crispy Fries (L)",price:4.00},
    {name:"Chicken Sandwich",price:10.50},{name:"Onion Rings",price:4.50},
    {name:"Milkshake",price:6.50},{name:"Chicken Nuggets x6",price:7.00}
  ],
  "Park / Culture Center": [
    {name:"Park Entry",price:12.00},{name:"Guided Tour",price:18.00},
    {name:"Bike Rental (2hr)",price:16.00},{name:"Audio Guide",price:8.00},
    {name:"Souvenir Item",price:22.00},{name:"Refreshment Pack",price:9.00}
  ],
  "Beauty Salon": [
    {name:"Haircut & Styling",price:55.00},{name:"Hair Coloring",price:95.00},
    {name:"Manicure & Pedicure",price:48.00},{name:"Facial Treatment",price:72.00},
    {name:"Eyebrow Threading",price:18.00},{name:"Lash Extension",price:85.00}
  ],
  "Bakery / Pastry": [
    {name:"Pain au Chocolat",price:4.50},{name:"Lemon Tart",price:7.00},
    {name:"Sourdough Loaf",price:9.00},{name:"Mille-Feuille",price:8.50},
    {name:"Almond Croissant",price:5.00},{name:"Éclair",price:6.50}
  ],
  "Club": [
    {name:"Entry + 1 Drink",price:25.00},{name:"Bottle Service (Table)",price:180.00},
    {name:"Premium Cocktail",price:18.00},{name:"VIP Wristband",price:45.00},
    {name:"Shots x3",price:22.00},{name:"Reserved Booth",price:120.00}
  ]
};

const defaultItems = [
  {name:"Service",price:25.00},{name:"Add-on",price:18.00},
  {name:"Extra",price:12.00},{name:"Package",price:45.00},
  {name:"Item",price:30.00},{name:"Premium Option",price:55.00}
];

function rand(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
function randInt(a,b) { return Math.floor(Math.random()*(b-a+1))+a; }
function shuffle(arr) { return [...arr].sort(()=>Math.random()-0.5); }
function stars(n) { return '★'.repeat(n) + '☆'.repeat(5-n); }

function selectCat(el, value) {
  document.querySelectorAll('.cat-chip').forEach(b => b.classList.remove('selected'));
  el.classList.add('selected');
  document.getElementById('venueCategory').value = value;
}

function generate() {
  const name = document.getElementById('venueName').value.trim();
  const loc = document.getElementById('venueLocation').value.trim();
  const cat = document.getElementById('venueCategory').value;

  if (!name || !loc) {
    alert('Please enter a venue name and location.');
    return;
  }
  if (!cat) {
    alert('Please select a venue category.');
    return;
  }

  document.getElementById('output').classList.add('show');
  document.getElementById('reviewOutput').innerHTML = '';
  document.getElementById('receiptOutput').innerHTML = '';

  if (currentMode === 'review') {
    generateReview(name, loc, cat);
  } else {
    generateReceipt(name, loc, cat);
  }

  document.getElementById('output').scrollIntoView({behavior:'smooth', block:'start'});
}

function generateReview(name, loc, cat) {
  const idx = randInt(0, reviewTemplates.length - 1);
  const text = reviewTemplates[idx](name, loc, cat);
  const rating = randInt(4, 5);
  const reviewerNames = ['James H.','Sofia M.','Luca T.','Priya N.','Ben K.','Amara D.','Oliver W.','Mei L.','Carlos R.','Hannah S.'];
  const reviewer = rand(reviewerNames);
  const months = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
  const now = new Date();
  const dateStr = `${months[now.getMonth()]} ${now.getFullYear()}`;

  document.getElementById('reviewOutput').innerHTML = `
    <div class="review-card">
      <div class="template-badge">Template #${String(idx+1).padStart(3,'0')} of 100</div>
      <div class="review-meta">
        <div>
          <div class="review-venue-name">${name}</div>
          <div class="review-category">${cat}</div>
        </div>
        <div class="review-stars">${stars(rating)}</div>
      </div>
      <p class="review-text">${text}</p>
      <div class="review-footer">
        <span>${reviewer} · ${loc}</span>
        <span>${dateStr}</span>
      </div>
    </div>
    <div class="action-row">
      <button class="action-btn" onclick="copyReview()">Copy Review</button>
      <button class="action-btn" onclick="generate()">Regenerate</button>
    </div>
  `;
  window._lastReview = text;
}

function copyReview() {
  if (window._lastReview) {
    navigator.clipboard.writeText(window._lastReview).then(()=>{
      const btn = document.querySelector('.action-btn');
      const orig = btn.textContent;
      btn.textContent = '✓ Copied!';
      setTimeout(()=>btn.textContent=orig, 2000);
    });
  }
}

function generateReceipt(name, loc, cat) {
  const dateVal = document.getElementById('receiptDate').value;
  const hr = document.getElementById('timeHour').value;
  const min = document.getElementById('timeMin').value;
  const ampm = document.getElementById('timeAmPm').value;
  const numItems = parseInt(document.getElementById('numItems').value);
  const payment = document.getElementById('paymentMethod').value;

  const dateObj = dateVal ? new Date(dateVal + 'T12:00:00') : new Date();
  const months = ['January','February','March','April','May','June','July','August','September','October','November','December'];
  const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
  const dateFormatted = `${days[dateObj.getDay()]}, ${months[dateObj.getMonth()]} ${dateObj.getDate()}, ${dateObj.getFullYear()}`;
  const timeFormatted = `${String(hr).padStart(2,'0')}:${String(min).padStart(2,'0')} ${ampm}`;

  const pool = menuItems[cat] || defaultItems;
  const selectedItems = shuffle(pool).slice(0, numItems);

  // Add qty variance
  const orderLines = selectedItems.map(item => {
    const qty = item.price < 15 ? randInt(1,3) : 1;
    return { name: item.name, price: item.price, qty, total: Math.round(item.price * qty * 100)/100 };
  });

  const subtotal = orderLines.reduce((s,i)=>s+i.total,0);
  const taxRate = 0.08;
  const serviceCharge = parseFloat((subtotal * 0.10).toFixed(2));
  const tax = parseFloat((subtotal * taxRate).toFixed(2));
  const total = parseFloat((subtotal + serviceCharge + tax).toFixed(2));

  const barcodeNum = Math.random().toString(36).substr(2,12).toUpperCase();
  const receiptId = 'RCP-' + Date.now().toString().slice(-8);

  document.getElementById('receiptOutput').innerHTML = `
    <div class="receipt-wrap">
      <div class="receipt">
        <div class="receipt-top-edge"></div>
        <div class="receipt-body">
          <div class="receipt-header">
            <div class="receipt-logo">${name}</div>
            <div class="receipt-venue">${cat}</div>
            <div class="receipt-location">${loc}</div>
            <div class="receipt-datetime">${dateFormatted}<br>${timeFormatted}</div>
            <div class="receipt-datetime" style="margin-top:4px;font-size:9px;color:#aaa">${receiptId}</div>
          </div>

          ${orderLines.map(i=>`
            <div class="receipt-line">
              <span class="item">${i.qty > 1 ? i.qty+'× ':''} ${i.name}</span>
              <span class="dots"></span>
              <span class="price">$${i.total.toFixed(2)}</span>
            </div>
          `).join('')}

          <hr class="receipt-divider">

          <div class="receipt-total-line">
            <span>Subtotal</span><span>$${subtotal.toFixed(2)}</span>
          </div>
          <div class="receipt-total-line">
            <span>Service (10%)</span><span>$${serviceCharge.toFixed(2)}</span>
          </div>
          <div class="receipt-total-line">
            <span>Tax (8%)</span><span>$${tax.toFixed(2)}</span>
          </div>
          <div class="receipt-grand">
            <span>TOTAL</span><span>$${total.toFixed(2)}</span>
          </div>

          <div class="receipt-payment">
            Payment: ${payment}<br>
            ${payment.includes('Cash') ? `Cash Tendered: $${(Math.ceil(total/10)*10).toFixed(2)}<br>Change: $${((Math.ceil(total/10)*10)-total).toFixed(2)}` : 'Status: APPROVED ✓'}
          </div>

          <div class="receipt-barcode">
            <svg id="barcodeSvg"></svg>
            <div class="receipt-barcode-num">${barcodeNum}</div>
          </div>

          <div class="receipt-footer-text">
            Thank you for visiting ${name}!<br>
            Please retain this receipt for your records.<br>
            All sales are final. No refunds on services.
          </div>
        </div>
        <div class="receipt-bottom-edge"></div>
      </div>
    </div>
    <div class="action-row">
      <button class="action-btn" onclick="window.print()">Print Receipt</button>
      <button class="action-btn" onclick="generate()">Regenerate</button>
    </div>
  `;

  // Render barcode
  setTimeout(() => {
    try {
      JsBarcode("#barcodeSvg", barcodeNum, {
        format: "CODE128",
        width: 1.5,
        height: 45,
        displayValue: false,
        background: "transparent",
        lineColor: "#222"
      });
    } catch(e) { console.log('Barcode error:', e); }
  }, 50);
}
</script>
</body>
</html>
