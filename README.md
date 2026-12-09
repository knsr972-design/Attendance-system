<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#10233B">
<title>الحضور الذكي — متوسطة كفاح البروف</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%2310233B'/%3E%3Cpath d='M256 70l128 44v112c0 84-54 150-128 186-74-36-128-102-128-186V114z' fill='%23D4A017'/%3E%3Cpath d='M170 215c32-14 62-12 86 8 24-20 54-22 86-8v102c-32-14-62-12-86 8-24-20-54-22-86-8z' fill='%2310233B'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600&family=Noto+Kufi+Arabic:wght@600;700&display=swap" rel="stylesheet">

<style>
:root{
  --bg:#EEF2F6; --surface:#FFFFFF; --surface-2:#F5F8FB; --ink:#10233B; --muted:#586A7E; --line:#DCE4EC;
  --navy:#10233B; --navy-2:#183759; --gold:#D4A017; --accent:#1F5F8B;
  --primary:#10233B; --on-primary:#FFFFFF;
  --ok:#1C7A50; --ok-bg:#E2F4EA; --ok-solid:#1C7A50;
  --late:#8A5A00; --late-bg:#FFF0C7;
  --bad:#B3342F; --bad-bg:#FBE4E2; --bad-solid:#B3342F;
  --info:#1F5F8B; --info-bg:#E4EEF7;
  --shadow:0 1px 2px rgba(16,35,59,.06),0 6px 18px rgba(16,35,59,.06);
  --display:'Noto Kufi Arabic','IBM Plex Sans Arabic',Tahoma,sans-serif;
  --body:'IBM Plex Sans Arabic','Segoe UI',Tahoma,sans-serif;
}
@media (prefers-color-scheme: dark){
  :root{
    --bg:#0B1521; --surface:#13243A; --surface-2:#0F1D2F; --ink:#E8EEF5; --muted:#9AAABB; --line:#26394F;
    --accent:#6FB1E0; --primary:#3B82BF; --on-primary:#FFFFFF;
    --ok:#5FD39B; --ok-bg:#123A2A; --late:#F0C14B; --late-bg:#3B2E0B;
    --bad:#FF8A84; --bad-bg:#3F1A19; --info:#8CC4EE; --info-bg:#17304A;
    --shadow:0 1px 2px rgba(0,0,0,.3),0 6px 18px rgba(0,0,0,.25);
  }
}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:400 15px/1.7 var(--body);-webkit-tap-highlight-color:transparent}
h1,h2,h3{font-family:var(--display);margin:0;line-height:1.45}
h2{font-size:17px} h3{font-size:15.5px}
p{margin:0}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
[hidden],.hidden{display:none!important}
.muted{color:var(--muted)} .tiny{font-size:12.5px}
.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.print-only,.print-block{display:none}
bdi{unicode-bidi:isolate}

/* ===== هيكل التطبيق ===== */
.app{min-height:100vh;display:grid;grid-template-columns:minmax(0,1fr)}
.side{display:none}
.content{min-width:0;padding-bottom:calc(84px + env(safe-area-inset-bottom))}
.topbar{position:sticky;top:0;z-index:30;background:var(--navy);color:#fff;padding:10px 16px;padding-top:calc(10px + env(safe-area-inset-top));display:grid;gap:10px;box-shadow:0 2px 10px rgba(16,35,59,.25)}
.tb-brand{display:flex;align-items:center;gap:10px}
.tb-brand svg{width:28px;height:33px;flex:none}
.tb-brand b{font:700 16px/1.3 var(--display)}
.tb-title{display:none}
.tb-ctrl{display:flex;align-items:center;gap:8px}
.tb-ctrl select{flex:1;min-width:0;min-height:42px;padding:0 12px;border-radius:10px;border:1px solid rgba(255,255,255,.3);background:rgba(255,255,255,.1);color:#fff;font-weight:600}
.tb-ctrl select option{color:#10233B;background:#fff}
.sync{display:inline-flex;align-items:center;gap:7px;min-height:42px;padding:0 12px;border-radius:10px;border:1px solid rgba(255,255,255,.3);background:rgba(255,255,255,.1);color:#fff;font-size:13px;font-weight:600;white-space:nowrap}
.sync .dot{width:9px;height:9px;border-radius:50%;background:#9AAABB;flex:none}
.sync[data-s=ok] .dot{background:#4ADE9B}
.sync[data-s=busy] .dot{background:#6FB1E0;animation:pulse 1s ease-in-out infinite}
.sync[data-s=pending] .dot,.sync[data-s=offline] .dot{background:#F0C14B}
.sync[data-s=error] .dot{background:#FF6B63}
@keyframes pulse{50%{opacity:.35}}
main{padding:16px;max-width:1180px;margin:0 auto}
.view{display:grid;gap:16px}

@media(min-width:1024px){
  .app{grid-template-columns:276px minmax(0,1fr)}
  .side{display:flex;flex-direction:column;gap:6px;background:var(--navy);color:#fff;position:sticky;top:0;height:100vh;padding:22px 16px}
  .side .brand{display:flex;align-items:center;gap:12px;padding:4px 8px 18px;margin-bottom:8px;border-bottom:1px solid rgba(255,255,255,.14)}
  .side .brand svg{width:44px;height:52px;flex:none}
  .side .brand b{display:block;font:700 17px/1.35 var(--display)}
  .side .brand span{font-size:12.5px;color:#B9C7D8}
  .side nav{display:grid;gap:4px}
  .side nav button{display:flex;align-items:center;gap:12px;min-height:46px;padding:0 14px;border-radius:10px;border:0;background:transparent;color:#C9D6E6;font-weight:600;text-align:right;border-inline-start:3px solid transparent}
  .side nav button:hover{background:rgba(255,255,255,.07);color:#fff}
  .side nav button[aria-current=page]{background:rgba(255,255,255,.12);color:#fff;border-inline-start-color:var(--gold)}
  .side nav svg{width:22px;height:22px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
  .side .foot{margin-top:auto;font-size:12px;color:#8FA3BA;padding:0 8px}
  .content{padding-bottom:32px}
  .topbar{background:var(--surface);color:var(--ink);box-shadow:none;border-bottom:1px solid var(--line);grid-template-columns:1fr auto;align-items:center;padding:14px 32px}
  .tb-brand{display:none}
  .tb-title{display:block;font-size:20px}
  .tb-ctrl select{background:var(--surface-2);color:var(--ink);border-color:var(--line);min-width:230px}
  .tb-ctrl select option{color:inherit}
  .sync{background:var(--surface-2);color:var(--ink);border-color:var(--line)}
  main{padding:24px 32px}
  .tabbar{display:none!important}
}

/* ===== مكونات ===== */
.card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:18px;box-shadow:var(--shadow)}
.card-head{display:flex;justify-content:space-between;align-items:flex-start;gap:10px;margin-bottom:14px}
.card-head p{margin-top:2px;font-size:13px;color:var(--muted)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;min-height:44px;padding:0 18px;border-radius:10px;border:1px solid var(--line);background:var(--surface);font-weight:600;text-align:center;line-height:1.3}
.btn:hover{background:var(--surface-2)}
.btn-primary{background:var(--primary);color:var(--on-primary);border-color:transparent}
.btn-primary:hover{background:var(--primary);filter:brightness(1.12)}
.btn-ok{background:var(--ok-solid);color:#fff;border-color:transparent}
.btn-ok:hover{background:var(--ok-solid);filter:brightness(1.1)}
.btn-bad{background:var(--bad-solid);color:#fff;border-color:transparent}
.btn-bad:hover{background:var(--bad-solid);filter:brightness(1.1)}
.btn-ghost-bad{color:var(--bad);border-color:transparent;background:transparent}
.btn-ghost-bad:hover{background:var(--bad-bg)}
.btn-sm{min-height:36px;padding:0 12px;font-size:13px;border-radius:8px}
.btn-block{width:100%}
.btn:disabled{opacity:.5;cursor:not-allowed;filter:none}
.btn-row{display:flex;flex-wrap:wrap;gap:10px}
.icon-btn{width:40px;height:40px;border-radius:50%;border:0;background:transparent;font-size:26px;line-height:1;color:var(--muted)}
.icon-btn:hover{background:var(--surface-2)}

.field{display:grid;gap:5px;margin-bottom:14px}
.field>label,.lbl{font-weight:600;font-size:13.5px}
.field small{color:var(--muted);font-size:12.5px}
input[type=text],input[type=password],input[type=date],input[type=month],input[type=time],input[type=search],input[type=url],select,textarea{
  width:100%;min-height:44px;padding:0 12px;border:1px solid var(--line);border-radius:10px;background:var(--surface-2)}
textarea{padding:10px 12px;line-height:1.5;resize:vertical}
input:focus,select:focus,textarea:focus{border-color:var(--accent)}
.ltr{direction:ltr;text-align:left}
.check{display:flex;gap:10px;align-items:flex-start;font-size:13.5px;margin:14px 0;padding:12px 14px;border-radius:10px;background:var(--info-bg)}
.check input{width:20px;height:20px;margin-top:3px;flex:none}
.msg{min-height:22px;margin-top:8px;font-size:13.5px;font-weight:600}
.msg.ok{color:var(--ok)} .msg.bad{color:var(--bad)} .msg.info{color:var(--info)}
.note{font-size:13px;padding:10px 14px;border-radius:10px;background:var(--late-bg);color:var(--late)}
.note.info{background:var(--info-bg);color:var(--info)}
hr{border:0;border-top:1px solid var(--line);margin:16px 0}

.badge{display:inline-block;padding:2px 11px;border-radius:999px;font-size:12.5px;font-weight:600;white-space:nowrap}
.b-ok,.st-present{background:var(--ok-bg);color:var(--ok)}
.b-late,.st-late{background:var(--late-bg);color:var(--late)}
.b-bad,.st-absent{background:var(--bad-bg);color:var(--bad)}
.b-info,.st-excused{background:var(--info-bg);color:var(--info)}

.avatar{width:44px;height:44px;border-radius:50%;object-fit:cover;flex:none;background:var(--info-bg);color:var(--info);display:grid;place-content:center;font:700 16px var(--display);border:2px solid var(--surface);box-shadow:0 0 0 1px var(--line)}
.empty{padding:28px 12px;text-align:center;color:var(--muted);font-size:14px}
.empty b{display:block;color:var(--ink);font-size:15px;margin-bottom:2px}

/* مؤشرات */
.kpis{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
@media(min-width:760px){.kpis{grid-template-columns:repeat(4,minmax(0,1fr))}}
.kpi{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px 16px;box-shadow:var(--shadow);border-top:4px solid var(--line)}
.kpi span{display:block;font-size:13px;color:var(--muted)}
.kpi b{display:block;font:700 30px/1.25 var(--display);font-variant-numeric:tabular-nums}
.kpi small{display:block;min-height:20px;font-size:12.5px;color:var(--muted)}
.kpi.ok{border-top-color:var(--ok-solid)} .kpi.ok b{color:var(--ok)}
.kpi.bad{border-top-color:var(--bad-solid)} .kpi.bad b{color:var(--bad)}
.kpi.rate{border-top-color:var(--gold)}
.bar{height:6px;border-radius:99px;background:var(--line);overflow:hidden;margin-top:4px}
.bar i{display:block;height:100%;background:var(--gold);border-radius:99px}

/* الماسح */
.split{display:grid;gap:16px}
@media(min-width:1024px){.split{grid-template-columns:minmax(0,1.7fr) minmax(300px,1fr);align-items:start}}
.stage{position:relative;background:#0A1320;border-radius:14px;overflow:hidden;min-height:260px;display:flex;align-items:center;justify-content:center}
.stage video{display:block;width:100%;height:auto}
.stage video.mirror{transform:scaleX(-1)}
.stage canvas{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.stage::before{content:"";position:absolute;inset:14px;pointer-events:none;z-index:2;
  background:
   linear-gradient(var(--gold),var(--gold)) top right/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) top right/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) top left/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) top left/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) bottom right/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) bottom right/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) bottom left/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) bottom left/3px 26px no-repeat}
.stage .placeholder{position:absolute;inset:0;display:grid;place-content:center;justify-items:center;text-align:center;color:#9FB0C4;padding:28px;gap:6px}
.stage .placeholder strong{color:#E8EEF5;font-family:var(--display);font-size:16px}
.live-chip{position:absolute;top:22px;right:22px;z-index:3;background:rgba(10,19,32,.8);color:#fff;border:1px solid rgba(212,160,23,.7);padding:3px 12px;border-radius:999px;font-size:13px;font-weight:600}
.last-seen{position:absolute;z-index:3;inset-inline:18px;bottom:18px;display:flex;align-items:center;gap:12px;background:rgba(28,122,80,.95);color:#fff;padding:10px 14px;border-radius:12px;transform:translateY(130%);opacity:0;visibility:hidden;transition:transform .25s,opacity .25s,visibility .25s}
.last-seen.show{transform:none;opacity:1;visibility:visible}
.last-seen .avatar{width:40px;height:40px;border-color:rgba(255,255,255,.7)}
.last-seen b{display:block;font-size:15px;line-height:1.3}
.last-seen small{opacity:.9}
.status-line{margin-top:12px;font-size:13.5px;color:var(--muted)}
.status-line b{color:var(--accent)}
.feed{display:grid;gap:8px;max-height:520px;overflow:auto;align-content:start}
.row{display:flex;align-items:center;gap:12px;padding:9px 12px;border:1px solid var(--line);border-radius:10px;background:var(--surface-2)}
.row .who{flex:1;min-width:0}
.row .who strong{display:block;font-size:14.5px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .who small{color:var(--muted);font-size:12.5px}
.row .end{text-align:left;font-size:12.5px;color:var(--muted);display:grid;gap:2px;justify-items:end}
.count{background:var(--info-bg);color:var(--info);border-radius:999px;padding:1px 12px;font-weight:700;font-size:13px}

/* الطلاب */
.toolbar{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.toolbar .search{flex:1 1 220px}
.toolbar .search input{background:var(--surface)}
.student-grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(270px,1fr))}
.s-card{display:grid;gap:12px;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px;box-shadow:var(--shadow)}
.s-card .top{display:flex;gap:12px;align-items:center}
.s-card .avatar{width:52px;height:52px}
.s-card strong{display:block;font-size:15px;line-height:1.35}
.s-card small{color:var(--muted);font-size:12.5px}
.s-card .acts{display:flex;gap:8px}
.s-card .acts .btn{flex:1}

/* الجداول */
.tools{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:14px;align-items:flex-end}
.tools .field{margin:0;flex:1 1 160px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:14px}
.table-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
table{width:100%;border-collapse:collapse;font-size:14px;background:var(--surface)}
th{background:var(--surface-2);text-align:right;padding:11px 12px;font-size:12.5px;color:var(--muted);border-bottom:1px solid var(--line);white-space:nowrap;font-weight:600}
td{padding:9px 12px;border-bottom:1px solid var(--line);vertical-align:middle}
tbody tr:last-child td{border-bottom:0}
tbody tr:nth-child(even) td{background:var(--surface-2)}
td.who{display:flex;align-items:center;gap:12px;min-width:200px}
td.who strong{display:block;line-height:1.35}
td.who small{color:var(--muted);font-size:12.5px}
td.num{white-space:nowrap;font-variant-numeric:tabular-nums}
.status-select{min-height:38px;width:auto;min-width:118px;font-weight:600;border-radius:8px;padding:0 10px}
tr.low td{background:var(--bad-bg)!important}

/* الإعدادات */
.settings{display:grid;gap:16px}
@media(min-width:1024px){.settings{grid-template-columns:1fr 1fr;align-items:start}.settings .wide{grid-column:1/-1}}
.stack{display:grid;gap:12px}
.cls-item{display:flex;align-items:center;gap:8px;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:var(--surface-2)}
.cls-item.active{border-color:var(--gold);background:var(--info-bg)}
.cls-item .who{flex:1;min-width:0}
.cls-item small{color:var(--muted);display:block;font-size:12.5px}
details{border:1px solid var(--line);border-radius:10px;padding:2px 14px;background:var(--surface-2)}
details summary{cursor:pointer;font-weight:600;padding:10px 0}
details ol{margin:0 0 12px;padding-inline-start:22px;display:grid;gap:6px;font-size:14px}
.cloud-state{display:flex;align-items:center;gap:10px;padding:12px 14px;border-radius:10px;background:var(--surface-2);border:1px solid var(--line);font-weight:600}
.cloud-state .dot{width:11px;height:11px;border-radius:50%;background:#9AAABB;flex:none}
.cloud-state[data-s=ok] .dot{background:#2EB872}
.cloud-state[data-s=pending] .dot,.cloud-state[data-s=offline] .dot{background:#E0A81B}
.cloud-state[data-s=error] .dot{background:#E5483F}
.cloud-state[data-s=busy] .dot{background:#4C9BD6}

.banner{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap;padding:11px 16px;border-radius:12px;background:var(--late-bg);color:var(--late);font-size:13.5px;font-weight:600;margin-bottom:16px}

/* النوافذ */
.modal{position:fixed;inset:0;z-index:80;background:rgba(8,16,28,.62);display:flex;align-items:flex-end;justify-content:center}
.modal.top{z-index:85}
.sheet{background:var(--surface);color:var(--ink);width:100%;max-height:94vh;display:flex;flex-direction:column;border-radius:18px 18px 0 0;box-shadow:0 -8px 40px rgba(0,0,0,.3)}
@media(min-width:700px){.modal{align-items:center;padding:24px}.sheet{width:min(560px,100%);border-radius:16px;max-height:90vh}.sheet.lg{width:min(860px,100%)}}
.sheet-head{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:14px 18px;border-bottom:1px solid var(--line)}
.sheet-body{padding:18px;overflow:auto}
.sheet-foot{display:flex;gap:10px;justify-content:flex-start;flex-wrap:wrap;padding:14px 18px;padding-bottom:calc(14px + env(safe-area-inset-bottom));border-top:1px solid var(--line);background:var(--surface-2);border-radius:0 0 16px 16px}
.sheet-foot .btn{flex:1 1 auto}
@media(min-width:700px){.sheet-foot .btn{flex:0 0 auto;min-width:120px}}
.dlg-msg{white-space:pre-line;line-height:1.8}
.reg-grid{display:grid;gap:16px}
@media(min-width:700px){.reg-grid{grid-template-columns:1fr 1fr}}
.reg-stage{background:#0A1320;border-radius:12px;min-height:210px;display:grid;place-items:center;overflow:hidden}
.reg-stage video,.reg-stage img{width:100%;max-height:300px;object-fit:contain;display:block}
.reg-stage video.mirror{transform:scaleX(-1)}
.reg-stage .ph{color:#9FB0C4;font-size:13px;padding:16px;text-align:center}
.samples-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin:16px 0 10px}
.samples{display:flex;flex-wrap:wrap;gap:10px;min-height:66px}
.sample{position:relative;width:66px;height:66px}
.sample img{width:66px;height:66px;border-radius:10px;object-fit:cover;border:2px solid var(--ok-solid)}
.sample button{position:absolute;top:-7px;left:-7px;width:24px;height:24px;border-radius:50%;border:0;background:var(--bad-solid);color:#fff;line-height:1;font-size:16px}
.sample-empty{display:grid;place-items:center;width:100%;border:2px dashed var(--line);border-radius:10px;color:var(--muted);font-size:13px;padding:14px;text-align:center}
.file-pre{width:100%;min-height:120px;font:12.5px/1.5 ui-monospace,Menlo,Consolas,monospace;direction:ltr;text-align:left;background:var(--surface-2)}
.file-meta{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:10px;font-size:13.5px}

/* الشريط السفلي */
.tabbar{position:fixed;inset:auto 0 0 0;background:var(--surface);border-top:1px solid var(--line);display:grid;grid-template-columns:repeat(5,1fr);padding-bottom:env(safe-area-inset-bottom);z-index:40;box-shadow:0 -4px 16px rgba(16,35,59,.08)}
.tabbar button{background:none;border:0;border-top:3px solid transparent;padding:8px 2px 6px;display:grid;justify-items:center;gap:2px;font-size:12px;font-weight:600;color:var(--muted);min-height:60px}
.tabbar svg{width:24px;height:24px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.tabbar button[aria-current=page]{color:var(--accent);border-top-color:var(--gold)}

.toast{position:fixed;left:50%;bottom:calc(86px + env(safe-area-inset-bottom));transform:translate(-50%,20px);background:var(--navy);color:#fff;padding:11px 20px;border-radius:12px;font-size:14px;font-weight:600;opacity:0;pointer-events:none;transition:opacity .2s,transform .2s;z-index:95;max-width:90vw;text-align:center;border-inline-start:4px solid var(--gold);box-shadow:0 8px 24px rgba(0,0,0,.3)}
.toast.show{opacity:1;torder-top-color:var(--ok-solid)} .kpi.ok b{color:var(--ok)}
.kpi.bad{border-top-color:var(--bad-solid)} .kpi.bad b{color:var(--bad)}
.kpi.rate{border-top-color:var(--gold)}
.bar{height:6px;border-radius:99px;background:var(--line);overflow:hidden;margin-top:4px}
.bar i{display:block;height:100%;background:var(--gold);border-radius:99px}

/* الماسح */
.split{display:grid;gap:16px}
@media(min-width:1024px){.split{grid-template-columns:minmax(0,1.7fr) minmax(300px,1fr);align-items:start}}
.stage{position:relative;background:#0A1320;border-radius:14px;overflow:hidden;min-height:260px;display:flex;align-items:center;justify-content:center}
.stage video{display:block;width:100%;height:auto}
.stage video.mirror{transform:scaleX(-1)}
.stage canvas{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.stage::before{content:"";position:absolute;inset:14px;pointer-events:none;z-index:2;
  background:
   linear-gradient(var(--gold),var(--gold)) top right/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) top right/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) top left/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) top left/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) bottom right/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) bottom right/3px 26px no-repeat,
   linear-gradient(var(--gold),var(--gold)) bottom left/26px 3px no-repeat,linear-gradient(var(--gold),var(--gold)) bottom left/3px 26px no-repeat}
.stage .placeholder{position:absolute;inset:0;display:grid;place-content:center;justify-items:center;text-align:center;color:#9FB0C4;padding:28px;gap:6px}
.stage .placeholder strong{color:#E8EEF5;font-family:var(--display);font-size:16px}
.live-chip{position:absolute;top:22px;right:22px;z-index:3;background:rgba(10,19,32,.8);color:#fff;border:1px solid rgba(212,160,23,.7);padding:3px 12px;border-radius:999px;font-size:13px;font-weight:600}
.last-seen{position:absolute;z-index:3;inset-inline:18px;bottom:18px;display:flex;align-items:center;gap:12px;background:rgba(28,122,80,.95);color:#fff;padding:10px 14px;border-radius:12px;transform:translateY(130%);opacity:0;visibility:hidden;transition:transform .25s,opacity .25s,visibility .25s}
.last-seen.show{transform:none;opacity:1;visibility:visible}
.last-seen .avatar{width:40px;height:40px;border-color:rgba(255,255,255,.7)}
.last-seen b{display:block;font-size:15px;line-height:1.3}
.last-seen small{opacity:.9}
.status-line{margin-top:12px;font-size:13.5px;color:var(--muted)}
.status-line b{color:var(--accent)}
.feed{display:grid;gap:8px;max-height:520px;overflow:auto;align-content:start}
.row{display:flex;align-items:center;gap:12px;padding:9px 12px;border:1px solid var(--line);border-radius:10px;background:var(--surface-2)}
.row .who{flex:1;min-width:0}
.row .who strong{display:block;font-size:14.5px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .who small{color:var(--muted);font-size:12.5px}
.row .end{text-align:left;font-size:12.5px;color:var(--muted);display:grid;gap:2px;justify-items:end}
.count{background:var(--info-bg);color:var(--info);border-radius:999px;padding:1px 12px;font-weight:700;font-size:13px}

/* الطلاب */
.toolbar{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.toolbar .search{flex:1 1 220px}
.toolbar .search input{background:var(--surface)}
.student-grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(270px,1fr))}
.s-card{display:grid;gap:12px;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px;box-shadow:var(--shadow)}
.s-card .top{display:flex;gap:12px;align-items:center}
.s-card .avatar{width:52px;height:52px}
.s-card strong{display:block;font-size:15px;line-height:1.35}
.s-card small{color:var(--muted);font-size:12.5px}
.s-card .acts{display:flex;gap:8px}
.s-card .acts .btn{flex:1}

/* الجداول */
.tools{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:14px;align-items:flex-end}
.tools .field{margin:0;flex:1 1 160px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:14px}
.table-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
table{width:100%;border-collapse:collapse;font-size:14px;background:var(--surface)}
th{background:var(--surface-2);text-align:right;padding:11px 12px;font-size:12.5px;color:var(--muted);border-bottom:1px solid var(--line);white-space:nowrap;font-weight:600}
td{padding:9px 12px;border-bottom:1px solid var(--line);vertical-align:middle}
tbody tr:last-child td{border-bottom:0}
tbody tr:nth-child(even) td{background:var(--surface-2)}
td.who{display:flex;align-items:center;gap:12px;min-width:200px}
td.who strong{display:block;line-height:1.35}
td.who small{color:var(--muted);font-size:12.5px}
td.num{white-space:nowrap;font-variant-numeric:tabular-nums}
.status-select{min-height:38px;width:auto;min-width:118px;font-weight:600;border-radius:8px;padding:0 10px}
tr.low td{background:var(--bad-bg)!important}

/* الإعدادات */
.settings{display:grid;gap:16px}
@media(min-width:1024px){.settings{grid-template-columns:1fr 1fr;align-items:start}.settings .wide{grid-column:1/-1}}
.stack{display:grid;gap:12px}
.cls-item{display:flex;align-items:center;gap:8px;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:var(--surface-2)}
.cls-item.active{border-color:var(--gold);background:var(--info-bg)}
.cls-item .who{flex:1;min-width:0}
.cls-item small{color:var(--muted);display:block;font-size:12.5px}
details{border:1px solid var(--line);border-radius:10px;padding:2px 14px;background:var(--surface-2)}
details summary{cursor:pointer;font-weight:600;padding:10px 0}
details ol{margin:0 0 12px;padding-inline-start:22px;display:grid;gap:6px;font-size:14px}
.cloud-state{display:flex;align-items:center;gap:10px;padding:12px 14px;border-radius:10px;background:var(--surface-2);border:1px solid var(--line);font-weight:600}
.cloud-state .dot{width:11px;height:11px;border-radius:50%;background:#9AAABB;flex:none}
.cloud-state[data-s=ok] .dot{background:#2EB872}
.cloud-state[data-s=pending] .dot,.cloud-state[data-s=offline] .dot{background:#E0A81B}
.cloud-state[data-s=error] .dot{background:#E5483F}
.cloud-state[data-s=busy] .dot{background:#4C9BD6}

.banner{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap;padding:11px 16px;border-radius:12px;background:var(--late-bg);color:var(--late);font-size:13.5px;font-weight:600;margin-bottom:16px}

/* النوافذ */
.modal{position:fixed;inset:0;z-index:80;background:rgba(8,16,28,.62);display:flex;align-items:flex-end;justify-content:center}
.modal.top{z-index:85}
.sheet{background:var(--surface);color:var(--ink);width:100%;max-height:94vh;display:flex;flex-direction:column;border-radius:18px 18px 0 0;box-shadow:0 -8px 40px rgba(0,0,0,.3)}
@media(min-width:700px){.modal{align-items:center;padding:24px}.sheet{width:min(560px,100%);border-radius:16px;max-height:90vh}.sheet.lg{width:min(860px,100%)}}
.sheet-head{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:14px 18px;border-bottom:1px solid var(--line)}
.sheet-body{padding:18px;overflow:auto}
.sheet-foot{display:flex;gap:10px;justify-content:flex-start;flex-wrap:wrap;padding:14px 18px;padding-bottom:calc(14px + env(safe-area-inset-bottom));border-top:1px solid var(--line);background:var(--surface-2);border-radius:0 0 16px 16px}
.sheet-foot .btn{flex:1 1 auto}
@media(min-width:700px){.sheet-foot .btn{flex:0 0 auto;min-width:120px}}
.dlg-msg{white-space:pre-line;line-height:1.8}
.reg-grid{display:grid;gap:16px}
@media(min-width:700px){.reg-grid{grid-template-columns:1fr 1fr}}
.reg-stage{background:#0A1320;border-radius:12px;min-height:210px;display:grid;place-items:center;overflow:hidden}
.reg-stage video,.reg-stage img{width:100%;max-height:300px;object-fit:contain;display:block}
.reg-stage video.mirror{transform:scaleX(-1)}
.reg-stage .ph{color:#9FB0C4;font-size:13px;padding:16px;text-align:center}
.samples-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin:16px 0 10px}
.samples{display:flex;flex-wrap:wrap;gap:10px;min-height:66px}
.sample{position:relative;width:66px;height:66px}
.sample img{width:66px;height:66px;border-radius:10px;object-fit:cover;border:2px solid var(--ok-solid)}
.sample button{position:absolute;top:-7px;left:-7px;width:24px;height:24px;border-radius:50%;border:0;background:var(--bad-solid);color:#fff;line-height:1;font-size:16px}
.sample-empty{display:grid;place-items:center;width:100%;border:2px dashed var(--line);border-radius:10px;color:var(--muted);font-size:13px;padding:14px;text-align:center}
.file-pre{width:100%;min-height:120px;font:12.5px/1.5 ui-monospace,Menlo,Consolas,monospace;direction:ltr;text-align:left;background:var(--surface-2)}
.file-meta{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:10px;font-size:13.5px}

/* الشريط السفلي */
.tabbar{position:fixed;inset:auto 0 0 0;background:var(--surface);border-top:1px solid var(--line);display:grid;grid-template-columns:repeat(5,1fr);padding-bottom:env(safe-area-inset-bottom);z-index:40;box-shadow:0 -4px 16px rgba(16,35,59,.08)}
.tabbar button{background:none;border:0;border-top:3px solid transparent;padding:8px 2px 6px;display:grid;justify-items:center;gap:2px;font-size:12px;font-weight:600;color:var(--muted);min-height:60px}
.tabbar svg{width:24px;height:24px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.tabbar button[aria-current=page]{color:var(--accent);border-top-color:var(--gold)}

.toast{position:fixed;left:50%;bottom:calc(86px + env(safe-area-inset-bottom));transform:translate(-50%,20px);background:var(--navy);color:#fff;padding:11px 20px;border-radius:12px;font-size:14px;font-weight:600;opacity:0;pointer-events:none;transition:opacity .2s,transform .2s;z-index:95;max-width:90vw;text-align:center;border-inline-start:4px solid var(--gold);box-shadow:0 8px 24px rgba(0,0,0,.3)}
.toast.show{opacity:1;transform:translate(-50%,0)}
.toast.bad{border-inline-start-color:#FF6B63} .toast.ok{border-inline-start-color:#4ADE9B}
@media(min-width:1024px){.toast{bottom:28px}}

.overlay{position:fixed;inset:0;z-index:100;background:var(--navy);color:#fff;display:grid;place-content:center;justify-items:center;text-align:center;padding:24px;gap:14px}
.overlay.lock{z-index:120}
.overlay svg.crest{width:64px;height:75px}
.overlay p{color:#B9C7D8;max-width:380px;font-size:14px}
.overlay input{max-width:240px;text-align:center;font-size:22px;letter-spacing:6px;background:rgba(255,255,255,.1);border-color:rgba(255,255,255,.3);color:#fff}
.spinner{width:42px;height:42px;border:4px solid rgba(255,255,255,.25);border-top-color:var(--gold);border-radius:50%;animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@media (prefers-reduced-motion: reduce){.spinner{animation-duration:3s}.toast,.last-seen{transition:none}.sync .dot{animation:none!important}}

/* الطباعة */
@page{size:A4;margin:14mm}
@media print{
  body{background:#fff;color:#000;font-size:12px}
  .no-print,.tabbar,.side,.topbar,.toast,.overlay,.modal{display:none!important}
  .app{display:block}.content{padding:0}
  .print-block{display:block}
  .print-only{display:inline-block}
  main{padding:0;max-width:none}
  .card{border:0;padding:0;box-shadow:none}
  .table-wrap{border:0}
  th{background:#eee;color:#000;border:1px solid #000}
  td{border:1px solid #000;color:#000;background:#fff!important}
  tr.low td{background:#fff!important}
  .badge{background:none!important;color:#000!important;border:1px solid #000}
  .avatar{display:none}
  .print-head{text-align:center;margin-bottom:12px;border-bottom:2px solid #000;padding-bottom:8px}
  .print-head h2{font-size:20px}
  .sign{display:flex!important;justify-content:space-between;margin-top:36px;font-size:13px}
}
.sign{display:none}
</style>
</head>
<body>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="crest" viewBox="0 0 48 56">
    <path d="M24 2 44 9v18c0 12-8.5 22-20 27C12.5 49 4 39 4 27V9z" fill="#D4A017"/>
    <path d="M12 22c4-2 8-2 12 1 4-3 8-3 12-1v15c-4-2-8-2-12 1-4-3-8-3-12-1z" fill="#10233B"/>
    <path d="M24 23v15" stroke="#D4A017" stroke-width="1.5"/>
  </symbol>
</svg>

<!-- التحميل -->
<div id="loader" class="overlay" role="status">
  <svg class="crest" viewBox="0 0 48 56"><use href="#crest"/></svg>
  <h2>متوسطة كفاح البروف</h2>
  <div class="spinner" id="loaderSpin"></div>
  <p id="loaderMsg">جاري تجهيز النظام…</p>
  <button class="btn btn-primary hidden" id="loaderRetry" data-action="reload">إعادة المحاولة</button>
</div>

<!-- القفل -->
<div id="lock" class="overlay lock hidden">
  <svg class="crest" viewBox="0 0 48 56"><use href="#crest"/></svg>
  <h2>النظام مقفل</h2>
  <p>أدخل رمز الدخول لفتح سجلات الحضور.</p>
  <input type="password" id="pinInput" inputmode="numeric" autocomplete="off" maxlength="8" aria-label="رمز الدخول">
  <button class="btn btn-primary" data-action="unlock">فتح</button>
  <p id="lockMsg" role="alert"></p>
</div>

<div class="app">
  <aside class="side no-print">
    <div class="brand">
      <svg viewBox="0 0 48 56" aria-hidden="true"><use href="#crest"/></svg>
      <div><b>متوسطة كفاح البروف</b><span>نظام الحضور الذكي</span></div>
    </div>
    <nav aria-label="التنقل الرئيسي">
      <button data-action="tab" data-tab="scan" aria-current="page"><svg viewBox="0 0 24 24"><path d="M4 8V6a2 2 0 0 1 2-2h2M16 4h2a2 2 0 0 1 2 2v2M20 16v2a2 2 0 0 1-2 2h-2M8 20H6a2 2 0 0 1-2-2v-2"/><circle cx="12" cy="11" r="3"/><path d="M7 17c1-2 3-3 5-3s4 1 5 3"/></svg>المسح والحضور</button>
      <button data-action="tab" data-tab="students"><svg viewBox="0 0 24 24"><circle cx="9" cy="8" r="3.2"/><path d="M3 20c0-3.3 2.7-6 6-6s6 2.7 6 6"/><circle cx="17" cy="9" r="2.4"/><path d="M17 14c2.2 0 4 1.8 4 4"/></svg>الطلاب</button>
      <button data-action="tab" data-tab="daily"><svg viewBox="0 0 24 24"><rect x="4" y="5" width="16" height="15" rx="2"/><path d="M4 10h16M9 3v4M15 3v4M9 15l2 2 4-4"/></svg>الكشف اليومي</button>
      <button data-action="tab" data-tab="monthly"><svg viewBox="0 0 24 24"><path d="M5 20V10M12 20V4M19 20v-7"/></svg>التقرير الشهري</button>
      <button data-action="tab" data-tab="settings"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 3v3M12 18v3M3 12h3M18 12h3M5.6 5.6l2.1 2.1M16.3 16.3l2.1 2.1M18.4 5.6l-2.1 2.1M7.7 16.3l-2.1 2.1"/></svg>الإعدادات</button>
    </nav>
    <div class="foot">الإصدار 3.0</div>
  </aside>

  <div class="content">
    <header class="topbar no-print">
      <div class="tb-brand"><svg viewBox="0 0 48 56" aria-hidden="true"><use href="#crest"/></svg><b>متوسطة كفاح البروف</b></div>
      <h1 class="tb-title" id="pageTitle">المسح والحضور</h1>
      <div class="tb-ctrl">
        <label for="classSelect" class="sr-only">الفصل</label>
        <select id="classSelect" data-change="classSelect"></select>
        <button class="sync" id="syncChip" data-action="syncNow" data-s="local" title="حالة قاعدة البيانات"><i class="dot"></i><span id="syncText">محلي</span></button>
      </div>
    </header>

    <main>
      <div id="insecureBanner" class="banner hidden no-print">الكاميرا لا تعمل إلا عبر رابط آمن (HTTPS). افتح الصفحة من رابط مستضاف (GitHub Pages أو Netlify) وليس من معاينة الملف.</div>
      <div id="memBanner" class="banner hidden no-print">التخزين المحلي غير متاح في هذه الشاشة، لذلك البيانات مؤقتة وستضيع عند إغلاق الصفحة. افتح الملف من رابط حقيقي (GitHub Pages أو Netlify)، أو اربط قاعدة بيانات من الإعدادات.</div>
      <div id="engineBanner" class="banner hidden no-print"><span id="engineText"></span><button class="btn btn-sm btn-primary hidden" id="engineRetry" data-action="retryEngine">إعادة المحاولة</button></div>
      <div id="backupBanner" class="banner hidden no-print"><span id="backupText"></span><button class="btn btn-sm btn-primary" data-action="backup">حفظ نسخة الآن</button></div>

      <div class="print-block print-head">
        <h2>متوسطة كفاح البروف</h2>
        <p id="printTitle" style="margin-top:4px;font-weight:700"></p>
        <p id="printMeta" style="margin-top:2px"></p>
      </div>

      <!-- 1 المسح -->
      <section id="view-scan" class="view">
        <div class="kpis" id="kpis"></div>
        <div class="split">
          <div class="card">
            <div class="card-head">
              <div><h2>مسح الوجوه</h2><p>يُسجَّل الحضور بعد تأكيد التعرف في لقطتين متتاليتين، وبحضور المعلم.</p></div>
              <span class="badge b-info" id="todayLabel"></span>
            </div>
            <div class="stage" id="stage">
              <span class="live-chip" id="liveChip">حاضر 0 من 0</span>
              <video id="scanVideo" autoplay muted playsinline class="hidden"></video>
              <canvas id="scanCanvas"></canvas>
              <div class="placeholder" id="scanPlaceholder"><strong>الكاميرا متوقفة</strong><span>اضغط «تشغيل الكاميرا» ثم اجعل الطلاب يمرون أمامها واحداً تلو الآخر.</span></div>
              <div class="last-seen" id="lastSeen" aria-live="polite"><span id="lastAvatar"></span><div><b id="lastName"></b><small id="lastNote"></small></div></div>
            </div>
            <div class="btn-row" style="margin-top:14px">
              <button class="btn btn-ok" id="btnStart" data-action="startScan">تشغيل الكاميرا</button>
              <button class="btn btn-bad hidden" id="btnStop" data-action="stopScan">إيقاف</button>
              <button class="btn" data-action="flipScan">تبديل الكاميرا</button>
            </div>
            <p class="status-line">الحالة: <b id="scanStatus">جاهز</b></p>
          </div>
          <div class="card">
            <div class="card-head"><div><h3>سُجّل حضورهم اليوم</h3><p>الأحدث في الأعلى</p></div><span class="count" id="feedCount">0</span></div>
            <div class="feed" id="feed"></div>
          </div>
        </div>
      </section>

      <!-- 2 الطلاب -->
      <section id="view-students" class="view hidden">
        <div class="toolbar no-print">
          <div class="search"><label for="studentSearch" class="sr-only">بحث</label><input type="search" id="studentSearch" data-input="studentSearch" placeholder="ابحث بالاسم أو الرقم الأكاديمي"></div>
          <span class="count" id="studentCount">0</span>
          <button class="btn btn-primary" data-action="openReg">＋ إضافة طالب</button>
        </div>
        <div class="student-grid" id="studentList"></div>
      </section>

      <!-- 3 الكشف اليومي -->
      <section id="view-daily" class="view hidden">
        <div class="card">
          <div class="card-head no-print"><div><h2>الكشف اليومي</h2><p>غيّر حالة أي طالب من القائمة. التعديل اليدوي لا يلغيه المسح بالكاميرا.</p></div></div>
          <div class="tools no-print">
            <div class="field"><label for="dailyDate">التاريخ</label><input type="date" id="dailyDate" data-change="dailyDate"></div>
            <div class="field"><label for="dailySearch">بحث</label><input type="search" id="dailySearch" data-input="dailySearch" placeholder="الاسم أو الرقم"></div>
            <button class="btn" data-action="exportDaily">تصدير CSV</button>
            <button class="btn btn-primary" data-action="print">طباعة</button>
          </div>
          <div class="chips" id="dailyChips"></div>
          <div class="table-wrap"><table>
            <thead><tr><th>الطالب</th><th>الحالة</th><th>الوقت</th></tr></thead>
            <tbody id="dailyBody"></tbody>
          </table></div>
        </div>
      </section>

      <!-- 4 الشهري -->
      <section id="view-monthly" class="view hidden">
        <div class="card">
          <div class="card-head no-print"><div><h2>التقرير الشهري</h2><p>تُحسب الأيام التي سُجّل فيها حضور طالب واحد على الأقل. الصفوف الحمراء نسبة حضورها أقل من 75٪.</p></div></div>
          <div class="tools no-print">
            <div class="field"><label for="monthInput">الشهر</label><input type="month" id="monthInput" data-change="monthInput"></div>
            <button class="btn" data-action="exportMonthly">تصدير CSV</button>
            <button class="btn btn-primary" data-action="print">طباعة</button>
          </div>
          <p class="muted" id="monthSummary" style="margin-bottom:12px"></p>
          <div class="table-wrap"><table>
            <thead><tr><th>الطالب</th><th>حضور</th><th>تأخر</th><th>بعذر</th><th>غياب</th><th>النسبة</th></tr></thead>
            <tbody id="monthBody"></tbody>
          </table></div>
        </div>
      </section>

      <!-- 5 الإعدادات -->
      <section id="view-settings" class="view hidden">
        <div class="settings">

          <div class="card stack wide">
            <div class="card-head" style="margin:0"><div><h2>قاعدة البيانات</h2><p>اربط النظام بقاعدة بيانات في Google Sheets لتُحفظ السجلات خارج المتصفح وتظهر على كل هاتف.</p></div></div>
            <div class="cloud-state" id="cloudState" data-s="local"><i class="dot"></i><span id="cloudStateText">غير مرتبط — البيانات على هذا الهاتف فقط</span></div>
            <details id="cloudHelp">
              <summary>طريقة الإعداد (مرة واحدة، 5 دقائق)</summary>
              <ol>
                <li>أنشئ ملف <b>Google Sheets</b> جديداً باسم «حضور كفاح البروف».</li>
                <li>من القائمة: <b>الإضافات (Extensions)</b> ← <b>Apps Script</b>.</li>
                <li>احذف الكود الموجود، ثم اضغط زر «نسخ كود قاعدة البيانات» أدناه والصقه. غيّر قيمة <bdi>TOKEN</bdi> في أول الكود إلى كلمة سر طويلة من اختيارك.</li>
                <li>اضغط <b>نشر (Deploy)</b> ← <b>نشر جديد</b> ← النوع <b>تطبيق ويب</b>. نفّذ باسم: <b>أنا</b>. من يملك الوصول: <b>أي شخص</b>. ثم وافق على الأذونات.</li>
                <li>انسخ رابط تطبيق الويب (ينتهي بـ <bdi>/exec</bdi>) والصقه في الخانة أدناه مع كلمة السر، ثم اضغط «ربط».</li>
              </ol>
              <p class="tiny muted" style="margin-bottom:12px">«أي شخص» تعني أن الرابط يُفتح للجميع، لكن أي طلب بدون كلمة السر يُرفض. لا تشارك الرابط ولا الكلمة خارج المدرسة. عند تعديل الكود لاحقاً انشر نسخة جديدة.</p>
              <button class="btn btn-sm" data-action="copyScript" style="margin-bottom:12px">نسخ كود قاعدة البيانات</button>
            </details>
            <div class="field"><label for="cloudUrl">رابط تطبيق الويب</label><input type="url" id="cloudUrl" class="ltr" placeholder="https://script.google.com/macros/s/.../exec" autocomplete="off"></div>
            <div class="field"><label for="cloudToken">كلمة السر (TOKEN)</label><input type="password" id="cloudToken" class="ltr" autocomplete="off"></div>
            <div class="btn-row">
              <button class="btn btn-primary" id="btnConnect" data-action="connectCloud">ربط قاعدة البيانات</button>
              <button class="btn" id="btnSyncNow" data-action="syncNow">مزامنة الآن</button>
              <button class="btn btn-ghost-bad hidden" id="btnDisconnect" data-action="disconnectCloud">فصل الاتصال</button>
            </div>
            <p class="msg" id="cloudMsg" role="status"></p>
          </div>

          <div class="card stack" id="classesCard">
            <div class="card-head" style="margin:0"><div><h2>الفصول</h2><p>لكل فصل طلابه وسجل حضوره.</p></div></div>
            <div class="tools" style="margin:0">
              <div class="field"><label for="newGrade">الصف</label>
                <select id="newGrade"><option>الأول المتوسط</option><option>الثاني المتوسط</option><option>الثالث المتوسط</option></select></div>
              <div class="field"><label for="newSection">الشعبة</label><input type="text" id="newSection" maxlength="10" placeholder="مثال: أ"></div>
              <button class="btn btn-primary" data-action="addClass">إضافة فصل</button>
            </div>
            <div class="stack" id="classList"></div>
          </div>

          <div class="card stack">
            <div class="card-head" style="margin:0"><div><h2>التعرف والدوام</h2></div></div>
            <div class="field"><label for="setThreshold">صرامة التعرف على الوجه</label>
              <select id="setThreshold" data-change="threshold">
                <option value="0.45">صارم (أخطاء أقل، قد يرفض أحياناً)</option>
                <option value="0.5">متوسط (موصى به)</option>
                <option value="0.55">متساهل (أسهل، لكن احتمال الخطأ أعلى)</option>
              </select></div>
            <div class="field"><label for="setLate">وقت بدء الدوام للتأخر</label>
              <input type="time" id="setLate" data-change="lateAfter">
              <small>من يُمسح بعد هذا الوقت يُسجَّل «متأخر». اتركه فارغاً لإيقاف التأخر.</small></div>
            <div class="field"><label for="setLock">قفل تلقائي بعد عدم الاستخدام</label>
              <select id="setLock" data-change="autoLock"><option value="0">بدون</option><option value="2">دقيقتان</option><option value="5">5 دقائق</option><option value="10">10 دقائق</option><option value="15">15 دقيقة</option></select>
              <small>لا يعمل أثناء تشغيل الماسح، ويلزم تعيين رمز دخول.</small></div>
          </div>

          <div class="card stack">
            <div class="card-head" style="margin:0"><div><h2>رمز الدخول</h2><p id="pinState"></p></div></div>
            <div class="field"><label for="pinNew">رمز جديد (4 إلى 8 أرقام)</label><input type="password" id="pinNew" inputmode="numeric" maxlength="8" autocomplete="new-password"></div>
            <div class="btn-row">
              <button class="btn btn-primary" data-action="savePin">حفظ الرمز</button>
              <button class="btn btn-ghost-bad hidden" id="btnRemovePin" data-action="removePin">إزالة الرمز</button>
            </div>
            <p class="note">الرمز يمنع الاستخدام العابر فقط ولا يشفّر البيانات.</p>
          </div>

          <div class="card stack">
            <div class="card-head" style="margin:0"><div><h2>النسخ الاحتياطي</h2><p>نسخة كاملة بصيغة JSON تحتفظ بها خارج النظام.</p></div></div>
            <div class="btn-row">
              <button class="btn btn-ok" data-action="backup">تصدير نسخة احتياطية</button>
              <button class="btn" data-action="openRestore">استعادة نسخة</button>
            </div>
            <p class="msg" id="backupMsg" role="status"></p>
            <p class="note">الملف يحتوي صور الطلاب وبصمات وجوههم. احفظه في مكان آمن ولا ترسله في مجموعات.</p>
            <p class="muted tiny" id="storageInfo"></p>
          </div>

          <div class="card stack">
            <div class="card-head" style="margin:0"><div><h2>حدود النظام</h2></div></div>
            <p class="muted">التعرف بالوجه لا يميّز صورة مطبوعة أو صورة على شاشة هاتف عن الوجه الحقيقي. لذلك يُستخدم المسح بحضور المعلم، ويُراجَع الكشف اليومي قبل اعتماده.</p>
          </div>
        </div>
      </section>

      <div class="print-block sign"><span>توقيع المعلم: ____________</span><span>مدير المدرسة: ____________</span></div>
    </main>
  </div>
</div>

<nav class="tabbar no-print" aria-label="التنقل الرئيسي">
  <button data-action="tab" data-tab="scan" aria-current="page"><svg viewBox="0 0 24 24"><path d="M4 8V6a2 2 0 0 1 2-2h2M16 4h2a2 2 0 0 1 2 2v2M20 16v2a2 2 0 0 1-2 2h-2M8 20H6a2 2 0 0 1-2-2v-2"/><circle cx="12" cy="11" r="3"/><path d="M7 17c1-2 3-3 5-3s4 1 5 3"/></svg>المسح</button>
  <button data-action="tab" data-tab="students"><svg viewBox="0 0 24 24"><circle cx="9" cy="8" r="3.2"/><path d="M3 20c0-3.3 2.7-6 6-6s6 2.7 6 6"/><circle cx="17" cy="9" r="2.4"/><path d="M17 14c2.2 0 4 1.8 4 4"/></svg>الطلاب</button>
  <button data-action="tab" data-tab="daily"><svg viewBox="0 0 24 24"><rect x="4" y="5" width="16" height="15" rx="2"/><path d="M4 10h16M9 3v4M15 3v4M9 15l2 2 4-4"/></svg>اليوم</button>
  <button data-action="tab" data-tab="monthly"><svg viewBox="0 0 24 24"><path d="M5 20V10M12 20V4M19 20v-7"/></svg>الشهر</button>
  <button data-action="tab" data-tab="settings"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 3v3M12 18v3M3 12h3M18 12h3M5.6 5.6l2.1 2.1M16.3 16.3l2.1 2.1M18.4 5.6l-2.1 2.1M7.7 16.3l-2.1 2.1"/></svg>الإعدادات</button>
</nav>

<!-- نافذة تسجيل طالب -->
<div id="regModal" class="modal hidden" role="dialog" aria-modal="true" aria-labelledby="regTitle">
  <div class="sheet lg">
    <div class="sheet-head"><h2 id="regTitle">إضافة طالب</h2><button class="icon-btn" data-action="closeReg" aria-label="إغلاق">×</button></div>
    <div class="sheet-body">
      <div class="reg-grid">
        <div>
          <div class="field"><label for="regName">اسم الطالب</label><input type="text" id="regName" maxlength="80" autocomplete="off" placeholder="مثال: خالد أحمد"></div>
          <div class="field"><label for="regId">الرقم الأكاديمي</label><input type="text" id="regId" maxlength="20" autocomplete="off" placeholder="مثال: 1001"></div>
          <div class="btn-row">
            <button class="btn" data-action="regCamStart">تشغيل الكاميرا</button>
            <button class="btn hidden" id="btnRegFlip" data-action="regCamFlip">تبديل</button>
            <label class="btn">من الصور<input type="file" id="regFile" accept="image/*" data-change="regFile" hidden></label>
          </div>
        </div>
        <div class="reg-stage">
          <video id="regVideo" autoplay muted playsinline class="hidden"></video>
          <img id="regPreview" class="hidden" alt="الصورة المختارة">
          <div class="ph" id="regPlaceholder">تظهر هنا الكاميرا أو الصورة المختارة</div>
        </div>
      </div>
      <div class="samples-head">
        <strong>لقطات الوجه <span id="sampleCount" class="muted">(0 من 5)</span></strong>
        <button class="btn btn-sm btn-primary" id="btnAddSample" data-action="addSample">التقاط لقطة</button>
      </div>
      <div class="samples" id="samples"></div>
      <p class="muted tiny" style="margin-top:8px">الأدق ٣ لقطات: النظر للأمام، ثم ميل بسيط يميناً ويساراً، بإضاءة جيدة وبدون نظارة شمسية. اللقطات المتطابقة تماماً تُرفض.</p>
      <label class="check"><input type="checkbox" id="regConsent"><span>أؤكد أن ولي أمر الطالب وإدارة المدرسة وافقا على حفظ بصمة وجه الطالب.</span></label>
      <p class="msg" id="regMsg" role="status"></p>
    </div>
    <div class="sheet-foot">
      <button class="btn btn-primary" id="btnSaveStudent" data-action="saveStudent">حفظ الطالب</button>
      <button class="btn" data-action="closeReg">إلغاء</button>
    </div>
  </div>
</div>

<!-- نافذة عامة (تأكيد، إدخال، تصدير، استعادة) -->
<div id="dlg" class="modal top hidden" role="dialog" aria-modal="true" aria-labelledby="dlgTitle">
  <div class="sheet">
    <div class="sheet-head"><h2 id="dlgTitle"></h2></div>
    <div class="sheet-body" id="dlgBody"></div>
    <div class="sheet-foot" id="dlgFoot"></div>
  </div>
</div>

<div id="toast" class="toast" role="status" aria-live="polite"></div>

<script type="text/plain" id="gsCode">/**
 * قاعدة بيانات الحضور الذكي — متوسطة كفاح البروف
 * يعمل داخل Google Sheets (Extensions > Apps Script).
 * غيّر قيمة TOKEN قبل النشر ثم أدخل الرمز نفسه في إعدادات النظام.
 */
var TOKEN = 'غيّر-هذا-الرمز-إلى-كلمة-سر-طويلة';
var VERSION = 2;

var SHEETS = {
  Classes:    ['id', 'name'],
  Students:   ['uid', 'classId', 'studentId', 'name', 'createdAt', 'photo', 'descriptors'],
  Attendance: ['key', 'classId', 'date', 'studentId', 'status', 'time', 'method', 'timestamp']
};

function doGet() {
  return out_({ ok: true, app: 'kifah-attendance', version: VERSION });
}

function doPost(e) {
  var lock = LockService.getScriptLock();
  try {
    lock.waitLock(30000);
    var req = JSON.parse(e.postData.contents);
    if (!req || req.token !== TOKEN) return out_({ ok: false, error: 'unauthorized' });
    ensureSheets_();
    switch (req.action) {
      case 'ping':        return out_({ ok: true, version: VERSION });
      case 'stats':       return out_({ ok: true, data: stats_() });
      case 'pullClasses': return out_({ ok: true, data: pullClasses_() });
      case 'pullClass':   return out_({ ok: true, data: pullClass_(String(req.classId)) });
      case 'batch':       return out_({ ok: true, data: batch_(req.ops || []) });
      default:            return out_({ ok: false, error: 'unknown action' });
    }
  } catch (err) {
    return out_({ ok: false, error: String(err && err.message || err) });
  } finally {
    try { lock.releaseLock(); } catch (x) {}
  }
}

function out_(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON);
}

function ensureSheets_() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  Object.keys(SHEETS).forEach(function (name) {
    var sh = ss.getSheetByName(name);
    if (!sh) {
      sh = ss.insertSheet(name);
      sh.getRange(1, 1, 1, SHEETS[name].length).setValues([SHEETS[name]]);
    }
  });
}
function sheet_(name) { return SpreadsheetApp.getActiveSpreadsheet().getSheetByName(name); }

function readRows_(name) {
  var sh = sheet_(name), last = sh.getLastRow();
  if (last < 2) return [];
  return sh.getRange(2, 1, last - 1, SHEETS[name].length).getValues();
}
function writeRows_(name, startRow, rows) {
  if (!rows.length) return;
  var width = SHEETS[name].length;
  var rng = sheet_(name).getRange(startRow, 1, rows.length, width);
  rng.setNumberFormat('@');
  rng.setValues(rows.map(function (r) { return r.map(function (v) { return String(v == null ? '' : v); }); }));
}
function upsert_(name, rows) {
  var map = {};
  rows.forEach(function (r) { map[String(r[0])] = r; });
  rows = Object.keys(map).map(function (k) { return map[k]; });
  var sh = sheet_(name), last = sh.getLastRow();
  var keys = last < 2 ? [] : sh.getRange(2, 1, last - 1, 1).getValues().map(function (r) { return String(r[0]); });
  var index = {};
  keys.forEach(function (k, i) { index[k] = i; });
  var append = [];
  rows.forEach(function (r) {
    var k = String(r[0]);
    if (Object.prototype.hasOwnProperty.call(index, k)) writeRows_(name, index[k] + 2, [r]);
    else append.push(r);
  });
  if (append.length) writeRows_(name, Math.max(sh.getLastRow(), 1) + 1, append);
}
function deleteWhere_(name, pred) {
  var sh = sheet_(name), last = sh.getLastRow();
  if (last < 2) return 0;
  var width = SHEETS[name].length;
  var all = sh.getRange(2, 1, last - 1, width).getValues();
  var keep = all.filter(function (r) { return !pred(r); });
  if (keep.length === all.length) return 0;
  sh.getRange(2, 1, last - 1, width).clearContent();
  writeRows_(name, 2, keep);
  return all.length - keep.length;
}
function clearAll_() {
  Object.keys(SHEETS).forEach(function (name) {
    var sh = sheet_(name), last = sh.getLastRow();
    if (last >= 2) sh.getRange(2, 1, last - 1, SHEETS[name].length).clearContent();
  });
}

function classRow_(c) { return [c.id, c.name]; }
function studentRow_(s) {
  return [s.uid, s.classId, s.studentId, s.name, s.createdAt || '', s.photo || '', JSON.stringify(s.descriptors || [])];
}
function attRow_(a) {
  return [a.key, a.classId, a.date, a.studentId, a.status, a.time || '', a.method || '', a.timestamp || 0];
}

function stats_() {
  return {
    classes: Math.max(sheet_('Classes').getLastRow() - 1, 0),
    students: Math.max(sheet_('Students').getLastRow() - 1, 0),
    attendance: Math.max(sheet_('Attendance').getLastRow() - 1, 0)
  };
}
function pullClasses_() {
  return readRows_('Classes').map(function (r) { return { id: String(r[0]), name: String(r[1]) }; });
}
function pullClass_(classId) {
  var students = readRows_('Students').filter(function (r) { return String(r[1]) === classId; }).map(function (r) {
    var d = [];
    try { d = JSON.parse(r[6] || '[]'); } catch (x) {}
    return { uid: String(r[0]), classId: classId, studentId: String(r[2]), name: String(r[3]),
             createdAt: String(r[4] || ''), photo: String(r[5] || ''), descriptors: d };
  });
  var attendance = readRows_('Attendance').filter(function (r) { return String(r[1]) === classId; }).map(function (r) {
    return { key: String(r[0]), classId: classId, date: String(r[2]), studentId: String(r[3]), status: String(r[4]),
             time: String(r[5] || ''), method: String(r[6] || ''), timestamp: Number(r[7]) || 0 };
  });
  return { students: students, attendance: attendance };
}

function batch_(ops) {
  var failed = [], applied = 0;
  var pending = { Classes: [], Students: [], Attendance: [] };
  function flush() {
    Object.keys(pending).forEach(function (n) { if (pending[n].length) upsert_(n, pending[n]); pending[n] = []; });
  }
  ops.forEach(function (op, i) {
    try {
      switch (op.t) {
        case 'putClass':   pending.Classes.push(classRow_(op.d)); break;
        case 'putStudent': pending.Students.push(studentRow_(op.d)); break;
        case 'putAtt':     pending.Attendance.push(attRow_(op.d)); break;
        case 'delStudent':
          flush();
          deleteWhere_('Students', function (r) { return String(r[0]) === String(op.uid); });
          deleteWhere_('Attendance', function (r) { return String(r[1]) === String(op.classId) && String(r[3]) === String(op.studentId); });
          break;
        case 'delClass':
          flush();
          deleteWhere_('Classes', function (r) { return String(r[0]) === String(op.id); });
          deleteWhere_('Students', function (r) { return String(r[1]) === String(op.id); });
          deleteWhere_('Attendance', function (r) { return String(r[1]) === String(op.id); });
          break;
        case 'replaceAll':
          pending = { Classes: [], Students: [], Attendance: [] };
          clearAll_();
          upsert_('Classes', op.d.classes.map(classRow_));
          upsert_('Students', op.d.students.map(studentRow_));
          upsert_('Attendance', op.d.attendance.map(attRow_));
          break;
        default: throw new Error('unknown op ' + op.t);
      }
      applied++;
    } catch (err) {
      failed.push({ i: i, error: String(err && err.message || err) });
    }
  });
  flush();
  return { applied: applied, failed: failed };
}
</script>

<script>
(() => {
'use strict';

/* ================================================================
   إعداد اختياري: اربط كل الأجهزة بقاعدة البيانات تلقائياً
   ضع رابط تطبيق الويب وكلمة السر هنا مرة واحدة قبل رفع الملف.
   ================================================================ */
const CLOUD_DEFAULT = { url: '', token: '' };

/* ========================= ثوابت ========================= */
const SCHOOL = 'متوسطة كفاح البروف';
const DB_NAME = 'SmartFaceAttendanceDB_v1';
const DB_VERSION = 1;
const OLD_LS_KEY = 'smart_face_ls_mirror_v1';
const FACE_SCRIPTS = ['vendor/face-api.js', 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/dist/face-api.js'];
const MODEL_BASES = ['models/', 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/model/'];
const CONFIRM_FRAMES = 2;
const MAX_SAMPLES = 5;
const SAME_SAMPLE_DIST = 0.08;
const DUP_FACE_DIST = 0.42;
const LOW_ATTENDANCE = 75;
const AUTO_SYNC_MS = 3 * 60 * 1000;
const DEFAULTS = { threshold: 0.5, lateAfter: '', autoLockMin: 5 };
const STATUS = {
  present: { label: 'حاضر', badge: 'b-ok' },
  late:    { label: 'متأخر', badge: 'b-late' },
  absent:  { label: 'غائب', badge: 'b-bad' },
  excused: { label: 'غائب بعذر', badge: 'b-info' }
};
const TITLES = { scan: 'المسح والحضور', students: 'الطلاب', daily: 'الكشف اليومي', monthly: 'التقرير الشهري', settings: 'الإعدادات' };

/* ========================= أدوات ========================= */
const $ = (id) => document.getElementById(id);
const esc = (s) => String(s == null ? '' : s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
const pad = (n) => String(n).padStart(2, '0');
const dateStr = (d = new Date()) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
const timeStr = (d = new Date()) => `${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
const dayName = (ds) => new Date(ds + 'T00:00:00').toLocaleDateString('ar', { weekday: 'long' });
const gradeRank = (n) => (n.includes('الأول') ? 1 : n.includes('الثاني') ? 2 : n.includes('الثالث') ? 3 : 9);
const euclid = (a, b) => { let s = 0; for (let i = 0; i < a.length; i++) { const d = a[i] - b[i]; s += d * d; } return Math.sqrt(s); };
const round5 = (arr) => Array.from(arr, (x) => Math.round(x * 1e5) / 1e5);
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const shots = (n) => (n === 2 ? 'لقطتان' : n >= 3 && n <= 10 ? n + ' لقطات' : n + ' لقطة');
const fmtSize = (n) => (n > 1048576 ? (n / 1048576).toFixed(1) + ' MB' : Math.max(1, Math.round(n / 1024)) + ' KB');

let toastTimer;
function toast(msg, type = 'info') {
  const t = $('toast');
  t.textContent = msg; t.className = 'toast show ' + type;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 3600);
}
function setMsg(id, text, type = 'info') { const el = $(id); el.textContent = text; el.className = 'msg ' + type; }

async function copyText(text) {
  try { if (navigator.clipboard && window.isSecureContext) { await navigator.clipboard.writeText(text); return true; } } catch (e) {}
  try {
    const ta = document.createElement('textarea');
    ta.value = text; ta.setAttribute('readonly', ''); ta.style.cssText = 'position:fixed;top:-1000px;opacity:0';
    document.body.appendChild(ta); ta.select(); ta.setSelectionRange(0, text.length);
    const ok = document.execCommand('copy'); ta.remove(); return ok;
  } catch (e) { return false; }
}
function saveBlob(name, blob) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = name.replace(/[\\/:*?"<>|]/g, '-');
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 4000);
}
const csvCell = (v) => {
  let s = String(v == null ? '' : v);
  if (/^[=+\-@\t\r]/.test(s)) s = "'" + s;
  return '"' + s.replace(/"/g, '""') + '"';
};

/* ========================= النوافذ ========================= */
function dialog({ title, body, buttons }) {
  return new Promise((resolve) => {
    const root = $('dlg'), b = $('dlgBody'), f = $('dlgFoot');
    $('dlgTitle').textContent = title;
    if (typeof body === 'string') b.innerHTML = body; else { b.innerHTML = ''; b.appendChild(body); }
    f.innerHTML = '';
    const close = (v) => { root.classList.add('hidden'); document.removeEventListener('keydown', onKey, true); resolve(v); };
    const onKey = (e) => { if (e.key === 'Escape') { e.stopPropagation(); close(undefined); } };
    buttons.forEach((bt) => {
      const el = document.createElement('button');
      el.type = 'button'; el.className = 'btn ' + (bt.cls || ''); el.textContent = bt.label;
      el.addEventListener('click', async () => {
        if (bt.onClick) { const r = await bt.onClick(el); if (r === false) return; }
        close(typeof bt.value === 'function' ? bt.value() : bt.value);
      });
      f.appendChild(el);
    });
    document.addEventListener('keydown', onKey, true);
    root.classList.remove('hidden');
    setTimeout(() => { const first = b.querySelector('input,textarea') || f.querySelector('.btn-primary,.btn-bad') || f.querySelector('.btn'); if (first) first.focus(); }, 40);
  });
}
const ask = (message, o = {}) => dialog({
  title: o.title || 'تأكيد',
  body: `<p class="dlg-msg">${esc(message)}</p>`,
  buttons: [
    { label: o.ok || 'تأكيد', cls: o.danger ? 'btn-bad' : 'btn-primary', value: true },
    { label: o.cancel || 'إلغاء', value: false }
  ]
}).then((v) => v === true);
const inform = (title, message) => dialog({ title, body: `<p class="dlg-msg">${esc(message)}</p>`, buttons: [{ label: 'حسناً', cls: 'btn-primary', value: true }] });
function askText(title, label, value = '') {
  return dialog({
    title,
    body: `<div class="field" style="margin:0"><label for="dlgInput">${esc(label)}</label><input type="text" id="dlgInput" maxlength="80" value="${esc(value)}"></div>`,
    buttons: [
      { label: 'حفظ', cls: 'btn-primary', value: () => $('dlgInput').value.trim(), onClick: () => ($('dlgInput').value.trim() ? true : false) },
      { label: 'إلغاء', value: null }
    ]
  });
}
/* نافذة تنزيل ملف: تنزيل + مشاركة + نسخ، لتعمل حتى لو منع المتصفح التنزيل المباشر */
function fileDialog({ title, name, text, mime, note }) {
  const blob = new Blob([text], { type: mime });
  let file = null;
  try { file = new File([blob], name, { type: mime }); } catch (e) {}
  let canShare = false;
  try { canShare = !!(file && navigator.canShare && navigator.canShare({ files: [file] })); } catch (e) {}
  const wrap = document.createElement('div');
  wrap.innerHTML = `<div class="file-meta"><b dir="auto">${esc(name)}</b><span class="muted">${fmtSize(blob.size)}</span></div>
    <textarea class="file-pre" readonly rows="5" aria-label="معاينة المحتوى">${esc(text.length > 1200 ? text.slice(0, 1200) + '\n…' : text)}</textarea>
    <p class="muted tiny" style="margin-top:8px">${esc(note || 'إن لم يبدأ التنزيل، اضغط «نسخ المحتوى» ثم الصقه في ملف نصي واحفظه بنفس الامتداد.')}</p>
    <p class="msg" id="fileMsg" role="status"></p>`;
  return dialog({
    title, body: wrap,
    buttons: [
      { label: 'تنزيل الملف', cls: 'btn-primary', onClick: () => { try { saveBlob(name, blob); setMsg('fileMsg', 'بدأ التنزيل. تحقق من مجلد التنزيلات.', 'ok'); } catch (e) { setMsg('fileMsg', 'تعذر التنزيل. استخدم «نسخ المحتوى».', 'bad'); } return false; } },
      ...(canShare ? [{ label: 'مشاركة', onClick: async () => { try { await navigator.share({ files: [file], title: name }); } catch (e) { if (e.name !== 'AbortError') setMsg('fileMsg', 'تعذرت المشاركة.', 'bad'); } return false; } }] : []),
      { label: 'نسخ المحتوى', onClick: async () => { const ok = await copyText(text); setMsg('fileMsg', ok ? 'تم نسخ المحتوى.' : 'تعذر النسخ تلقائياً. حدّد النص في المربع يدوياً.', ok ? 'ok' : 'bad'); return false; } },
      { label: 'إغلاق', value: true }
    ]
  });
}

/* ========================= قاعدة البيانات المحلية (ذاكرة مؤقتة) ========================= */
const DB = {
  dbP: null,
  open() {
    if (this.dbP) return this.dbP;
    this.dbP = new Promise((res, rej) => {
      if (!window.indexedDB) return rej(new Error('IndexedDB غير متاح'));
      const r = indexedDB.open(DB_NAME, DB_VERSION);
      r.onupgradeneeded = (e) => {
        const db = e.target.result;
        if (!db.objectStoreNames.contains('classes')) db.createObjectStore('classes', { keyPath: 'id' });
        if (!db.objectStoreNames.contains('students')) db.createObjectStore('students', { keyPath: 'uid' }).createIndex('classId', 'classId', { unique: false });
        if (!db.objectStoreNames.contains('attendance')) db.createObjectStore('attendance', { keyPath: 'key' }).createIndex('classId', 'classId', { unique: false });
        if (!db.objectStoreNames.contains('meta')) db.createObjectStore('meta', { keyPath: 'key' });
      };
      r.onsuccess = () => res(r.result);
      r.onerror = () => rej(r.error);
    }).catch((e) => { this.dbP = null; throw e; });
    return this.dbP;
  },
  async tx(stores, mode, work) {
    const db = await this.open();
    return new Promise((res, rej) => {
      const t = db.transaction(stores, mode);
      let out;
      try { out = work(t); } catch (e) { try { t.abort(); } catch (x) {} return rej(e); }
      t.oncomplete = () => res(out instanceof IDBRequest ? out.result : out);
      t.onerror = () => rej(t.error);
      t.onabort = () => rej(t.error || new Error('تم إلغاء العملية'));
    });
  },
  getAll(s) { return this.tx(s, 'readonly', (t) => t.objectStore(s).getAll()).then((r) => r || []); },
  getByClass(s, c) { return this.tx(s, 'readonly', (t) => t.objectStore(s).index('classId').getAll(c)).then((r) => r || []); },
  count(s, c) { return this.tx(s, 'readonly', (t) => t.objectStore(s).index('classId').count(c)); },
  get(s, k) { return this.tx(s, 'readonly', (t) => t.objectStore(s).get(k)); },
  put(s, v) { return this.tx(s, 'readwrite', (t) => t.objectStore(s).put(v)); },
  async getMeta(k, d = null) { const r = await this.get('meta', k); return r ? r.value : d; },
  setMeta(k, v) { return this.put('meta', { key: k, value: v }); },
  deleteWhere(t, store, classId, pred, done) {
    const cur = t.objectStore(store).index('classId').openCursor(IDBKeyRange.only(classId));
    cur.onsuccess = () => { const c = cur.result; if (!c) { if (done) done(); return; } if (pred(c.value)) c.delete(); c.continue(); };
  },
  deleteStudent(st) {
    return this.tx(['students', 'attendance'], 'readwrite', (t) => {
      t.objectStore('students').delete(st.uid);
      this.deleteWhere(t, 'attendance', st.classId, (a) => a.studentId === st.studentId);
    });
  },
  deleteClass(id) {
    return this.tx(['classes', 'students', 'attendance'], 'readwrite', (t) => {
      t.objectStore('classes').delete(id);
      this.deleteWhere(t, 'students', id, () => true);
      this.deleteWhere(t, 'attendance', id, () => true);
    });
  },
  replaceAll(d) {
    return this.tx(['classes', 'students', 'attendance', 'meta'], 'readwrite', (t) => {
      ['classes', 'students', 'attendance'].forEach((s) => t.objectStore(s).clear());
      d.classes.forEach((c) => t.objectStore('classes').put(c));
      d.students.forEach((s) => t.objectStore('students').put(s));
      d.attendance.forEach((a) => t.objectStore('attendance').put(a));
      if (d.activeClassId) t.objectStore('meta').put({ key: 'activeClassId', value: d.activeClassId });
    });
  },
  async applyServerClasses(classes) {
    const ids = new Set(classes.map((c) => c.id));
    for (const c of await this.getAll('classes')) if (!ids.has(c.id)) await this.deleteClass(c.id);
    await this.tx('classes', 'readwrite', (t) => { classes.forEach((c) => t.objectStore('classes').put({ id: c.id, name: c.name })); });
  },
  replaceClassData(classId, students, attendance) {
    return this.tx(['students', 'attendance'], 'readwrite', (t) => {
      let waiting = 2;
      const done = () => {
        if (--waiting) return;
        students.forEach((s) => t.objectStore('students').put(s));
        attendance.forEach((a) => t.objectStore('attendance').put(a));
      };
      this.deleteWhere(t, 'students', classId, () => true, done);
      this.deleteWhere(t, 'attendance', classId, () => true, done);
    });
  }
};

/* ========================= تخزين مؤقت في الذاكرة (احتياطي) =========================
   يُستخدم تلقائياً إذا منعت الشاشة (مثل المعاينة داخل تطبيق) الوصول إلى تخزين المتصفح،
   فيبقى النظام كله شغالاً بدل أن يتوقف عند شاشة التحميل. */
const MemDB = (() => {
  const st = { classes: new Map(), students: new Map(), attendance: new Map(), meta: new Map() };
  const keyOf = { classes: 'id', students: 'uid', attendance: 'key', meta: 'key' };
  const clone = (v) => (v == null ? v : JSON.parse(JSON.stringify(v)));
  const byClass = (s, c) => [...st[s].values()].filter((x) => x.classId === c).map(clone);
  const dropClass = (name, id, pred) => { [...st[name]].forEach(([k, x]) => { if (x.classId === id && pred(x)) st[name].delete(k); }); };
  return {
    memory: true,
    async open() { return true; },
    async getAll(s) { return [...st[s].values()].map(clone); },
    async getByClass(s, c) { return byClass(s, c); },
    async count(s, c) { return byClass(s, c).length; },
    async get(s, k) { return clone(st[s].get(k)); },
    async put(s, v) { st[s].set(v[keyOf[s]], clone(v)); },
    async getMeta(k, d = null) { const r = st.meta.get(k); return r ? clone(r.value) : d; },
    async setMeta(k, v) { st.meta.set(k, { key: k, value: clone(v) }); },
    async deleteStudent(x) { st.students.delete(x.uid); dropClass('attendance', x.classId, (a) => a.studentId === x.studentId); },
    async deleteClass(id) { st.classes.delete(id); dropClass('students', id, () => true); dropClass('attendance', id, () => true); },
    async replaceAll(d) {
      ['classes', 'students', 'attendance'].forEach((n) => st[n].clear());
      d.classes.forEach((c) => st.classes.set(c.id, clone(c)));
      d.students.forEach((x) => st.students.set(x.uid, clone(x)));
      d.attendance.forEach((a) => st.attendance.set(a.key, clone(a)));
      if (d.activeClassId) st.meta.set('activeClassId', { key: 'activeClassId', value: d.activeClassId });
    },
    async applyServerClasses(classes) {
      const ids = new Set(classes.map((c) => c.id));
      for (const id of [...st.classes.keys()]) if (!ids.has(id)) await this.deleteClass(id);
      classes.forEach((c) => st.classes.set(c.id, { id: c.id, name: c.name }));
    },
    async replaceClassData(classId, students, attendance) {
      dropClass('students', classId, () => true); dropClass('attendance', classId, () => true);
      students.forEach((x) => st.students.set(x.uid, clone(x)));
      attendance.forEach((a) => st.attendance.set(a.key, clone(a)));
    }
  };
})();

/* ========================= المزامنة مع قاعدة البيانات السحابية ========================= */
const SYNC_TEXT = {
  local:   ['محلي', 'غير مرتبط بقاعدة بيانات — البيانات على هذا الهاتف فقط'],
  ok:      ['متصل', 'متصل بقاعدة البيانات — كل التغييرات محفوظة'],
  busy:    ['مزامنة', 'جاري المزامنة مع قاعدة البيانات…'],
  pending: ['معلّق', 'تغييرات بانتظار الرفع إلى قاعدة البيانات'],
  offline: ['غير متصل', 'لا يوجد اتصال — ستُرفع التغييرات تلقائياً عند عودته'],
  error:   ['خطأ', 'تعذر الاتصال بقاعدة البيانات']
};
const entityId = (op) => (op.t === 'putClass' ? op.d.id : op.t === 'putStudent' ? op.d.uid : op.t === 'putAtt' ? op.d.key : null);

const Sync = {
  cfg: null, outbox: [], inflight: new Set(), flushing: false, state: 'local', detail: '', timer: null, lastOk: 0,
  enabled() { return !!(this.cfg && this.cfg.url && this.cfg.token); },
  async init() {
    let cfg = await DB.getMeta('cloud', null);
    if (!cfg && CLOUD_DEFAULT.url && CLOUD_DEFAULT.token) cfg = { url: CLOUD_DEFAULT.url, token: CLOUD_DEFAULT.token };
    this.cfg = cfg;
    this.outbox = await DB.getMeta('outbox', []);
    this.setState(this.enabled() ? (this.outbox.length ? 'pending' : 'ok') : 'local');
  },
  setState(state, detail = '') {
    this.state = state; this.detail = detail;
    const chip = $('syncChip'), short = SYNC_TEXT[state][0];
    chip.dataset.s = state;
    $('syncText').textContent = state === 'pending' ? `${short} ${this.outbox.length}` : short;
    chip.title = detail || SYNC_TEXT[state][1];
    const cs = $('cloudState');
    if (cs) {
      cs.dataset.s = state;
      $('cloudStateText').textContent = (detail || SYNC_TEXT[state][1]) + (state === 'pending' ? ` (${this.outbox.length})` : '');
    }
    const on = this.enabled();
    if ($('btnDisconnect')) { $('btnDisconnect').classList.toggle('hidden', !on); $('btnSyncNow').classList.toggle('hidden', !on); }
  },
  async call(action, payload = {}, cfg = this.cfg, timeout = 60000) {
    const ctl = new AbortController();
    const to = setTimeout(() => ctl.abort(), timeout);
    let res;
    try {
      res = await fetch(cfg.url, { method: 'POST', headers: { 'Content-Type': 'text/plain;charset=utf-8' }, body: JSON.stringify({ token: cfg.token, action, ...payload }), signal: ctl.signal, redirect: 'follow' });
    } finally { clearTimeout(to); }
    if (!res.ok) { const e = new Error('http ' + res.status); e.http = true; throw e; }
    let j;
    try { j = await res.json(); } catch (x) { const e = new Error('bad-json'); e.badJson = true; throw e; }
    if (!j || !j.ok) { const e = new Error((j && j.error) || 'error'); e.server = true; throw e; }
    return j.data;
  },
  explain(e) {
    if (e.server && e.message === 'unauthorized') return { kind: 'error', text: 'كلمة السر غير صحيحة. تأكد أنها مطابقة لقيمة TOKEN في الكود.' };
    if (e.server) return { kind: 'error', text: 'رفض الخادم الطلب: ' + e.message };
    if (e.badJson) return { kind: 'error', text: 'الرد غير صالح. تأكد أنك نشرت التطبيق بصلاحية «أي شخص» وأن الرابط ينتهي بـ /exec.' };
    if (e.http) return { kind: 'error', text: 'ردّ الخادم برمز خطأ ' + e.message.replace('http ', '') + '. راجع إعدادات النشر.' };
    return { kind: 'offline', text: 'تعذر الوصول إلى الخادم. تحقق من الإنترنت.' };
  },
  handleError(e) {
    console.warn('sync', e);
    const x = this.explain(e);
    this.setState(x.kind, x.text);
    if (x.kind === 'offline' && this.outbox.length) this.kick(20000);
    return x;
  },
  kick(ms) { clearTimeout(this.timer); this.timer = setTimeout(() => this.flush(), ms); },
  async enqueue(op) {
    if (!this.enabled()) return;
    if (op.t === 'replaceAll') this.outbox = this.outbox.filter((o) => this.inflight.has(o));
    else if (entityId(op)) { const id = entityId(op); this.outbox = this.outbox.filter((o) => this.inflight.has(o) || !(o.t === op.t && entityId(o) === id)); }
    this.outbox.push(op);
    await DB.setMeta('outbox', this.outbox);
    this.setState('pending', '');
    this.kick(700);
  },
  async flush() {
    if (!this.enabled() || this.flushing) return;
    if (!this.outbox.length) { if (this.state !== 'ok') this.setState('ok'); return; }
    this.flushing = true; this.setState('busy');
    try {
      while (this.outbox.length) {
        const chunk = []; let size = 0;
        for (const op of this.outbox) {
          const s = JSON.stringify(op).length;
          if (chunk.length && (chunk.length >= 40 || size + s > 900000)) break;
          chunk.push(op); size += s;
        }
        chunk.forEach((o) => this.inflight.add(o));
        try {
          const r = await this.call('batch', { ops: chunk }, this.cfg, 120000);
          if (r && r.failed && r.failed.length) console.warn('عمليات رفضها الخادم', r.failed);
        } finally { /* تُزال من القائمة فقط عند النجاح */ }
        this.outbox = this.outbox.filter((o) => !chunk.includes(o));
        chunk.forEach((o) => this.inflight.delete(o));
        await DB.setMeta('outbox', this.outbox);
      }
      this.lastOk = Date.now(); this.setState('ok');
    } catch (e) { this.inflight.clear(); this.handleError(e); }
    finally { this.flushing = false; }
  },
  async pull(classId) {
    if (!this.enabled()) return false;
    await this.flush();
    if (this.outbox.length) return false;
    this.setState('busy');
    try {
      const classes = await this.call('pullClasses');
      if (!classes.length && (await DB.getAll('classes')).length) { this.setState('error', 'قاعدة البيانات فارغة بينما في هذا الهاتف بيانات. استخدم «ربط» لرفعها.'); return false; }
      let d = null;
      if (classId && classes.some((c) => c.id === classId)) d = await this.call('pullClass', { classId });
      if (this.outbox.length) { this.setState('pending'); return false; }
      await DB.applyServerClasses(classes);
      if (d) {
        const students = d.students.filter((s) => Array.isArray(s.descriptors)).map((s) => ({ ...s, uid: `${classId}__${s.studentId}` }));
        await DB.replaceClassData(classId, students, d.attendance);
      }
      this.lastOk = Date.now(); this.setState('ok');
      return true;
    } catch (e) { this.handleError(e); return false; }
  }
};

const Repo = {
  async putClass(c) { await DB.put('classes', c); await Sync.enqueue({ t: 'putClass', d: c }); },
  async deleteClass(id) { await DB.deleteClass(id); await Sync.enqueue({ t: 'delClass', id }); },
  async putStudent(s) { await DB.put('students', s); await Sync.enqueue({ t: 'putStudent', d: s }); },
  async deleteStudent(s) { await DB.deleteStudent(s); await Sync.enqueue({ t: 'delStudent', uid: s.uid, classId: s.classId, studentId: s.studentId }); },
  async putAttendance(a) { await DB.put('attendance', a); await Sync.enqueue({ t: 'putAtt', d: a }); },
  async replaceAll(d) { await DB.replaceAll(d); await Sync.enqueue({ t: 'replaceAll', d: { classes: d.classes, students: d.students, attendance: d.attendance } }); }
};

/* ========================= حالة التطبيق ========================= */
const S = {
  classes: [], classId: null, students: [], studentMap: {}, todayMap: {}, todayDate: dateStr(),
  settings: { ...DEFAULTS }, pin: null, locked: false, lockTimer: null, failCount: 0, lockedUntil: 0,
  matcher: null, tab: 'scan', marking: new Set(), syncBusy: false,
  scanning: false, scanStream: null, scanTimer: null, facing: 'user', mirror: true, streak: {},
  regOpen: false, regBusy: false, regEditing: null, regStream: null, regFacing: 'user', regMode: null, samples: [], regObjUrl: null, lastSampleAt: 0,
  dailyToken: 0, lastSeenTimer: null
};
const getDescs = (s) => {
  const arr = s.descriptors || (s.descriptor ? [s.descriptor] : []);
  return arr.map((d) => (Array.isArray(d) ? d : Object.values(d || {}))).filter((d) => d.length === 128);
};
const clsName = (id) => ((S.classes.find((c) => c.id === id) || {}).name || '');

/* ========================= رمز الدخول والقفل ========================= */
function cyrb53(str, seed = 0) {
  let h1 = 0xdeadbeef ^ seed, h2 = 0x41c6ce57 ^ seed;
  for (let i = 0, ch; i < str.length; i++) { ch = str.charCodeAt(i); h1 = Math.imul(h1 ^ ch, 2654435761); h2 = Math.imul(h2 ^ ch, 1597334677); }
  h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
  h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
  return (4294967296 * (2097151 & h2) + (h1 >>> 0)).toString(16);
}
async function hashPin(pin, salt, legacy) {
  const text = salt + ':' + pin;
  if (!legacy && window.crypto && crypto.subtle) {
    const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(text));
    return Array.from(new Uint8Array(buf)).map((b) => pad(b.toString(16))).join('');
  }
  return 'f' + cyrb53(text);
}
function lockApp(initial) {
  if (!S.pin) return;
  stopScanner(); stopRegCamera();
  S.locked = true;
  $('lock').classList.remove('hidden');
  $('pinInput').value = ''; $('lockMsg').textContent = '';
  if (!initial) setTimeout(() => $('pinInput').focus(), 50);
}
async function tryUnlock() {
  const now = Date.now();
  if (now < S.lockedUntil) { $('lockMsg').textContent = `محاولات كثيرة. انتظر ${Math.ceil((S.lockedUntil - now) / 1000)} ثانية.`; return; }
  const h = await hashPin($('pinInput').value.trim(), S.pin.salt, S.pin.hash.startsWith('f'));
  if (h === S.pin.hash) { S.locked = false; S.failCount = 0; $('lock').classList.add('hidden'); armLock(); }
  else {
    S.failCount++; $('pinInput').value = '';
    if (S.failCount >= 5) { S.lockedUntil = Date.now() + 30000; S.failCount = 0; $('lockMsg').textContent = 'رمز خاطئ 5 مرات. انتظر 30 ثانية.'; }
    else $('lockMsg').textContent = 'الرمز غير صحيح.';
  }
}
function armLock() {
  clearTimeout(S.lockTimer);
  if (!S.pin || !S.settings.autoLockMin) return;
  S.lockTimer = setTimeout(() => { if (S.scanning) armLock(); else lockApp(); }, S.settings.autoLockMin * 60000);
}
['pointerdown', 'keydown', 'touchstart'].forEach((ev) => document.addEventListener(ev, () => { if (!S.locked) armLock(); }, { passive: true }));

/* ========================= الفصول والبيانات ========================= */
async function loadClasses() {
  S.classes = await DB.getAll('classes');
  S.classes.sort((a, b) => gradeRank(a.name) - gradeRank(b.name) || a.name.localeCompare(b.name, 'ar'));
}
async function loadClassData() {
  S.todayDate = dateStr();
  S.students = (await DB.getByClass('students', S.classId)).filter((s) => getDescs(s).length);
  S.students.sort((a, b) => a.name.localeCompare(b.name, 'ar'));
  S.studentMap = {};
  S.students.forEach((s) => { S.studentMap[s.studentId] = s; });
  S.todayMap = {};
  (await DB.getByClass('attendance', S.classId)).forEach((a) => { if (a.date === S.todayDate) S.todayMap[a.studentId] = a; });
  buildMatcher();
}
function buildMatcher() {
  S.matcher = S.students.length ? S.students.map((s) => ({ id: s.studentId, descs: getDescs(s).map((d) => Float32Array.from(d)) })) : null;
}
/* أقرب طالب بأقل مسافة بين لقطاته؛ يُرفض الالتباس بين طالبين متقاربين */
function matchFace(desc) {
  if (!S.matcher) return null;
  let best = null, second = Infinity;
  for (const e of S.matcher) {
    let d = Infinity;
    for (const x of e.descs) { const v = euclid(desc, x); if (v < d) d = v; }
    if (!best || d < best.dist) { if (best) second = Math.min(second, best.dist); best = { id: e.id, dist: d }; }
    else if (d < second) second = d;
  }
  if (!best || best.dist > S.settings.threshold) return null;
  if (second <= S.settings.threshold && second - best.dist < 0.04) return null;
  return best;
}
async function switchClass(id) {
  stopScanner(); stopRegCamera();
  S.classId = id;
  await DB.setMeta('activeClassId', id);
  await loadClassData();
  renderAll();
  syncAndRefresh(false);
}
async function reloadFromLocal() {
  await loadClasses();
  if (!S.classes.some((c) => c.id === S.classId) && S.classes[0]) { S.classId = S.classes[0].id; await DB.setMeta('activeClassId', S.classId); }
  await loadClassData();
  renderAll();
}
async function syncAndRefresh(manual) {
  if (!Sync.enabled()) { if (manual) { toast('لم يُربط النظام بقاعدة بيانات بعد', 'info'); goTab('settings'); } return; }
  if (S.scanning || S.regOpen || S.syncBusy) { if (manual) toast('أوقف الماسح أو أغلق نافذة التسجيل أولاً', 'info'); return; }
  S.syncBusy = true;
  try {
    const ok = await Sync.pull(S.classId);
    if (ok) { await reloadFromLocal(); if (manual) toast('تمت المزامنة مع قاعدة البيانات', 'ok'); }
    else if (manual) toast(Sync.detail || 'تعذرت المزامنة. ستُعاد المحاولة تلقائياً.', 'bad');
  } finally { S.syncBusy = false; }
}

/* ========================= الحضور ========================= */
function isLateNow() {
  const t = S.settings.lateAfter;
  if (!t) return false;
  const n = new Date();
  return `${pad(n.getHours())}:${pad(n.getMinutes())}` > t;
}
async function saveAttendance(studentId, date, status, method) {
  const isToday = date === S.todayDate;
  const prev = isToday ? S.todayMap[studentId] : null;
  let time = '';
  if ((status === 'present' || status === 'late') && isToday) time = prev && prev.time ? prev.time : timeStr();
  const rec = { key: `${S.classId}__${date}__${studentId}`, classId: S.classId, date, studentId, status, time, method, timestamp: Date.now() };
  if (isToday) S.todayMap[studentId] = rec;
  try { await Repo.putAttendance(rec); }
  catch (e) { if (isToday) { if (prev) S.todayMap[studentId] = prev; else delete S.todayMap[studentId]; } throw e; }
  return rec;
}
async function markFromScan(studentId) {
  if (S.marking.has(studentId)) return false;
  S.marking.add(studentId);
  try {
    if (dateStr() !== S.todayDate) await loadClassData();
    const rec = S.todayMap[studentId];
    if (rec && (rec.status === 'present' || rec.status === 'late')) return false;
    if (rec && rec.method === 'manual') return false;
    await saveAttendance(studentId, S.todayDate, isLateNow() ? 'late' : 'present', 'face_ai');
    return true;
  } finally { S.marking.delete(studentId); }
}
function counts(map) {
  let p = 0, l = 0, x = 0, a = 0;
  S.students.forEach((s) => {
    const r = map[s.studentId], st = r ? r.status : 'absent';
    if (st === 'present') p++; else if (st === 'late') l++; else if (st === 'excused') { x++; a++; } else a++;
  });
  const total = S.students.length;
  return { total, p, l, x, a, att: p + l, rate: total ? Math.round(((p + l) / total) * 100) : 0 };
}

/* ========================= الرسم ========================= */
const avatar = (s) => s.photo
  ? `<img class="avatar" src="${esc(s.photo)}" alt="">`
  : `<div class="avatar" aria-hidden="true">${esc((s.name || '؟').trim().charAt(0))}</div>`;

function renderHeader() {
  $('classSelect').innerHTML = S.classes.map((c) => `<option value="${esc(c.id)}"${c.id === S.classId ? ' selected' : ''}>${esc(c.name)}</option>`).join('');
  $('todayLabel').textContent = `${dayName(S.todayDate)} ${S.todayDate}`;
  $('pageTitle').textContent = TITLES[S.tab];
}
function renderStats() {
  const c = counts(S.todayMap);
  $('kpis').innerHTML = `
    <div class="kpi"><span>طلاب الفصل</span><b>${c.total}</b><small>&nbsp;</small></div>
    <div class="kpi ok"><span>حاضرون اليوم</span><b>${c.att}</b><small>${c.l ? 'منهم متأخر: ' + c.l : '&nbsp;'}</small></div>
    <div class="kpi bad"><span>غائبون اليوم</span><b>${c.a}</b><small>${c.x ? 'منهم بعذر: ' + c.x : '&nbsp;'}</small></div>
    <div class="kpi rate"><span>نسبة الحضور</span><b>${c.rate}%</b><div class="bar" aria-hidden="true"><i style="width:${c.rate}%"></i></div></div>`;
  $('liveChip').textContent = `حاضر ${c.att} من ${c.total}`;
}
function renderFeed() {
  const list = S.students
    .filter((s) => { const r = S.todayMap[s.studentId]; return r && (r.status === 'present' || r.status === 'late'); })
    .sort((a, b) => S.todayMap[b.studentId].timestamp - S.todayMap[a.studentId].timestamp);
  $('feedCount').textContent = list.length;
  $('feed').innerHTML = list.length ? list.map((s) => {
    const r = S.todayMap[s.studentId];
    return `<div class="row">${avatar(s)}<div class="who"><strong>${esc(s.name)}</strong><small>رقم <bdi>${esc(s.studentId)}</bdi></small></div>
      <div class="end"><span class="badge ${STATUS[r.status].badge}">${STATUS[r.status].label}</span><span>${esc(r.time || '')}</span></div></div>`;
  }).join('') : '<div class="empty"><b>لم يُسجَّل حضور أحد بعد</b>شغّل الكاميرا لبدء المسح.</div>';
}
function renderStudents() {
  const q = $('studentSearch').value.trim();
  const list = S.students.filter((s) => !q || s.name.includes(q) || s.studentId.includes(q));
  $('studentCount').textContent = S.students.length;
  $('studentList').innerHTML = list.length ? list.map((s) => `
    <div class="s-card">
      <div class="top">${avatar(s)}<div><strong>${esc(s.name)}</strong><small>رقم <bdi>${esc(s.studentId)}</bdi> · ${shots(getDescs(s).length)}</small></div></div>
      <div class="acts"><button class="btn btn-sm" data-action="editStudent" data-uid="${esc(s.uid)}">تعديل</button>
      <button class="btn btn-sm btn-ghost-bad" data-action="delStudent" data-uid="${esc(s.uid)}">حذف</button></div>
    </div>`).join('')
    : (S.students.length ? '<div class="empty" style="grid-column:1/-1"><b>لا نتائج</b>جرّب كلمة أخرى.</div>'
      : '<div class="empty card" style="grid-column:1/-1"><b>لا يوجد طلاب في هذا الفصل</b>اضغط «إضافة طالب» لتسجيل أول طالب وبصمة وجهه.</div>');
}
function renderSamples() {
  $('sampleCount').textContent = `(${S.samples.length} من ${MAX_SAMPLES})`;
  $('samples').innerHTML = S.samples.length ? S.samples.map((s, i) =>
    `<div class="sample"><img src="${esc(s.photo)}" alt="لقطة ${i + 1}"><button type="button" data-action="rmSample" data-i="${i}" aria-label="حذف اللقطة ${i + 1}">×</button></div>`).join('')
    : '<div class="sample-empty">لم تُلتقط أي لقطة بعد</div>';
}
async function renderBanner() {
  const last = await DB.getMeta('lastBackupAt', 0);
  const days = last ? Math.floor((Date.now() - last) / 864e5) : null;
  const need = !Sync.enabled() && S.students.length > 0 && (days === null || days >= 7);
  $('backupBanner').classList.toggle('hidden', !need);
  if (need) $('backupText').textContent = days === null ? 'البيانات على هذا الهاتف فقط ولم تُحفظ منها نسخة. اربط قاعدة بيانات من الإعدادات أو احفظ نسخة احتياطية.' : `آخر نسخة احتياطية قبل ${days} يوماً.`;
}
async function renderDaily() {
  const date = $('dailyDate').value || dateStr();
  const token = ++S.dailyToken;
  let map = S.todayMap;
  if (date !== S.todayDate) {
    map = {};
    (await DB.getByClass('attendance', S.classId)).forEach((a) => { if (a.date === date) map[a.studentId] = a; });
    if (token !== S.dailyToken) return;
  }
  const c = counts(map);
  $('dailyChips').innerHTML = `<span class="badge b-ok">حاضر ${c.p}</span><span class="badge b-late">متأخر ${c.l}</span><span class="badge b-info">بعذر ${c.x}</span><span class="badge b-bad">غائب ${c.a - c.x}</span><span class="badge b-info">النسبة ${c.rate}%</span>`;
  const q = $('dailySearch').value.trim();
  const rows = S.students.filter((s) => !q || s.name.includes(q) || s.studentId.includes(q));
  $('dailyBody').innerHTML = rows.length ? rows.map((s) => {
    const r = map[s.studentId], st = r ? r.status : 'absent';
    const opts = Object.keys(STATUS).map((k) => `<option value="${k}"${k === st ? ' selected' : ''}>${STATUS[k].label}</option>`).join('');
    return `<tr><td class="who">${avatar(s)}<div><strong>${esc(s.name)}</strong><small>رقم <bdi>${esc(s.studentId)}</bdi></small></div></td>
      <td><select class="status-select no-print st-${st}" data-change="setStatus" data-sid="${esc(s.studentId)}" data-date="${date}" aria-label="حالة ${esc(s.name)}">${opts}</select><span class="print-only badge">${STATUS[st].label}</span></td>
      <td class="num">${esc(r && r.time ? r.time : '')}${r && r.method === 'manual' ? ' <small class="muted">(يدوي)</small>' : ''}</td></tr>`;
  }).join('') : '<tr><td colspan="3"><div class="empty"><b>لا يوجد طلاب</b>أضف طلاب الفصل أولاً.</div></td></tr>';
}
async function monthData() {
  const month = $('monthInput').value || dateStr().slice(0, 7);
  const att = (await DB.getByClass('attendance', S.classId)).filter((a) => a.date.startsWith(month));
  const days = [...new Set(att.filter((a) => a.status === 'present' || a.status === 'late').map((a) => a.date))].sort();
  const by = {};
  att.forEach((a) => { (by[a.studentId] = by[a.studentId] || {})[a.date] = a.status; });
  const rows = S.students.map((s) => {
    const mine = by[s.studentId] || {};
    const dd = days.filter((d) => !s.createdAt || d >= s.createdAt);
    let p = 0, l = 0, e = 0;
    dd.forEach((d) => { const st = mine[d]; if (st === 'present') p++; else if (st === 'late') l++; else if (st === 'excused') e++; });
    return { s, mine, p, l, e, a: dd.length - p - l - e, total: dd.length, pct: dd.length ? Math.round(((p + l) / dd.length) * 100) : 0 };
  });
  return { month, days, rows };
}
async function renderMonthly() {
  const { month, days, rows } = await monthData();
  $('monthSummary').textContent = days.length ? `أيام الدراسة المسجلة في ${month}: ${days.length}` : `لا توجد أيام حضور مسجلة في ${month}.`;
  $('monthBody').innerHTML = rows.length ? rows.map((r) => `
    <tr class="${r.total && r.pct < LOW_ATTENDANCE ? 'low' : ''}">
      <td class="who">${avatar(r.s)}<div><strong>${esc(r.s.name)}</strong><small>رقم <bdi>${esc(r.s.studentId)}</bdi></small></div></td>
      <td class="num">${r.p}</td><td class="num">${r.l}</td><td class="num">${r.e}</td><td class="num">${r.a}</td><td class="num"><b>${r.total ? r.pct + '%' : ''}</b></td></tr>`).join('')
    : '<tr><td colspan="6"><div class="empty"><b>لا يوجد طلاب</b>أضف طلاب الفصل أولاً.</div></td></tr>';
}
async function renderSettings() {
  const cnt = await Promise.all(S.classes.map((c) => DB.count('students', c.id)));
  $('classList').innerHTML = S.classes.map((c, i) => `
    <div class="cls-item${c.id === S.classId ? ' active' : ''}">
      <div class="who"><strong>${esc(c.name)}</strong><small>${cnt[i]} طالب${c.id === S.classId ? ' · الفصل النشط' : ''}</small></div>
      ${c.id !== S.classId ? `<button class="btn btn-sm btn-primary" data-action="selectClass" data-id="${esc(c.id)}">اختيار</button>` : ''}
      <button class="btn btn-sm" data-action="renameClass" data-id="${esc(c.id)}">تسمية</button>
      ${S.classes.length > 1 ? `<button class="btn btn-sm btn-ghost-bad" data-action="delClass" data-id="${esc(c.id)}">حذف</button>` : ''}
    </div>`).join('');
  $('setThreshold').value = String(S.settings.threshold);
  $('setLate').value = S.settings.lateAfter || '';
  $('setLock').value = String(S.settings.autoLockMin);
  $('pinState').textContent = S.pin ? 'الرمز مفعّل.' : 'لا يوجد رمز؛ أي شخص يفتح الصفحة يرى السجلات ويعدّلها.';
  $('btnRemovePin').classList.toggle('hidden', !S.pin);
  if (Sync.enabled() && !$('cloudUrl').value) $('cloudUrl').value = Sync.cfg.url;
  Sync.setState(Sync.state, Sync.detail);
  let info = '';
  try {
    if (navigator.storage && navigator.storage.estimate) { const e = await navigator.storage.estimate(); info = `المساحة المستخدمة على الهاتف: ${(e.usage / 1048576).toFixed(1)} MB. `; }
    if (navigator.storage && navigator.storage.persisted) info += (await navigator.storage.persisted()) ? 'التخزين المحلي محمي من الحذف التلقائي.' : 'التخزين المحلي غير مثبّت؛ قد يحذفه المتصفح عند امتلاء الهاتف.';
  } catch (e) {}
  if (DB.memory) info = 'تنبيه: التخزين مؤقت (في الذاكرة) ولن تبقى البيانات بعد إغلاق الصفحة.';
  $('storageInfo').textContent = info;
}
function renderAll() {
  renderHeader(); renderStats(); renderFeed(); renderStudents(); renderSamples(); renderBanner();
  if (S.tab === 'daily') renderDaily();
  if (S.tab === 'monthly') renderMonthly();
  if (S.tab === 'settings') renderSettings();
}
function goTab(name) {
  if (name !== 'scan') stopScanner();
  S.tab = name;
  document.querySelectorAll('.view').forEach((v) => v.classList.add('hidden'));
  $('view-' + name).classList.remove('hidden');
  document.querySelectorAll('[data-action=tab]').forEach((b) => { if (b.dataset.tab === name) b.setAttribute('aria-current', 'page'); else b.removeAttribute('aria-current'); });
  renderAll();
  window.scrollTo(0, 0);
}

/* ========================= الكاميرا والماسح ========================= */
async function openCamera(facing) {
  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) throw new Error('insecure');
  return navigator.mediaDevices.getUserMedia({ video: { facingMode: { ideal: facing }, width: { ideal: 1280 }, height: { ideal: 720 } }, audio: false });
}
const detOpts = (size = 320) => new faceapi.TinyFaceDetectorOptions({ inputSize: size, scoreThreshold: 0.5 });
const setScanStatus = (t) => { $('scanStatus').textContent = t; };
const camError = (e) => (e.message === 'insecure' ? 'الكاميرا تحتاج رابطاً آمناً (HTTPS).' : 'تعذر تشغيل الكاميرا. اسمح للمتصفح باستخدامها من إعدادات الموقع.');

let audioCtx;
function playBeep() {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = 'sine'; o.frequency.value = 880; g.gain.value = 0.1;
    o.connect(g); g.connect(audioCtx.destination);
    o.start(); o.stop(audioCtx.currentTime + 0.14);
  } catch (e) {}
}
function showLastSeen(st, late) {
  $('lastAvatar').innerHTML = avatar(st);
  $('lastName').textContent = st.name;
  $('lastNote').textContent = late ? 'سُجّل متأخراً' : 'تم تسجيل الحضور';
  const el = $('lastSeen');
  el.classList.add('show');
  clearTimeout(S.lastSeenTimer);
  S.lastSeenTimer = setTimeout(() => el.classList.remove('show'), 2600);
}

async function startScanner() {
  if (S.scanning) return;
  if (!requireEngine()) return;
  if (!S.students.length) { toast('سجّل طلاب الفصل أولاً', 'bad'); goTab('students'); return; }
  if (!S.matcher) buildMatcher();
  const video = $('scanVideo'), canvas = $('scanCanvas');
  try { S.scanStream = await openCamera(S.facing); }
  catch (e) { toast(camError(e), 'bad'); return; }
  S.mirror = S.facing === 'user';
  video.classList.toggle('mirror', S.mirror);
  video.srcObject = S.scanStream;
  await new Promise((r) => { if (video.readyState >= 1) r(); else video.onloadedmetadata = () => r(); });
  await video.play().catch(() => {});
  canvas.width = video.videoWidth; canvas.height = video.videoHeight;
  video.classList.remove('hidden');
  $('scanPlaceholder').classList.add('hidden');
  $('btnStart').classList.add('hidden'); $('btnStop').classList.remove('hidden');
  S.scanning = true; S.streak = {};
  setScanStatus('جاري المسح…');
  scanTick();
}
function stopScanner() {
  S.scanning = false;
  clearTimeout(S.scanTimer);
  if (S.scanStream) { S.scanStream.getTracks().forEach((t) => t.stop()); S.scanStream = null; }
  const video = $('scanVideo'), canvas = $('scanCanvas');
  video.srcObject = null; video.classList.add('hidden');
  canvas.getContext('2d').clearRect(0, 0, canvas.width, canvas.height);
  $('scanPlaceholder').classList.remove('hidden');
  $('btnStart').classList.remove('hidden'); $('btnStop').classList.add('hidden');
  setScanStatus('متوقف');
  S.streak = {};
}
function drawBox(ctx, W, box, text, color, textColor) {
  const x = S.mirror ? W - box.x - box.width : box.x;
  ctx.lineWidth = Math.max(3, W / 320);
  ctx.strokeStyle = color;
  ctx.strokeRect(x, box.y, box.width, box.height);
  const fs = Math.max(15, Math.round(W / 38));
  ctx.font = `600 ${fs}px "IBM Plex Sans Arabic", Tahoma, sans-serif`;
  ctx.direction = 'rtl'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  const tw = ctx.measureText(text).width + 20, th = fs + 12;
  let ly = box.y - th - 4; if (ly < 0) ly = box.y + box.height + 4;
  ctx.fillStyle = color; ctx.fillRect(x + box.width / 2 - tw / 2, ly, tw, th);
  ctx.fillStyle = textColor; ctx.fillText(text, x + box.width / 2, ly + th / 2);
}
async function scanTick() {
  if (!S.scanning) return;
  const t0 = performance.now();
  try {
    const video = $('scanVideo'), canvas = $('scanCanvas');
    const dets = await faceapi.detectAllFaces(video, detOpts()).withFaceLandmarks().withFaceDescriptors();
    if (!S.scanning) return;
    const ctx = canvas.getContext('2d');
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const seen = new Set();
    let changed = false;
    for (const d of dets) {
      const m = matchFace(d.descriptor);
      const box = d.detection.box;
      if (m) {
        const sid = m.id, st = S.studentMap[sid];
        seen.add(sid);
        S.streak[sid] = (S.streak[sid] || 0) + 1;
        const confirmed = S.streak[sid] >= CONFIRM_FRAMES;
        drawBox(ctx, canvas.width, box, st ? st.name : sid, confirmed ? '#1F7A52' : '#D4A017', confirmed ? '#fff' : '#10233B');
        if (confirmed && st) {
          try {
            if (await markFromScan(sid)) { changed = true; playBeep(); showLastSeen(st, S.todayMap[sid] && S.todayMap[sid].status === 'late'); }
          } catch (e) { console.error(e); toast('تعذر حفظ الحضور. تحقق من مساحة الهاتف.', 'bad'); }
        }
      } else {
        drawBox(ctx, canvas.width, box, 'غير معروف', '#B3342F', '#fff');
      }
    }
    Object.keys(S.streak).forEach((k) => { if (!seen.has(k)) delete S.streak[k]; });
    if (changed) { renderStats(); renderFeed(); }
  } catch (e) { console.error(e); }
  if (S.scanning) S.scanTimer = setTimeout(scanTick, Math.max(120, 300 - (performance.now() - t0)));
}

/* ========================= تسجيل الطلاب ========================= */
async function startRegCamera() {
  stopRegCamera();
  try { S.regStream = await openCamera(S.regFacing); }
  catch (e) { setMsg('regMsg', camError(e) + ' يمكنك اختيار صورة من الهاتف.', 'bad'); return; }
  const v = $('regVideo');
  v.classList.toggle('mirror', S.regFacing === 'user');
  v.srcObject = S.regStream;
  v.classList.remove('hidden');
  $('regPreview').classList.add('hidden'); $('regPlaceholder').classList.add('hidden');
  $('btnRegFlip').classList.remove('hidden');
  S.regMode = 'camera';
}
function stopRegCamera() {
  if (S.regStream) { S.regStream.getTracks().forEach((t) => t.stop()); S.regStream = null; }
  const v = $('regVideo');
  v.srcObject = null; v.classList.add('hidden');
  $('btnRegFlip').classList.add('hidden');
  if (S.regMode === 'camera') { S.regMode = null; if ($('regPreview').classList.contains('hidden')) $('regPlaceholder').classList.remove('hidden'); }
}
function resetRegForm() {
  S.samples = []; S.regMode = null; S.lastSampleAt = 0;
  if (S.regObjUrl) { URL.revokeObjectURL(S.regObjUrl); S.regObjUrl = null; }
  $('regPreview').classList.add('hidden'); $('regPreview').removeAttribute('src');
  $('regPlaceholder').classList.remove('hidden');
  $('regMsg').textContent = '';
  $('regConsent').checked = false;
  renderSamples();
}
async function openReg(student) {
  S.regEditing = student || null;
  resetRegForm();
  $('regTitle').textContent = student ? `تعديل بيانات الطالب` : 'إضافة طالب';
  $('regName').value = student ? student.name : '';
  $('regId').value = student ? student.studentId : '';
  $('regId').disabled = !!student;
  $('btnSaveStudent').textContent = student ? 'حفظ التعديلات' : 'حفظ الطالب';
  $('regModal').classList.remove('hidden');
  S.regOpen = true;
  if (student) setMsg('regMsg', 'يمكنك تعديل الاسم فقط، أو التقاط لقطات جديدة لتحل محل اللقطات الحالية.', 'info');
  setTimeout(() => $('regName').focus(), 60);
  startRegCamera();
}
function closeReg() {
  stopRegCamera(); resetRegForm();
  $('regModal').classList.add('hidden');
  S.regOpen = false; S.regEditing = null;
}
function onRegFile(ev) {
  const f = ev.target.files[0];
  if (!f) return;
  stopRegCamera();
  if (S.regObjUrl) URL.revokeObjectURL(S.regObjUrl);
  S.regObjUrl = URL.createObjectURL(f);
  const img = $('regPreview');
  img.src = S.regObjUrl;
  img.classList.remove('hidden'); $('regPlaceholder').classList.add('hidden');
  S.regMode = 'image';
  ev.target.value = '';
}
function cropFace(src, box) {
  const sw = src.videoWidth || src.naturalWidth || src.width, sh = src.videoHeight || src.naturalHeight || src.height;
  const side = Math.min(Math.max(box.width, box.height) * 1.7, sw, sh);
  const cx = box.x + box.width / 2, cy = box.y + box.height / 2;
  const sx = Math.min(Math.max(cx - side / 2, 0), sw - side), sy = Math.min(Math.max(cy - side / 2, 0), sh - side);
  const c = document.createElement('canvas');
  c.width = c.height = 180;
  c.getContext('2d').drawImage(src, sx, sy, side, side, 0, 0, 180, 180);
  return c.toDataURL('image/jpeg', 0.65);
}
async function addSample() {
  if (S.regBusy) return;
  if (!requireEngine()) return;
  if (S.samples.length >= MAX_SAMPLES) { setMsg('regMsg', `الحد الأقصى ${MAX_SAMPLES} لقطات.`, 'bad'); return; }
  if (Date.now() - S.lastSampleAt < 700) return;
  let src;
  if (S.regMode === 'camera') {
    const v = $('regVideo');
    if (!v.videoWidth) { setMsg('regMsg', 'انتظر ظهور صورة الكاميرا ثم أعد المحاولة.', 'bad'); return; }
    src = document.createElement('canvas');
    src.width = v.videoWidth; src.height = v.videoHeight;
    src.getContext('2d').drawImage(v, 0, 0);
  } else if (S.regMode === 'image') {
    src = $('regPreview');
    if (src.decode) await src.decode().catch(() => {});
  } else { setMsg('regMsg', 'شغّل الكاميرا أو اختر صورة أولاً.', 'bad'); return; }

  const btn = $('btnAddSample');
  S.regBusy = true; btn.disabled = true;
  setMsg('regMsg', 'جاري فحص الوجه…', 'info');
  try {
    const dets = await faceapi.detectAllFaces(src, detOpts(416)).withFaceLandmarks().withFaceDescriptors();
    if (dets.length === 0) { setMsg('regMsg', 'لم يظهر وجه واضح. قرّب الوجه وحسّن الإضاءة ثم أعد المحاولة.', 'bad'); return; }
    if (dets.length > 1) { setMsg('regMsg', 'يظهر أكثر من وجه. اترك الطالب وحده في الصورة.', 'bad'); return; }
    const d = dets[0];
    if (d.detection.box.width < 90) { setMsg('regMsg', 'الوجه صغير في الصورة. اقترب من الكاميرا.', 'bad'); return; }
    const desc = round5(d.descriptor);
    if (S.samples.some((s) => euclid(s.descriptor, desc) < SAME_SAMPLE_DIST)) {
      setMsg('regMsg', 'هذه اللقطة مطابقة للقطة سابقة. حرّك رأس الطالب قليلاً (يميناً أو يساراً) ثم التقط مرة أخرى.', 'bad'); return;
    }
    S.samples.push({ descriptor: desc, photo: cropFace(src, d.detection.box) });
    S.lastSampleAt = Date.now();
    renderSamples();
    setMsg('regMsg', S.samples.length < 3 ? `تمت إضافة اللقطة ${S.samples.length}. يُفضّل ${3 - S.samples.length} إضافية بزاوية مختلفة قليلاً.` : 'تمت إضافة اللقطة. يمكنك الحفظ الآن.', 'ok');
  } catch (e) { console.error(e); setMsg('regMsg', 'حدث خطأ أثناء فحص الوجه.', 'bad'); }
  finally { S.regBusy = false; btn.disabled = false; }
}
async function findSimilarAcrossSchool(samples, exceptUid) {
  const all = await DB.getAll('students');
  for (const s of all) {
    if (s.uid === exceptUid) continue;
    const ds = getDescs(s);
    for (const smp of samples) for (const d of ds) if (euclid(smp.descriptor, d) < DUP_FACE_DIST) return s;
  }
  return null;
}
async function saveStudent() {
  if (S.regBusy) return;
  const editing = S.regEditing;
  const name = $('regName').value.trim().replace(/\s+/g, ' ');
  const sid = editing ? editing.studentId : $('regId').value.trim();
  if (!name || !sid) return setMsg('regMsg', 'أدخل اسم الطالب ورقمه.', 'bad');
  if (!editing && !S.samples.length) return setMsg('regMsg', 'أضف لقطة واحدة على الأقل لوجه الطالب.', 'bad');
  if (S.samples.length && !$('regConsent').checked) return setMsg('regMsg', 'أكّد موافقة ولي الأمر والإدارة قبل حفظ بصمة الوجه.', 'bad');
  if (!editing && S.students.some((s) => s.studentId === sid)) {
    const ex = S.students.find((s) => s.studentId === sid);
    return setMsg('regMsg', `الرقم ${sid} مسجل للطالب «${ex.name}». لتحديث بياناته اضغط «تعديل» من قائمة الطلاب.`, 'bad');
  }
  const btn = $('btnSaveStudent');
  S.regBusy = true; btn.disabled = true;
  try {
    const uid = `${S.classId}__${sid}`;
    if (S.samples.length) {
      const twin = await findSimilarAcrossSchool(S.samples, uid);
      if (twin) {
        const go = await ask(`هذا الوجه يشبه الطالب «${twin.name}» (رقم ${twin.studentId}) المسجل في «${clsName(twin.classId) || 'فصل آخر'}».\nإذا كان الطالب نفسه فلا تحفظه مرة ثانية. وإن كان شخصاً مختلفاً (مثل التوأم) فاختر المتابعة.`, { title: 'وجه مشابه لطالب مسجل', ok: 'طالب مختلف، متابعة', cancel: 'إلغاء' });
        if (!go) return;
      }
    }
    const rec = {
      uid, classId: S.classId, studentId: sid, name,
      photo: S.samples.length ? S.samples[0].photo : editing.photo,
      descriptors: S.samples.length ? S.samples.map((s) => s.descriptor) : getDescs(editing),
      createdAt: editing ? (editing.createdAt || '') : dateStr()
    };
    await Repo.putStudent(rec);
    await loadClassData();
    closeReg();
    renderAll();
    toast(editing ? 'تم حفظ التعديلات' : `تم حفظ «${name}» وبصمة وجهه`, 'ok');
  } catch (e) { console.error(e); setMsg('regMsg', 'تعذر الحفظ. تحقق من مساحة الهاتف وأن التصفح غير خفي.', 'bad'); }
  finally { S.regBusy = false; btn.disabled = false; }
}

/* ========================= الفصول ========================= */
async function addClass() {
  const grade = $('newGrade').value, sec = $('newSection').value.trim();
  const name = sec ? `${grade} (${sec})` : grade;
  if (S.classes.some((c) => c.name === name)) { toast('هذا الفصل موجود مسبقاً', 'bad'); return; }
  const id = `class_${Date.now()}`;
  await Repo.putClass({ id, name });
  $('newSection').value = '';
  await loadClasses();
  await switchClass(id);
  toast(`تمت إضافة «${name}» وتفعيله`, 'ok');
}
async function renameClass
