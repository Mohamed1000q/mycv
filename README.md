[index.html](https://github.com/user-attachments/files/23343231/index.html)
index.html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Editable Online CV</title>
  <style>
    :root {
      --accent: #2563eb;
      --muted: #6b7280;
    }
    * { box-sizing: border-box; }
    body {
      font-family: 'Segoe UI', Roboto, sans-serif;
      background: #f3f4f6;
      margin: 0;
      padding: 24px;
      color: #111;
    }
    .card {
      max-width: 900px;
      margin: 0 auto;
      background: #fff;
      border-radius: 12px;
      box-shadow: 0 6px 18px rgba(0,0,0,.08);
      overflow: hidden;
    }
    header {
      display: flex;
      gap: 18px;
      align-items: center;
      padding: 26px;
    }
    .photo {
      width: 110px;
      height: 110px;
      border-radius: 12px;
      background: linear-gradient(135deg,var(--accent),#6b46c1);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      font-weight: 700;
      font-size: 28px;
    }
    h1 { margin: 0; font-size: 22px; }
    .title { color: var(--muted); margin-top: 6px; }
    .contacts {
      display: flex; gap: 10px; flex-wrap: wrap; margin-top: 10px;
    }
    .contact {
      background: #f8fafc;
      padding: 8px 10px;
      border-radius: 8px;
      font-size: 14px;
      color: #111;
    }
    main {
      display: grid;
      grid-template-columns: 1fr 320px;
      gap: 20px;
      padding: 24px;
    }
    .section {
      padding: 16px;
      border-radius: 10px;
    }
    .section h2 {
      margin: 0 0 12px 0;
      font-size: 16px;
      color: var(--accent);
    }
    .item { margin-bottom: 12px; }
    .muted { color: var(--muted); font-size: 14px; }
    aside { padding: 16px; border-left: 1px solid #efefef; }
    .social-list { display: flex; flex-direction: column; gap: 8px; }
    .social-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .btn {
      display: inline-block;
      padding: 8px 10px;
      border-radius: 8px;
      border: 0;
      background: var(--accent);
      color: #fff;
      cursor: pointer;
    }
    .btn.secondary {
      background: #e6eef8;
      color: var(--accent);
    }
    .controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      padding: 16px;
    }
    input[type=text] {
      padding: 8px;
      border-radius: 8px;
      border: 1px solid #ddd;
      width: 100%;
    }
    @media print {
      body { background: #fff; padding: 0; }
      .controls, .btn, header .photo { display: none; }
      main { grid-template-columns: 1fr; }
      .card { box-shadow: none; border-radius: 0; }
    }
  </style>
</head>
<body>
  <div class="card">
    <header>
      <div class="photo" id="photo">MM</div>
      <div class="head-info">
        <h1 contenteditable id="name">Muhammad Mahmoud</h1>
        <div class="title" contenteditable id="headline">Web Designer - Technical Translator</div>
        <div class="contacts">
          <div class="contact" contenteditable id="email">email@example.com</div>
          <div class="contact" contenteditable id="phone">+20 1X XXX XXXX</div>
        </div>
      </div>
      <div style="padding-right:12px">
        <button class="btn" id="saveBtn">Save</button>
        <button class="btn secondary" id="loadBtn">Load</button>
      </div>
    </header>

    <main>
      <section class="section">
        <h2>Profile</h2>
        <div contenteditable id="about" class="muted">
          Write a short summary about yourself — your experience, goals, and key skills.
        </div>

        <h2 style="margin-top:18px">Experience</h2>
        <div id="experiences">
          <div class="item">
            <strong contenteditable class="exp-title">Freelance Web Designer</strong>
            <div class="muted" contenteditable class="exp-period">2022 — Present · Freelance</div>
            <div contenteditable class="exp-desc">Describe your work, tasks, and achievements here.</div>
          </div>
        </div>
        <button class="btn secondary" id="addExp">Add Experience</button>

        <h2 style="margin-top:18px">Skills</h2>
        <div id="skills" contenteditable>HTML, CSS, JavaScript, Translation</div>
      </section>

      <aside>
        <div class="section">
          <h2>Social Links</h2>
          <div class="social-list" id="socialList"></div>
          <div style="margin-top:10px">
            <input type="text" id="newSocialName" placeholder="Platform name (LinkedIn)">
            <input type="text" id="newSocialUrl" placeholder="Profile URL (https://)">
            <div style="display:flex;gap:8px;margin-top:8px">
              <button class="btn" id="addSocial">Add Link</button>
              <button class="btn secondary" id="clearSocial">Clear</button>
            </div>
          </div>
        </div>

        <div class="section" style="margin-top:12px">
          <h2>Education</h2>
          <div contenteditable id="education" class="muted">University Name · Major · Years</div>
        </div>

        <div class="section" style="margin-top:12px">
          <h2>Quick Actions</h2>
          <div class="controls">
            <button class="btn" id="exportHtml">Download HTML</button>
            <button class="btn" id="printBtn">Print / PDF</button>
            <button class="btn secondary" id="resetBtn">Reset</button>
          </div>
        </div>
      </aside>
    </main>
  </div>

  <script>
    const STORAGE_KEY = 'editable_cv_en_v1';
    function qs(id){return document.getElementById(id);}
    const defaultData = {
      name: qs('name').innerText,
      headline: qs('headline').innerText,
      email: qs('email').innerText,
      phone: qs('phone').innerText,
      about: qs('about').innerText,
      experiences: [{title: 'Freelance Web Designer', period: '2022 — Present', desc: 'Describe your work.'}],
      skills: qs('skills').innerText,
      education: qs('education').innerText,
      social: [{name:'LinkedIn', url:'https://linkedin.com'}, {name:'GitHub', url:'https://github.com'}]
    };
    function renderSocial(list){
      const c = qs('socialList');
      c.innerHTML='';
      list.forEach((s,i)=>{
        const row=document.createElement('div');
        row.className='social-row';
        row.innerHTML=`<div style="flex:1"><strong contenteditable class='s-name'>${s.name}</strong>
        <div contenteditable class='s-url muted'>${s.url}</div></div>
        <div><button class='btn' data-i='${i}' data-a='save'>Save</button>
        <button class='btn secondary' data-i='${i}' data-a='del'>Delete</button></div>`;
        c.appendChild(row);
      });
    }
    function loadState(){try{const raw=localStorage.getItem(STORAGE_KEY);return raw?JSON.parse(raw):null}catch{return null}}
    let state = loadState() || defaultData;
    function applyState(){
      qs('name').innerText=state.name;
      qs('headline').innerText=state.headline;
      qs('email').innerText=state.email;
      qs('phone').innerText=state.phone;
      qs('about').innerText=state.about;
      qs('skills').innerText=state.skills;
      qs('education').innerText=state.education;
      const expBox=qs('experiences');
      expBox.innerHTML='';
      state.experiences.forEach(e=>{
        const div=document.createElement('div');
        div.className='item';
        div.innerHTML=`<strong contenteditable class='exp-title'>${e.title}</strong>
        <div class='muted' contenteditable class='exp-period'>${e.period}</div>
        <div contenteditable class='exp-desc'>${e.desc}</div>`;
        expBox.appendChild(div);
      });
      renderSocial(state.social);
      updatePhoto();
    }
    function saveState(){
      state.name=qs('name').innerText;
      state.headline=qs('headline').innerText;
      state.email=qs('email').innerText;
      state.phone=qs('phone').innerText;
      state.about=qs('about').innerText;
      state.skills=qs('skills').innerText;
      state.education=qs('education').innerText;
      state.experiences=Array.from(document.querySelectorAll('#experiences .item')).map(i=>({
        title:i.querySelector('.exp-title').innerText,
        period:i.querySelector('.exp-period').innerText,
        desc:i.querySelector('.exp-desc').innerText
      }));
      state.social=Array.from(document.querySelectorAll('#socialList .social-row')).map(r=>({
        name:r.querySelector('.s-name').innerText,
        url:r.querySelector('.s-url').innerText
      }));
      localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
      alert('Saved locally!');
      updatePhoto();
    }
    qs('saveBtn').addEventListener('click',saveState);
    qs('loadBtn').addEventListener('click',()=>{state=loadState()||defaultData;applyState();alert('Loaded from storage!')});
    qs('addExp').addEventListener('click',()=>{state.experiences.push({title:'Job Title',period:'Year - Year',desc:'Details...'});applyState();});
    qs('addSocial').addEventListener('click',()=>{
      const name=qs('newSocialName').value.trim()||'Platform';
      const url=qs('newSocialUrl').value.trim()||'#';
      state.social.push({name,url});
      qs('newSocialName').value='';
      qs('newSocialUrl').value='';
      renderSocial(state.social);
    });
    qs('clearSocial').addEventListener('click',()=>{if(confirm('Clear all links?')){state.social=[];renderSocial(state.social)}});
    document.getElementById('socialList').addEventListener('click',e=>{
      const b=e.target.closest('button');if(!b)return;
      const i=Number(b.dataset.i);const a=b.dataset.a;
      if(a=='del'){state.social.splice(i,1);renderSocial(state.social);}
      else if(a=='save'){saveState();}
    });
    qs('exportHtml').addEventListener('click',()=>{
      saveState();
      const html=`<!doctype html><html><meta charset='utf-8'><body>${document.querySelector('.card').outerHTML}</body></html>`;
      const blob=new Blob([html],{type:'text/html'});
      const url=URL.createObjectURL(blob);
      const a=document.createElement('a');
      a.href=url;a.download=(state.name||'cv')+'.html';
      document.body.appendChild(a);a.click();a.remove();URL.revokeObjectURL(url);
    });
    qs('printBtn').addEventListener('click',()=>window.print());
    qs('resetBtn').addEventListener('click',()=>{
      if(confirm('Reset all fields?')){localStorage.removeItem(STORAGE_KEY);state=JSON.parse(JSON.stringify(defaultData));applyState();}
    });
    function updatePhoto(){
      const initials=(state.name||'').split(' ').map(p=>p[0]||'').slice(0,2).join('').toUpperCase()||'MM';
      qs('photo').innerText=initials;
    }
    applyState();
    document.addEventListener('focusout',()=>{if(window._t)clearTimeout(window._t);window._t=setTimeout(saveState,800);});
  </script>
</body>
</html>
