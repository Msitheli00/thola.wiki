Welcome to the thola wiki!
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>National Marketplace — Cases & Procurement Portal</title>
<style>
  :root{
    --primary:#176f4b;
    --accent:#2ea66b;
    --dark:#15362a;
    --muted:#6b7280;
    --bg:#f6fbf7;
    --card:#fff;
    --radius:12px;
    --shadow: 0 10px 30px rgba(21,54,42,0.06);
    --container:1200px;
    --gap:16px;
    --sidebar-w:240px;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;background:var(--bg);color:var(--dark);-webkit-font-smoothing:antialiased}
  a{color:inherit;text-decoration:none}
  .wrap{max-width:var(--container);margin:0 auto;padding:0 18px}

  /* Header */
  header.topbar{background:linear-gradient(90deg,var(--primary),var(--accent));color:white;padding:12px 0;box-shadow:0 4px 12px rgba(0,0,0,0.06);position:sticky;top:0;z-index:40}
  .topbar .wrap{display:flex;align-items:center;justify-content:space-between;gap:12px}
  .brand{display:flex;align-items:center;gap:12px}
  .crest{width:44px;height:44px;border-radius:10px;background:rgba(255,255,255,0.08);display:flex;align-items:center;justify-content:center;font-weight:800}
  .brand h1{margin:0;font-size:18px}
  nav.main-nav{display:flex;gap:10px;align-items:center}
  nav.main-nav a{padding:8px 12px;border-radius:8px;font-weight:700;color:rgba(255,255,255,0.95)}
  nav.main-nav a.cta{background:rgba(255,255,255,0.08)}
  .hamburger{display:none;background:transparent;border:0;color:white;font-size:22px;padding:8px;cursor:pointer}

  /* Layout with sidebar */
  .app-layout{display:flex;gap:20px;max-width:var(--container);margin:18px auto;padding:0 18px;align-items:flex-start}
  .sidebar{
    width:var(--sidebar-w);
    min-width:var(--sidebar-w);
    background:linear-gradient(180deg, rgba(23,111,75,0.04), rgba(46,166,107,0.02));
    border-radius:12px;
    padding:12px;
    box-shadow:var(--shadow);
    position:sticky;
    top:84px;
    height:calc(100vh - 110px);
    overflow:auto;
  }
  .sidebar .nav-section{margin-bottom:12px}
  .side-link{
    display:flex;align-items:center;gap:10px;padding:10px;border-radius:10px;color:var(--dark);font-weight:700;
  }
  .side-link:hover{background:rgba(23,111,75,0.06)}
  .side-link.active{background:linear-gradient(90deg,var(--primary),var(--accent));color:white}
  .side-link .icon{width:28px;text-align:center;font-size:16px;opacity:0.9}

  /* Main content area */
  .content-area{flex:1;min-width:0} /* allow shrinking */
  .panel{background:var(--card);border-radius:14px;padding:18px;box-shadow:var(--shadow)}
  .hero h1{margin:0 0 8px 0;font-size:26px}
  .hero p{margin:0;color:var(--muted)}
  .search-large{display:flex;gap:10px;margin-top:14px}
  .search-large input{flex:1;padding:14px;border-radius:999px;border:1px solid #e6f2e9;background:#fff}
  .search-large button{background:var(--dark);color:white;border:0;padding:12px 18px;border-radius:999px;font-weight:700;cursor:pointer}
  .chips{display:flex;flex-wrap:wrap;gap:10px;margin-top:12px}
  .chip{background:#fff;padding:8px 12px;border-radius:999px;border:1px solid rgba(0,0,0,0.05);font-weight:700}
  .banner{height:140px;border-radius:12px;background-image:linear-gradient(90deg, rgba(23,111,75,0.12), rgba(46,166,107,0.06));display:flex;align-items:center;justify-content:center;font-weight:800;color:var(--dark);margin-top:14px}

  /* Grid / Cards */
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:14px;margin-top:18px}
  .card{background:var(--card);border-radius:12px;padding:12px;box-shadow:var(--shadow);border:1px solid rgba(0,0,0,0.03)}
  .item-image{height:140px;border-radius:10px;background:#f6f6f6;display:flex;align-items:center;justify-content:center;font-size:28px;color:var(--muted)}
  .item-title{font-weight:800;margin-top:10px}
  .item-meta{color:var(--muted);font-size:13px;margin-top:6px}
  .item-actions{display:flex;gap:8px;margin-top:12px}
  .btn-primary{background:var(--primary);color:white;padding:10px 12px;border-radius:10px;border:0;font-weight:800;cursor:pointer}
  .btn-outline{padding:10px 12px;border-radius:10px;border:1px solid rgba(0,0,0,0.06);background:white;cursor:pointer}

  /* content layout */
  .kpi{display:flex;justify-content:space-between;align-items:center}
  .kpi .num{font-weight:800;font-size:20px}
  .case-row{display:flex;align-items:center;justify-content:space-between;padding:12px;border-radius:10px;border:1px solid #f0f4f6;margin-bottom:10px}
  .badge{padding:6px 10px;border-radius:20px;font-weight:700}
  .badge.open{background:rgba(46,166,107,0.12);color:var(--primary)}
  .badge.closed{background:#f0f2f4;color:#4b5563}

  /* footer */
  footer.site-footer{margin-top:30px;background:#0f1720;color:white;padding:22px}
  footer.site-footer .wrap{display:flex;justify-content:space-between;align-items:center;gap:12px}

  /* pages container */
  .page{display:none;padding-bottom:48px}
  .page.active{display:block}

  /* responsive */
  @media (max-width:1100px){
    .app-layout{padding:0 12px}
    .sidebar{display:none;position:static;height:auto;top:auto}
    .hamburger{display:inline-block}
    nav.main-nav{display:none}
  }
  @media (max-width:640px){
    .grid{grid-template-columns:1fr}
    .hero h1{font-size:20px}
  }

  /* utilities */
  .muted{color:var(--muted)}
  .center{text-align:center}
  form input, form textarea{width:100%;padding:12px;border:1px solid #eef4f2;border-radius:8px}
  .small{font-size:13px;color:var(--muted)}
  .sidebar-footer{margin-top:12px;font-size:13px;color:var(--muted)}
  /* overlay for mobile sidebar */
  .sidebar-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.35);z-index:60}
  .sidebar-open .sidebar-overlay{display:block}
  .sidebar-open .sidebar{display:block;position:fixed;left:12px;top:84px;height:calc(100vh - 108px);z-index:70}
</style>
</head>
<body>
  <header class="topbar" role="banner">
    <div class="wrap">
      <div style="display:flex;align-items:center;gap:10px">
        <button id="hamburger" class="hamburger" aria-label="Open menu" title="Open menu">☰</button>
        <div class="brand" aria-hidden="true">
          <div class="crest">🌿</div>
          <div>
            <div style="font-size:12px;opacity:.9">National Marketplace</div>
            <h1>Cases & Procurement Portal</h1>
          </div>
        </div>
      </div>

      <nav class="main-nav" role="navigation" aria-label="Main">
        <a href="#/" data-link>Home</a>
        <a href="#/market" data-link>Marketplace</a>
        <a href="#/reports" data-link>Reports</a>
        <a href="#/contact" data-link>Contact</a>
        <a href="#/login" class="cta" data-link>Sign in</a>
      </nav>
    </div>
  </header>

  <div id="app-shell" class="app-layout" role="main">
    <!-- Sidebar -->
    <aside id="sidebar" class="sidebar" aria-label="Main navigation">
      <nav>
        <div class="nav-section" role="navigation" aria-label="Primary">
          <a href="#/" class="side-link" data-link data-target="home"><span class="icon">🏠</span><span>Home</span></a>
          <a href="#/dashboard" class="side-link" data-link data-target="dashboard"><span class="icon">📊</span><span>Dashboard</span></a>
          <a href="#/market" class="side-link" data-link data-target="market"><span class="icon">🛒</span><span>Marketplace</span></a>
          <a href="#/reports" class="side-link" data-link data-target="reports"><span class="icon">📁</span><span>Reports</span></a>
          <a href="#/tracking" class="side-link" data-link data-target="tracking"><span class="icon">🔎</span><span>Track Case</span></a>
          <a href="#/contact" class="side-link" data-link data-target="contact"><span class="icon">✉️</span><span>Contact</span></a>
        </div>
        <div class="nav-section">
          <a href="#/profile" class="side-link" data-link data-target="profile"><span class="icon">👤</span><span>Profile</span></a>
          <a href="#/login" class="side-link" data-link data-target="login"><span class="icon">🔐</span><span>Sign in</span></a>
        </div>
      </nav>

      <div class="sidebar-footer">© 2025 • National Marketplace</div>
    </aside>

    <!-- overlay used on small screens -->
    <div id="sidebarOverlay" class="sidebar-overlay" aria-hidden="true"></div>

    <!-- Content area -->
    <div class="content-area">
      <!-- Home -->
      <section id="home" class="page active">
        <div class="panel hero">
          <div>
            <h1>Find cases, tenders and procurement fast</h1>
            <p class="muted">Search by case ID, keywords or reference. Discover trending procurement items and reports.</p>

            <div class="search-large" role="search" aria-label="Search cases">
              <input id="searchMain" placeholder="Search cases, tenders, suppliers or keywords" />
              <button id="searchBtn">Search</button>
            </div>

            <div class="chips" aria-hidden="true">
              <div class="chip" tabindex="0">Procurement</div>
              <div class="chip" tabindex="0">Tenders</div>
              <div class="chip" tabindex="0">Open Cases</div>
              <div class="chip" tabindex="0">Reports</div>
              <div class="chip" tabindex="0">Suppliers</div>
            </div>

            <div class="banner">Featured: Procurement Drive — Learn how to apply</div>

            <h3 style="margin-top:18px">Trending items</h3>
            <div class="grid" id="trendingGrid"></div>
          </div>

          <aside style="min-width:260px;margin-left:18px">
            <div class="panel">
              <h4 style="margin-top:0">Quick analytics</h4>
              <div class="kpi"><div class="num">25</div><div class="muted">Open cases</div></div>
              <div class="kpi" style="margin-top:10px"><div class="num">10</div><div class="muted">Closed</div></div>
            </div>

            <div class="panel" style="margin-top:12px">
              <h4 style="margin-top:0">Notifications</h4>
              <ul style="margin:0;padding-left:18px;color:var(--muted)">
                <li>New tender: Construction supplies</li>
                <li>Case #12345 updated</li>
              </ul>
            </div>

            <div class="panel" style="margin-top:12px">
              <h4 style="margin-top:0">Learn</h4>
              <p class="muted">How to register suppliers • How to submit documents</p>
            </div>
          </aside>
        </div>

        <div style="margin-top:18px">
          <div class="panel">
            <h3 style="margin-top:0">Recent trend</h3>
            <div id="miniChart" style="margin-top:12px"></div>
          </div>

          <div class="panel" style="margin-top:14px">
            <h3 style="margin-top:0">Recent Cases</h3>
            <div style="margin-top:10px">
              <div class="case-row">
                <div><strong>Case #12345</strong><div class="small muted">01/09/2025</div></div>
                <div class="badge open">Open</div>
              </div>
              <div class="case-row">
                <div><strong>Case #12344</strong><div class="small muted">01/06/2025</div></div>
                <div class="badge closed">Closed</div>
              </div>
              <div class="case-row">
                <div><strong>Case #12343</strong><div class="small muted">01/04/2025</div></div>
                <div class="badge open">Open</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Marketplace -->
      <section id="market" class="page">
        <div class="panel">
          <h2 style="margin-top:0">Marketplace — Cases & Procurement</h2>
          <p class="muted">Browse open procurement cases and requests for proposals.</p>
          <div class="grid" id="marketGrid" style="margin-top:14px"></div>
        </div>
      </section>

      <!-- Reports -->
      <section id="reports" class="page">
        <div class="panel">
          <h2 style="margin-top:0">Reports</h2>
          <p class="muted">Downloadable dashboards and CSV exports for analytics teams.</p>
          <table style="width:100%;margin-top:12px;border-collapse:collapse">
            <thead><tr style="text-align:left;color:var(--muted)"><th>Report</th><th>Date</th><th>Action</th></tr></thead>
            <tbody>
              <tr><td>Procurement Summary</td><td>01/09/2025</td><td><button class="btn-outline">Download</button></td></tr>
              <tr><td>Case Timeline</td><td>01/08/2025</td><td><button class="btn-outline">Download</button></td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- Tracking (example page) -->
      <section id="tracking" class="page">
        <div class="panel">
          <h2 style="margin-top:0">Track a Case</h2>
          <p class="muted">Enter a case ID to find the latest status and timeline.</p>
          <div style="display:flex;gap:8px;margin-top:12px">
            <input id="trackingInput" placeholder="Enter case ID (e.g. 12345)" />
            <button id="trackingBtn" class="btn-primary">Lookup</button>
          </div>
          <div id="trackingResult" style="margin-top:12px" class="small muted">No results (demo).</div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="page">
        <div class="panel" style="max-width:820px;margin:0 auto">
          <h2 style="margin-top:0">Contact & Support</h2>
          <p class="muted">For supplier registration and procurement help.</p>
          <form id="contactForm" style="display:grid;gap:10px;margin-top:12px">
            <input name="name" placeholder="Name" required />
            <input name="email" type="email" placeholder="Email" required />
            <textarea name="message" placeholder="Message" required style="min-height:120px"></textarea>
            <div style="display:flex;gap:8px">
              <button type="submit" class="btn-primary">Send message</button>
              <button type="reset" class="btn-outline">Reset</button>
            </div>
          </form>
        </div>
      </section>

      <!-- Login -->
      <section id="login" class="page">
        <div class="panel" style="max-width:520px;margin:20px auto">
          <h2 style="margin-top:0">Sign in</h2>
          <p class="muted">Use your organizational credentials to access dashboards and submissions.</p>
          <form id="loginForm" style="display:grid;gap:10px;margin-top:12px">
            <input name="user" placeholder="User ID or email" required />
            <input name="password" type="password" placeholder="Password" required />
            <div style="display:flex;justify-content:space-between;align-items:center">
              <label class="small"><input type="checkbox" /> Keep me signed in</label>
              <a href="#/contact" data-link class="small">Forgot?</a>
            </div>
            <div style="display:flex;gap:8px">
              <button class="btn-primary" type="submit">Sign in</button>
              <a href="#/market" data-link class="btn-outline">Continue as guest</a>
            </div>
          </form>
        </div>
      </section>

      <!-- Dashboard -->
      <section id="dashboard" class="page">
        <div class="panel">
          <h2 style="margin-top:0">Dashboard</h2>
          <p class="muted">Overview of your submissions, saved items and analytics.</p>
          <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:12px">
            <div class="card"><div style="font-weight:800;font-size:20px">12</div><div class="muted">My submissions</div></div>
            <div class="card"><div style="font-weight:800;font-size:20px">5</div><div class="muted">Saved items</div></div>
            <div class="card"><div style="font-weight:800;font-size:20px">3</div><div class="muted">Pending actions</div></div>
          </div>
        </div>
      </section>

      <!-- Profile (placeholder) -->
      <section id="profile" class="page">
        <div class="panel" style="max-width:720px;margin:20px auto">
          <h2 style="margin-top:0">Profile</h2>
          <p class="muted">User profile and settings (demo).</p>
        </div>
      </section>
    </div>
  </div>

  <footer class="site-footer">
    <div class="wrap">
      <div>
        <div style="font-weight:800">National Marketplace</div>
        <div style="opacity:.9;font-size:13px">© 2025</div>
      </div>
      <div class="small">Support · Terms · Privacy</div>
    </div>
  </footer>

<script>
  // Basic routing + sidebar behaviour
  const pages = document.querySelectorAll('.page');
  const sideLinks = document.querySelectorAll('.side-link');
  const topLinks = document.querySelectorAll('[data-link]');
  const appShell = document.getElementById('app-shell');
  const sidebar = document.getElementById('sidebar');
  const sidebarOverlay = document.getElementById('sidebarOverlay');
  const hamburger = document.getElementById('hamburger');

  function showPage(hash){
    // determine id (default home)
    const route = (hash || '#/').replace('#','') || '/';
    const id = (route.split('/')[1] || 'home') || 'home';
    pages.forEach(p => p.classList.toggle('active', p.id === id));
    // highlight sidebar link
    sideLinks.forEach(link => {
      const target = link.dataset.target || link.getAttribute('href').replace('#/','').replace('/','') || 'home';
      link.classList.toggle('active', target === id);
    });
    // optionally close mobile sidebar after nav
    if(document.body.classList.contains('sidebar-open')) toggleSidebar(false);
    window.scrollTo(0,0);
  }

  function onNavClick(e){
    if(e.target.matches('[data-link]')) {
      e.preventDefault();
      const href = e.target.getAttribute('href');
      location.hash = href;
    } else {
      // handle clicks on elements inside the link (icon/span)
      const parent = e.target.closest('[data-link]');
      if(parent){
        e.preventDefault();
        const href = parent.getAttribute('href');
        location.hash = href;
      }
    }
  }

  window.addEventListener('hashchange', ()=> showPage(location.hash));
  document.addEventListener('click', onNavClick);
  showPage(location.hash);

  // Populate trending and marketplace lists (placeholder items)
  const trending = document.getElementById('trendingGrid');
  for(let i=0;i<6;i++){
    const card = document.createElement('article'); card.className='card';
    card.innerHTML = `<div class="item-image">IMG</div>
      <div class="item-title">Case / Item #${12345 + i}</div>
      <div class="item-meta">Location · Dept · Updated ${i+1}d</div>
      <div class="item-actions"><button class="btn-primary">View</button><button class="btn-outline">Track</button></div>`;
    trending.appendChild(card);
  }
  const marketGrid = document.getElementById('marketGrid');
  for(let i=0;i<9;i++){
    const card = document.createElement('article'); card.className='card';
    card.innerHTML = `<div class="item-image">IMG</div>
      <div class="item-title">Procurement #${5300 + i}</div>
      <div class="item-meta">Closing: 10/09/2025 · Dept</div>
      <div class="item-actions"><button class="btn-primary">Details</button><button class="btn-outline">Save</button></div>`;
    marketGrid.appendChild(card);
  }

  // Mini bar chart (simple SVG)
  (function drawMini(){
    const data = [30,50,80,65,90,72,85];
    const svgNS = 'http://www.w3.org/2000/svg';
    const w = 560, h = 160;
    const svg = document.createElementNS(svgNS,'svg'); svg.setAttribute('viewBox',`0 0 ${w} ${h}`); svg.setAttribute('width','100%'); svg.setAttribute('height','160');
    const max = Math.max(...data);
    data.forEach((d,i)=>{
      const bw = 32, gap=12;
      const x = 10 + i*(bw+gap);
      const barH = (d/max)*120;
      const y = 120 - barH + 20;
      const rect = document.createElementNS(svgNS,'rect');
      rect.setAttribute('x',x); rect.setAttribute('y',y); rect.setAttribute('width',bw); rect.setAttribute('height',barH);
      rect.setAttribute('rx',8); rect.setAttribute('fill','url(#g)');
      svg.appendChild(rect);
      const txt = document.createElementNS(svgNS,'text');
      txt.setAttribute('x', x + bw/2); txt.setAttribute('y', 150); txt.setAttribute('text-anchor','middle');
      txt.setAttribute('font-size','11'); txt.setAttribute('fill','#6b7280'); txt.textContent = ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'][i];
      svg.appendChild(txt);
    });
    const defs = document.createElementNS(svgNS,'defs');
    const lin = document.createElementNS(svgNS,'linearGradient'); lin.setAttribute('id','g'); lin.setAttribute('x1','0'); lin.setAttribute('x2','0'); lin.setAttribute('y1','0'); lin.setAttribute('y2','1');
    const stop1 = document.createElementNS(svgNS,'stop'); stop1.setAttribute('offset','0%'); stop1.setAttribute('stop-color','var(--accent)');
    const stop2 = document.createElementNS(svgNS,'stop'); stop2.setAttribute('offset','100%'); stop2.setAttribute('stop-color','var(--primary)');
    lin.appendChild(stop1); lin.appendChild(stop2); defs.appendChild(lin); svg.appendChild(defs);
    document.getElementById('miniChart').appendChild(svg);
  })();

  // Search behaviour (demo)
  document.getElementById('searchBtn').addEventListener('click', ()=>{
    const q = document.getElementById('searchMain').value.trim();
    if(!q){ alert('Type a case ID or keyword to search'); return; }
    location.hash = '#/market';
    setTimeout(()=> alert('Demo search: "'+q+'". Integrate a search API to return real results.'), 250);
  });

  // Forms (demo handlers)
  document.getElementById('contactForm').addEventListener('submit', (e)=>{
    e.preventDefault(); alert('Thanks — your message was sent (demo).');
    e.target.reset();
  });
  document.getElementById('loginForm').addEventListener('submit', (e)=>{
    e.preventDefault(); location.hash = '#/dashboard';
  });

  // Tracking demo
  document.getElementById('trackingBtn').addEventListener('click', ()=>{
    const q = document.getElementById('trackingInput').value.trim();
    document.getElementById('trackingResult').textContent = q ? `No backend — demo lookup for ${q}` : 'Enter a case ID';
  });

  // Sidebar toggle for small screens
  function toggleSidebar(open){
    if(typeof open === 'undefined') open = !document.body.classList.contains('sidebar-open');
    document.body.classList.toggle('sidebar-open', open);
    sidebarOverlay.setAttribute('aria-hidden', !open);
    hamburger.setAttribute('aria-expanded', open ? 'true' : 'false');
  }
  hamburger.addEventListener('click', ()=> toggleSidebar(true));
  sidebarOverlay.addEventListener('click', ()=> toggleSidebar(false));
  // close sidebar on Esc
  document.addEventListener('keydown', (e)=> { if(e.key === 'Escape') toggleSidebar(false); });

  // Keyboard accessible chips => demo action
  document.querySelectorAll('.chip').forEach(chip=>{
    chip.addEventListener('keypress', e => { if(e.key === 'Enter') alert('Demo filter: ' + chip.textContent); });
  });
</script>
</body>
</html>
