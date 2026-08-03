<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bajrang Tiwari — Account Manager &amp; Customer Support Executive</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;1,9..144,500&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#152238;
    --ink-soft:#2b3a56;
    --paper:#f6f4ee;
    --paper-dim:#ece8dc;
    --brass:#a9803f;
    --brass-bright:#c99a4d;
    --slate:#6b7280;
    --resolved:#3f7d58;
    --line: rgba(21,34,56,0.14);
    --line-light: rgba(246,244,238,0.18);
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  ::selection{background:var(--brass-bright);color:var(--ink);}
  a{color:inherit;}
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--brass);
  }
  h1,h2,h3{font-family:'Fraunces',serif;margin:0;}
  :focus-visible{outline:2px solid var(--brass);outline-offset:3px;}

  /* ---------- HERO / CASE HEADER ---------- */
  .case-header{
    background:var(--ink);
    color:var(--paper);
    padding:56px 24px 40px;
    position:relative;
    overflow:hidden;
  }
  .case-header::before{
    content:"";
    position:absolute;
    inset:0;
    background-image:
      linear-gradient(var(--line-light) 1px, transparent 1px),
      linear-gradient(90deg, var(--line-light) 1px, transparent 1px);
    background-size:64px 64px;
    opacity:0.5;
    mask-image:radial-gradient(circle at 30% 20%, black, transparent 75%);
  }
  .case-wrap{max-width:840px;margin:0 auto;position:relative;}
  .case-id-row{
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
    gap:10px;
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    letter-spacing:0.08em;
    color:var(--brass-bright);
    border-bottom:1px solid var(--line-light);
    padding-bottom:16px;
    margin-bottom:28px;
    opacity:0;
    animation:rise .6s ease forwards;
  }
  .status-chip{
    display:inline-flex;
    align-items:center;
    gap:6px;
    background:rgba(63,125,88,0.18);
    color:#7cd19c;
    border:1px solid rgba(124,209,156,0.35);
    padding:4px 10px;
    border-radius:100px;
    font-size:11px;
  }
  .status-chip::before{
    content:"";
    width:6px;height:6px;border-radius:50%;
    background:#7cd19c;
    box-shadow:0 0 0 3px rgba(124,209,156,0.2);
  }
  .case-name{
    font-size:clamp(40px,7vw,68px);
    font-weight:500;
    line-height:1.02;
    opacity:0;
    animation:rise .7s ease .1s forwards;
  }
  .case-role{
    font-family:'IBM Plex Mono',monospace;
    font-size:14px;
    color:var(--brass-bright);
    margin-top:12px;
    letter-spacing:0.04em;
    opacity:0;
    animation:rise .7s ease .2s forwards;
  }
  .case-summary{
    max-width:60ch;
    margin-top:22px;
    font-size:16.5px;
    line-height:1.65;
    color:#d7dce8;
    opacity:0;
    animation:rise .7s ease .3s forwards;
  }
  .case-meta{
    display:flex;
    flex-wrap:wrap;
    gap:22px;
    margin-top:32px;
    padding-top:24px;
    border-top:1px solid var(--line-light);
    opacity:0;
    animation:rise .7s ease .4s forwards;
  }
  .case-meta a, .case-meta span{
    font-size:14px;
    display:flex;
    align-items:center;
    gap:8px;
    text-decoration:none;
    color:var(--paper);
  }
  .case-meta a:hover{color:var(--brass-bright);}
  .case-meta .k{
    font-family:'IBM Plex Mono',monospace;
    font-size:10px;
    text-transform:uppercase;
    color:var(--slate);
    letter-spacing:0.1em;
    display:block;
    margin-bottom:2px;
  }
  @keyframes rise{
    from{opacity:0; transform:translateY(14px);}
    to{opacity:1; transform:translateY(0);}
  }
  @media (prefers-reduced-motion: reduce){
    .case-id-row,.case-name,.case-role,.case-summary,.case-meta{animation:none;opacity:1;}
    html{scroll-behavior:auto;}
  }

  /* ---------- SECTIONS ---------- */
  section{padding:64px 24px;max-width:840px;margin:0 auto;}
  .section-head{
    display:flex;
    align-items:baseline;
    gap:14px;
    margin-bottom:36px;
  }
  .section-head h2{font-size:26px;font-weight:500;}
  .rule{flex:1;height:1px;background:var(--line);}

  /* Experience — case file entries */
  .case-log{border-left:1px solid var(--line);margin-left:6px;}
  .entry{
    position:relative;
    padding:0 0 44px 30px;
    opacity:0;
    transform:translateY(10px);
    transition:opacity .6s ease, transform .6s ease;
  }
  .entry.in{opacity:1;transform:translateY(0);}
  .entry:last-child{padding-bottom:0;}
  .entry::before{
    content:"";
    position:absolute;
    left:-6px; top:4px;
    width:11px;height:11px;
    border-radius:50%;
    background:var(--paper);
    border:2px solid var(--brass);
  }
  .entry-top{
    display:flex;
    justify-content:space-between;
    align-items:flex-start;
    flex-wrap:wrap;
    gap:10px 16px;
    margin-bottom:6px;
  }
  .entry-role{font-family:'Fraunces',serif;font-size:20px;font-weight:500;}
  .entry-org{color:var(--brass);font-weight:600;}
  .entry-when{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    color:var(--slate);
    white-space:nowrap;
    padding-top:4px;
  }
  .entry-where{
    font-family:'IBM Plex Mono',monospace;
    font-size:12px;
    color:var(--slate);
    margin-bottom:12px;
  }
  .entry ul{margin:0;padding-left:18px;color:var(--ink-soft);line-height:1.6;font-size:15px;}
  .entry li{margin-bottom:6px;}
  .outcome{
    display:inline-flex;
    align-items:center;
    gap:6px;
    margin-top:12px;
    font-family:'IBM Plex Mono',monospace;
    font-size:11px;
    letter-spacing:0.06em;
    text-transform:uppercase;
    color:var(--resolved);
    background:rgba(63,125,88,0.08);
    border:1px solid rgba(63,125,88,0.25);
    padding:5px 10px;
    border-radius:4px;
  }
  .outcome::before{content:"✓";font-weight:700;}

  /* Skills */
  .skill-grid{
    display:flex;
    flex-wrap:wrap;
    gap:10px;
  }
  .skill{
    font-size:13.5px;
    padding:8px 14px;
    border:1px solid var(--line);
    border-radius:6px;
    background:var(--paper-dim);
    color:var(--ink-soft);
  }

  /* Education */
  .edu-card{
    display:flex;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:12px;
    padding:22px;
    border:1px solid var(--line);
    border-radius:8px;
    background:var(--paper-dim);
  }
  .edu-card h3{font-size:18px;font-weight:500;}
  .edu-card p{margin:4px 0 0;color:var(--slate);font-size:14px;}
  .edu-year{font-family:'IBM Plex Mono',monospace;font-size:13px;color:var(--brass);}

  /* Footer / contact */
  footer{
    background:var(--ink);
    color:var(--paper);
    padding:56px 24px;
    text-align:center;
  }
  footer h2{font-size:30px;font-weight:500;margin-bottom:14px;}
  footer p{color:#c3c9d8;font-size:15px;max-width:44ch;margin:0 auto 26px;line-height:1.6;}
  .cta-row{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;}
  .btn{
    font-family:'IBM Plex Mono',monospace;
    font-size:13px;
    letter-spacing:0.04em;
    text-decoration:none;
    padding:12px 22px;
    border-radius:6px;
    display:inline-block;
  }
  .btn-primary{background:var(--brass);color:var(--ink);font-weight:500;}
  .btn-primary:hover{background:var(--brass-bright);}
  .btn-ghost{border:1px solid var(--line-light);color:var(--paper);}
  .btn-ghost:hover{border-color:var(--brass-bright);color:var(--brass-bright);}
  .foot-note{margin-top:40px;font-size:11px;color:var(--slate);font-family:'IBM Plex Mono',monospace;}

  @media (max-width:600px){
    .case-header{padding:40px 18px 32px;}
    section{padding:48px 18px;}
  }
</style>
</head>
<body>

<header class="case-header">
  <div class="case-wrap">
    <div class="case-id-row">
      <span>FILE NO. BT‑2026‑014 · CLIENT RELATIONS</span>
      <span class="status-chip">Open to new accounts</span>
    </div>
    <h1 class="case-name">Bajrang Tiwari</h1>
    <div class="case-role">Account Manager · Customer Support Executive</div>
    <p class="case-summary">
      Four-plus years resolving billing disputes, untangling technical issues, and keeping accounts healthy in
      high-volume support environments. I'm the person a client's escalation lands on — and the one who closes it
      with the relationship intact.
    </p>
    <div class="case-meta">
      <a href="mailto:bajrangtiwari1999@gmail.com"><span class="k">Email</span>bajrangtiwari1999@gmail.com</a>
      <a href="tel:+919621787975"><span class="k">Phone</span>+91 96217 87975</a>
      <span><span class="k">Based in</span>Delhi NCR — Noida / Gurugram</span>
    </div>
  </div>
</header>

<section id="summary">
  <div class="section-head">
    <span class="eyebrow">Case Summary</span>
    <div class="rule"></div>
  </div>
  <p style="font-size:17px;line-height:1.75;color:var(--ink-soft);max-width:62ch;">
    I work the space between a customer's frustration and a company's bottom line. Billing disputes, renewal risk,
    technical breakdowns — my job is to get to the root of it fast, fix what's broken, and leave the client more
    confident in the account than before it went sideways. Along the way I've grown revenue on existing accounts
    through upselling and cross-selling, and built the kind of trust that keeps clients from walking.
  </p>
</section>

<section id="experience">
  <div class="section-head">
    <span class="eyebrow">Account History</span>
    <div class="rule"></div>
  </div>
  <div class="case-log">

    <div class="entry">
      <div class="entry-top">
        <div><span class="entry-role">Account Manager</span> — <span class="entry-org">Encore</span></div>
        <div class="entry-when">09/2024 – 02/2026</div>
      </div>
      <div class="entry-where">Gurugram, Haryana</div>
      <ul>
        <li>Handled multiple client accounts, resolving disputes while consistently meeting deadlines</li>
        <li>Developed and executed strategies to grow revenue from existing accounts through upselling and cross-selling</li>
        <li>Acted as primary point of contact for client account health, escalations, and renewals</li>
      </ul>
      <span class="outcome">Accounts retained</span>
    </div>

    <div class="entry">
      <div class="entry-top">
        <div><span class="entry-role">Senior Representative, Operations</span> — <span class="entry-org">Concentrix</span></div>
        <div class="entry-when">09/2023 – 09/2024</div>
      </div>
      <div class="entry-where">Gurugram, Haryana</div>
      <ul>
        <li>Supported customers through product selection, order placement, and billing inquiry resolution</li>
        <li>Analyzed customer data to identify cross-selling and upselling opportunities</li>
        <li>Served as a senior point of contact for complex customer issues within the operations team</li>
      </ul>
      <span class="outcome">Escalations resolved</span>
    </div>

    <div class="entry">
      <div class="entry-top">
        <div><span class="entry-role">Associate Account Manager</span> — <span class="entry-org">Sutherland</span></div>
        <div class="entry-when">09/2022 – 09/2023</div>
      </div>
      <div class="entry-where">Bhopal, India</div>
      <ul>
        <li>Resolved customer complaints promptly and professionally, fostering positive long-term relationships</li>
        <li>Developed strategies to increase revenue from current customers</li>
        <li>Coordinated with cross-functional teams to ensure timely resolution of account issues</li>
      </ul>
      <span class="outcome">Relationships fostered</span>
    </div>

    <div class="entry">
      <div class="entry-top">
        <div><span class="entry-role">Customer Service Associate</span> — <span class="entry-org">Teleperformance</span></div>
        <div class="entry-when">08/2021 – 09/2022</div>
      </div>
      <div class="entry-where">Indore, India</div>
      <ul>
        <li>Built strong client relationships by understanding customer needs and expectations</li>
        <li>Assisted customers with billing and payment inquiries, ensuring timely issue resolution</li>
        <li>Consistently met service quality and satisfaction targets in a high-volume support environment</li>
      </ul>
      <span class="outcome">Targets met</span>
    </div>

  </div>
</section>

<section id="skills">
  <div class="section-head">
    <span class="eyebrow">Working Toolkit</span>
    <div class="rule"></div>
  </div>
  <div class="skill-grid">
    <span class="skill">Customer support services</span>
    <span class="skill">Billing inquiries resolution</span>
    <span class="skill">Technical troubleshooting</span>
    <span class="skill">Customer needs analysis</span>
    <span class="skill">Effective communication</span>
    <span class="skill">Client relationship management</span>
    <span class="skill">Customer retention strategies</span>
    <span class="skill">Account management</span>
    <span class="skill">Microsoft Excel</span>
    <span class="skill">Microsoft Outlook</span>
  </div>
</section>

<section id="education">
  <div class="section-head">
    <span class="eyebrow">Education</span>
    <div class="rule"></div>
  </div>
  <div class="edu-card">
    <div>
      <h3>Bachelor of Computer Applications</h3>
      <p>Bhopal School of Social Sciences, Bhopal, India</p>
    </div>
    <div class="edu-year">2021</div>
  </div>
</section>

<footer id="contact">
  <h2>Let's talk about your account.</h2>
  <p>Open to Account Manager, Customer Support, and Client Relations roles across Delhi NCR — reach out directly, no ticket required.</p>
  <div class="cta-row">
    <a class="btn btn-primary" href="mailto:bajrangtiwari1999@gmail.com">Email me</a>
    <a class="btn btn-ghost" href="tel:+919621787975">Call +91 96217 87975</a>
  </div>
  <div class="foot-note">FILE BT‑2026‑014 — LAST UPDATED AUGUST 2026</div>
</footer>

<script>
  const entries = document.querySelectorAll('.entry');
  const io = new IntersectionObserver((items)=>{
    items.forEach(item=>{
      if(item.isIntersecting){
        item.target.classList.add('in');
        io.unobserve(item.target);
      }
    });
  }, {threshold:0.2});
  entries.forEach(e=>io.observe(e));
</script>

</body>
</html>
