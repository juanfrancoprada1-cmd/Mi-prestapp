<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>PrestApp — Gestión de Préstamos</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=JetBrains+Mono:wght@300;400;600&display=swap" rel="stylesheet"/>
<style>
:root{
  --bg:#0a0c10;--surf:#111318;--card:#181c24;--bdr:#252b38;
  --acc:#00e5a0;--acc2:#00b8ff;--warn:#ff5c5c;--mora:#f5a623;
  --txt:#e8edf5;--mut:#6b7a99;--cap:#8a93b0;--r:14px;
}
*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{
  background:var(--bg);color:var(--txt);
  font-family:'JetBrains Mono',monospace;font-size:14px;
  min-height:100vh;display:flex;flex-direction:column;align-items:center;
  padding:28px 14px 90px;position:relative;overflow-x:hidden;
  transition:font-size .2s, background .3s, color .3s;
}
body::before{content:'';position:fixed;inset:0;pointer-events:none;
  background:radial-gradient(ellipse 60% 40% at 80% 10%,var(--acc) 0%,transparent 60%),
    radial-gradient(ellipse 50% 30% at 10% 80%,var(--acc2) 0%,transparent 60%);
  opacity: 0.12;}
/* BG STYLES */
.gbg{position:fixed;inset:0;opacity:.14;pointer-events:none;
  background-image:linear-gradient(var(--bdr) 1px,transparent 1px),
    linear-gradient(90deg,var(--bdr) 1px,transparent 1px);
  background-size:40px 40px;transition:opacity .3s;}
body.bg-dots .gbg{background-image:radial-gradient(var(--bdr) 1px,transparent 1px);background-size:22px 22px;}
body.bg-none .gbg{opacity:0;}

/* DENSITY */
body.compact .card{padding:14px 12px;}
body.compact .cgrid{gap:7px;}
body.compact .cbox{padding:13px 12px;}
body.wide .card{padding:28px 22px;}
body.wide .cgrid{gap:13px;}
/* CORNERS */
body.sharp{--r:4px;}
body.sharp .tbtn,.sharp .ft,.sharp .mbtn,.sharp .tt,.sharp .met,.sharp .cc,.sharp .cdc{border-radius:4px!important;}
/* ANIMATIONS OFF & BATTERY */
body.no-anim * {transition:none!important;animation:none!important;}
body.battery-mode * {transition:none!important;animation:none!important;box-shadow:none!important;}
body.battery-mode::before {opacity: 0 !important;}

/* HEADER */
header{text-align:center;margin-bottom:24px;}
.logo{font-family:'Syne',sans-serif;font-size:clamp(1.8rem,5vw,2.6rem);font-weight:800;line-height:1;}
.logo span{color:var(--acc);}
.sub{font-size:.58rem;color:var(--mut);margin-top:5px;letter-spacing:.2em;}

/* DASHBOARD SALUD FINANCIERA */
.dash-grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(200px,1fr)); gap:12px; margin-bottom:24px; width:100%; max-width:940px; }
.dash-card { background:var(--card); border:1px solid var(--bdr); border-radius:var(--r); padding:18px; transition:border-color .2s; }
.dash-card:hover { border-color:var(--acc2); }
.dash-lbl { font-size:.62rem; color:var(--mut); text-transform:uppercase; letter-spacing:.08em; margin-bottom:6px; font-weight:700;}
.dash-val { font-family:'Syne',sans-serif; font-size:1.6rem; font-weight:800; color:var(--txt);}
.dash-pb { height:6px; background:var(--surf); border-radius:99px; margin-top:10px; overflow:hidden; border:1px solid var(--bdr);}
.dash-pf { height:100%; background:linear-gradient(90deg,var(--acc),var(--acc2)); border-radius:99px; transition:width .5s ease; }
.sem-row { display:flex; justify-content:space-between; margin-top:8px; font-size:.9rem; font-weight:bold; background:var(--surf); padding:8px 12px; border-radius:8px; border:1px solid var(--bdr);}

/* TOOLBAR */
.toolbar{width:100%;max-width:940px;display:flex;justify-content:flex-end;gap:8px;margin-bottom:14px;flex-wrap:wrap;}
.tbtn{display:flex;align-items:center;gap:6px;padding:8px 14px;border-radius:9px;
  font-family:'JetBrains Mono',monospace;font-size:.68rem;font-weight:600;
  letter-spacing:.05em;cursor:pointer;border:1px solid var(--bdr);
  background:var(--card);transition:all .2s;white-space:nowrap;color:var(--mut);}
.tbtn svg{width:12px;height:12px;stroke:currentColor;fill:none;stroke-width:2;flex-shrink:0;}
.tbtn.clr:hover{border-color:var(--warn);color:var(--warn);background:#ff5c5c08;}
.tbtn.cpy:hover,.tbtn.cpy.done{border-color:var(--acc);color:var(--acc);background:#00e5a010;}
.tbtn.cfg:hover{border-color:var(--acc2);color:var(--acc2);background:#00b8ff08;}
/* GRID */
.grid{width:100%;max-width:940px;display:grid;grid-template-columns:1fr 1fr;gap:14px;}
@media(max-width:640px){.grid{grid-template-columns:1fr;}}
/* CARD */
.card{background:var(--card);border:1px solid var(--bdr);border-radius:var(--r);
  padding:20px 18px;position:relative;overflow:hidden;transition:border-color .25s;}
.card:hover{border-color:var(--mut);}
.card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--acc),transparent);opacity:0;transition:opacity .3s;}
.card:hover::before{opacity:1;}
.ctitle{font-family:'Syne',sans-serif;font-size:.66rem;font-weight:700;
  letter-spacing:.14em;text-transform:uppercase;color:var(--mut);
  margin-bottom:16px;display:flex;align-items:center;gap:7px;}
.ctitle svg{width:13px;height:13px;stroke:var(--acc);fill:none;stroke-width:2;}
/* FIELDS */
.field{margin-bottom:12px;}
.field:last-child{margin-bottom:0;}
label.lbl{display:block;font-size:.58rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mut);margin-bottom:4px;}
.iw{position:relative;}
.pfx{position:absolute;left:11px;top:50%;transform:translateY(-50%);color:var(--acc);font-size:.8rem;pointer-events:none;font-weight:600;}
.inp{width:100%;background:var(--surf);border:1px solid var(--bdr);border-radius:8px;
  color:var(--txt);font-family:'JetBrains Mono',monospace;font-size:.84rem;
  padding:10px 10px 10px 30px;outline:none;transition:border-color .2s,box-shadow .2s;
  -webkit-appearance:none;appearance:none;}
.inp.np{padding-left:11px;}
.inp::-webkit-inner-spin-button,.inp::-webkit-outer-spin-button{-webkit-appearance:none;}
.inp:focus{border-color:var(--acc);box-shadow:0 0 0 3px var(--acc)12;}
.inp.err{border-color:var(--warn)!important;}
.errmsg{font-size:.58rem;color:var(--warn);margin-top:3px;display:none;}
input[type=date].inp{padding:10px;color-scheme:dark;}
body[data-light="true"] input[type=date].inp {color-scheme:light;}
textarea.inp{padding:9px 10px;resize:none;min-height:58px;line-height:1.4;}
/* AUTOCOMPLETE */
.ac-wrap{position:relative;}
.ac-drop{position:absolute;top:calc(100% + 4px);left:0;right:0;background:var(--card);
  border:1px solid var(--acc);border-radius:9px;z-index:50;display:none;
  box-shadow:0 10px 30px #00000070;overflow:hidden;max-height:180px;overflow-y:auto;}
.ac-drop.show{display:block;}
.ac-item{padding:9px 12px;font-size:.75rem;cursor:pointer;transition:background .12s;border-bottom:1px solid var(--bdr);}
.ac-item:last-child{border-bottom:none;}
.ac-item:hover{background:var(--surf);}
.ac-item em{color:var(--acc);font-style:normal;font-weight:700;}
/* TERM TABS */
.ttabs{display:grid;grid-template-columns:1fr 1fr;gap:6px;}
.tt{padding:9px;border-radius:8px;border:1px solid var(--bdr);
  background:var(--surf);color:var(--mut);font-family:'JetBrains Mono',monospace;
  font-size:.68rem;font-weight:600;cursor:pointer;text-align:center;transition:all .2s;}
.tt.on{background:linear-gradient(135deg,var(--acc)20,var(--acc2)15);border-color:var(--acc);color:var(--acc);}
/* MONTHS */
.slbl{font-size:.58rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mut);margin-bottom:7px;}
.mgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:4px;margin-bottom:12px;}
.mbtn{background:var(--surf);border:1px solid var(--bdr);border-radius:6px;
  color:var(--mut);font-family:'JetBrains Mono',monospace;font-size:.58rem;
  padding:7px 2px;cursor:pointer;text-align:center;transition:all .15s;}
.mbtn:hover{border-color:var(--acc2);color:var(--acc2);}
.mbtn.on{background:linear-gradient(135deg,var(--acc)18,var(--acc2)10);border-color:var(--acc);color:var(--acc);font-weight:700;}
/* MORA */
.divider{height:1px;background:var(--bdr);margin:12px 0;}
.morarow{display:flex;align-items:center;gap:12px;margin-top:4px;}
.mordnum{font-family:'Syne',sans-serif;font-size:1.9rem;font-weight:800;color:var(--mora);line-height:1;min-width:42px;}
.mordlbl{font-size:.54rem;color:var(--mut);}
input[type=range]{width:100%;accent-color:var(--mora);cursor:pointer;height:4px;margin:6px 0;}
.gracemsg{font-size:.6rem;color:var(--mut);padding:5px 9px;background:var(--surf);
  border:1px solid var(--bdr);border-radius:6px;margin-top:5px;line-height:1.4;}
.gracemsg em{color:var(--mora);font-style:normal;font-weight:700;}
/* RESULT */
.result{width:100%;max-width:940px;margin-top:14px;display:none;}
.result.show{display:block;}
.rcard{background:var(--card);border:1px solid var(--bdr);border-radius:var(--r);
  padding:20px 18px;animation:fadeUp .3s ease both;}
@keyframes fadeUp{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
@keyframes pulseg{0%{box-shadow:0 0 0 0 var(--acc)50;}70%{box-shadow:0 0 0 16px transparent;}100%{box-shadow:0 0 0 0 transparent;}}
.rcard.pulse{animation:pulseg .5s ease;}
/* COMP CHART */
.cbox{background:var(--surf);border:1px solid var(--bdr);border-radius:12px;padding:18px 16px;margin-bottom:14px;}
.ctrow{display:flex;align-items:center;gap:7px;font-size:.6rem;letter-spacing:.1em;text-transform:uppercase;color:var(--mut);margin-bottom:14px;}
.ctrow svg{width:12px;height:12px;stroke:var(--acc);fill:none;stroke-width:2;}
.bars{display:flex;align-items:flex-end;gap:16px;height:130px;justify-content:center;padding:0 10px;}
.bgroup{display:flex;flex-direction:column;align-items:center;gap:7px;flex:1;max-width:100px;height:100%;}
.bcol{display:flex;flex-direction:column;justify-content:flex-end;width:100%;height:100%;position:relative;}
.b{width:100%;border-radius:6px 6px 0 0;min-height:4px;position:relative;transition:height .4s ease;}
.b:hover{opacity:.82;}
.b::after{content:attr(data-t);position:absolute;bottom:calc(100% + 5px);left:50%;transform:translateX(-50%);
  background:var(--bg);border:1px solid var(--bdr);padding:4px 9px;border-radius:6px;
  font-size:.58rem;white-space:nowrap;color:var(--txt);pointer-events:none;z-index:10;opacity:0;transition:opacity .15s;}
.b:hover::after{opacity:1;}
.b.bc{background:linear-gradient(180deg,#8a93b0,#4a5168);}
.b.bi{background:linear-gradient(180deg,#ff8888,#ff5c5c);}
.b.bm{background:linear-gradient(180deg,#ffcc66,#f5a623);}
.binfo{display:flex;flex-direction:column;align-items:center;gap:2px;}
.bamt{font-family:'Syne',sans-serif;font-size:.68rem;font-weight:700;text-align:center;}
.bnm{font-size:.56rem;color:var(--mut);text-transform:uppercase;letter-spacing:.05em;}
.leg{display:flex;gap:14px;flex-wrap:wrap;margin-top:12px;padding-top:10px;border-top:1px solid var(--bdr);justify-content:center;}
.li{display:flex;align-items:center;gap:5px;font-size:.58rem;color:var(--mut);}
.ld{width:8px;height:8px;border-radius:2px;}
.ld.c{background:#4a5168;}.ld.i{background:#ff5c5c;}.ld.m{background:#f5a623;}
/* METRICS */
.mets{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:9px;margin-bottom:14px;}
.met{background:var(--surf);border:1px solid var(--bdr);border-radius:9px;padding:11px 10px;}
.ml{font-size:.53rem;letter-spacing:.09em;text-transform:uppercase;color:var(--mut);margin-bottom:3px;}
.mv{font-family:'Syne',sans-serif;font-size:1.1rem;font-weight:700;color:var(--txt);}
.mv.g{color:var(--acc);}.mv.r{color:var(--warn);}.mv.b{color:var(--acc2);}.mv.o{color:var(--mora);}.mv.cap{color:var(--cap);}
/* TOTALS */
.tline{display:flex;align-items:center;justify-content:space-between;padding:9px 13px;border-radius:7px;font-size:.71rem;margin-bottom:4px;}
.tline.s{background:var(--surf);border:1px solid var(--bdr);}
.tline.s .tk{color:var(--mut);}.tline.s .tv{color:var(--txt);font-weight:600;}
.tline.M{background:linear-gradient(135deg,var(--acc)12,var(--acc2)08);border:1px solid var(--acc)30;margin-top:7px;}
.tline.M .tk{font-family:'Syne',sans-serif;font-size:.68rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--mut);}
.tline.M .tv{font-family:'Syne',sans-serif;font-size:1.45rem;font-weight:800;color:var(--acc);}
/* SECTION HEAD */
.sh{font-family:'Syne',sans-serif;font-size:.68rem;font-weight:700;letter-spacing:.12em;
  text-transform:uppercase;color:var(--mut);margin:14px 0 11px;display:flex;align-items:center;gap:6px;}
.sh svg{width:11px;height:11px;stroke:var(--acc2);fill:none;stroke-width:2;}
.twocol{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
@media(max-width:480px){.twocol{grid-template-columns:1fr;}}
/* CUOTAS */
.ch{display:flex;justify-content:space-between;align-items:center;margin-bottom:11px;flex-wrap:wrap;gap:7px;}
.clbl{font-family:'Syne',sans-serif;font-size:.66rem;font-weight:700;letter-spacing:.12em;
  text-transform:uppercase;color:var(--mut);display:flex;align-items:center;gap:6px;}
.clbl svg{width:11px;height:11px;stroke:var(--acc);fill:none;stroke-width:2;}
.cbal{font-size:.6rem;color:var(--mut);background:var(--surf);border:1px solid var(--bdr);padding:3px 10px;border-radius:99px;}
.cbal span{color:var(--acc);font-weight:700;}
.pgwrap{margin-bottom:12px;}
.pglbl{display:flex;justify-content:space-between;font-size:.6rem;color:var(--mut);margin-bottom:4px;}
.pglbl .pgpct{color:var(--acc);}
.pgbg{background:var(--surf);border-radius:99px;height:5px;overflow:hidden;border:1px solid var(--bdr);}
.pgfill{height:100%;border-radius:99px;background:linear-gradient(90deg,var(--acc),var(--acc2));transition:width .4s;}
.cgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:9px;}
.cc{background:var(--surf);border:1px solid var(--bdr);border-radius:9px;padding:13px;}
.cch{display:flex;justify-content:space-between;align-items:center;margin-bottom:9px;}
.ccnb{background:var(--acc)15;color:var(--acc);border-radius:4px;padding:2px 7px;font-size:.68rem;font-weight:700;}
.ccv{font-size:.68rem;color:var(--acc2);font-weight:600;}
.cf{margin-bottom:8px;}
.cf label{font-size:.54rem;color:var(--mut);text-transform:uppercase;letter-spacing:.07em;margin-bottom:3px;display:block;}
.ci{background:var(--bg);border:1px solid var(--bdr);border-radius:7px;color:var(--txt);
  padding:7px 9px;font-family:'JetBrains Mono',monospace;font-size:.76rem;
  outline:none;width:100%;transition:border-color .2s;-webkit-appearance:none;}
.ci:focus{border-color:var(--acc);}
.cd{background:var(--bg);border:1px solid var(--acc)40;border-radius:7px;color:var(--txt);
  padding:7px 9px;font-family:'JetBrains Mono',monospace;font-size:.7rem;
  outline:none;width:100%;color-scheme:dark;transition:border-color .2s;}
body[data-light="true"] .cd {color-scheme:light;}
.cd:focus{border-color:var(--acc);}
.cn{background:var(--bg);border:1px solid var(--bdr);border-radius:7px;color:var(--txt);
  padding:6px 9px;font-family:'JetBrains Mono',monospace;font-size:.7rem;
  outline:none;width:100%;resize:none;min-height:42px;line-height:1.4;}
.ckrow{display:flex;align-items:center;gap:7px;margin-top:7px;}
.cck{accent-color:var(--acc);width:15px;height:15px;cursor:pointer;}
.pill{display:inline-block;font-size:.56rem;padding:2px 7px;border-radius:99px;font-weight:700;}
.pp{background:var(--acc)20;color:var(--acc);border:1px solid var(--acc)40;}
.pn{background:var(--warn)15;color:var(--warn);border:1px solid var(--warn)30;}
/* SAVE BTN */
.savebtn{width:100%;padding:15px;margin-top:16px;border-radius:12px;border:none;cursor:pointer;
  background:linear-gradient(135deg,var(--acc),var(--acc2));
  font-family:'Syne',sans-serif;font-size:.9rem;font-weight:800;
  letter-spacing:.1em;text-transform:uppercase;color:#060810;
  transition:all .22s;display:flex;align-items:center;justify-content:center;gap:7px;}
.savebtn:hover{transform:translateY(-2px);box-shadow:0 8px 28px var(--acc)35;}
.savebtn svg{width:15px;height:15px;stroke:#060810;fill:none;stroke-width:2.5;}
/* SECTION OUTER */
.secout{width:100%;max-width:940px;margin-top:32px;}
.sechead{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;flex-wrap:wrap;gap:8px;}
.sectitle{font-family:'Syne',sans-serif;font-size:1rem;font-weight:800;display:flex;align-items:center;gap:7px;}
.sectitle svg{width:15px;height:15px;stroke:var(--acc);fill:none;stroke-width:2;}
.cnbdg{font-size:.62rem;color:var(--mut);background:var(--surf);border:1px solid var(--bdr);padding:4px 11px;border-radius:99px;}
/* CLIENT SEARCH/FILTER */
.ctls{display:flex;gap:9px;margin-bottom:8px;flex-wrap:wrap;align-items:center;}
.sw{flex:1;min-width:160px;position:relative;}
.si{display:block;position:absolute;left:10px;top:50%;transform:translateY(-50%);
  width:13px;height:13px;stroke:var(--mut);fill:none;stroke-width:2;}
.sinp{width:100%;background:var(--surf);border:1px solid var(--bdr);border-radius:8px;
  color:var(--txt);font-family:'JetBrains Mono',monospace;font-size:.75rem;
  padding:9px 9px 9px 30px;outline:none;transition:border-color .2s;-webkit-appearance:none;}
.sinp:focus{border-color:var(--acc);}
.ftabs{display:flex;gap:5px;flex-wrap:wrap;}
.ft{padding:6px 10px;border-radius:7px;font-family:'JetBrains Mono',monospace;
  font-size:.61rem;font-weight:600;cursor:pointer;letter-spacing:.03em;
  border:1px solid var(--bdr);background:var(--surf);color:var(--mut);transition:all .16s;white-space:nowrap;}
.ft.on{border-color:var(--acc);color:var(--acc);background:var(--acc)0e;}
.ft:hover:not(.on){color:var(--txt);}
/* ADVANCED FILTERS */
.adv-toggle{display:flex;align-items:center;gap:6px;font-size:.62rem;color:var(--mut);
  cursor:pointer;padding:5px 0;margin-bottom:6px;user-select:none;width:fit-content;}
.adv-toggle svg{width:11px;height:11px;stroke:var(--mut);fill:none;stroke-width:2;transition:transform .2s;}
.adv-toggle.open svg{transform:rotate(180deg);}
.adv-toggle:hover{color:var(--acc2);}
.adv-panel{display:none;background:var(--surf);border:1px solid var(--bdr);border-radius:9px;
  padding:13px;margin-bottom:12px;animation:fadeUp .2s ease both;}
.adv-panel.open{display:block;}
.adv-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px;}
.adv-field{display:flex;flex-direction:column;gap:4px;}
.adv-field label{font-size:.56rem;letter-spacing:.09em;text-transform:uppercase;color:var(--mut);}
.adv-inp{background:var(--card);border:1px solid var(--bdr);border-radius:7px;color:var(--txt);
  font-family:'JetBrains Mono',monospace;font-size:.74rem;padding:7px 9px;outline:none;
  width:100%;-webkit-appearance:none;transition:border-color .2s;}
.adv-inp:focus{border-color:var(--acc);}
body[data-light="true"] .adv-inp[type=date] {color-scheme:light;}
.adv-reset{font-size:.62rem;color:var(--warn);cursor:pointer;padding:5px 0;border:none;background:none;font-family:'JetBrains Mono',monospace;}
.adv-reset:hover{text-decoration:underline;}
/* CLIENT CARD & AVATAR */
.nocl{text-align:center;padding:36px;color:var(--mut);font-size:.7rem;
  background:var(--card);border:1px dashed var(--bdr);border-radius:var(--r);}
.ccard{background:var(--card);border:1px solid var(--bdr);border-radius:var(--r);margin-bottom:10px;overflow:hidden;transition:border-color .2s;}
.ccard:hover{border-color:var(--mut);}
.ccard.spaid{border-color:var(--acc)28;}
.ccard.smora{border-color:var(--mora)35;}
.csum{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;flex-wrap:wrap;gap:9px;cursor:pointer;user-select:none;}
.csum-wrap{display:flex;align-items:center;gap:12px;}
.c-avatar{width:42px;height:42px;border-radius:50%;background:var(--surf);border:2px solid var(--bdr);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:1.1rem;color:var(--mut);overflow:hidden;flex-shrink:0;cursor:pointer;}
.c-avatar img{width:100%;height:100%;object-fit:cover;}
.c-avatar.sta{border-color:var(--acc2);color:var(--acc2);}
.c-avatar.stp{border-color:var(--acc);color:var(--acc);}
.c-avatar.stm{border-color:var(--mora);color:var(--mora);}
.cleft{display:flex;flex-direction:column;gap:3px;}
.cname{font-family:'Syne',sans-serif;font-size:.86rem;font
