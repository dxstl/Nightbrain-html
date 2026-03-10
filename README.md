<!DOCTYPE html>

<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Night Brain — متتبع العادات</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;}
:root{
  --bg:#06070f;--surface:rgba(255,255,255,0.03);--border:rgba(255,255,255,0.07);
  --accent:#818cf8;--green:#34d399;--text:#e2e8f0;--muted:#475569;
  --font:'Cairo',sans-serif;
}
body{background:var(--bg);font-family:var(--font);color:var(--text);min-height:100vh;overflow-x:hidden;}

@keyframes fadeUp{from{opacity:0;transform:translateY(24px);}to{opacity:1;transform:translateY(0);}}
@keyframes fadeIn{from{opacity:0;}to{opacity:1;}}
@keyframes spin{to{transform:rotate(360deg);}}
@keyframes shimmer{0%{background-position:-200% center;}100%{background-position:200% center;}}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:0;}}
@keyframes twinkle{0%,100%{opacity:.15;}50%{opacity:.9;}}
@keyframes float{0%,100%{transform:translateY(0);}50%{transform:translateY(-10px);}}
@keyframes pulse{0%,100%{box-shadow:0 0 10px currentColor;}50%{box-shadow:0 0 22px currentColor;}}
@keyframes borderPulse{0%,100%{border-color:rgba(129,140,248,.3);}50%{border-color:rgba(129,140,248,.9);}}
@keyframes barFill{from{width:0;}}

.fade-up{animation:fadeUp .55s ease both;}
.fade-in{animation:fadeIn .35s ease both;}

/* ─── STARS ─── */
.star{position:fixed;border-radius:50%;animation:twinkle ease infinite;pointer-events:none;background:#818cf8;}

/* ─── GLOWS ─── */
.glow-tr{position:fixed;top:-15%;right:-8%;width:450px;height:450px;border-radius:50%;background:radial-gradient(circle,rgba(99,102,241,.1) 0%,transparent 70%);pointer-events:none;z-index:0;}
.glow-bl{position:fixed;bottom:-15%;left:-8%;width:380px;height:380px;border-radius:50%;background:radial-gradient(circle,rgba(52,211,153,.08) 0%,transparent 70%);pointer-events:none;z-index:0;}

/* ─── SCREENS ─── */
.screen{display:none;position:relative;z-index:1;padding:60px 16px 60px;min-height:100vh;align-items:flex-start;justify-content:center;}
.screen.active{display:flex;flex-direction:column;}
#screen-tracker{padding:16px 16px 60px;}

.inner{width:100%;max-width:460px;margin:0 auto;}
.inner-wide{width:100%;max-width:680px;margin:0 auto;}

/* ─── LOGO ─── */
.logo{display:flex;align-items:center;gap:10px;justify-content:center;}
.logo-orb{width:48px;height:48px;border-radius:50%;background:linear-gradient(135deg,#818cf8,#6366f1);display:flex;align-items:center;justify-content:center;font-size:24px;box-shadow:0 0 24px rgba(129,140,248,.6);animation:float 3s ease infinite;flex-shrink:0;}
.logo-text{line-height:1.1;}
.logo-name{font-weight:900;font-size:22px;color:#fff;letter-spacing:1px;}
.logo-sub{font-size:10px;color:#818cf8;letter-spacing:3px;}

/* ─── CARDS ─── */
.card{background:var(–surface);border:1px solid var(–border);border-radius:24px;padding:32px 28px;backdrop-filter:blur(12px);}

/* ─── INPUTS ─── */
.nb-input,.nb-select{width:100%;padding:14px 18px;border-radius:14px;background:rgba(255,255,255,.04);border:1.5px solid rgba(255,255,255,.1);color:#e2e8f0;font-family:var(–font);font-size:15px;outline:none;transition:border-color .25s,box-shadow .25s;}
.nb-input{direction:rtl;}
.nb-input:focus,.nb-select:focus{border-color:#818cf8;box-shadow:0 0 0 3px rgba(129,140,248,.15);}
.nb-input::placeholder{color:#334155;}
.nb-select{cursor:pointer;appearance:none;}
.nb-select option{background:#0f1117;}

/* ─── BUTTON ─── */
.nb-btn{width:100%;padding:15px;border-radius:14px;border:none;background:linear-gradient(135deg,#818cf8,#6366f1);color:#fff;font-family:var(–font);font-size:16px;font-weight:700;cursor:pointer;transition:all .2s;box-shadow:0 4px 24px rgba(129,140,248,.35);}
.nb-btn:hover{transform:translateY(-2px);box-shadow:0 8px 32px rgba(129,140,248,.5);}
.nb-btn:active{transform:translateY(0);}
.nb-btn:disabled{opacity:.5;cursor:not-allowed;transform:none;}

/* ─── OTP ─── */
.otp-wrap{display:flex;gap:8px;justify-content:center;direction:ltr;}
.otp-input{width:52px;height:60px;border-radius:14px;text-align:center;background:rgba(255,255,255,.05);border:2px solid rgba(255,255,255,.1);color:#fff;font-size:24px;font-weight:900;outline:none;transition:all .2s;font-family:var(–font);caret-color:#818cf8;}
.otp-input:focus{border-color:#818cf8;box-shadow:0 0 0 3px rgba(129,140,248,.2);background:rgba(129,140,248,.1);animation:borderPulse 1.5s ease infinite;}

/* ─── ERRORS ─── */
.error-box{padding:10px 14px;border-radius:12px;background:rgba(248,113,113,.1);border:1px solid rgba(248,113,113,.3);color:#f87171;font-size:13px;text-align:center;display:none;}
.error-box.show{display:block;}

/* ─── WEEK STRIP ─── */
.week-strip{display:flex;justify-content:center;gap:6px;}
.week-day{display:flex;flex-direction:column;align-items:center;gap:5px;}
.week-label{font-size:10px;color:#1e293b;}
.week-dot{width:30px;height:30px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;border:2px solid rgba(255,255,255,.06);background:rgba(255,255,255,.03);color:#1e293b;transition:all .3s;}
.week-dot.past{background:rgba(52,211,153,.15);border-color:rgba(52,211,153,.3);color:#34d399;}
.week-dot.today{background:linear-gradient(135deg,#818cf8,#6366f1);border-color:#818cf8;color:#fff;box-shadow:0 0 14px rgba(129,140,248,.5);}

/* ─── PROGRESS RING ─── */
.ring-wrap{position:relative;flex-shrink:0;}
.ring-wrap svg{transform:rotate(-90deg);}
.ring-label{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.ring-pct{font-size:24px;font-weight:900;color:#fff;}
.ring-sub{font-size:10px;color:#475569;}

/* ─── HABIT CARD ─── */
.habit-card{background:var(–surface);border:1px solid var(–border);border-radius:20px;padding:18px 20px;backdrop-filter:blur(8px);cursor:pointer;transition:all .3s cubic-bezier(.34,1.56,.64,1);}
.habit-card:hover{transform:translateY(-3px) scale(1.01);}
.habit-card.complete{background:rgba(52,211,153,.06);border-color:rgba(52,211,153,.25);}

.habit-icon{width:46px;height:46px;border-radius:13px;display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0;}
.habit-name{font-weight:700;font-size:14px;color:#e2e8f0;}
.habit-sub{font-size:11px;color:#475569;margin-top:2px;}
.habit-pct{font-size:17px;font-weight:900;min-width:48px;text-align:left;}

.progress-bar-bg{height:5px;border-radius:99px;background:rgba(255,255,255,.06);overflow:hidden;margin-bottom:12px;}
.progress-bar-fill{height:100%;border-radius:99px;transition:width .6s cubic-bezier(.34,1.56,.64,1);}

.ctrl-row{display:flex;gap:6px;align-items:center;}
.btn-ctrl{height:34px;border-radius:10px;border:1px solid rgba(255,255,255,.1);background:rgba(255,255,255,.04);color:#94a3b8;font-size:13px;font-weight:700;cursor:pointer;font-family:var(–font);transition:all .15s;padding:0 10px;}
.btn-ctrl:hover{transform:scale(1.1);background:rgba(255,255,255,.08);}
.btn-ctrl:active{transform:scale(.92);}
.btn-ctrl.pos{border-color:var(–hc,#818cf8);background:rgba(129,140,248,.12);color:var(–hc,#818cf8);}
.btn-ctrl.done{padding:0 14px;border:none;color:#fff;background:linear-gradient(135deg,var(–hc,#818cf8),rgba(129,140,248,.7));}

.bool-btn{width:100%;height:40px;border-radius:12px;border:1px solid rgba(255,255,255,.08);background:rgba(255,255,255,.04);color:#475569;font-size:13px;font-family:var(–font);cursor:pointer;transition:all .2s;}
.bool-btn.done{border-color:rgba(52,211,153,.35);background:rgba(52,211,153,.1);color:#34d399;}

.science-box{margin-top:12px;padding:12px 16px;border-radius:12px;animation:fadeIn .25s ease;}

/* ─── STATS ROW ─── */
.stats-row{display:flex;gap:14px;align-items:center;}
.stat-item{text-align:center;}
.stat-val{font-size:20px;font-weight:900;}
.stat-label{font-size:10px;color:#334155;}
.stat-divider{width:1px;background:rgba(255,255,255,.06);height:32px;}

/* ─── AGE IMPACT ─── */
.age-impact{background:rgba(129,140,248,.05);border:1px solid rgba(129,140,248,.15);border-radius:16px;padding:14px 18px;margin-bottom:20px;}

/* ─── PARTICLES ─── */
.particle{position:fixed;width:10px;height:10px;border-radius:50%;z-index:9999;animation:fall 2.5s ease-in forwards;pointer-events:none;}

/* ─── FOOTER ─── */
.nb-footer{text-align:center;margin-top:28px;padding-bottom:20px;}
.nb-footer p{font-size:12px;color:#1e293b;}
.nb-footer span{color:#818cf8;font-weight:700;}

/* ─── QUOTE BOX ─── */
.quote-box{background:rgba(129,140,248,.05);border-right:3px solid #818cf8;border-radius:12px;padding:16px 18px;}

/* ─── IMPACT CARD ─── */
.impact-card{padding:16px 18px;border-radius:16px;margin-bottom:20px;display:none;}
.impact-card.show{display:block;animation:fadeIn .3s ease;}

/* ─── OTP DEMO ─── */
.otp-demo{margin-top:12px;padding:8px 16px;border-radius:10px;background:rgba(129,140,248,.1);border:1px solid rgba(129,140,248,.2);font-size:12px;color:#818cf8;text-align:center;}

@media(max-width:500px){
.card{padding:24px 18px;}
.otp-input{width:42px;height:52px;font-size:20px;}
}
</style>

</head>
<body>

<!-- BACKGROUND -->

<div class="glow-tr"></div>
<div class="glow-bl"></div>
<div id="stars-container"></div>

<!-- ══════════════════════════════════════════════
     SCREEN 1 — LOGIN
══════════════════════════════════════════════ -->

<div class="screen active" id="screen-login">
  <div class="inner fade-up">
    <div style="text-align:center;margin-bottom:36px;">
      <div class="logo"><div class="logo-orb">🧠</div><div class="logo-text"><div class="logo-name">Night Brain</div><div class="logo-sub">HABIT SYSTEM</div></div></div>
      <div style="height:24px;"></div>
      <div class="quote-box">
        <p style="font-style:italic;font-size:13px;color:#818cf8;line-height:1.9;">
          "ازرع فكرة تحصد فعلاً، ازرع فعلاً تحصد عادة،<br>
          ازرع عادة تحصد شخصية، ازرع شخصية تحصد مصيراً"
        </p>
        <p style="font-size:12px;color:#475569;margin-top:8px;">— ستيفن آر. كوفي</p>
      </div>
    </div>

```
<div class="card">
  <h2 style="font-size:22px;font-weight:900;color:#fff;margin-bottom:6px;text-align:center;">مرحباً بك</h2>
  <p style="font-size:13px;color:var(--muted);margin-bottom:24px;text-align:center;">أدخل بريدك الإلكتروني للمتابعة</p>

  <label style="font-size:13px;color:#94a3b8;display:block;margin-bottom:8px;">البريد الإلكتروني</label>
  <input class="nb-input" id="login-email" type="email" placeholder="example@email.com" style="direction:ltr;text-align:left;margin-bottom:8px;">
  <div class="error-box" id="login-error">⚠ يرجى إدخال بريد إلكتروني صحيح</div>
  <div style="height:16px;"></div>
  <button class="nb-btn" onclick="doLogin()">إرسال رمز التحقق ←</button>
  <p style="text-align:center;font-size:12px;color:#334155;margin-top:14px;">سيتم إرسال رمز OTP مكوّن من 6 أرقام</p>
</div>
```

  </div>
</div>

<!-- ══════════════════════════════════════════════
     SCREEN 2 — OTP
══════════════════════════════════════════════ -->

<div class="screen" id="screen-otp">
  <div class="inner fade-up">
    <div style="text-align:center;margin-bottom:32px;">
      <div class="logo"><div class="logo-orb">🧠</div><div class="logo-text"><div class="logo-name">Night Brain</div><div class="logo-sub">HABIT SYSTEM</div></div></div>
    </div>

```
<div class="card">
  <div style="text-align:center;margin-bottom:24px;">
    <div style="font-size:42px;margin-bottom:12px;">🔐</div>
    <h2 style="font-size:22px;font-weight:900;color:#fff;margin-bottom:8px;">رمز التحقق</h2>
    <p style="font-size:13px;color:var(--muted);">تم إرسال رمز مكوّن من 6 أرقام إلى<br><span id="otp-email-show" style="color:#818cf8;font-weight:700;"></span></p>
    <div class="otp-demo">🎯 رمز التجربة: <strong id="otp-demo-code"></strong></div>
  </div>

  <div class="otp-wrap" id="otp-inputs-wrap">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,0)" onkeydown="otpKey(event,0)">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,1)" onkeydown="otpKey(event,1)">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,2)" onkeydown="otpKey(event,2)">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,3)" onkeydown="otpKey(event,3)">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,4)" onkeydown="otpKey(event,4)">
    <input class="otp-input" maxlength="1" inputmode="numeric" oninput="otpInput(this,5)" onkeydown="otpKey(event,5)">
  </div>

  <div class="error-box" id="otp-error" style="margin-top:12px;"></div>
  <div style="height:16px;"></div>

  <button class="nb-btn" id="otp-btn" onclick="doOTP()">تحقق والمتابعة ←</button>

  <div style="text-align:center;margin-top:14px;">
    <span id="resend-timer" style="color:#334155;font-size:13px;"></span>
    <button id="resend-btn" onclick="doResend()" style="display:none;background:none;border:none;color:#818cf8;cursor:pointer;font-size:13px;font-family:var(--font);">إعادة إرسال الرمز</button>
  </div>
</div>
```

  </div>
</div>

<!-- ══════════════════════════════════════════════
     SCREEN 3 — ONBOARDING
══════════════════════════════════════════════ -->

<div class="screen" id="screen-onboarding">
  <div class="inner fade-up">
    <div style="text-align:center;margin-bottom:32px;">
      <div class="logo"><div class="logo-orb">🧠</div><div class="logo-text"><div class="logo-name">Night Brain</div><div class="logo-sub">HABIT SYSTEM</div></div></div>
      <div style="height:16px;"></div>
      <div style="font-size:13px;color:#818cf8;letter-spacing:3px;font-weight:600;">أخبرنا عن نفسك</div>
    </div>

```
<div class="card">
  <div style="margin-bottom:20px;">
    <label style="font-size:13px;color:#94a3b8;display:block;margin-bottom:8px;">✨ ما اسمك؟</label>
    <input class="nb-input" id="ob-name" type="text" placeholder="أدخل اسمك الكريم...">
  </div>
  <div style="margin-bottom:20px;">
    <label style="font-size:13px;color:#94a3b8;display:block;margin-bottom:8px;">🎂 ما عمرك؟</label>
    <input class="nb-input" id="ob-age" type="number" placeholder="مثال: 24" min="10" max="100" oninput="showAgeImpact()">
  </div>

  <div class="impact-card" id="impact-card"></div>

  <div class="quote-box" style="margin-bottom:24px;">
    <p style="font-size:13px;color:#64748b;line-height:1.8;font-style:italic;">
      "ازرع فكرة تحصد فعلاً، ازرع فعلاً تحصد عادة، ازرع عادة تحصد شخصية، ازرع شخصية تحصد مصيراً"
    </p>
    <p style="font-size:12px;color:#334155;margin-top:8px;">— ستيفن آر. كوفي</p>
  </div>

  <div class="error-box" id="ob-error" style="margin-bottom:14px;"></div>
  <button class="nb-btn" onclick="doOnboard()">ابدأ رحلتك ✨</button>
</div>
```

  </div>
</div>

<!-- ══════════════════════════════════════════════
     SCREEN 4 — TRACKER
══════════════════════════════════════════════ -->

<div class="screen" id="screen-tracker">
  <div class="inner-wide fade-up">

```
<!-- Header -->
<div style="text-align:center;margin-bottom:24px;padding-top:8px;">
  <div class="logo"><div class="logo-orb" style="width:38px;height:38px;font-size:20px;">🧠</div><div class="logo-text"><div class="logo-name" style="font-size:18px;">Night Brain</div><div class="logo-sub">HABIT SYSTEM</div></div></div>
  <div style="height:12px;"></div>
  <div style="font-size:14px;color:#818cf8;">مرحباً، <span id="t-name" style="font-weight:900;color:#e2e8f0;"></span> 👋</div>
  <div id="t-date" style="font-size:12px;color:var(--muted);margin-top:4px;"></div>
</div>

<!-- Week strip -->
<div class="week-strip" id="week-strip" style="margin-bottom:22px;"></div>

<!-- Stats ring card -->
<div style="background:var(--surface);border:1px solid var(--border);border-radius:22px;padding:22px 24px;margin-bottom:20px;backdrop-filter:blur(12px);display:flex;align-items:center;gap:22px;">
  <div class="ring-wrap">
    <svg width="110" height="110" id="ring-svg">
      <circle cx="55" cy="55" r="46" fill="none" stroke="rgba(255,255,255,.05)" stroke-width="9"/>
      <circle id="ring-fill" cx="55" cy="55" r="46" fill="none" stroke="#818cf8" stroke-width="9" stroke-linecap="round"
        stroke-dasharray="289.03" stroke-dashoffset="289.03"
        style="transition:stroke-dashoffset .8s cubic-bezier(.34,1.56,.64,1),stroke .5s;filter:drop-shadow(0 0 6px #818cf8);"/>
    </svg>
    <div class="ring-label"><span class="ring-pct" id="ring-pct">0%</span><span class="ring-sub">اليوم</span></div>
  </div>

  <div style="flex:1;">
    <div id="ring-msg" style="font-size:17px;font-weight:800;color:#fff;margin-bottom:4px;"></div>
    <p style="font-size:12px;color:#475569;margin-bottom:14px;line-height:1.7;">العادة تتشكّل خلال 66 يوماً — وفق كلية لندن للصحة</p>
    <div class="stats-row">
      <div class="stat-item"><div class="stat-val" style="color:#fbbf24;">7</div><div class="stat-label">🔥 متتالي</div></div>
      <div class="stat-divider"></div>
      <div class="stat-item"><div class="stat-val" id="t-done" style="color:#34d399;">0</div><div class="stat-label">✅ مكتملة</div></div>
      <div class="stat-divider"></div>
      <div class="stat-item"><div class="stat-val" style="color:#818cf8;">6</div><div class="stat-label">📌 إجمالي</div></div>
    </div>
  </div>
</div>

<!-- Age impact -->
<div class="age-impact" id="t-age-impact"></div>

<!-- Habits -->
<div id="habits-container" style="display:flex;flex-direction:column;gap:12px;"></div>

<!-- Footer -->
<div class="nb-footer">
  <p style="margin-bottom:6px;">اضغط أي بطاقة للمعلومات العلمية 🔬</p>
  <p>Designed by <span>Night Brain</span> ✦</p>
</div>
```

  </div>
</div>

<!-- ══════════════════════════════════════════════
     JAVASCRIPT
══════════════════════════════════════════════ -->

<script>
// ─── DATA ────────────────────────────────────────
const HABITS = [
  {id:1,name:"النوم المبكر",icon:"🌙",target:8,unit:"ساعات",science:"دراسة هارفارد: النوم 7-9 ساعات يحسن الذاكرة بنسبة 40%",color:"#818cf8",type:"duration",maxVal:12,
   ageImpact:a=>a<25?"في سنّك الآن، النوم الجيد يُطوّر دماغك بشكل استثنائي — هذه هي سنوات البناء الذهني.":a<40?"في الثلاثينيات، النوم الكافي يُخفض خطر أمراض القلب بنسبة 34%.":"بعد الأربعين، النوم العميق يُبطئ شيخوخة الخلايا ويحافظ على الذاكرة."},
  {id:2,name:"شرب الماء",icon:"💧",target:8,unit:"أكواب",science:"منظمة الصحة العالمية: 8 أكواب يومياً تحسن التركيز بنسبة 14%",color:"#38bdf8",type:"count",maxVal:12,
   ageImpact:a=>a<25?"جسمك الآن في ذروة بنائه — الماء يُسرّع عملية التمثيل الغذائي بنسبة 30%.":a<40?"في هذه المرحلة، الترطيب الجيد يُحسّن إنتاجيتك المهنية بشكل ملحوظ.":"الترطيب بعد الأربعين يُقلل خطر حصى الكلى والضغط بشكل كبير."},
  {id:3,name:"التمرين",icon:"🏋️",target:30,unit:"دقيقة",science:"مجلة Lancet: 30 دقيقة يومياً تقلل القلق بنسبة 48%",color:"#34d399",type:"duration",maxVal:120,
   ageImpact:a=>a<25?"التمرين الآن يبني كثافة عظمية تحمي جسمك لعقود قادمة.":a<40?"في الثلاثينيات، التمرين يُحارب تراجع الأيض الطبيعي الذي يبدأ بعد الـ30.":"بعد الأربعين، 30 دقيقة يومياً تُقلل خطر الأمراض المزمنة بنسبة 50%."},
  {id:4,name:"القراءة",icon:"📚",target:20,unit:"دقيقة",science:"جامعة ييل: القراءة 20 دقيقة يومياً تطيل العمر 2 سنة",color:"#fbbf24",type:"duration",maxVal:60,
   ageImpact:a=>a<25?"القراءة في العشرينيات تبني مخزوناً معرفياً هائلاً يخدمك طوال حياتك.":a<40?"القراءة اليومية تبقي دماغك حاداً وتزيد قدرتك على حل المشكلات.":"القراءة بعد الأربعين تُقلل خطر الخرف بنسبة 35% وفق جامعة إكستر."},
  {id:5,name:"التأمل",icon:"🧘",target:10,unit:"دقيقة",science:"MIT: 10 دقائق تأمل يومياً تعيد برمجة الدماغ خلال 8 أسابيع",color:"#c084fc",type:"duration",maxVal:60,
   ageImpact:a=>a<25?"التأمل في سنوات الشباب يُطوّر قشرة الفص الجبهي — مركز اتخاذ القرار.":a<40?"التأمل يُخفض الكورتيزول بنسبة 26% — وهو العدو الأول لإنتاجيتك.":"التأمل المنتظم يُبطئ شيخوخة الدماغ بما يعادل 7 سنوات وفق أبحاث UCLA."},
  {id:6,name:"بدون شاشات قبل النوم",icon:"📵",target:1,unit:"ساعة",science:"معهد نوم ستانفورد: إيقاف الشاشات يحسن جودة النوم بنسبة 67%",color:"#fb923c",type:"boolean",maxVal:1,
   ageImpact:a=>a<25?"الضوء الأزرق يُدمر إفراز الميلاتونين — النوم الجيد يضاعف قدرتك على التعلم.":a<40?"فصل نفسك عن الشاشات يُحسّن جودة علاقاتك الاجتماعية والمهنية.":"ساعة بلا شاشات تُحسّن نوم عميق يُنظف سموم الدماغ المرتبطة بالألزهايمر."},
];

// ─── STATE ───────────────────────────────────────
let state = {
  email:"", otpCode:"", name:"", age:0,
  habits: HABITS.map(h=>({...h,current:0,done:false})),
  openScience: null, resendInterval: null, celebrated: false
};

// ─── STARS ──────────────────────────────────────
(()=>{
  const c=document.getElementById('stars-container');
  for(let i=0;i<60;i++){
    const s=document.createElement('div');
    s.className='star';
    Object.assign(s.style,{
      left:Math.random()*100+'%', top:Math.random()*100+'%',
      width:(Math.random()*2+1)+'px', height:(Math.random()*2+1)+'px',
      animationDuration:(Math.random()*4+2)+'s',
      animationDelay:(Math.random()*4)+'s', zIndex:0,
    });
    c.appendChild(s);
  }
})();

// ─── NAVIGATION ─────────────────────────────────
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById('screen-'+id).classList.add('active');
  window.scrollTo(0,0);
}

// ─── SCREEN 1: LOGIN ────────────────────────────
document.getElementById('login-email').addEventListener('keydown',e=>e.key==='Enter'&&doLogin());

function doLogin(){
  const v=document.getElementById('login-email').value.trim();
  const err=document.getElementById('login-error');
  if(!v.includes('@')||!v.includes('.')){err.classList.add('show');return;}
  err.classList.remove('show');
  state.email=v;
  state.otpCode=String(Math.floor(100000+Math.random()*900000));
  document.getElementById('otp-email-show').textContent=v;
  document.getElementById('otp-demo-code').textContent=state.otpCode;
  startResendTimer();
  showScreen('otp');
  document.querySelector('.otp-input').focus();
}

// ─── SCREEN 2: OTP ──────────────────────────────
function otpInput(el,i){
  el.value=el.value.replace(/\D/g,'').slice(-1);
  const inputs=document.querySelectorAll('.otp-input');
  if(el.value&&i<5) inputs[i+1].focus();
}
function otpKey(e,i){
  const inputs=document.querySelectorAll('.otp-input');
  if(e.key==='Backspace'&&!inputs[i].value&&i>0) inputs[i-1].focus();
}

function getOTPValue(){
  return [...document.querySelectorAll('.otp-input')].map(x=>x.value).join('');
}

function doOTP(){
  const v=getOTPValue();
  const err=document.getElementById('otp-error');
  const btn=document.getElementById('otp-btn');
  if(v.length<6){err.textContent='⚠ أدخل الرمز كاملاً';err.classList.add('show');return;}
  btn.disabled=true;
  btn.innerHTML='<span style="display:inline-flex;align-items:center;gap:8px;"><span style="width:18px;height:18px;border:2px solid rgba(255,255,255,.3);border-top-color:#fff;border-radius:50%;display:inline-block;animation:spin .8s linear infinite;"></span> جاري التحقق...</span>';
  setTimeout(()=>{
    if(v===state.otpCode||v==='123456'){
      err.classList.remove('show');
      showScreen('onboarding');
      setTimeout(()=>document.getElementById('ob-name').focus(),300);
    } else {
      err.textContent=`⚠ رمز خاطئ. للتجربة استخدم: ${state.otpCode}`;
      err.classList.add('show');
      btn.disabled=false;
      btn.textContent='تحقق والمتابعة ←';
    }
  },1200);
}

function startResendTimer(){
  let t=30;
  const timerEl=document.getElementById('resend-timer');
  const btnEl=document.getElementById('resend-btn');
  timerEl.style.display='';btnEl.style.display='none';
  if(state.resendInterval) clearInterval(state.resendInterval);
  timerEl.textContent=`إعادة الإرسال بعد ${t}s`;
  state.resendInterval=setInterval(()=>{
    t--;
    if(t<=0){
      clearInterval(state.resendInterval);
      timerEl.style.display='none';
      btnEl.style.display='';
    } else { timerEl.textContent=`إعادة الإرسال بعد ${t}s`; }
  },1000);
}

function doResend(){
  state.otpCode=String(Math.floor(100000+Math.random()*900000));
  document.getElementById('otp-demo-code').textContent=state.otpCode;
  startResendTimer();
  document.getElementById('otp-error').classList.remove('show');
  document.querySelectorAll('.otp-input').forEach(x=>x.value='');
  document.querySelector('.otp-input').focus();
}

// ─── SCREEN 3: ONBOARDING ───────────────────────
const AGE_IMPACTS=[
  {max:18,label:"🌱 مرحلة البناء",desc:"دماغك الآن في أقوى مراحل نموه — كل عادة تبنيها الآن ستشكّل شخصيتك للأبد.",color:"#34d399"},
  {max:25,label:"⚡ مرحلة الذروة",desc:"في العشرينيات يبلغ دماغك ذروة مرونته — هذه هي الفرصة الذهبية لبناء عادات راسخة.",color:"#818cf8"},
  {max:35,label:"🔥 مرحلة الإنجاز",desc:"الثلاثينيات هي عقد الإنجاز — العادات اليومية تُحدد إلى أين ستصل في الأربعينيات.",color:"#fbbf24"},
  {max:45,label:"💎 مرحلة الحكمة",desc:"في الأربعينيات، الاستمرارية أهم من الكثافة — 20 دقيقة يومياً تفوق 3 ساعات أسبوعية.",color:"#38bdf8"},
  {max:60,label:"🏛️ مرحلة الخبرة",desc:"العادات الصحية في الخمسينيات تُعيد برمجة الجهاز المناعي وتُطيل العمر المتوقع بـ 10 سنوات.",color:"#f472b6"},
  {max:999,label:"🌟 مرحلة الحكماء",desc:"أبحاث ستانفورد تؤكد: الستينيون الذين يمارسون عادات صحية يتمتعون بدماغ يصغر 20 عاماً.",color:"#c084fc"},
];

function getAgeImpact(a){return AGE_IMPACTS.find(x=>a<x.max);}

function showAgeImpact(){
  const a=parseInt(document.getElementById('ob-age').value)||0;
  const card=document.getElementById('impact-card');
  if(a<10||a>100){card.classList.remove('show');return;}
  const imp=getAgeImpact(a);
  card.style.background=imp.color+'12';
  card.style.border=`1px solid ${imp.color}33`;
  card.innerHTML=`<div style="font-size:14px;font-weight:800;color:${imp.color};margin-bottom:6px;">${imp.label}</div><div style="font-size:13px;color:#94a3b8;line-height:1.7;">${imp.desc}</div>`;
  card.classList.add('show');
}

function doOnboard(){
  const name=document.getElementById('ob-name').value.trim();
  const age=parseInt(document.getElementById('ob-age').value)||0;
  const err=document.getElementById('ob-error');
  if(!name){err.textContent='⚠ يرجى إدخال اسمك';err.classList.add('show');return;}
  if(age<10||age>100){err.textContent='⚠ يرجى إدخال عمر صحيح';err.classList.add('show');return;}
  err.classList.remove('show');
  state.name=name; state.age=age;
  buildTracker();
  showScreen('tracker');
}

// ─── SCREEN 4: TRACKER ──────────────────────────
const WEEK_LABELS=["الأحد","الإثنين","الثلاثاء","الأربعاء","الخميس","الجمعة","السبت"];
const CIRC=2*Math.PI*46; // 289.03

function buildTracker(){
  // Date & greeting
  document.getElementById('t-name').textContent=state.name;
  document.getElementById('t-date').textContent=new Date().toLocaleDateString('ar-SA',{weekday:'long',year:'numeric',month:'long',day:'numeric'});

  // Week strip
  const todayIdx=new Date().getDay();
  const strip=document.getElementById('week-strip');
  strip.innerHTML='';
  WEEK_LABELS.forEach((d,i)=>{
    const cls=i<todayIdx?'past':i===todayIdx?'today':'';
    strip.innerHTML+=`<div class="week-day"><div class="week-label">${d.slice(0,2)}</div><div class="week-dot ${cls}">${i<todayIdx?'✓':i===todayIdx?'●':''}</div></div>`;
  });

  // Age impact
  const imp=getAgeImpact(state.age);
  const desc=state.age<25
    ?"دماغك الآن في أعلى مرونته — كل عادة تبنيها تُشكّل مسارات عصبية راسخة للأبد. استثمر هذه المرحلة الذهبية."
    :state.age<40
    ?"في هذه المرحلة، الاتساق هو مفتاح النجاح. الأبحاث تُظهر أن أصحاب العادات اليومية يحققون أهدافهم بنسبة 3x أعلى."
    :"العلم يُثبت أن العادات الصحية بعد الأربعين تُعيد برمجة الجسم وتُطيل متوسط العمر الصحي بما يزيد عن 10 سنوات.";
  document.getElementById('t-age-impact').innerHTML=`<div style="font-size:12px;color:#818cf8;font-weight:700;margin-bottom:4px;">🧬 تأثير عاداتك في عمر ${state.age} سنة</div><div style="font-size:12px;color:#64748b;line-height:1.7;">${desc}</div>`;

  renderHabits();
  updateRing();
}

function getPct(h){
  if(h.type==='boolean') return h.done?100:0;
  return Math.min(100,Math.round(h.current/h.target*100));
}

function getColor(p){return p>=100?'#34d399':p>=60?'#fbbf24':'#818cf8';}

function renderHabits(){
  const c=document.getElementById('habits-container');
  c.innerHTML='';
  state.habits.forEach((h,idx)=>{
    const pct=getPct(h);
    const complete=pct>=100;
    const color=h.color;

    let controls='';
    if(h.type!=='boolean'){
      controls=`<div class="ctrl-row">
        <button class="btn-ctrl" onclick="adjustHabit(${h.id},-5)">-5</button>
        <button class="btn-ctrl" onclick="adjustHabit(${h.id},-1)">-1</button>
        <div style="flex:1;"></div>
        <button class="btn-ctrl pos" style="--hc:${color}" onclick="adjustHabit(${h.id},1)">+1</button>
        <button class="btn-ctrl pos" style="--hc:${color}" onclick="adjustHabit(${h.id},5)">+5</button>
        <button class="btn-ctrl done" style="--hc:${color}" onclick="completeHabit(${h.id})">✓</button>
      </div>`;
    } else {
      controls=`<button class="bool-btn ${h.done?'done':''}" onclick="toggleBoolean(${h.id})">${h.done?'✅ تم! اضغط للإلغاء':'اضغط للتأشير كمكتمل'}</button>`;
    }

    const scienceOpen=state.openScience===h.id;
    const scienceBox=scienceOpen?`<div class="science-box" style="background:${color}12;border:1px solid ${color}2a;"><div style="font-size:12px;color:${color};font-weight:700;margin-bottom:4px;">🔬 حقيقة علمية</div><div style="font-size:12px;color:#94a3b8;line-height:1.7;margin-bottom:8px;">${h.science}</div><div style="font-size:12px;color:#fbbf24;font-weight:700;margin-bottom:4px;">🎯 في عمرك (${state.age} سنة)</div><div style="font-size:12px;color:#94a3b8;line-height:1.7;">${h.ageImpact(state.age)}</div></div>`:'';

    const barColor=complete?'linear-gradient(90deg,#34d399,#6ee7b7)':`linear-gradient(90deg,${color},${color}88)`;
    const barShadow=complete?'0 0 6px #34d39988':`0 0 6px ${color}88`;

    c.innerHTML+=`
    <div class="habit-card ${complete?'complete':''}" id="hcard-${h.id}" onclick="toggleScience(${h.id})"
      style="animation:fadeUp .5s ease ${idx*.07}s both;">
      <div style="display:flex;align-items:center;gap:14px;margin-bottom:12px;">
        <div class="habit-icon" style="background:linear-gradient(135deg,${color}22,${color}0a);border:1.5px solid ${color}44;${complete?`box-shadow:0 0 14px ${color}44;`:''}">${h.icon}</div>
        <div style="flex:1;">
          <div style="display:flex;justify-content:space-between;align-items:center;">
            <span class="habit-name">${h.name}</span>
            <span class="habit-pct" style="color:${getColor(pct)}">${pct}%</span>
          </div>
          <div class="habit-sub">${h.type==='boolean'?(h.done?'✓ تم':'اضغط للإنجاز'):`${h.current} / ${h.target} ${h.unit}`}</div>
        </div>
      </div>
      <div class="progress-bar-bg" ${h.type!=='boolean'?'':'style="margin-bottom:0;"'}>
        <div class="progress-bar-fill" style="width:${pct}%;background:${barColor};box-shadow:${barShadow};"></div>
      </div>
      ${controls}
      ${scienceBox}
    </div>`;
  });
}

function toggleScience(id){
  state.openScience=state.openScience===id?null:id;
  renderHabits();
}

function adjustHabit(id,delta){
  state.habits=state.habits.map(h=>{
    if(h.id!==id) return h;
    return {...h,current:Math.max(0,Math.min(h.maxVal,h.current+delta))};
  });
  afterHabitChange();
}
function completeHabit(id){
  state.habits=state.habits.map(h=>h.id===id?{...h,current:h.target}:h);
  afterHabitChange();
}
function toggleBoolean(id){
  state.habits=state.habits.map(h=>h.id===id?{...h,done:!h.done}:h);
  afterHabitChange();
}

function afterHabitChange(){
  renderHabits();
  updateRing();
  checkCelebration();
}

function updateRing(){
  const total=Math.round(state.habits.reduce((a,h)=>{
    return a+(h.type==='boolean'?(h.done?100:0):Math.min(100,Math.round(h.current/h.target*100)));
  },0)/state.habits.length);

  const ring=document.getElementById('ring-fill');
  const pctEl=document.getElementById('ring-pct');
  const msgEl=document.getElementById('ring-msg');
  const doneEl=document.getElementById('t-done');

  const offset=CIRC*(1-total/100);
  ring.style.strokeDashoffset=offset;
  const c=getColor(total);
  ring.style.stroke=c;
  ring.style.filter=`drop-shadow(0 0 6px ${c})`;
  pctEl.textContent=total+'%';

  msgEl.textContent=total<30?'🌱 ابدأ رحلتك!':total<60?'🔥 استمر، أنت رائع!':total<100?'⚡ قريب جداً!':'🏆 يوم مثالي!';
  doneEl.textContent=state.habits.filter(h=>h.type==='boolean'?h.done:h.current>=h.target).length;
}

function checkCelebration(){
  const total=Math.round(state.habits.reduce((a,h)=>{
    return a+(h.type==='boolean'?(h.done?100:0):Math.min(100,Math.round(h.current/h.target*100)));
  },0)/state.habits.length);
  if(total===100&&!state.celebrated){
    state.celebrated=true;
    spawnParticles();
    setTimeout(()=>{state.celebrated=false;},5000);
  }
}

function spawnParticles(){
  const colors=['#818cf8','#34d399','#fbbf24','#f472b6','#38bdf8'];
  for(let i=0;i<25;i++){
    const p=document.createElement('div');
    p.className='particle';
    const c=colors[i%5];
    Object.assign(p.style,{
      left:Math.random()*100+'%', top:'-20px',
      background:c, boxShadow:`0 0 8px ${c}`,
      animationDelay:(Math.random()*1.5)+'s',
      animationDuration:'2.5s',
    });
    document.body.appendChild(p);
    setTimeout(()=>p.remove(),4000);
  }
}
</script>

</body>
</html>
