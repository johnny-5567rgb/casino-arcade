<!doctype html><font></font>
<html lang="pl"><font></font>
<head><font></font>
<meta charset="utf-8"><font></font>
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><font></font>
<meta name="theme-color" content="#101426"><font></font>
<meta name="description" content="Casino Arcade — zręcznościowe gry z wirtualnymi punktami."><font></font>
<link rel="manifest" href="manifest.json"><font></font>
<title>Casino Arcade</title><font></font>
<style><font></font>
:root{--bg:#0b1020;--panel:#151d35;--panel2:#1d2947;--gold:#ffd166;--green:#42d392;--red:#ff667a;--text:#f4f6ff;--muted:#aab4d0}<font></font>
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at top,#202c50,#0b1020 55%);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,sans-serif;min-height:100vh}<font></font>
header{padding:18px 16px 10px;text-align:center}h1{margin:0;font-size:clamp(27px,7vw,42px);letter-spacing:1px}h1 span{color:var(--gold)}.sub{color:var(--muted);font-size:13px;margin-top:5px}<font></font>
.balance{margin:12px auto 8px;max-width:560px;background:linear-gradient(110deg,#25365b,#182542);border:1px solid #435780;border-radius:18px;padding:13px;display:flex;justify-content:space-between;align-items:center;gap:8px}.balance small{color:var(--muted)}.amount{font-size:27px;font-weight:900;color:var(--gold);font-variant-numeric:tabular-nums}<font></font>
main{max-width:760px;margin:auto;padding:10px 14px 40px}.tabs{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.game{background:linear-gradient(145deg,var(--panel2),var(--panel));border:1px solid #344365;border-radius:17px;padding:16px;text-align:left;color:var(--text);min-height:83px;font-size:16px;font-weight:750;cursor:pointer}.game:active,button:active{transform:scale(.98)}.game b{display:block;font-size:25px;margin-bottom:3px}.game.active{border-color:var(--gold);box-shadow:0 0 0 1px var(--gold)}<font></font>
.card{margin-top:14px;background:linear-gradient(145deg,#192440,#111a30);border:1px solid #344365;border-radius:20px;padding:18px;min-height:290px}.card h2{margin:0 0 12px;font-size:22px}.muted{color:var(--muted);font-size:13px}.row{display:flex;gap:9px;flex-wrap:wrap;align-items:center;margin:12px 0}.row>*{flex:1}<font></font>
input,select{min-width:0;width:100%;padding:12px;border-radius:11px;border:1px solid #526387;background:#0d1529;color:white;font:inherit}<font></font>
button{border:0;border-radius:12px;padding:12px 15px;background:var(--gold);color:#171a24;font-weight:850;font-size:15px;cursor:pointer}<font></font>
button.secondary{background:#344568;color:white}button.green{background:var(--green)}button.red{background:var(--red)}<font></font>
.result{font-size:22px;font-weight:900;text-align:center;padding:18px 8px;min-height:76px;color:var(--gold)}<font></font>
.big{font-size:56px;text-align:center;padding:15px}.wheel{width:190px;height:190px;border-radius:50%;margin:12px auto;background:conic-gradient(#d83b4e 0 30deg,#17223d 30deg 60deg,#d83b4e 60deg 90deg,#17223d 90deg 120deg,#d83b4e 120deg 150deg,#17223d 150deg 180deg,#d83b4e 180deg 210deg,#17223d 210deg 240deg,#d83b4e 240deg 270deg,#17223d 270deg 300deg,#d83b4e 300deg 330deg,#17223d 330deg);border:7px solid var(--gold);display:grid;place-items:center;box-shadow:0 0 22px #0008;transition:transform 2.2s cubic-bezier(.12,.75,.15,1)}.wheel span{background:#0b1020;border:4px solid var(--gold);border-radius:50%;padding:18px;font-weight:900}<font></font>
.slots{display:flex;justify-content:center;gap:9px;margin:20px 0}.reel{background:#f5f1df;color:#1b2233;border-radius:12px;width:75px;height:75px;display:grid;place-items:center;font-size:40px;box-shadow:inset 0 -5px #c7c1ad}<font></font>
.ach{display:flex;justify-content:space-between;padding:9px 0;border-bottom:1px solid #344365}.locked{opacity:.4}<font></font>
footer{text-align:center;color:#8f9ab8;font-size:11px;padding:20px}<font></font>
@keyframes pop{50%{transform:scale(1.13)}}.win{animation:pop .45s ease 2;color:var(--green)!important}.lose{color:var(--red)!important}<font></font>
</style><font></font>
</head><font></font>
<body><font></font>
<header><h1>🎮 CASINO <span>ARCADE</span></h1><div class="sub">Gry zręcznościowe • tylko wirtualne punkty</div></header><font></font>
<main><font></font>
<div class="balance"><div><small>TWOJE PUNKTY</small><div class="amount" id="balance">100</div></div><div style="text-align:right"><small>POZIOM</small><div id="level" style="font-size:21px;font-weight:900">1</div></div></div><font></font>
<div class="tabs" id="games"><font></font>
<button class="game active" data-game="roulette"><b>🎡</b>Ruletka / koło</button><font></font>
<button class="game" data-game="slots"><b>🎰</b>Sloty</button><font></font>
<button class="game" data-game="penalty"><b>⚽</b>Rzuty karne</button><font></font>
<button class="game" data-game="coin"><b>🪙</b>Orzeł czy reszka</button><font></font>
<button class="game" data-game="dice"><b>🎲</b>Kostki</button><font></font>
<button class="game" data-game="guess"><b>🔢</b>Zgadnij liczbę</button><font></font>
<button class="game" data-game="double"><b>⚡</b>Double</button><font></font>
<button class="game" data-game="achievements"><b>🏆</b>Osiągnięcia</button><font></font>
<button class="game" data-game="admin"><b>🛠️</b>Panel admina</button><font></font>
</div><font></font>
<section class="card" id="panel"></section><font></font>
<footer>Casino Arcade • Punkty są wyłącznie wirtualne, nie mają wartości pieniężnej i nie można ich wypłacić. Postęp zapisuje się na tym urządzeniu.</footer><font></font>
</main><font></font>
<script><font></font>
const KEY='casinoArcadeSaveV1';<font></font>
let data=JSON.parse(localStorage.getItem(KEY)||'null')||{balance:100,played:0,wins:0,best:100,ach:[],history:[]};<font></font>
let current='roulette', wheelTurn=0;<font></font>
const $=id=>document.getElementById(id);<font></font>
function save(){data.best=Math.max(data.best,data.balance);localStorage.setItem(KEY,JSON.stringify(data));$('balance').textContent=data.balance.toLocaleString('pl-PL');$('level').textContent=1+Math.floor(data.wins/5);checkAch();}<font></font>
function checkAch(){let list=[['first','Pierwsza gra','Zagraj po raz pierwszy',data.played>=1],['winner','Pierwsza wygrana','Wygraj dowolną grę',data.wins>=1],['ten','Seria gier','Zagraj 10 razy',data.played>=10],['rich','Tysiąc punktów','Zdobądź 1000 punktów',data.balance>=1000],['champ','Mistrz','Wygraj 25 razy',data.wins>=25]];list.forEach(a=>{if(a[3]&&!data.ach.includes(a[0]))data.ach.push(a[0]);});localStorage.setItem(KEY,JSON.stringify(data));}<font></font>
function wager(){let n=Number($('bet')?.value);if(!Number.isInteger(n)||n<1||n>data.balance){say('Wpisz stawkę od 1 do '+data.balance+'.');return null;}return n;}<font></font>
function say(t,kind=''){let r=$('result');if(r){r.textContent=t;r.className='result '+kind;}}<font></font>
function finish(bet,win,profit,label){data.played++;if(win){data.balance+=profit;data.wins++;say(label+'  +' +profit+' pkt','win');}else{data.balance-=bet;say(label+'  −'+bet+' pkt','lose');}data.history.unshift({label,delta:win?profit:-bet});data.history=data.history.slice(0,20);save();}<font></font>
function betUI(){return `<div class="row"><label style="flex:1">Stawka punktów<input id="bet" type="number" min="1" step="1" value="10"></label></div>`}<font></font>
function render(){<font></font>
document.querySelectorAll('.game').forEach(b=>b.classList.toggle('active',b.dataset.game===current));<font></font>
let p=$('panel');<font></font>
if(current==='roulette')p.innerHTML=`<h2>🎡 Ruletka / koło</h2><div class="muted">Wybierz kolor. Trafienie daje 2× stawki łącznie (zysk + stawka).</div>${betUI()}<div class="wheel" id="wheel"><span>🎯</span></div><div class="row"><button onclick="roulette('red')">🔴 Czerwone</button><button class="secondary" onclick="roulette('black')">⚫ Czarne</button><button class="green" onclick="roulette('green')">🟢 Zielone</button></div><div id="result" class="result">Powodzenia!</div>`;<font></font>
if(current==='slots')p.innerHTML=`<h2>🎰 Sloty</h2><div class="muted">Trzy takie same symbole = wygrana 5× stawki; dwie takie same = 2×.</div>${betUI()}<div class="slots"><div class="reel" id="s1">🍒</div><div class="reel" id="s2">⭐</div><div class="reel" id="s3">🍋</div></div><button class="block" onclick="slots()">Zakręć</button><div id="result" class="result">Gotowy?</div>`;<font></font>
if(current==='penalty')p.innerHTML=`<h2>⚽ Rzuty karne</h2><div class="muted">Wybierz róg bramki. Bramkarz losowo broni jeden z trzech kierunków.</div>${betUI()}<div class="row"><button onclick="penalty(0)">↖ Lewy</button><button class="secondary" onclick="penalty(1)">↑ Środek</button><button onclick="penalty(2)">↗ Prawy</button></div><div class="big" id="ball">🥅</div><div id="result" class="result">Wybierz kierunek strzału!</div>`;<font></font>
if(current==='coin')p.innerHTML=`<h2>🪙 Orzeł czy reszka</h2>${betUI()}<div class="row"><button onclick="coin('orzeł')">🦅 Orzeł</button><button class="secondary" onclick="coin('reszka')">🌙 Reszka</button></div><div class="big" id="coin">🪙</div><div id="result" class="result">Wybierz stronę monety.</div>`;<font></font>
if(current==='dice')p.innerHTML=`<h2>🎲 Kostki</h2><div class="muted">Wybierz, czy suma dwóch kostek będzie większa czy mniejsza niż 7. Remis zwraca stawkę.</div>${betUI()}<div class="row"><button onclick="dice('high')">Więcej niż 7</button><button class="secondary" onclick="dice('low')">Mniej niż 7</button></div><div class="big" id="dice">🎲 🎲</div><div id="result" class="result">Rzuć kostkami!</div>`;<font></font>
if(current==='guess')p.innerHTML=`<h2>🔢 Zgadnij liczbę</h2><div class="muted">Wylosuję liczbę od 1 do 5. Trafienie daje 4× stawki łącznie.</div>${betUI()}<div class="row"><label>Twoja liczba<input id="guessNum" type="number" min="1" max="5" value="3"></label></div><button onclick="guess()">Sprawdź</button><div id="result" class="result">Jaka liczba wypadnie?</div>`;<font></font>
if(current==='double')p.innerHTML=`<h2>⚡ Double</h2><div class="muted">Wybierz czerwony lub czarny. Trafienie daje 2× stawki łącznie.</div>${betUI()}<div class="big" id="double">⚡</div><div class="row"><button onclick="doubleGame('red')">🔴 Czerwony</button><button class="secondary" onclick="doubleGame('black')">⚫ Czarny</button></div><div id="result" class="result">Wybierz kolor.</div>`;<font></font>
if(current==='achievements')p.innerHTML=`<h2>🏆 Osiągnięcia</h2><div class="muted">Twoje odznaki zapisują się na tym urządzeniu.</div><div id="achList"></div><h3>Statystyki</h3><p>Rozegrane gry: <b>${data.played}</b> • Wygrane: <b>${data.wins}</b> • Najwyższe saldo: <b>${data.best}</b></p>`;<font></font>
if(current==='admin')p.innerHTML=`<h2>🛠️ Panel administratora</h2><div class="muted">Wpisz kod administratora, aby dodać wirtualne punkty.</div><div class="row"><input id="adminCode" type="password" placeholder="Kod administratora"></div><div class="row"><input id="adminAmount" type="number" min="1" placeholder="Liczba punktów"></div><button onclick="adminAdd()">Dodaj punkty</button><div id="result" class="result">Panel zablokowany</div><p class="muted">Uwaga: w tej wersji kod znajduje się w pliku aplikacji, więc nie jest zabezpieczeniem dla publicznej strony.</p>`;<font></font>
if(current==='achievements'){let names=[['first','🎮 Pierwszy start'],['winner','🥇 Pierwsza wygrana'],['ten','🔥 10 rozegranych gier'],['rich','🪙 1000 punktów'],['champ','🏆 25 wygranych']];$('achList').innerHTML=names.map(a=>`<div class="ach ${data.ach.includes(a[0])?'':'locked'}"><span>${a[1]}</span><b>${data.ach.includes(a[0])?'ODblokowane':'Zablokowane'}</b></div>`).join('');}<font></font>
}<font></font>
function roulette(c){let b=wager();if(!b)return;let r=Math.random(),out=r<.46?'red':r<.92?'black':'green';wheelTurn+=720+Math.random()*360;let w=$('wheel');w.style.transform=`rotate(${wheelTurn}deg)`;setTimeout(()=>{if(out===c){let mult=c==='green'?12:2;finish(b,true,b*(mult-1),'Wypadło '+(out==='red'?'🔴 czerwone':out==='black'?'⚫ czarne':'🟢 zielone')+'!');}else finish(b,false,0,'Wypadło '+out+' — tym razem nie!');},1900);}<font></font>
function slots(){let b=wager();if(!b)return;let s=['🍒','⭐','🍋','💎','🔔'];let a=[0,1,2].map(()=>s[Math.floor(Math.random()*s.length)]);['s1','s2','s3'].forEach((id,i)=>$(id).textContent=a[i]);let n=a.every(x=>x===a[0])?5:(new Set(a).size===2?2:0);if(n)finish(b,true,b*(n-1),'Wygrana slotów!');else finish(b,false,0,'Brak trafienia.');}<font></font>
function penalty(x){let b=wager();if(!b)return;let g=Math.floor(Math.random()*3);$('ball').textContent='⚽';if(x!==g)finish(b,true,b,'GOOOL!');else finish(b,false,0,'Bramkarz obronił!');}<font></font>
function coin(x){let b=wager();if(!b)return;$('coin').textContent='🪙';let r=Math.random()<.5?'orzeł':'reszka';setTimeout(()=>{if(x===r)finish(b,true,b,'Wypadł '+r+'!');else finish(b,false,0,'Wypadła '+r+'.');},450);}<font></font>
function dice(x){let b=wager();if(!b)return;let a=1+Math.floor(Math.random()*6),c=1+Math.floor(Math.random()*6),s=a+c;$('dice').textContent=`${a} + ${c} = ${s}`;if(s===7){data.played++;say('Remis — stawka wraca.');save();}else if((x==='high'&&s>7)||(x==='low'&&s<7))finish(b,true,b,'Dobry rzut!');else finish(b,false,0,'Nie tym razem.');}<font></font>
function guess(){let b=wager();if(!b)return;let n=Number($('guessNum').value);if(!Number.isInteger(n)||n<1||n>5){say('Wybierz liczbę 1–5.');return;}let r=1+Math.floor(Math.random()*5);if(n===r)finish(b,true,b*3,'Trafiono '+r+'!');else finish(b,false,0,'Wylosowano '+r+'.');}<font></font>
function doubleGame(x){let b=wager();if(!b)return;let r=Math.random()<.5?'red':'black';$('double').textContent=r==='red'?'🔴':'⚫';if(x===r)finish(b,true,b,'Trafiony kolor!');else finish(b,false,0,'Wypadł inny kolor.');}<font></font>
function adminAdd(){if($('adminCode').value!=='kupa5567'){say('Nieprawidłowy kod.','lose');return;}let n=Number($('adminAmount').value);if(!Number.isSafeInteger(n)||n<1||n>100000000){say('Wpisz liczbę od 1 do 100 000 000.');return;}data.balance+=n;save();say('Dodano '+n.toLocaleString('pl-PL')+' punktów!','win');}<font></font>
document.querySelectorAll('.game').forEach(b=>b.addEventListener('click',()=>{current=b.dataset.game;render();}));<font></font>
save();render();<font></font>
if('serviceWorker' in navigator && location.protocol.startsWith('http'))navigator.serviceWorker.register('./sw.js').catch(()=>{});<font></font>
</script><font></font>
</body></html>
