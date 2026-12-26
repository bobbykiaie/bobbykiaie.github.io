---
layout: page
title: Set by Set
permalink: /
---

<!-- Set by Set holiday offer, December 2026 -->
<aside id="sbs-holiday" class="sbs-block" aria-labelledby="sbs-holiday-title" hidden>
  <div class="sbs-label">Holiday sale &nbsp; · &nbsp; Through Dec 27</div>
  <h2 id="sbs-holiday-title">Save on Pro Yearly</h2>
  <div id="sbs-year">
    <p class="sbs-rate"><strong>US$19.99</strong> for your first year</p>
    <p>Eligible new subscribers start with a 14-day free trial. Renews at US$29.99 a year.</p>
    <div class="sbs-actions"><a href="https://apps.apple.com/redeem?ctx=offercodes&amp;id=6780252393&amp;code=SBSYEAR26">Redeem Yearly on the App Store</a></div>
  </div>
  <div class="sbs-option" id="sbs-month">
    <p><strong>Monthly</strong> · US$2.99 for your first month<br>Renews at US$4.99 a month.</p>
    <a href="https://apps.apple.com/redeem?ctx=offercodes&amp;id=6780252393&amp;code=SBSMONTH26">Redeem Monthly →</a>
  </div>
  <div class="sbs-option" id="sbs-life">
    <p><strong>Lifetime</strong> · US$49.99 once <s>US$69.99</s><br>Open Pro in the app and select Lifetime.</p>
    <a href="https://apps.apple.com/app/apple-store/id6780252393?pt=126476627&amp;ct=christmas_2026&amp;mt=8">Get Set by Set →</a>
  </div>
  <p class="sbs-note" id="sbs-terms">Subscription offers are for new subscribers and those whose plans have expired. Redeem above before subscribing. Plans renew automatically unless canceled. Redeem by Dec 27 at 11:59 p.m. Pacific while codes last.</p>
  <p class="sbs-note">US prices shown. Confirm your local offer and eligibility with Apple before purchase.</p>
</aside>
<style>
#sbs-holiday{background:radial-gradient(ellipse at top right,#163c79,transparent 69%),#0b101a;border-top:4px solid #2f7df7;margin-bottom:18px}
#sbs-holiday[hidden],#sbs-holiday [hidden]{display:none}
#sbs-holiday h2{color:white}
#sbs-holiday strong{color:white}
#sbs-holiday .sbs-rate{margin:0 0 5px}
#sbs-holiday .sbs-rate strong{font-size:26px;letter-spacing:-.03em}
#sbs-holiday a{color:#abd2ff;font-weight:650}
#sbs-holiday .sbs-actions a{background:#165ccc;color:white;margin-top:18px}
#sbs-holiday .sbs-option{display:flex;align-items:center;flex-wrap:wrap;column-gap:12px;border-top:1px solid #48607d;margin-top:16px;padding-top:15px}
#sbs-holiday .sbs-option p{flex:1 1 290px}
#sbs-holiday .sbs-option a{display:flex;align-items:center;min-height:44px;font-size:15px}
#sbs-holiday .sbs-note{font-size:14px;color:#dbeafe;margin-top:10px}
</style>
<script>
(function () {
  const el = id => document.getElementById('sbs-' + id);
  const isPlan = new URLSearchParams(window.location.search).get('ct') === 'newyear_2027';
  function refreshOffer() {
    const now = new Date();
    const plans = now >= new Date('2026-12-20T08:00:00Z') && now < new Date('2026-12-28T08:00:00Z');
    const life = now >= new Date(2026, 11, 20) && now < new Date(2026, 11, 28);
    el('holiday').hidden = isPlan || !(plans || life);
    el('year').hidden = el('month').hidden = el('terms').hidden = !plans;
    el('life').hidden = !life;
    el('holiday-title').textContent = plans ? 'Save on Pro Yearly' : 'Save on Pro Lifetime';
  }
  refreshOffer();
  window.addEventListener('pageshow', refreshOffer);
  document.addEventListener('visibilitychange', refreshOffer);
  if (!el('holiday').hidden) window.setInterval(refreshOffer, 15000);
})();
</script>
<!-- End Set by Set holiday offer -->

<section class="sbs-block" aria-labelledby="block-title">
  <div class="sbs-label">Strength training &nbsp; / &nbsp; 4 days a week</div>
  <h2 id="block-title">Build your 12-week block</h2>
  <p>Start with a free upper/lower plan. Build a base, work toward heavier sets, then finish with a lighter recovery week.</p>
  <div class="sbs-phases" aria-label="Plan phases">
    <div>Base<span>Weeks 1–4</span></div>
    <div>Strength<span>Weeks 5–8</span></div>
    <div>Peak<span>Weeks 9–11</span></div>
    <div>Deload<span>Week 12</span></div>
  </div>
  <div class="sbs-actions">
    <a href="https://set-by-set-ai-gateway.set-by-set.workers.dev/p/ul4-12w1">Open the 12-week plan</a>
    <a id="sbs-store" href="https://apps.apple.com/app/apple-store/id6780252393?pt=126476627&amp;ct=website_main&amp;mt=8">Get Set by Set on the App Store</a>
    <script>
      // Keep the plan link intact and tag only downloads from the New Year landing URL.
      if (new URLSearchParams(window.location.search).get('ct') === 'newyear_2027') {
        const store = document.getElementById('sbs-store');
        const destination = new URL(store.href);
        destination.searchParams.set('ct', 'newyear_2027');
        store.href = destination.href;
      }
    </script>
  </div>
  <p class="sbs-note">New to the app? Install it, come back here and open the plan. Tap <strong>Add to my plans</strong> to save it. Free includes up to three saved plans.</p>
</section>
<style>
.sbs-block{font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue",sans-serif;background:#0b1e3d;color:white;border-radius:22px;padding:clamp(20px,4vw,32px);margin:0 0 28px;text-align:left}
.sbs-block .sbs-label{color:#a5cbff;letter-spacing:.08em;text-transform:uppercase;font-size:11px;font-weight:650}
.sbs-block h2{font-weight:700;font-size:clamp(29px,5vw,39px);letter-spacing:-.035em;line-height:1.08;margin:12px 0}
.sbs-block p{color:#e3eeff;line-height:1.45;font-size:16px;margin:0}
.sbs-phases{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:8px;margin:24px 0}
.sbs-phases div{border-top:4px solid #97c6ff;padding-top:8px;font-size:15px;font-weight:600}
.sbs-phases div:nth-child(2){border-color:#639fff}.sbs-phases div:nth-child(3){border-color:#2f7df7}.sbs-phases div:last-child{border-color:#59d8b1}
.sbs-phases span{display:block;color:#ceddf4;font-size:13px;font-weight:400}
.sbs-actions{display:flex;flex-wrap:wrap;gap:10px}
.sbs-actions a,.sbs-actions a:visited{display:flex;flex:1 1 205px;align-items:center;justify-content:center;min-height:48px;padding:0 12px;border-radius:13px;background:#fff;color:#0c3778;font-size:15px;line-height:1.3;font-weight:650;text-align:center;text-decoration:none}
.sbs-actions a+a,.sbs-actions a+a:visited{color:white;background:#213c65}
.sbs-actions a:hover{text-decoration:underline}.sbs-actions a:focus-visible{outline:3px solid #70e2c6;outline-offset:3px}
.sbs-block .sbs-note{margin-top:14px;font-size:14px;color:#d6e6ff}
@media(max-width:440px){.sbs-phases{grid-template-columns:1fr 1fr;row-gap:15px}}
</style>

## About Set by Set

Set by Set is a workout journal and lifting tracker for iPhone and Apple Watch. You log your sets, reps and weights, see the muscles you trained in 3D, and follow a plan you built, imported or asked Coach for. You can use it without an account and without ads. iCloud, Apple Health, Apple Watch, Bluetooth heart rate and challenges with friends are there if you want them.

## Get Help

For support, privacy questions, or account/provider connection help, email [bobbykiaie@gmail.com](mailto:bobbykiaie@gmail.com).

When contacting support, describe what you were doing and include your iPhone model and iOS version. Do not send HealthKit records, Google access tokens, passwords, or other sensitive health information.

## Common Questions

### What is free, and what is Pro?

Logging is free: every set, your full history, a 3D map of the muscles in each workout, the Apple Watch app, live heart rate, up to three plans of your own, and challenges with friends. Pro adds the coaching: a target for every set, plans built by Coach, changing a workout by asking, charts for each lift and a weekly muscle map.

### How much is Pro?

In the US it is $4.99 a month, $29.99 a year or $69.99 once for Lifetime, unless a sale is shown at the top of this page. New subscribers can try the yearly plan free for 14 days. The App Store shows the price in your country before you buy.

### Can it tell me what to lift next?

Yes, with Pro. It looks at what you did last time. Say you aim for three sets of 8 to 10 reps and got 10, 10 and 9: it can suggest one more rep at the same weight, and more weight once every set reaches 10. You decide whether to follow it.

### Does it work on iPhone Duo?

Yes. Stand it half-folded on a bench during a workout and Focus view opens by itself, with your set, then the rest countdown, on the upper half and reps, weight and Log set on the lower. Closed, tap Focus and the outer display shows one set at a time. Open, the log sits beside the muscles you have trained in that session. Focus view works on every iPhone, too.

### Does it work with Apple Watch?

Yes, and the Watch app is free. Log sets from your wrist and see your heart rate. From version 1.6, your Watch also taps your wrist when your rest is over, if heart rate is on.

### Is an account required?

No. Set by Set's core planner, exercise library, workout logging, auto-saved drafts, and progress features work without a Set by Set account. Optional Sign in with Apple accounts unlock cloud-synced profile sharing, plan publishing and ratings, and free friend competitions.

### How do friend competitions protect my privacy?

Other members see your name or handle and each workout's name, date, number of sets, records and points. Weights, reps, notes, heart rate, Apple Health data and bodyweight are never uploaded to a competition.

### How do I manage health connections?

Open Set by Set, tap the gear on **Today** to open Settings, then choose **Health connections**. Apple Health is optional, and you can change its access in iOS Settings or the Health app.

### How do I connect Apple Watch or a Bluetooth heart-rate sensor?

Start a workout and open the heart-rate menu. Apple Watch tracking can be enabled or disabled there. To use a compatible Bluetooth Heart Rate Service sensor, start a scan and choose the nearby device. Live samples stay on your device. With Advanced Coach on, short heart-rate results, such as how far your heart rate fell between sets, can be part of what is sent to Anthropic.

### How do I remove my data?

Delete individual routines and workouts in Set by Set, disconnect optional providers, or delete the app to remove its local data. With iCloud sync on, your plans, custom exercises, exercise-library edits and a copy of your workout history (exercises, sets, reps, weights, effort ratings and notes) are kept in your private iCloud account and managed through Apple's iCloud controls. Heart-rate information is left out of that copy and stays on your iPhone.

## Policies

- [Privacy Policy](privacy)
- [Terms of Use](terms)
