---
layout: page
title: Set by Set
permalink: /
---

<!-- Set by Set holiday offer, December 2026 -->
<aside id="sbs-holiday" class="sbs-block" aria-labelledby="sbs-holiday-title" hidden>
  <div class="sbs-label">Holiday sale &nbsp; / &nbsp; December 20–27</div>
  <h2 id="sbs-holiday-title">Get Pro for life.</h2>
  <p>Pay once for next-set targets, recovery-based rest and progress charts. No subscription required.</p>
  <p class="sbs-price"><strong>US$49.99</strong> &nbsp; <s>US$69.99</s> &nbsp; · &nbsp; Save US$20 in the US. Local prices vary.</p>
  <div class="sbs-actions"><a href="https://apps.apple.com/app/apple-store/id6780252393?pt=126476627&amp;ct=christmas_2026&amp;mt=8">Get Set by Set on the App Store</a></div>
  <p class="sbs-note">In the app, open Pro and select <strong>Lifetime</strong>. Wait until you see the discounted price before tapping <strong>Buy Lifetime</strong>. The free trial is for Yearly.</p>
</aside>
<style>
#sbs-holiday{background:radial-gradient(ellipse at top right,#163c79,transparent 70%),#0b101a;border-top:4px solid #2f7df7;margin-bottom:18px}
#sbs-holiday[hidden]{display:none}
#sbs-holiday .sbs-price{margin:16px 0 20px;font-size:14px}
#sbs-holiday .sbs-price strong{color:white;font-size:22px}
#sbs-holiday .sbs-actions a{background:#145cc9;color:white}
#sbs-holiday .sbs-note{font-size:14px;color:#dbeafe}
</style>
<script>
(function () {
  const banner = document.getElementById('sbs-holiday');
  function refreshOffer() {
    const now = new Date();
    banner.hidden = now < new Date(2026, 11, 20) || now >= new Date(2026, 11, 28)
      || new URLSearchParams(window.location.search).get('ct') === 'newyear_2027';
  }
  refreshOffer();
  window.addEventListener('pageshow', refreshOffer);
  document.addEventListener('visibilitychange', refreshOffer);
  if (!banner.hidden) window.setInterval(refreshOffer, 60000);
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
  <p class="sbs-note">New to the app? Install it, come back here and open the plan. Tap <strong>Add to My Plans</strong> to save it. Free includes up to three saved plans.</p>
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

Set by Set is an iPhone and Apple Watch strength-training app that helps lifters build single-week or multi-phase workout plans, log sets and effort with auto-saved drafts, track weekly volume on a 3D muscle figure, share or rate community plans, compete with friends on consistency and effort, and receive adaptive coaching. Its core planner and workout tools work without an account; optional iCloud, Apple Health, Apple Watch, Bluetooth heart-rate, and social features remain under the user's control.

## Get Help

For support, privacy questions, or account/provider connection help, email [bobbykiaie@gmail.com](mailto:bobbykiaie@gmail.com).

When contacting support, describe what you were doing and include your iPhone model and iOS version. Do not send HealthKit records, Google access tokens, passwords, or other sensitive health information.

## Common Questions

### Is an account required?

No. Set by Set's core planner, exercise library, workout logging, auto-saved drafts, and progress features work without a Set by Set account. Optional Sign in with Apple accounts unlock cloud-synced profile sharing, plan publishing and ratings, and free friend competitions.

### How do friend competitions protect my privacy?

Competitions upload only qualifying workout counts, session duration, set counts, and personal-record flags needed for leaderboard points. Heart rate, cardio-response metrics, Apple Health data, bodyweight, raw weights/reps, and private workout notes are never uploaded.

### How do I manage health connections?

Open Set by Set, tap the gear on **Today** to open Settings, then choose **Health connections**. Apple Health is optional, and you can change its access in iOS Settings or the Health app.

### How do I connect Apple Watch or a Bluetooth heart-rate sensor?

Start a workout and open the heart-rate menu. Apple Watch tracking can be enabled or disabled there. To use a compatible Bluetooth Heart Rate Service sensor, start a scan and choose the nearby device. Live samples and saved cardio-response insights stay on your device.

### How do I remove my data?

Delete individual routines and workouts in Set by Set, disconnect optional providers, or delete the app to remove its local data. With iCloud sync on, your plans, custom exercises, exercise-library edits and a copy of your workout history (exercises, sets, reps, weights, effort ratings and notes) are kept in your private iCloud account and managed through Apple's iCloud controls. Heart-rate information is left out of that copy and stays on your iPhone.

## Policies

- [Privacy Policy](privacy)
- [Terms of Use](terms)
