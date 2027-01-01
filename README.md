<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INKTYPE — Your handwriting, your font</title>
<style>
:root{--pink:#f5a9c8;--pink2:#ffe3ef;--pink3:#fff3f8;--deep:#c85d8b;--ink:#403640;--muted:#927f8a;--line:#f3d5e2;--white:#fff}
*{box-sizing:border-box}body{margin:0;height:100vh;overflow:hidden;background:linear-gradient(135deg,#ffd6e7 0%,#ffc2dc 55%,#ffe4f0 100%);color:var(--ink);font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}
header{height:66px;padding:8px clamp(14px,3vw,42px);display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #f8e3ec;background:#ffffffed;position:relative;z-index:5;backdrop-filter:blur(12px)}
.logo{font-weight:900;letter-spacing:2px;font-size:24px;color:#d66f9a}.logo span{color:#604b59}.tag{font-size:12px;color:var(--muted);margin-top:2px}
nav{display:flex;gap:9px;flex-wrap:wrap}.btn{border:0;border-radius:14px;padding:11px 16px;background:var(--pink2);color:#8e4968;font-weight:750;cursor:pointer;transition:transform .18s,box-shadow .18s,background .18s;box-shadow:0 4px 12px #e99cbd22}
.btn:hover{transform:translateY(-3px) scale(1.025);background:#ffd2e4;box-shadow:0 9px 20px #d66f9a35}.btn:active{transform:scale(.95)}.btn.primary{background:var(--pink);color:white}.btn.primary:hover{background:#e98ab2}.btn.ghost{background:white;border:1px solid var(--line)}
main{height:calc(100vh - 66px);max-width:1440px;margin:0 auto;padding:10px 16px 14px;display:flex;flex-direction:column;min-height:0}.hero{text-align:left;margin:0 4px 10px}.eyebrow{color:var(--deep);font-weight:800;letter-spacing:2px;font-size:11px}.hero h1{font-size:clamp(32px,5vw,54px);margin:10px 0;color:#594552}.hero p{color:var(--muted);margin:0 auto;max-width:650px;line-height:1.6}
.card{background:white;border:1px solid #f5dce7;border-radius:20px;padding:14px 16px;box-shadow:0 14px 40px #b95f8310;margin:0;min-height:0;overflow:auto}.section-title{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}.section-title h2{margin:0;font-size:20px}.small{font-size:13px;color:var(--muted)}
.progress-wrap{height:9px;background:#faeaf1;border-radius:20px;overflow:hidden;margin:18px 0 8px}.progress{height:100%;width:0;background:linear-gradient(90deg,#f6b6d0,#d96e9c);transition:width .25s}
.workspace{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(240px,.8fr);gap:22px;margin-top:20px}.draw-area{min-width:0}.canvas-shell{background:#fffafd;border:2px dashed #efbfd3;border-radius:20px;padding:12px;position:relative}
canvas{display:block;width:100%;height:auto;aspect-ratio:1.45/1;touch-action:none;border-radius:12px;background:white;cursor:crosshair}
.guide-label{position:absolute;top:20px;left:22px;font-size:11px;color:#c8b8c1;pointer-events:none}
.controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:13px}.side{display:flex;flex-direction:column;gap:14px}.letter-now{background:var(--pink3);border-radius:18px;padding:20px;text-align:center}.letter-now .letter{font-size:64px;font-weight:300;color:#d9cbd2;line-height:1.1}.letter-now strong{display:block;margin-top:8px}.field{display:flex;flex-direction:column;gap:7px}.field label{font-size:13px;font-weight:750;color:#765d6c}input,textarea,select{font:inherit;border:1px solid var(--line);border-radius:12px;padding:12px;background:#fffafd;color:var(--ink);outline:none;width:100%}input:focus,textarea:focus,select:focus{border-color:var(--pink);box-shadow:0 0 0 3px #f5a9c833}
input[type=range]{padding:0;accent-color:#dd79a2} .letter-grid{display:grid;grid-template-columns:repeat(13,1fr);gap:6px;margin-top:15px}.letter-chip{border:1px solid var(--line);background:#fffafd;border-radius:9px;padding:8px 2px;text-align:center;color:#9c8491;font-size:13px}.letter-chip.done{background:#ffe4ef;color:#a74770;border-color:#f2b4ce}.letter-chip.current{outline:2px solid var(--deep);font-weight:900}
textarea{min-height:105px;resize:vertical}.preview{min-height:100px;border:1px solid var(--line);border-radius:15px;padding:18px;white-space:pre-wrap;overflow-wrap:anywhere;background:#fffafd;font-size:30px;line-height:1.5;font-variant-ligatures:none;font-feature-settings:"liga" 0,"clig" 0}
.notice{background:#fff5f9;border:1px solid #f6d9e6;border-radius:14px;padding:12px 14px;color:#866b79;font-size:13px;line-height:1.55}
.hidden{display:none!important}.font-list{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}.font-item{border:1px solid var(--line);border-radius:15px;padding:15px;background:#fffafd}.font-item b{display:block;margin-bottom:7px}.font-item .sample{font-size:23px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;margin:8px 0 12px}.font-actions{display:flex;gap:7px;flex-wrap:wrap}.font-actions .btn{padding:8px 10px;font-size:12px}
footer{display:none}
main>.card{display:none;flex:1}
main>.card.active{display:block}
#creator.active{display:flex;flex-direction:column}
#creator .workspace{flex:1;min-height:0;margin-top:10px}
#creator .draw-area{display:flex;flex-direction:column;min-height:0}
#creator .canvas-shell{flex:1;min-height:180px;display:flex}
#pad{height:100%;min-height:180px;max-height:calc(100vh - 285px);aspect-ratio:auto}
#creator .side{overflow:auto}
#creator .letter-grid{grid-template-columns:repeat(13,minmax(0,1fr));gap:4px}
#creator .letter-chip{padding:5px 1px}
#studio .workspace{margin-top:14px}
@media(max-width:800px){
 body{height:auto;min-height:100vh;overflow:auto}
 header{height:auto;min-height:62px;align-items:flex-start;gap:8px;flex-direction:column}
 nav{width:100%}
 main{height:auto;min-height:calc(100vh - 62px);padding:10px}
 main>.card.active{min-height:calc(100vh - 145px);overflow:visible}
 .workspace{grid-template-columns:1fr}
 #creator .workspace{display:flex;flex-direction:column}
 #creator .canvas-shell{min-height:250px}
 #pad{height:250px}
 #creator .letter-grid{grid-template-columns:repeat(8,minmax(0,1fr))}
 .hero{margin-bottom:10px}
}
@media(max-width:800px){.workspace{grid-template-columns:1fr}.letter-grid{grid-template-columns:repeat(8,1fr)}header{align-items:flex-start;gap:12px;flex-direction:column}nav{width:100%}.btn{padding:10px 12px}}

/* INKTYPE canvas-first desktop layout */
@media (min-width:801px){
  body{height:100vh;min-height:0;overflow:hidden}
  header{height:64px;min-height:64px}
  main{
    height:calc(100vh - 64px);
    max-height:calc(100vh - 64px);
    padding:8px 14px 12px;
    display:grid;
    grid-template-rows:auto minmax(0,1fr);
    gap:8px;
    min-height:0;
  }
  .hero{margin:0 4px;min-height:48px;display:flex;align-items:center}
  .hero h1{font-size:clamp(20px,2vw,27px);margin:0 0 2px}
  .hero p{font-size:11px;line-height:1.25}
  main>.card{min-height:0;height:100%;overflow:hidden;padding:12px 14px}
  main>.card.active{display:block;min-height:0}
  #creator.active{
    display:grid;
    grid-template-rows:auto minmax(0,1fr);
    gap:8px;
  }
  #creator .section-title{min-height:34px}
  #creator .workspace{
    display:grid;
    grid-template-columns:minmax(0,1fr) minmax(245px,290px);
    gap:14px;
    min-height:0;
    height:100%;
    margin-top:0;
  }
  #creator .draw-area{
    display:grid;
    grid-template-rows:minmax(0,1fr) auto auto;
    gap:8px;
    min-width:0;
    min-height:0;
  }
  #creator .canvas-shell{
    width:100%;
    height:100%;
    min-height:0;
    padding:8px;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
  }
  #creator #pad{
    display:block;
    width:100%;
    height:100%;
    max-width:100%;
    max-height:100%;
    min-height:0;
    aspect-ratio:900 / 620;
    object-fit:contain;
  }
  #creator .controls{margin-top:0;gap:7px}
  #creator .side{
    min-height:0;
    overflow-y:auto;
    padding-right:3px;
    gap:9px;
  }
  #creator .letter-now{padding:10px}
  #creator .letter-now .letter{font-size:clamp(38px,5vh,58px)}
  #creator .letter-grid{grid-template-columns:repeat(8,minmax(0,1fr));gap:3px}
  #creator .letter-chip{padding:4px 1px;font-size:11px}
  #creator .notice{padding:8px 10px;font-size:11px}
  #creator .field{gap:4px}
  #creator .small{font-size:11px}
}


@media (min-width:801px){
  #creator .workspace{
    grid-template-columns:minmax(0,1fr) minmax(205px,235px);
    gap:12px;
  }
  #creator .draw-area{
    grid-template-rows:minmax(0,1fr) auto auto;
    gap:10px;
  }
  #creator .canvas-shell{
    padding:10px;
    border-width:2px;
  }
  #creator #pad{
    width:100%;
    height:100%;
    max-width:100%;
    max-height:100%;
    aspect-ratio:900 / 620;
  }
  #creator .side{gap:12px}
  #creator .letter-grid{grid-template-columns:repeat(7,minmax(0,1fr));gap:5px}
  #creator .letter-chip{padding:7px 2px;font-size:12px}
  #creator .side .field label{font-size:14px}
  #creator .side input{padding:13px}
  #creator .side>.btn{padding:14px 16px;font-size:14px}
}


/* Canvas resizing reflows the entire drawing workspace */
@media (min-width:801px){
  #creator .workspace{
    display:grid;
    grid-template-columns:minmax(320px, 1fr) minmax(205px, 235px);
    gap:12px;
    min-height:0;
    height:100%;
    align-items:stretch;
  }
  #creator .draw-area{
    display:grid;
    grid-template-rows:minmax(240px,1fr) auto auto;
    gap:9px;
    min-width:0;
    min-height:0;
  }
  #creator .canvas-shell{
    resize:both;
    overflow:auto;
    width:100%;
    height:100%;
    min-width:320px;
    min-height:240px;
    max-width:100%;
    max-height:100%;
    box-sizing:border-box;
    flex:none;
  }
  #creator #pad{
    display:block;
    width:100%;
    height:100%;
    max-width:none;
    max-height:none;
    min-width:0;
    min-height:0;
    aspect-ratio:auto;
    object-fit:fill;
  }
  #creator .controls{width:100%;align-items:center;flex-wrap:wrap}
  #creator .side{min-width:0;overflow:auto;container-type:inline-size;container-name:fontsidebar}
  #creator .side .field,
  #creator .side input,
  #creator .side>.btn{min-width:0;max-width:100%;width:100%}
}
@media (max-width:800px){
  #creator .canvas-shell{
    resize:both;
    overflow:auto;
    width:100%;
    height:320px;
    min-width:220px;
    min-height:220px;
    max-width:100%;
    max-height:65vh;
    box-sizing:border-box;
  }
  #creator #pad{width:100%;height:100%;aspect-ratio:auto}
}
/* Keep the UI clear when the drawing surface is resized */
#creator .canvas-shell{scrollbar-width:thin;scrollbar-color:#efb4cc #fff3f8}
#creator .draw-area .controls{min-width:0}
#creator .draw-area .controls .btn{flex:0 0 auto}


@media (min-width:801px){
  #creator .side{
    container-type:inline-size;
    container-name:fontsidebar;
    box-sizing:border-box;
    width:100%;
    min-width:0;
  }
  #creator .side .letter-grid{
    width:100%;
    grid-template-columns:repeat(auto-fit,minmax(25px,1fr));
  }
  #creator .side .field,
  #creator .side input,
  #creator .side>.btn{width:100%;min-width:0;box-sizing:border-box}
  #creator .side input{font-size:clamp(11px,1.1cqi + 9px,15px)}
  #creator .side>.btn{font-size:clamp(11px,1.2cqi + 8px,15px);white-space:normal}
  #creator .side .small{font-size:clamp(10px,.9cqi + 8px,13px);line-height:1.35}
  #creator .side .letter-chip{font-size:clamp(10px,.8cqi + 8px,13px);padding:clamp(4px,.7cqi,8px) 2px}
}


@media (min-width:801px){
  #creator .workspace{
    grid-template-columns:minmax(320px,1fr) minmax(205px,260px);
    gap:12px;
  }
  #creator .draw-area{min-width:0}
  #creator .canvas-shell{
    position:relative;
    resize:none !important;
    overflow:hidden;
    width:100%;
    min-width:0;
    max-width:100%;
    box-sizing:border-box;
  }
  #creator .canvas-edge-grip{
    position:absolute;
    z-index:4;
    top:0;
    right:-1px;
    width:12px;
    height:100%;
    cursor:col-resize;
    touch-action:none;
    background:linear-gradient(90deg,transparent,#efb4cc55);
    border-right:2px solid #e9a4bf;
  }
  #creator .canvas-edge-grip:hover{background:#f8c9dc99}
  #creator .side{
    display:flex !important;
    visibility:visible !important;
    min-width:0;
    width:100%;
    overflow-y:auto;
    align-self:stretch;
  }
}


/* Import / Export TTF modal */
.modal-backdrop{position:fixed;inset:0;background:rgba(64,54,64,.28);backdrop-filter:blur(4px);display:flex;align-items:center;justify-content:center;z-index:50;padding:16px}
.modal-card{background:#fff;border:1px solid #f5dce7;border-radius:20px;box-shadow:0 20px 60px rgba(185,95,131,.18);width:min(480px,100%);padding:20px 22px;display:flex;flex-direction:column;gap:14px}
.modal-head{display:flex;align-items:center;justify-content:space-between;gap:12px}
.modal-head h3{margin:0;font-size:18px;color:#594552}
.dropzone{border:2px dashed #efbfd3;border-radius:16px;background:#fffafd;padding:26px 16px;text-align:center;cursor:pointer;transition:background .18s,border-color .18s,transform .18s}
.dropzone:hover,.dropzone.dragover{background:#fff0f6;border-color:#d66f9a;transform:scale(1.01)}
.dropzone strong{display:block;color:#8e4968;margin-bottom:4px}
.modal-actions{display:flex;gap:9px;flex-wrap:wrap;justify-content:flex-end}


/* INKTYPE Christmas overlay decorations (non-destructive, pointer-events: none) */
.xmas-snow-layer{
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:2;
  overflow:hidden;
}
.xmas-flake{
  position:absolute;
  top:-18px;
  border-radius:999px;
  background:radial-gradient(circle at 30% 30%, #ffffff 0%, #ffeef5 70%, rgba(255,255,255,0) 100%);
  box-shadow:0 0 6px rgba(255,255,255,.85);
  animation:xmasSnowFall linear infinite;
}
@keyframes xmasSnowFall{
  0%{transform:translate3d(0,-20px,0) rotate(0deg);opacity:0}
  10%{opacity:.9}
  90%{opacity:.85}
  100%{transform:translate3d(var(--xmas-drift, 36px), 104vh, 0) rotate(360deg);opacity:0}
}
.xmas-lights{
  position:fixed;
  top:64px;
  left:0;
  right:0;
  height:18px;
  display:flex;
  justify-content:space-around;
  align-items:flex-start;
  pointer-events:none;
  z-index:6;
  padding:0 12px;
}
.xmas-lights::before{
  content:"";
  position:absolute;
  top:2px;
  left:0;
  right:0;
  height:2px;
  background:rgba(44,92,66,.35);
}
.xmas-bulb{
  position:relative;
  width:9px;
  height:13px;
  border-radius:0 0 9px 9px;
  margin-top:2px;
  animation:xmasBulbTwinkle 1.8s ease-in-out infinite alternate;
}
.xmas-bulb:nth-child(4n+1){background:#e0485c;box-shadow:0 2px 10px rgba(224,72,92,.75)}
.xmas-bulb:nth-child(4n+2){background:#ffd166;box-shadow:0 2px 10px rgba(255,209,102,.8);animation-delay:.45s}
.xmas-bulb:nth-child(4n+3){background:#47b881;box-shadow:0 2px 10px rgba(71,184,129,.75);animation-delay:.9s}
.xmas-bulb:nth-child(4n){background:#f5a9c8;box-shadow:0 2px 10px rgba(245,169,200,.85);animation-delay:1.35s}
@keyframes xmasBulbTwinkle{
  0%{filter:brightness(.75);transform:translateY(0)}
  100%{filter:brightness(1.3);transform:translateY(1px)}
}
.xmas-garland{
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  height:22px;
  pointer-events:none;
  z-index:3;
  background:
    radial-gradient(circle at 12px 18px, #d93848 5px, transparent 6px),
    radial-gradient(circle at 38px 16px, #f2c14e 4px, transparent 5px),
    repeating-linear-gradient(90deg, rgba(35,107,67,.28) 0 18px, rgba(56,142,92,.22) 18px 36px);
  mask-image:linear-gradient(to top, rgba(0,0,0,.65), transparent);
  -webkit-mask-image:linear-gradient(to top, rgba(0,0,0,.65), transparent);
}
.xmas-ribbon-swirl{
  position:fixed;
  top:78px;
  right:14px;
  width:28px;
  height:140px;
  pointer-events:none;
  z-index:4;
  opacity:.52;
  background:repeating-linear-gradient(
    -28deg,
    #f5a9c8 0 9px,
    #fff3f8 9px 15px,
    #7ec8d9 15px 24px,
    #fff3f8 24px 30px
  );
  border-radius:14px;
  box-shadow:0 8px 18px rgba(200,93,139,.14);
  transform-origin:top center;
  animation:xmasSway 4.2s ease-in-out infinite alternate;
}
@keyframes xmasSway{
  0%{transform:rotate(-3deg)}
  100%{transform:rotate(3.5deg)}
}
header{
  border-bottom-color:#e6c5cf !important;
  box-shadow:0 6px 22px rgba(185,48,68,.08);
}
.logo::after{
  content:" 🎄";
  font-size:19px;
}
.card{
  border-color:#efd0da !important;
  box-shadow:0 14px 40px rgba(185,48,68,.09), 0 0 0 1px rgba(71,184,129,.12) inset !important;
}
.btn.primary{
  background:linear-gradient(135deg,#e0485c,#f5a9c8) !important;
}
.btn.primary:hover{
  background:linear-gradient(135deg,#c9374b,#e98ab2) !important;
}
@media (prefers-reduced-motion:reduce){
  .xmas-flake,.xmas-bulb,.xmas-ribbon-swirl{animation:none !important}
}

/* ===== INKTYPE guided tutorial ===== */
.tut-outline{position:fixed;display:none;z-index:210;pointer-events:none;border:3px solid #2f6fe8;border-radius:12px;box-shadow:0 0 0 4px rgba(47,111,232,.2),0 0 18px rgba(47,111,232,.45);transition:left .25s,top .25s,width .25s,height .25s}
.tut-outline.show{display:block}
.tut-tag{position:absolute;left:-3px;top:-34px;max-width:280px;padding:5px 10px;border-radius:8px;background:#2f6fe8;color:#fff;font:700 12px/1.2 Inter,system-ui,sans-serif;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tut-tag:empty{display:none}
.tut-outline.below .tut-tag{top:auto;bottom:-34px}
.tut-pop{position:fixed;z-index:220;right:18px;bottom:44px;display:block;width:min(360px,calc(100vw - 32px));box-sizing:border-box;background:#fff;color:#403640;border:2px solid #2f6fe8;border-radius:18px;box-shadow:0 18px 50px rgba(30,60,140,.25);padding:18px 18px 16px;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}
.tut-pop.left{right:auto;left:18px}
.tut-pop h3{margin:0 40px 8px 0;font-size:18px;color:#1f4fb8;line-height:1.3}
.tut-pop p{margin:0 0 16px;font-size:14px;line-height:1.55}
.tut-x{position:absolute;top:10px;right:10px;width:34px;height:34px;border:0;border-radius:50%;background:#2f6fe8;color:#fff;font-size:16px;font-weight:800;cursor:pointer;display:flex;align-items:center;justify-content:center;line-height:1}
.tut-x:hover{background:#1f58cc}
.tut-foot{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.tut-count{font-size:12px;font-weight:700;color:#927f8a}
.tut-btns{display:flex;gap:8px}
.tut-btn{border:0;border-radius:12px;padding:9px 15px;font-size:13px;font-weight:700;cursor:pointer;background:#eef3ff;color:#1f4fb8;font-family:inherit}
.tut-btn.primary{background:#2f6fe8;color:#fff}
.tut-btn:disabled{opacity:.4;cursor:default}
</style>
</head>
<body>
<header><div><div class="logo">INK<span>TYPE</span> ✿</div><div class="tag">Your handwriting. Your font.</div></div><nav><button class="btn ghost" onclick="go('creator')">Font creator</button><button class="btn ghost" onclick="go('studio')">Text studio</button><button class="btn ghost" onclick="go('library')">My fonts</button><button class="btn ghost" id="tutReplay">? Tutorial</button><button class="btn primary" id="openImportExport">Import / Export TTF</button></nav></header>
<main>
<section id="creator" class="card">
 <div class="section-title"><div><h2>✍️ Handwrite your alphabet</h2><div class="small">Draw over the pale guide, then save each letter.</div></div><div style="display:flex;align-items:center;gap:9px;flex-wrap:wrap"><label class="small" for="alphabetMode">Alphabet</label><select id="alphabetMode" style="width:auto;min-width:185px"><option value="both">Uppercase + lowercase</option><option value="lower">Lowercase only</option><option value="upper">Uppercase only</option></select><div class="small" id="counter">0 / 52 letters completed</div></div></div>
 
 <div class="workspace">
  <div class="draw-area">
   <div class="canvas-shell"><span class="guide-label">DRAW YOUR LETTER HERE</span><canvas id="pad" width="900" height="620"></canvas></div>
   <div class="controls">
    <button class="btn" id="undo">↶ Undo</button><button class="btn" id="redo">↷ Redo</button><button class="btn" id="eraser">⌫ Eraser: Off</button><button class="btn" id="clear">Clear</button>
   </div>
   <div class="controls" style="align-items:center"><label class="small" for="brush">Brush size</label><input id="brush" type="range" min="3" max="34" value="13" style="max-width:180px"><span class="small" id="brushVal">13 px</span><button class="btn primary" id="saveLetter">Done — next letter →</button></div>
  </div>
  <aside class="side">
   
   <div class="field"><div class="letter-grid" id="letterGrid"></div></div>
   <div class="field"><label for="fontName">Your font name</label><input id="fontName" maxlength="40" placeholder="e.g. Pink Doodles"></div>
   <button class="btn primary" id="makeFont">✧ Make my font</button>
   <div class="small">Complete every letter in your selected alphabet to generate your font.</div>
  </aside>
 </div>
</section>

<section id="studio" class="card">
 <div class="section-title"><div><h2>💌 Text studio</h2><div class="small">Type normally, then preview it in your handmade font.</div></div></div>
 <div class="workspace">
  <div class="field"><label for="sourceText">Your text</label><textarea id="sourceText" placeholder="Type something wonderful...">Hello! This is my handmade font.</textarea><div class="controls"><select id="fontSelect"><option value="">Choose a saved font</option></select><button class="btn primary" id="convert">Convert</button><button class="btn" id="copyText">Copy text</button></div></div>
  <div class="field"><label>Live preview</label><div class="preview" id="textPreview">Your converted text will appear here.</div><div class="small">Copy includes rich-text font information where supported. Install the downloaded TTF in the app/device to display your handmade font after pasting.</div></div>
 </div>
</section>

<section id="library" class="card">
 <div class="section-title"><div><h2>🎀 My fonts</h2><div class="small">Fonts saved in this browser on this device.</div></div></div>
 <div id="fontLibrary" class="font-list"><div class="small">No fonts yet. Make your first font above!</div></div>
</section>

<section class="card">
 <h2 style="margin-top:0">📱 Using your font on Windows & Android</h2>
 <div class="notice"><b>Windows:</b> Download the .TTF file, open Downloads, right-click the file and choose Install. Reopen apps that were already running.<br><br><b>Android:</b> Download the .TTF file. Android does not offer one universal system-wide font installer; import the file into an app that supports custom fonts. Some phone makers also offer font settings that vary by device.<br><br><b>Copying:</b> Copy Text copies the characters, not their visual styling. The app where you paste must have the same font installed or imported.</div>
</section>
</main><footer>Made with care and a little pink ✿ INKTYPE</footer>

<div id="ioModal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="ioModalTitle">
 <div class="modal-card">
  <div class="modal-head">
   <h3 id="ioModalTitle">Import / Export TTF</h3>
   <button class="btn ghost" id="closeIoModal" style="padding:6px 11px">Close</button>
  </div>
  <div class="dropzone" id="fontDropzone" tabindex="0" role="button" aria-label="Drop any font file or ZIP archive here or click to browse">
   <strong>Drop any font file (.TTF, .OTF, .WOFF, .ZIP…) here</strong>
   <div class="small">or click to browse — ZIP archives are automatically unpacked</div>
   <input type="file" id="fontFileInput" class="hidden">
  </div>
  <div class="small" id="ioStatus">Imported fonts are added to Text Studio and My Fonts so you can preview, type, copy, and export them again.</div>
  <div class="modal-actions">
   <button class="btn" id="exportActiveFont">Export selected TTF</button>
   <button class="btn primary" id="browseFontBtn">Browse file</button>
  </div>
 </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/opentype.js@1.3.4/dist/opentype.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js"></script>
<script>
const allAlphabet=[...'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz'];
let alphabet=[...allAlphabet];
const pad=document.getElementById('pad'),ctx=pad.getContext('2d');
let current=0, strokes={}, undoStack=[], redoStack=[], drawing=false, activeStroke=null, erasing=false, generatedFonts=[], activeFontUrl=null;
const key=()=>alphabet[current];
function applyAlphabetMode(mode){
 alphabet = mode==='upper' ? [...'ABCDEFGHIJKLMNOPQRSTUVWXYZ'] : mode==='lower' ? [...'abcdefghijklmnopqrstuvwxyz'] : [...allAlphabet];
 current=0; refreshLetter();
}
function drawCanvas(){
 ctx.clearRect(0,0,pad.width,pad.height);ctx.fillStyle='#fff';ctx.fillRect(0,0,pad.width,pad.height);
 ctx.strokeStyle='#f3e3eb';ctx.lineWidth=2;ctx.setLineDash([8,9]);ctx.beginPath();ctx.moveTo(30,160);ctx.lineTo(870,160);ctx.moveTo(30,470);ctx.lineTo(870,470);ctx.stroke();ctx.setLineDash([]);
 ctx.fillStyle='#f0e7ec';ctx.textAlign='center';ctx.textBaseline='middle';ctx.font='300 330px Georgia';ctx.fillText(key(),450,315);
 ctx.save();ctx.scale(1,1);
 (strokes[key()]||[]).forEach(s=>drawStroke(s));ctx.restore();
}
function drawStroke(s){if(!s.points.length)return;ctx.beginPath();ctx.lineCap='round';ctx.lineJoin='round';ctx.lineWidth=s.size;ctx.strokeStyle=s.erase?'#ffffff':s.color;ctx.moveTo(s.points[0].x,s.points[0].y);for(let p of s.points.slice(1))ctx.lineTo(p.x,p.y);if(s.points.length===1){ctx.lineTo(s.points[0].x+.1,s.points[0].y+.1)}ctx.stroke()}
function pos(e){let r=pad.getBoundingClientRect();return{x:(e.clientX-r.left)*pad.width/r.width,y:(e.clientY-r.top)*pad.height/r.height}}
// Pointer drawing handlers are registered in the linked-resize controller below.
function snapshot(){return JSON.stringify(strokes[key()]||[])}
function restore(s){strokes[key()]=JSON.parse(s);drawCanvas();updateGrid()}
document.getElementById('undo').onclick=()=>{let a=strokes[key()]||[];if(a.length){undoStack.push(JSON.stringify(a));a.pop();drawCanvas();updateGrid()}};
document.getElementById('redo').onclick=()=>{if(redoStack.length){strokes[key()]=JSON.parse(redoStack.pop());drawCanvas()}};
document.getElementById('eraser').onclick=e=>{erasing=!erasing;e.target.textContent='⌫ Eraser: '+(erasing?'On':'Off');e.target.classList.toggle('primary',erasing)};
document.getElementById('clear').onclick=()=>{if(confirm('Clear this letter and start again?')){strokes[key()]=[];drawCanvas();updateGrid()}};
document.getElementById('brush').oninput=e=>document.getElementById('brushVal').textContent=e.target.value+' px';
function updateGrid(){
 let done=alphabet.filter(c=>(strokes[c]||[]).length>0).length;document.getElementById('counter').textContent=done+' / '+alphabet.length+' letters completed';
 document.getElementById('letterGrid').innerHTML=alphabet.map((c,i)=>`<button class="letter-chip ${strokes[c]?.length?'done':''} ${i===current?'current':''}" data-i="${i}" title="${c}">${c}</button>`).join('');
 document.querySelectorAll('.letter-chip').forEach(b=>b.onclick=()=>{current=Number(b.dataset.i);refreshLetter()});
}
function refreshLetter(){drawCanvas();updateGrid()}
document.getElementById('saveLetter').onclick=()=>{finishActiveStroke();if(!(strokes[key()]||[]).some(s=>s.points&&s.points.length>0)){alert('Draw this letter first!');return}if(current<alphabet.length-1){current++;refreshLetter()}else{updateGrid();alert('Alphabet complete! Give your font a name and press Make my font.')}};
function outlineForStroke(s,path){
 const pts=s.points;if(!pts || !pts.length)return;
 let left=[],right=[],r=s.size/2;
 for(let i=0;i<pts.length;i++){let a=pts[Math.max(0,i-1)],b=pts[Math.min(pts.length-1,i+1)],dx=b.x-a.x,dy=b.y-a.y,len=Math.hypot(dx,dy)||1,nx=-dy/len,ny=dx/len;left.push({x:pts[i].x+nx*r,y:pts[i].y+ny*r});right.push({x:pts[i].x-nx*r,y:pts[i].y-ny*r})}
 let poly=left.concat(right.reverse());if(poly.length<3)return;
 path.moveTo(poly[0].x,poly[0].y);for(let p of poly.slice(1))path.lineTo(p.x,p.y);path.close();
}
function glyphPath(char){
 // Fit each handwritten glyph to a consistent font cell. This removes the
 // oversized fixed side-bearing that caused letters to look far apart.
 const arr=(strokes[char]||[]).filter(s=>!s.erase && s.points && s.points.length);
 const p=new opentype.Path();
 const all=arr.flatMap(s=>s.points);
 if(!all.length) return {path:p,advanceWidth:620};

 const minX=Math.min(...all.map(v=>v.x)), maxX=Math.max(...all.map(v=>v.x));
 const minY=Math.min(...all.map(v=>v.y)), maxY=Math.max(...all.map(v=>v.y));
 const rawW=Math.max(1,maxX-minX), rawH=Math.max(1,maxY-minY);

 // Capitals are taller; lowercase letters sit on the same baseline but use
 // a shorter x-height. Preserve the proportions of the user's handwriting.
 const targetH = char===char.toUpperCase() ? 650 : 465;
 const targetW = 520;
 const scale=Math.min(targetW/rawW,targetH/rawH);
 const drawnW=rawW*scale;
 const left=55+(targetW-drawnW)/2;
 const baseline=170;

 for(const s of arr){
   const converted={
     points:s.points.map(v=>({
       x:left+(v.x-minX)*scale,
       y:baseline+(maxY-v.y)*scale
     })),
     size:Math.max(5,s.size*scale),
     erase:false
   };
   outlineForStroke(converted,p);
 }
 const advanceWidth=Math.max(260,Math.ceil(left+drawnW+65));
 return {path:p,advanceWidth};
}
function makeOpenType(name){
 if(!window.opentype){alert('Font generator library did not load. Check your internet connection and refresh.');return}
 let notDone=alphabet.filter(c=>!(strokes[c]||[]).some(s=>s.points&&s.points.length));
 if(notDone.length){alert('Please draw all '+alphabet.length+' letters first. Missing: '+notDone.slice(0,12).join(' ')+(notDone.length>12?'…':''));return}
 let glyphs=[new opentype.Glyph({name:'.notdef',unicode:0,advanceWidth:600,path:new opentype.Path()})];
 alphabet.forEach(c=>{
   const made=glyphPath(c);
   glyphs.push(new opentype.Glyph({
     name:'uni'+c.charCodeAt(0).toString(16).toUpperCase(),
     unicode:c.charCodeAt(0),
     advanceWidth:made.advanceWidth,
     path:made.path
   }));
 });
 glyphs.push(new opentype.Glyph({name:'space',unicode:32,advanceWidth:300,path:new opentype.Path()}));
 let font=new opentype.Font({familyName:name,styleName:'Regular',unitsPerEm:1000,ascender:850,descender:-150,glyphs});
 return font;
}
function downloadFont(font,name){let buf=font.toArrayBuffer(),blob=new Blob([buf],{type:'font/ttf'}),url=URL.createObjectURL(blob),a=document.createElement('a');a.href=url;a.download=name.replace(/[^a-z0-9-_ ]/gi,'').trim().replace(/\s+/g,'-')+'.ttf';a.click();setTimeout(()=>URL.revokeObjectURL(url),1500)}
document.getElementById('makeFont').onclick=()=>{
 let name=document.getElementById('fontName').value.trim();if(!name){alert('Give your font a name first!');document.getElementById('fontName').focus();return}
 try{let font=makeOpenType(name);if(!font)return;let data=font.toArrayBuffer();let blob=new Blob([data],{type:'font/ttf'});let url=URL.createObjectURL(blob);let id=Date.now();generatedFonts.push({id,name,blobUrl:url,blob,strokes:JSON.parse(JSON.stringify(strokes))});addFontToLibrary(generatedFonts[generatedFonts.length-1]);downloadFont(font,name);alert('Your font is ready! The .TTF download has started.');go('studio')}catch(e){console.error(e);alert('Could not generate the font: '+e.message)}
};
function downloadBlob(blob,name,ext='ttf'){
 let url=URL.createObjectURL(blob),a=document.createElement('a');
 const safe=(name||'font').replace(/[^a-z0-9-_ ]/gi,'').trim().replace(/\s+/g,'-')||'font';
 a.href=url;a.download=safe+'.'+ext;a.click();
 setTimeout(()=>URL.revokeObjectURL(url),1500);
}
function addFontToLibrary(f){
 let box=document.createElement('div');box.className='font-item';
 const editBtn=f.imported?'':`<button class="btn edit">Edit letters</button>`;
 box.innerHTML=`<b></b><div class="sample">Aa Bb Cc 123</div><div class="font-actions"><button class="btn primary use">Use</button><button class="btn download">Download ${(f.ext||'ttf').toUpperCase()}</button>${editBtn}</div>`;
 box.querySelector('b').textContent=f.name+(f.imported?' (Imported)':'');
 box.querySelector('.use').onclick=()=>{selectFont(f);go('studio')};
 box.querySelector('.download').onclick=()=>exportFontRecord(f);
 if(!f.imported){
  box.querySelector('.edit').onclick=()=>{strokes=JSON.parse(JSON.stringify(f.strokes));current=0;document.getElementById('fontName').value=f.name;refreshLetter();go('creator')};
 }
 document.getElementById('fontLibrary').querySelector('.small')?.remove();
 document.getElementById('fontLibrary').prepend(box);
 let opt=document.createElement('option');opt.value=f.id;opt.textContent=f.name+(f.imported?' (Imported)':'');document.getElementById('fontSelect').append(opt);
}
function exportFontRecord(f){
 if(f.imported && f.blob){downloadBlob(f.blob,f.name,f.ext||'ttf');return}
 let font=makeOpenTypeFrom(f.strokes,f.name);
 if(font)downloadFont(font,f.name);
}
function makeOpenTypeFrom(data,name){let old=strokes;strokes=data;let f=makeOpenType(name);strokes=old;return f}
function registerFontFace(f,blob){
 let family='userfont'+f.id;
 let styleId='fontface-'+f.id;
 let style=document.getElementById(styleId);
 if(!style){style=document.createElement('style');style.id=styleId;document.head.append(style)}
 if(f._url)URL.revokeObjectURL(f._url);
 let url=URL.createObjectURL(blob);
 f._url=url;
 style.textContent=`@font-face{font-family:"${family}";src:url("${url}")}`;
 return family;
}
function selectFont(f){
 let blob=f.blob;
 if(!f.imported){
  let font=makeOpenTypeFrom(f.strokes,f.name);
  if(!font)return;
  blob=new Blob([font.toArrayBuffer()],{type:'font/ttf'});
  f.blob=blob;
 }
 const family=registerFontFace(f,blob);
 const preview=document.getElementById('textPreview');
 preview.style.fontFamily='"'+family+'",sans-serif';
 preview.style.fontVariantLigatures='none';
 preview.style.fontFeatureSettings='"liga" 0, "clig" 0';
 document.getElementById('fontSelect').value=f.id;
 preview.textContent=document.getElementById('sourceText').value;
 if(document.fonts && document.fonts.load){
  document.fonts.load('30px "'+family+'"').then(()=>{
   preview.textContent=document.getElementById('sourceText').value;
  }).catch(()=>{});
 }
}
document.getElementById('fontSelect').onchange=e=>{let f=generatedFonts.find(x=>String(x.id)===e.target.value);if(f)selectFont(f)};
async function exportPreviewPng(fontRecord){
 const previewEl=document.getElementById('textPreview');
 const textValue=document.getElementById('sourceText').value || '';
 if(!textValue.trim()){alert('Type some text first.');return}
 const family='userfont'+fontRecord.id;
 if(document.fonts && document.fonts.load){
  try{await document.fonts.load('64px "'+family+'"');}catch(_){}
 }
 const computed=getComputedStyle(previewEl);
 const lineHeightPx=Math.max(48,Math.round((parseFloat(computed.lineHeight)||96)*1.45));
 const fontSizePx=72;
 const padX=48,padY=40;
 const canvas=document.createElement('canvas');
 const cctx=canvas.getContext('2d');
 cctx.font=`${fontSizePx}px "${family}", sans-serif`;

 const rawLines=textValue.split(/\r?\n/);
 const wrappedLines=[];
 const maxTextWidth=1120;
 for(const raw of rawLines){
  if(!raw){wrappedLines.push('');continue;}
  const words=raw.split(/(\s+)/);
  let line='';
  for(const part of words){
   const candidate=line+part;
   if(cctx.measureText(candidate).width>maxTextWidth && line.trim()){
    wrappedLines.push(line.trimEnd());
    line=part.trimStart();
   }else{
    line=candidate;
   }
  }
  wrappedLines.push(line.trimEnd());
 }

 canvas.width=maxTextWidth+padX*2;
 canvas.height=Math.max(180,wrappedLines.length*lineHeightPx+padY*2);
 cctx.clearRect(0,0,canvas.width,canvas.height);
 cctx.fillStyle='#ffffff';
 cctx.fillRect(0,0,canvas.width,canvas.height);

 cctx.font=`${fontSizePx}px "${family}", sans-serif`;
 cctx.fillStyle='#403640';
 cctx.textBaseline='top';
 cctx.textAlign='left';
 wrappedLines.forEach((ln,idx)=>{
  cctx.fillText(ln,padX,padY+idx*lineHeightPx);
 });

 const blob=await new Promise(resolve=>canvas.toBlob(resolve,'image/png'));
 if(blob){
  downloadBlob(blob,(fontRecord.name||'inktype-text')+'-preview','png');
 }
}
document.getElementById('convert').onclick=async()=>{let f=generatedFonts.find(x=>String(x.id)===document.getElementById('fontSelect').value);if(!f){alert('Create or select a font first.');return}selectFont(f);await exportPreviewPng(f)};
document.getElementById('sourceText').oninput=()=>{document.getElementById('textPreview').textContent=document.getElementById('sourceText').value};
document.getElementById('copyText').onclick=async()=>{
 const textValue=document.getElementById('sourceText').value;
 const selected=generatedFonts.find(x=>String(x.id)===document.getElementById('fontSelect').value);
 if(!selected){alert('Choose your handmade font and press Convert first.');return}
 try{
   const safeFamily=selected.name.replace(/["\\]/g,'');
   const escaped=textValue.replace(/[&<>"]/g,ch=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[ch]));
   const htmlValue=`<div style="font-family:'${safeFamily}',sans-serif;white-space:pre-wrap">${escaped}</div>`;
   if(navigator.clipboard && window.ClipboardItem){
     await navigator.clipboard.write([new ClipboardItem({
       'text/html':new Blob([htmlValue],{type:'text/html'}),
       'text/plain':new Blob([textValue],{type:'text/plain'})
     })]);
     alert('Copied with font styling information! For the handmade look in another app, install the downloaded TTF there first.');
   }else{
     await navigator.clipboard.writeText(textValue);
     alert('Copied the text. Install the TTF in the app where you paste it to see your handmade font.');
   }
 }catch(e){
   try{await navigator.clipboard.writeText(textValue);alert('Copied the words. To keep the handmade appearance, install the TTF in the app where you paste it.')}
   catch(err){alert('Clipboard access was blocked. Please select and copy the text manually.')}
 }
};
function go(id){
 document.querySelectorAll('main>.card').forEach(el=>el.classList.toggle('active',el.id===id));
 
 if(id==='creator')setTimeout(drawCanvas,30);
}
document.getElementById('alphabetMode').onchange=e=>applyAlphabetMode(e.target.value);
go('creator');
refreshLetter();

// Linked canvas + right-panel resizing.
const canvasShell = document.querySelector('#creator .canvas-shell');
const workspace = document.querySelector('#creator .workspace');
const sidePanel = document.querySelector('#creator .side');

// A dedicated edge grip makes the two-column resize reliable in all Chromium browsers.
const edgeGrip = document.createElement('div');
edgeGrip.className = 'canvas-edge-grip';
edgeGrip.setAttribute('role','separator');
edgeGrip.setAttribute('aria-label','Resize drawing canvas and alphabet panel');
edgeGrip.title = 'Drag to resize canvas and right panel';
canvasShell.appendChild(edgeGrip);

function setSplitFromCanvasWidth(width){
  if (window.innerWidth <= 800) return;
  const total = workspace.clientWidth;
  const gap = 12;
  const minCanvas = 320;
  const minSide = 205;
  const canvasWidth = Math.max(minCanvas, Math.min(Math.round(width), total - minSide - gap));
  const sideWidth = Math.max(minSide, total - canvasWidth - gap);
  workspace.style.gridTemplateColumns = `${canvasWidth}px minmax(${minSide}px, ${sideWidth}px)`;
  sidePanel.style.width = '100%';
  sidePanel.style.minWidth = '0';
  canvasShell.style.width = '100%';
  canvasShell.style.maxWidth = '100%';
}

let dragResize = null;
edgeGrip.addEventListener('pointerdown', e => {
  if (window.innerWidth <= 800) return;
  e.preventDefault();
  edgeGrip.setPointerCapture(e.pointerId);
  dragResize = {startX:e.clientX, startWidth:canvasShell.getBoundingClientRect().width};
});
edgeGrip.addEventListener('pointermove', e => {
  if (!dragResize) return;
  setSplitFromCanvasWidth(dragResize.startWidth + e.clientX - dragResize.startX);
});
function finishResize(){dragResize=null}
edgeGrip.addEventListener('pointerup',finishResize);
edgeGrip.addEventListener('pointercancel',finishResize);
window.addEventListener('resize',()=>{
  if(window.innerWidth<=800){workspace.style.gridTemplateColumns='1fr';}
  else if(!workspace.style.gridTemplateColumns){setSplitFromCanvasWidth(workspace.clientWidth-250);}
});

// Set a balanced initial split only after the creator panel has been laid out.
requestAnimationFrame(()=>{
  if(window.innerWidth>800) setSplitFromCanvasWidth(workspace.clientWidth-260);
});

// Reliable pointer drawing: preserve a stroke as soon as pointerdown occurs,
// and finish it on pointerup even if the pointer leaves the canvas.
pad.addEventListener('pointerdown', e => {
  e.preventDefault();
  if (pad.setPointerCapture) pad.setPointerCapture(e.pointerId);
  drawing = true;
  const stroke = {
    points:[pos(e)],
    size:Number(document.getElementById('brush').value),
    erase:erasing,
    color:'#493b45'
  };
  if (!Array.isArray(strokes[key()])) strokes[key()] = [];
  strokes[key()].push(stroke);
  activeStroke = stroke;
  drawCanvas();
}, {capture:true});
pad.addEventListener('pointermove', e => {
  if (!drawing || !activeStroke) return;
  e.preventDefault();
  activeStroke.points.push(pos(e));
  drawCanvas();
}, {capture:true});
function finishActiveStroke(){
  if (activeStroke && activeStroke.points.length === 1) {
    const point = activeStroke.points[0];
    activeStroke.points.push({x:point.x+0.2,y:point.y+0.2});
  }
  drawing = false;
  activeStroke = null;
}
pad.addEventListener('pointerup',finishActiveStroke,{capture:true});
pad.addEventListener('pointercancel',finishActiveStroke,{capture:true});



// Import / Export TTF & OTF support
const ioModal = document.getElementById('ioModal');
const ioStatus = document.getElementById('ioStatus');
const fontDropzone = document.getElementById('fontDropzone');
const fontFileInput = document.getElementById('fontFileInput');

function openIoModal(){
  ioModal.classList.remove('hidden');
  ioStatus.textContent = 'Imported fonts are added to Text Studio and My Fonts so you can preview, type, copy, and export them again.';
}
function closeIoModal(){
  ioModal.classList.add('hidden');
}
document.getElementById('openImportExport').onclick = openIoModal;
document.getElementById('closeIoModal').onclick = closeIoModal;
ioModal.addEventListener('click', e => { if (e.target === ioModal) closeIoModal(); });
document.getElementById('browseFontBtn').onclick = () => fontFileInput.click();
fontDropzone.addEventListener('click', () => fontFileInput.click());
fontDropzone.addEventListener('keydown', e => {
  if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); fontFileInput.click(); }
});

['dragenter','dragover'].forEach(ev => fontDropzone.addEventListener(ev, e => {
  e.preventDefault(); e.stopPropagation(); fontDropzone.classList.add('dragover');
}));
['dragleave','drop'].forEach(ev => fontDropzone.addEventListener(ev, e => {
  e.preventDefault(); e.stopPropagation(); fontDropzone.classList.remove('dragover');
}));
fontDropzone.addEventListener('drop', e => {
  const file = e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0];
  if (file) handleFontFile(file);
});
fontFileInput.addEventListener('change', e => {
  const file = e.target.files && e.target.files[0];
  if (file) handleFontFile(file);
  fontFileInput.value = '';
});

async function registerImportedFontBuffer(buffer, fileName, ext){
  const lowerExt = ext.toLowerCase();
  let familyName = fileName.replace(/\.[^.]+$/, '');
  if ((lowerExt === 'ttf' || lowerExt === 'otf') && window.opentype && typeof opentype.parse === 'function') {
    try {
      const parsed = opentype.parse(buffer);
      const parsedName = parsed.names && parsed.names.fontFamily && (parsed.names.fontFamily.en || Object.values(parsed.names.fontFamily)[0]);
      if (parsedName) familyName = String(parsedName).trim();
    } catch (parseErr) {
      console.warn('OpenType parse warning for', fileName, parseErr);
    }
  }
  const mimeMap = { ttf: 'font/ttf', otf: 'font/otf', woff: 'font/woff', woff2: 'font/woff2' };
  const blob = new Blob([buffer], { type: mimeMap[lowerExt] || 'application/octet-stream' });
  const record = {
    id: Date.now() + Math.floor(Math.random() * 100000),
    name: familyName || 'Imported Font',
    blob,
    ext: lowerExt,
    imported: true
  };
  generatedFonts.push(record);
  addFontToLibrary(record);
  return record;
}

async function handleFontFile(file){
  const nameLower = file.name.toLowerCase();
  const extMatch = nameLower.match(/\.([a-z0-9]+)$/);
  const ext = extMatch ? extMatch[1] : 'bin';

  try {
    // Handle ZIP archives (e.g. manga_temple.zip) by extracting all font files inside
    if (ext === 'zip' || file.type === 'application/zip' || file.type === 'application/x-zip-compressed') {
      if (!window.JSZip) {
        ioStatus.textContent = 'ZIP reader (JSZip) did not load. Check your internet connection and refresh.';
        return;
      }
      ioStatus.textContent = `Unpacking "${file.name}"…`;
      const buffer = await file.arrayBuffer();
      const zip = await JSZip.loadAsync(buffer);
      const fontEntries = [];
      zip.forEach((relativePath, entry) => {
        if (!entry.dir && /\.(ttf|otf|woff2?)$/i.test(relativePath)) {
          fontEntries.push({ relativePath, entry });
        }
      });
      if (!fontEntries.length) {
        ioStatus.textContent = `No font files (.ttf, .otf, .woff, .woff2) were found inside "${file.name}".`;
        return;
      }
      const imported = [];
      for (const { relativePath, entry } of fontEntries) {
        const entryBuf = await entry.async('arraybuffer');
        const baseName = relativePath.split('/').pop();
        const entryExt = baseName.split('.').pop().toLowerCase();
        const rec = await registerImportedFontBuffer(entryBuf, baseName, entryExt);
        imported.push(rec);
      }
      selectFont(imported[0]);
      go('studio');
      ioStatus.textContent = `Imported ${imported.length} font${imported.length > 1 ? 's' : ''} from "${file.name}" into Text Studio and My Fonts.`;
      setTimeout(closeIoModal, 500);
      return;
    }

    // Handle direct font files
    if (['ttf', 'otf', 'woff', 'woff2'].includes(ext)) {
      const buffer = await file.arrayBuffer();
      const record = await registerImportedFontBuffer(buffer, file.name, ext);
      selectFont(record);
      go('studio');
      ioStatus.textContent = `Imported "${record.name}" and opened it in Text Studio.`;
      setTimeout(closeIoModal, 350);
      return;
    }

    // Handle any other file type gracefully by storing it for download/re-export
    const buffer = await file.arrayBuffer();
    const record = await registerImportedFontBuffer(buffer, file.name, ext);
    ioStatus.textContent = `Added "${file.name}" (.${ext.toUpperCase()}) to My Fonts. Note: only font files (.ttf, .otf, .woff, .woff2) can preview text in Text Studio.`;
  } catch (err) {
    console.error(err);
    ioStatus.textContent = 'Could not read that file: ' + (err.message || 'Unknown error');
  }
}

document.getElementById('exportActiveFont').onclick = () => {
  const selectedId = document.getElementById('fontSelect').value;
  const selected = generatedFonts.find(x => String(x.id) === selectedId);
  if (selected) {
    exportFontRecord(selected);
    ioStatus.textContent = `Exported "${selected.name}".`;
    return;
  }
  const typedName = document.getElementById('fontName').value.trim();
  if (typedName) {
    const font = makeOpenType(typedName);
    if (font) {
      downloadFont(font, typedName);
      ioStatus.textContent = `Exported "${typedName}.ttf".`;
    }
    return;
  }
  ioStatus.textContent = 'Select a font in Text Studio first, or finish drawing and name a font to export.';
};


// Christmas decorations & snow animation (non-destructive overlay)
(function initChristmasDecor(){
  if (document.getElementById('xmasDecorRoot')) return;
  const root = document.createElement('div');
  root.id = 'xmasDecorRoot';

  const lights = document.createElement('div');
  lights.className = 'xmas-lights';
  lights.setAttribute('aria-hidden', 'true');
  for (let i = 0; i < 24; i++) {
    const bulb = document.createElement('span');
    bulb.className = 'xmas-bulb';
    lights.appendChild(bulb);
  }

  const snow = document.createElement('div');
  snow.className = 'xmas-snow-layer';
  snow.setAttribute('aria-hidden', 'true');
  const flakeCount = 34;
  for (let i = 0; i < flakeCount; i++) {
    const flake = document.createElement('span');
    flake.className = 'xmas-flake';
    const size = 4 + (i % 6) * 1.4;
    flake.style.width = size + 'px';
    flake.style.height = size + 'px';
    flake.style.left = ((i * 3.1) % 100) + '%';
    flake.style.animationDuration = (7 + (i % 7) * 1.8) + 's';
    flake.style.animationDelay = (-((i * 1.3) % 10)) + 's';
    flake.style.setProperty('--xmas-drift', ((i % 2 === 0 ? 1 : -1) * (18 + (i % 5) * 9)) + 'px');
    snow.appendChild(flake);
  }

  const swirl = document.createElement('div');
  swirl.className = 'xmas-ribbon-swirl';
  swirl.setAttribute('aria-hidden', 'true');

  const garland = document.createElement('div');
  garland.className = 'xmas-garland';
  garland.setAttribute('aria-hidden', 'true');

  root.append(lights, snow, swirl, garland);
  document.body.appendChild(root);
})();


/* ===== INKTYPE guided tutorial: opens on every visit ===== */
(function(){
  const q = s => document.querySelector(s);
  const headerBtn = t => [...document.querySelectorAll('header .btn')].find(b => b.textContent.trim().startsWith(t));

  const steps = [
    {title:'Welcome to INKTYPE! 🎀', text:'Let’s make your own handwriting font in a few quick steps. Press Next to follow along. You can close this guide any time with the X at the top right.'},
    {title:'Top buttons: move around', text:'Font creator is where you draw your letters. Text studio is where you type and preview your font. My fonts keeps the fonts you saved.', tag:'Switch pages here', target:()=>q('header nav')},
    {title:'Step 1: Draw your letter', text:'Draw inside the white box and trace over the faint grey letter. The letter you are working on is shown there.', tag:'Draw here ✏️', target:()=>q('#pad')},
    {title:'Change your pen size', text:'Slide this bar to make your pen thicker or thinner.', tag:'Brush size', target:()=>q('#brush')},
    {title:'Fix mistakes', text:'Press Undo to take back a stroke, Eraser to rub out parts of your letter, or Clear to start this letter again.', tag:'Undo · Eraser · Clear', target:()=>q('#undo').parentElement},
    {title:'Save and move on', text:'When your letter looks good, press Done — next letter. It saves the letter and takes you to the next one.', tag:'Save this letter', target:()=>q('#saveLetter')},
    {title:'Jump between letters', text:'Each box is one letter. Green boxes are letters you have already drawn. Click any box to go to that letter.', tag:'Letter boxes', target:()=>q('#letterGrid')},
    {title:'Name your font', text:'Type a name for your font here. Give it a name you like!', tag:'Type your font name', target:()=>q('#fontName')},
    {title:'Make your font', text:'When all the letters are done, press Make my font. Your .TTF font file downloads and your font is saved under My fonts.', tag:'Press to make font', target:()=>q('#makeFont')},
    {title:'Try your font', text:'Go to Text studio to type something and see it in your handmade font. Press Convert to save a picture of it.', tag:'Open Text studio', target:()=>headerBtn('Text studio')},
    {title:'Import or export a font', text:'Use Import / Export TTF to add a font file from your device, or to download a font again.', tag:'Import / Export', target:()=>q('#openImportExport')},
    {title:'You are all set! ✿', text:'You can open this guide again any time with the ? Tutorial button at the top.'}
  ];

  const outline = document.createElement('div');
  outline.className = 'tut-outline';
  outline.innerHTML = '<span class="tut-tag"></span>';

  const pop = document.createElement('div');
  pop.className = 'tut-pop';
  pop.setAttribute('role', 'dialog');
  pop.setAttribute('aria-label', 'INKTYPE tutorial');
  pop.innerHTML =
    '<button type="button" class="tut-x" aria-label="Close tutorial">✕</button>' +
    '<h3></h3><p></p>' +
    '<div class="tut-foot"><span class="tut-count"></span>' +
    '<div class="tut-btns"><button type="button" class="tut-btn back">Back</button>' +
    '<button type="button" class="tut-btn primary next">Next</button></div></div>';
  document.body.append(outline, pop);

  const tag = outline.querySelector('.tut-tag');
  const h3 = pop.querySelector('h3');
  const p = pop.querySelector('p');
  const count = pop.querySelector('.tut-count');
  const backBtn = pop.querySelector('.back');
  const nextBtn = pop.querySelector('.next');
  let idx = 0, isOpen = false;

  const overlaps = (a, b) => !(a.right < b.left || a.left > b.right || a.bottom < b.top || a.top > b.bottom);

  function hideHighlight(){ outline.classList.remove('show'); }

  function place(){
    if (!isOpen) return;
    const step = steps[idx];
    const el = step.target && step.target();
    if (!el) { hideHighlight(); return; }
    const r = el.getBoundingClientRect();
    if (r.width === 0 && r.height === 0) { hideHighlight(); return; }
    const m = 6;
    Object.assign(outline.style, {
      left: (r.left - m) + 'px', top: (r.top - m) + 'px',
      width: (r.width + m * 2) + 'px', height: (r.height + m * 2) + 'px'
    });
    tag.textContent = step.tag || '';
    outline.classList.toggle('below', r.top < 48);
    outline.classList.add('show');
    // Keep the popup from covering the button it is describing
    pop.classList.remove('left');
    if (overlaps(r, pop.getBoundingClientRect())) pop.classList.add('left');
  }

  function show(n){
    idx = Math.max(0, Math.min(steps.length - 1, n));
    const s = steps[idx];
    h3.textContent = s.title;
    p.textContent = s.text;
    count.textContent = 'Step ' + (idx + 1) + ' of ' + steps.length;
    backBtn.disabled = idx === 0;
    nextBtn.textContent = idx === steps.length - 1 ? 'Finish' : 'Next';
    const el = s.target && s.target();
    if (el) el.scrollIntoView({block: 'nearest'});
    place();
  }

  function openTour(){ isOpen = true; pop.style.display = 'block'; show(0); }
  function closeTour(){ isOpen = false; pop.style.display = 'none'; hideHighlight(); }

  pop.querySelector('.tut-x').onclick = closeTour;
  backBtn.onclick = () => show(idx - 1);
  nextBtn.onclick = () => idx === steps.length - 1 ? closeTour() : show(idx + 1);
  document.getElementById('tutReplay').onclick = openTour;
  document.addEventListener('keydown', e => { if (e.key === 'Escape' && isOpen) closeTour(); });
  window.addEventListener('resize', place);
  document.addEventListener('scroll', place, {capture: true, passive: true});

  setTimeout(openTour, 400);
})();

</script>
</body></html>
