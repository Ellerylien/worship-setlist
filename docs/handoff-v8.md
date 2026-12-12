# 敬拜歌單網頁交接文件（第八版）

## 1. 專案說明
教會主日敬拜歌單，聲音優先，主要用於手機與 LINE 內建瀏覽器。單一 index.html，CSS 與 JavaScript 皆內嵌。

## 2. 完整原始碼

原始 HTTP 回應：https://uq3kms4jrlwkkecy.boba.page/OPaTOEabCrQdgdvfJE3SWg/index.html

- UTF-8 原始位元組數：18931
- SHA-256：0776231c71ed9fbc7b2e273f56597ab5e930c2954ef7af7d5f4b28a1ae51b22f
- 原始碼有結尾換行。若無結尾換行，不要把 Markdown 關閉圍欄前的分隔換行存入原檔。
- 末尾 Cloudflare Insights 腳本只供原站統計，非功能所需；部署前可刪除，保留也不影響運作。請先驗證，再視需要刪除。

```html
<!doctype html><html lang="zh-Hant-TW"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>敬拜歌單</title><style>@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap');*{box-sizing:border-box}body{margin:0;background:#fff;color:#24352f;font:16px/1.7 'Noto Sans TC',sans-serif}main,header>div{max-width:760px;margin:auto;padding:24px}header{background:#edf3ee;border-bottom:1px solid #d4e1d8}h1{font-size:clamp(36px,8vw,60px);margin:0}h2{margin-top:0}h3{margin:.2em 0 .6em}section,footer{margin:48px 0}blockquote{margin:0 0 24px;border-left:4px solid #88a396;padding:12px 16px;background:#f5f7f4;white-space:pre-line}article{border:1px solid #d4e1d8;border-radius:14px;padding:16px;margin-bottom:18px}.tag,button{background:#e8f0e9;padding:4px 10px;border-radius:8px}iframe{display:block;width:100%;aspect-ratio:16/9;min-height:200px;border:0;margin:14px 0 8px;background:#182621;border-radius:8px}a{color:#315e4a}pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#f5f7f4;padding:14px}button{font:inherit;color:inherit;border:1px solid #829a8b;cursor:pointer;min-height:44px}.crew{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:8px 18px;margin:0;padding:16px;background:#f5f7f4;border-radius:12px}.crew div{display:flex;gap:10px;align-items:baseline}.crew dt{font-weight:700}.crew dd{margin:0}.actions{display:flex;align-items:center;gap:8px 14px;flex-wrap:wrap;margin-top:12px}.actions button{background:#315e4a;color:white;padding:4px 16px}.actions a{font-size:.875rem}.track-status{font-size:.875rem;font-weight:700;color:#315e4a}.slot iframe{max-width:420px}article:has(button[aria-pressed=true]){border-color:#769686;background:#fcfdfb}pre{margin-top:16px}button:focus-visible,a:focus-visible{outline:3px solid #688c79;outline-offset:3px}body{padding-bottom:calc(156px + env(safe-area-inset-bottom))}.audio-host{position:fixed;left:-10000px;top:0;width:360px;height:220px;pointer-events:none}.audio-host iframe{width:360px;height:220px;margin:0}.bar{position:fixed;inset:auto 0 0;background:#edf3ee;border-top:1px solid #adc2b4;padding:10px 12px calc(10px + env(safe-area-inset-bottom));z-index:5}.bar-inner{max-width:710px;margin:auto}.now{font-weight:700;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.transport{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:6px;margin:6px 0}.transport button{padding:4px 2px;background:#fff}.transport button[aria-pressed=true],#toggle{background:#315e4a;color:#fff}.transport button:disabled{opacity:.55;cursor:default}.timeline{display:flex;gap:10px;align-items:center;font-size:13px;font-variant-numeric:tabular-nums}.timeline progress{flex:1;min-width:0;accent-color:#315e4a}#status{display:block;color:#53655c}#status:empty{display:none}.transport{display:flex}.transport button{flex:1;min-width:0}.transport button+button{margin-left:5px}.bar{position:fixed;left:0;right:0;bottom:0;padding:10px 12px}.audio-host.visible{position:absolute;top:-120px;right:12px;left:auto;transform:scale(.52);transform-origin:top right;pointer-events:auto;background:#182621;border-radius:9px;overflow:hidden}#play-note{display:block;color:#53655c;font-size:13px}#play-note:empty{display:none}#loop:not([data-mode='0']){background:#315e4a;color:#fff}#loop{line-height:1.2}button,article,a,input{-webkit-tap-highlight-color:transparent}button,article{transition:transform 120ms ease,background-color 120ms ease}button:not(:disabled):active{transform:scale(.92);background-color:#b8d0bf}article:active{transform:scale(.985);background-color:#eff5ef}article{cursor:pointer}.transport button{min-width:44px;min-height:44px}.transport svg{display:block;width:21px;height:21px;margin:auto;color:inherit}.transport .pause-icon,.transport #toggle[data-playing='true'] .play-icon,.repeat-one,.repeat-off{display:none}.transport #toggle[data-playing='true'] .pause-icon,#loop[data-mode='2'] .repeat-one,#loop[data-mode='0'] .repeat-off{display:block}#loop[data-mode='0'] svg{opacity:.65}.repeat-label{display:block;font-size:10px}.timeline input[type=range]{flex:1;min-width:0;height:44px;margin:0;touch-action:none;accent-color:#315e4a;cursor:pointer}.timeline input:focus-visible{outline:2px solid #688c79;outline-offset:2px}@media(prefers-reduced-motion:reduce){button,article{transition:none}}#play-note{transition:opacity 250ms ease}#play-note.fading{opacity:0}@media(prefers-reduced-motion:reduce){#play-note{transition:none}}</style><header><div><b>2026.12.13（週日）</b><h1>敬拜歌單</h1>第二周配搭與敬拜</div></header><main><section style="margin-top:0"><h2>聚會時間</h2>上午8:30 練習／9:45 會前敬拜／10:00 主日敬拜／11:40 回饋<p><b>主題：</b>歡慶／獻上</p></section><section aria-labelledby="crew-title"><h2 id="crew-title">樂手編制</h2><dl class="crew"><div><dt>小幫手：</dt><dd>宸安</dd></div><div><dt>主領：</dt><dd>伯宣</dd></div><div><dt>BGV：</dt><dd>月禪</dd></div><div><dt>AG：</dt><dd>伯宣</dd></div><div><dt>EG：</dt><dd>知予</dd></div><div><dt>鼓：</dt><dd>宸安</dd></div><div><dt>音控（現場／線上）：</dt><dd>志翔</dd></div><div><dt>投影：</dt><dd>彥宏</dd></div></dl></section><div id="list"></div><footer><h2>Autotune歌單文字</h2><button id="copy">複製歌單文字</button><span id="copyStatus" role="status"></span><pre id="plain"></pre><small id="status" role="status"></small></footer></main><aside class="bar" aria-label="歌單播放器"><div id="audio-host" class="audio-host" aria-hidden="true"></div><div class="bar-inner"><small id="play-note" role="status"></small><div class="now" id="now" role="status">尚未播放</div><div class="transport"><button id="prev" aria-label="上一首" title="上一首" disabled><svg aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M5 5h2v14H5zm14 0L8 12l11 7z"/></svg></button><button id="toggle" aria-label="播放" title="播放" data-playing="false"><svg class="play-icon" aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M7 4l14 8-14 8z"/></svg><svg class="pause-icon" aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M6 4h4v16H6zm8 0h4v16h-4z"/></svg></button><button id="next" aria-label="下一首" title="下一首" disabled><svg aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M17 5h2v14h-2zM5 5l11 7-11 7z"/></svg></button><button id="loop" aria-label="循環：關" title="循環：關" data-mode="0"><svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M4 10V6h15l-3-3m3 3-3 3M20 14v4H5l3 3m-3-3 3-3"/><path class="repeat-one" d="M11 11l1-1v5"/><path class="repeat-off" d="M4 3l16 18"/></svg><small class="repeat-label" id="repeat-label" aria-hidden="true">關</small></button><button id="video-toggle" aria-label="顯示畫面" title="顯示畫面" aria-controls="audio-host" aria-pressed="false"><svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="13" rx="2"/><path d="M9 21h6m-3-4v4"/></svg></button></div><div class="timeline"><input id="progress" type="range" aria-label="歌曲進度" min="0" max="1" value="0" step="1" disabled><span id="time">0:00 / 0:00</span></div></div></aside><script>
// 每週更新：集中修改這兩段的經文和曲目。欄位依序為歌名、Key、速度、影片 ID、備註。
var groups=[['會前敬拜','詩篇103:2 我的心哪，你要稱頌耶和華，不可忘記他的一切恩惠。\n詩篇103:3 他赦免你的一切罪孽，醫治你的一切疾病。',[['Bethel He has done great things 祂成就奇事','D',156,'o1idtrFW3N8']]],['主日敬拜','賽9：6因有一嬰孩為我們而生；有一子賜給我們。政權必擔在他的肩頭上；他名稱為奇妙策士、全能的神、永在的父、和平的君。\n7 他的政權與平安必加增無窮。他必在大衛的寶座上治理他的國，以公平公義使國堅定穩固，從今直到永遠。萬軍之耶和華的熱心必成就這事。',[['10000reasons 為你聚集 Here for You','G',170,'dtj-G1gKnD8','前奏I -15．515 I 麻煩EG彈'],['Bethel Sing His Praise Again 更多讚美祂','D',132,'8mZFbCdLGCw','前奏I 31313131 I 41414141 I 31313131 I 31312121 I 麻煩EG彈'],['新靈92 齊來敬拜','D',132,'FbzaodEL-bQ','直接versus1'],['Elevation Worship 配得 Worthy','D',135,'Ak5WTb-mgeA','只跑Chorus&Bridge'],['Martin Smith Obsession 戀慕','D',77,'J6xF3gC1CXk','暫定']]]];
function $(id){return document.getElementById(id)}
function add(parent,tag,text){var el=document.createElement(tag);if(text)el.textContent=text;parent.appendChild(el);return el}
function watch(id){return 'https://www.youtube.com/watch?v='+id}
var lines=[],tracks=[];
groups.forEach(function(group){var section=add($('list'),'section');add(section,'h2',group[0]);add(section,'blockquote',group[1]);group[2].forEach(function(song){var name=song[0],key=song[1],bpm=song[2],id=song[3],note=song[4];var n=lines.length,card=add(section,'article');add(card,'h3',n+'. '+name);add(card,'span','Key '+key).className='tag';card.appendChild(document.createTextNode('　'));add(card,'span','速度 '+bpm).className='tag';if(note)add(card,'p','備註：'+note);var actions=add(card,'div');actions.className='actions';var button=add(actions,'button','播放');button.setAttribute('aria-label','播放：'+name);button.setAttribute('aria-pressed','false');var link=add(actions,'a','YouTube原始影片');link.href=watch(id);link.target='_blank';link.rel='noopener noreferrer';var status=add(actions,'span');status.className='track-status';status.setAttribute('role','status');tracks.push({id:id,name:name,button:button,status:status});button.onclick=function(e){e.stopPropagation();openTrack(n)};link.onclick=function(e){e.stopPropagation()};card.onclick=function(){openTrack(n)};lines.push(n+'. '+name+' '+key+' '+bpm+(note?' ('+note+')':'')+'\n'+watch(id));});});
$('plain').textContent=lines.join('\n');var timer;
function copied(){$('copy').textContent='已複製';$('copyStatus').textContent='';clearTimeout(timer);timer=setTimeout(function(){$('copy').textContent='複製歌單文字'},1800)}
function copyFallback(){var el=add(document.body,'textarea'),ok=false;el.value=$('plain').textContent;el.style.position='fixed';el.style.left='-9999px';el.setAttribute('readonly','');el.select();el.setSelectionRange(0,el.value.length);try{ok=document.execCommand('copy')}catch(e){}document.body.removeChild(el);$('copy').focus();if(ok)copied();else $('copyStatus').textContent=' 無法自動複製，請手動選取下方文字。'}
$('copy').onclick=function(){if(navigator.clipboard&&navigator.clipboard.writeText){try{navigator.clipboard.writeText($('plain').textContent).then(copied,copyFallback)}catch(e){copyFallback()}}else copyFallback()};
// 單一 iframe 常駐；切換曲目不重建、不換 src。
var current=-1,loaded=0,player=null,ready=false,want=false,mode=0,visible=false,playing=false;
var started=false,watchTimer=0,retryTimer=0,fadeTimer=0,clearTimer=0,autoPanel=false,rescued=false;
function stopWatch(){clearInterval(watchTimer);clearTimeout(retryTimer);watchTimer=0;retryTimer=0}
function setNote(text){clearTimeout(fadeTimer);clearTimeout(clearTimer);var note=$('play-note');note.className='';note.textContent=text}
function rescue(){stopWatch();rescued=true;want=false;state('等待手動播放',false);if(!visible){autoPanel=true;videoVisible(true)}setNote('此瀏覽器可能擋住播放，請按影片中的播放鍵。');fadeTimer=setTimeout(function(){$('play-note').className='fading';clearTimer=setTimeout(function(){setNote('')},260)},5500)}
function confirmPlayback(){started=true;rescued=false;stopWatch();setNote('');if(autoPanel){autoPanel=false;videoVisible(false)}}
function watchFirst(){if(started)return;stopWatch();var begin=Date.now();retryTimer=setTimeout(function(){if(!started&&want&&ready&&player.getPlayerState()!==1)player.playVideo()},1000);watchTimer=setInterval(function(){if(ready&&player.getPlayerState()===1){confirmPlayback();return}if(Date.now()-begin>=2000)rescue()},300)}
function format(n){n=Math.floor(n||0);var sec=n%60;return Math.floor(n/60)+':'+(sec<10?'0':'')+sec}
var slider=$('progress'),drag='',seekDuration=0;
function showTime(t,d){$('time').textContent=format(t)+' / '+format(d);slider.setAttribute('aria-valuetext',format(t)+' / '+format(d))}
function tick(reset){if(drag&&!reset)return;if(reset)drag='';var d=ready&&!reset&&current>=0?Math.floor(player.getDuration()||0):0,t=ready&&!reset&&current>=0?Math.floor(player.getCurrentTime()||0):0;slider.disabled=d<=0;slider.max=d||1;slider.value=t;showTime(t,d)}
function moveSeek(x){var r=slider.getBoundingClientRect(),n=Math.round(Math.max(0,Math.min(1,(x-r.left)/r.width))*seekDuration);slider.value=n;showTime(n,seekDuration)}
function commitSeek(){if(!ready||current<0||slider.disabled)return;want=true;state('載入中',true);player.seekTo(Number(slider.value),true);player.playVideo()}
slider.addEventListener('mousedown',function(e){if(slider.disabled||drag||e.button!==0)return;e.preventDefault();slider.focus();drag='mouse';seekDuration=Number(slider.max);moveSeek(e.clientX)});
window.addEventListener('mousemove',function(e){if(drag==='mouse'){e.preventDefault();moveSeek(e.clientX)}});
window.addEventListener('mouseup',function(e){if(drag==='mouse'){moveSeek(e.clientX);drag='';commitSeek()}});
slider.addEventListener('touchstart',function(e){if(slider.disabled||drag||!e.touches.length)return;e.preventDefault();drag='touch';seekDuration=Number(slider.max);moveSeek(e.touches[0].clientX)},{passive:false});
slider.addEventListener('touchmove',function(e){if(drag==='touch'&&e.touches.length){e.preventDefault();moveSeek(e.touches[0].clientX)}},{passive:false});
slider.addEventListener('touchend',function(e){if(drag!=='touch')return;e.preventDefault();if(e.changedTouches.length)moveSeek(e.changedTouches[0].clientX);drag='';commitSeek()},{passive:false});
slider.addEventListener('touchcancel',function(){if(drag==='touch'){drag='';tick(false)}});
window.addEventListener('blur',function(){if(drag){drag='';tick(false)}});
slider.oninput=function(){if(!drag)showTime(Number(slider.value),Number(slider.max))};slider.onchange=function(){if(!drag)commitSeek()};
document.addEventListener('touchstart',function(){},false);
function nav(){$('prev').disabled=current<0||(mode!==1&&current===0);$('next').disabled=current<0||(mode!==1&&current===tracks.length-1)}
function state(label,active){playing=label==='播放中';if(current>=0){tracks[current].status.textContent=label;tracks[current].button.setAttribute('aria-pressed',String(playing))}var button=$('toggle'),label=active?'暫停':'播放';button.setAttribute('aria-label',label);button.title=label;button.setAttribute('data-playing',String(active))}
function selectTrack(i){if(current>=0){tracks[current].status.textContent='';tracks[current].button.setAttribute('aria-pressed','false')}current=i;var title=i+'. '+tracks[i].name;$('now').textContent=title;$('now').title=title;nav()}
function playSelected(){if(!ready||current<0)return;if(loaded!==current){loaded=current;player.loadVideoById(tracks[current].id)}else player.playVideo()}
function openTrack(i){if(!tracks[i])return;if(current===i&&playing)return;if(i!==current){selectTrack(i);tick(true)}want=true;setNote('');state('載入中',true);watchFirst();playSelected()}
function paused(){stopWatch();want=false;state('已暫停',false);if(ready)player.pauseVideo()}
function videoVisible(show){visible=show;var host=$('audio-host');host.className='audio-host'+(show?' visible':'');host.setAttribute('aria-hidden',String(!show));var button=$('video-toggle');button.setAttribute('aria-pressed',String(show));button.title=show?'收起畫面':'顯示畫面';button.setAttribute('aria-label',button.title);frame.tabIndex=show?0:-1}
var frame=add($('audio-host'),'iframe');frame.title='YouTube 影片播放器';frame.tabIndex=-1;frame.setAttribute('allow','autoplay; encrypted-media; fullscreen');frame.setAttribute('allowfullscreen','');frame.setAttribute('referrerpolicy','strict-origin-when-cross-origin');
var origin=location.protocol+'//'+location.host;
frame.src='https://www.youtube.com/embed/'+tracks[0].id+'?enablejsapi=1&autoplay=0&playsinline=1&controls=1&hl=zh-TW&origin='+encodeURIComponent(origin);
window.onYouTubeIframeAPIReady=function(){player=new window.YT.Player(frame,{events:{onReady:function(e){player=e.target;ready=true;if(want)playSelected();else if(rescued&&current>=0&&loaded!==current){loaded=current;player.cueVideoById(tracks[current].id)}tick(false)},onStateChange:function(e){if(e.data===1){if(current<0)selectTrack(loaded);want=true;state('播放中',true);confirmPlayback()}else if(e.data===2){if(watchTimer&&!started)return;want=false;state('已暫停',false)}else if(e.data===0&&current>=0&&want){if(mode===2){state('載入中',true);player.seekTo(0,true);player.playVideo()}else if(current+1<tracks.length)openTrack(current+1);else if(mode===1)openTrack(0);else{want=false;state('歌單播放完畢',false)}}tick(false)},onAutoplayBlocked:function(){if(!started&&(watchTimer||rescued))return;want=false;state('等待手動播放',false);setNote('若沒有聲音，點「畫面」後在 YouTube 播放器內按播放。')},onError:function(){stopWatch();want=false;state('無法嵌入播放',false);$('play-note').textContent='無法嵌入播放，請使用歌曲的 YouTube 原始影片連結。'}}})};
var api=add(document.head,'script');api.onerror=function(){stopWatch();want=false;state('播放器未載入',false);$('play-note').textContent='請點「畫面」手動播放，或使用歌曲的 YouTube 原始影片連結。'};api.src='https://www.youtube.com/iframe_api';
$('toggle').onclick=function(){if(want)paused();else openTrack(current<0?0:current)};
$('prev').onclick=function(){if(current>=0)openTrack((current+tracks.length-1)%tracks.length)};
$('next').onclick=function(){if(current>=0)openTrack((current+1)%tracks.length)};
$('loop').onclick=function(){mode=(mode+1)%3;var label=['關','整單','單曲'][mode];$('repeat-label').textContent=label;this.title='循環：'+label;this.setAttribute('aria-label',this.title);this.setAttribute('data-mode',String(mode));nav()};
$('video-toggle').onclick=function(){autoPanel=false;videoVisible(!visible)};
setInterval(function(){tick(false)},500);
</script></html><script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"7b72d1637df14133b5a9042c2a923bdb","r":1,"spa":2}' crossorigin="anonymous"></script>
```

## 3. 內容規格

- 頁首：敬拜歌單／2026.12.13（週日）／第二周配搭與敬拜。
- 聚會時間：上午 8:30 練習／9:45 會前敬拜／10:00 主日敬拜／11:40 回饋。
- 主題：歡慶／獻上。
- 樂手編制：小幫手宸安、主領伯宣、BGV 月禪、AG 伯宣、EG 知予、鼓宸安、音控（現場／線上）志翔、投影彥宏。

### 經文（原樣）

**會前敬拜**

> 詩篇103:2 我的心哪，你要稱頌耶和華，不可忘記他的一切恩惠。
> 詩篇103:3 他赦免你的一切罪孽，醫治你的一切疾病。

**主日敬拜**

> 賽9：6因有一嬰孩為我們而生；有一子賜給我們。政權必擔在他的肩頭上；他名稱為奇妙策士、全能的神、永在的父、和平的君。
> 7 他的政權與平安必加增無窮。他必在大衛的寶座上治理他的國，以公平公義使國堅定穩固，從今直到永遠。萬軍之耶和華的熱心必成就這事。

### 六首歌曲

會前敬拜為 0，主日曲目為 1–5；卡片、播放器及 Autotune 編號一致。

- **0. Bethel He has done great things 祂成就奇事**｜Key D｜速度 156 BPM｜備註：無
  https://www.youtube.com/watch?v=o1idtrFW3N8
- **1. 10000reasons 為你聚集 Here for You**｜Key G｜速度 170 BPM｜備註：前奏I -15．515 I 麻煩EG彈
  https://www.youtube.com/watch?v=dtj-G1gKnD8
- **2. Bethel Sing His Praise Again 更多讚美祂**｜Key D｜速度 132 BPM｜備註：前奏I 31313131 I 41414141 I 31313131 I 31312121 I 麻煩EG彈
  https://www.youtube.com/watch?v=8mZFbCdLGCw
- **3. 新靈92 齊來敬拜**｜Key D｜速度 132 BPM｜備註：直接versus1
  https://www.youtube.com/watch?v=FbzaodEL-bQ
- **4. Elevation Worship 配得 Worthy**｜Key D｜速度 135 BPM｜備註：只跑Chorus&Bridge
  https://www.youtube.com/watch?v=Ak5WTb-mgeA
- **5. Martin Smith Obsession 戀慕**｜Key D｜速度 77 BPM｜備註：暫定
  https://www.youtube.com/watch?v=J6xF3gC1CXk

## 4. 功能規格
- 聲音優先：單一常駐 YouTube iframe，以 CSS 定位移到畫面外（position:fixed; left:-10000px）；不可用 display:none、visibility:hidden 或寬高為 0，以免 iOS 停播。切歌用 loadVideoById，不重建 iframe。
- JavaScript 維持 ES5 相容語法，不用 ?.、?? 等新語法，照顧部分 Android 上使用較舊 Chromium 的 LINE 內建瀏覽器。API 就緒時，在使用者點擊手勢內同步呼叫播放。
- 首次播放救援：約 1 秒補試一次 playVideo；約 2 秒還沒播就自動展開小播放器並提示按影片的播放鍵。規格約 160×90；第八版實際以 360×220 縮放 .52，約 187×114。開始播放後清除提示並只收起自動展開的畫面，聲音繼續；正常播放不能誤觸發。
- 底部固定列：顯示目前歌曲、上／下一首、播放／暫停、觸控及滑鼠拖曳進度（拖曳中停止自動更新）、關閉→整單→單曲循環、手動顯示小播放器。
- 控制鈕用內嵌 SVG、至少 44px 觸控熱區、約 100–150ms 的縮放回饋（原版 120ms），處理 -webkit-tap-highlight-color。
- 播完接下一首；整單播完回到 0、單曲從頭重播、關閉則最後一首播完停止。播放中的歌曲卡片有標示。
- 頁尾 Autotune 純文字與複製按鈕：每首用「編號. 英文歌名 中文歌名 大寫Key 速度 (備註)」，YouTube 網址另起一行。保留來源歌名實際寫法與語序；無備註不加括號。

## 5. 部署說明
將 index.html 放到 GitHub repo 根目錄並提交到 main。到 Settings → Pages，選 Deploy from a branch，再選 main 和 /(root)，儲存。部署完成後開啟 Pages 顯示的公開網址。功能所需的外部依賴只有公開的 Google Fonts（Noto Sans TC）和 YouTube IFrame API（含 YouTube 嵌入影片），不用建置或安裝套件。

## 6. 每週更新流程
以當週公告為準，只更新頁首日期、主題、經文和歌曲；依公告決定是否保留樂手名單。歌曲與經文集中在 groups 陣列，曲目依序填 [歌名, 大寫 Key, BPM, YouTube 影片 ID, 選填備註]。會前敬拜為 0，主日正式曲目從 1 開始；卡片、播放器和複製文字一致。保留程式結構，不分別手改生成的卡片或純文字。提交後等 Pages 部署，再跑以下測試。

## 7. 上線測試清單
- [ ] 手機開啟頁面，核對日期、時間、經文及歌曲，預設看不到影片框。
- [ ] 點歌即播，卡片與底部歌曲標示一致，播放／暫停及手動畫面切換正常。
- [ ] 播完自動接下一首；上下首與三段循環均正常，測試首尾邊界。
- [ ] 用觸控及滑鼠拖曳進度條，確認拖曳時不跳回、放開後跳到正確位置。
- [ ] 用複製按鈕貼到純文字欄，確認編號、備註及獨立網址行。
- [ ] 在 LINE 內建瀏覽器測首次播放；正常環境不展開救援，受阻時核對補試、提示、手動按影片播放，以及恢復時收起畫面且聲音不斷。
