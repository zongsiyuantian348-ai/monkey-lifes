<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>猿の人生シミュレーション</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:#172b22;color:#f5f3e8;font-family:system-ui,-apple-system,sans-serif}
main{max-width:680px;margin:auto;padding:12px}
header{background:#294a36;text-align:center;padding:17px;border-radius:17px}
h1{font-size:25px;margin:5px}
.sub{font-size:12px;color:#c9d8c6}
.panel{background:#263d30;padding:15px;border-radius:15px;margin-top:12px}
h2{font-size:17px;margin:0 0 12px}
button{border:0;border-radius:10px;padding:12px;background:#dcebd5;color:#203b29;font-weight:bold;font-size:14px;cursor:pointer;touch-action:manipulation}
button:disabled{opacity:.4;cursor:not-allowed}
button:active:not(:disabled){transform:scale(.97)}
.primary{background:#e6c16c}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.stat{background:#344c3b;padding:9px;border-radius:10px;font-size:13px}
.statline{display:flex;justify-content:space-between}
.bar{height:7px;background:#536658;border-radius:9px;margin-top:6px;overflow:hidden}
.fill{height:100%;background:#8fbd83;transition:width .3s}
.fill.low{background:#d77b63}
.scene{height:210px;position:relative;overflow:hidden;border-radius:17px;margin-top:12px;background:linear-gradient(#9bb8a1 0%,#668d70 60%,#345b3b 60%)}
.sun{position:absolute;right:35px;top:23px;width:43px;height:43px;border-radius:50%;background:#f8d88a;animation:pulse 3s infinite alternate}
.cloud{position:absolute;top:35px;left:-100px;font-size:38px;animation:cloud 18s linear infinite}
.tree{position:absolute;bottom:0;font-size:90px;transform-origin:bottom;animation:sway 4s infinite alternate}
.t1{left:-8px}.t2{right:-5px}
.ground{position:absolute;bottom:0;width:100%;height:25px;background:#31523a}
.monkey{position:absolute;z-index:2;bottom:22px;left:42%;font-size:74px;animation:idle 1.5s infinite}
.monkey.walk{animation:walk .4s infinite alternate}
.monkey.jump{animation:jump .6s}
.weather{position:absolute;inset:0;pointer-events:none}
.weather.rain{background:repeating-linear-gradient(105deg,transparent 0 15px,#d9efff66 16px 18px,transparent 19px 29px);animation:rain .35s linear infinite}
.weather.dark{background:#15251d88}
@keyframes idle{50%{transform:translateY(-7px) rotate(3deg)}}
@keyframes walk{to{transform:translateX(8px) rotate(9deg)}}
@keyframes jump{50%{transform:translateY(-65px) rotate(15deg)}}
@keyframes sway{to{transform:rotate(3deg)}}
@keyframes cloud{to{left:110%}}
@keyframes pulse{to{transform:scale(1.12)}}
@keyframes rain{to{background-position:0 30px}}
.event{background:#4a4932;border:1px solid #88804e;padding:13px;border-radius:12px;margin-top:12px}
.event h3{margin:0 0 8px;font-size:16px}
.event p{font-size:14px;line-height:1.6;margin:0 0 8px}
.choice{display:block;width:100%;text-align:left;margin-top:8px;background:#f5f0dc}
.log{max-height:170px;overflow:auto;font-size:12px}
.log div{padding:7px;border-bottom:1px solid #49604f}
.money{font-size:23px;color:#f3d17e;font-weight:bold}
.moneyrow{display:flex;justify-content:space-between;margin:7px 0;font-size:14px}
.progress{height:7px;background:#42594a;border-radius:9px;margin:10px 0;overflow:hidden}
.progress div{height:100%;background:#e8c46f;transition:width .3s}
#result{display:none;background:#f1e8d0;color:#253b2b;border-radius:15px;padding:20px;margin-top:12px;text-align:center}
#resultText{white-space:pre-line;line-height:1.8;font-size:14px}
#start{background:#f1e8d0;color:#263b2c;padding:18px;border-radius:16px;margin-top:12px;text-align:center}
#start button{margin:5px 0;width:100%}
.roulette-box{background:#fffaf0;border:2px solid #c8b88a;border-radius:12px;padding:14px;margin:10px 0}
input{width:100%;padding:10px;border-radius:8px;border:1px solid #8fa394;font-size:15px;margin-bottom:10px}
</style>
</head>
<body>
<main>
<header>
  <div>WILD LIFE SIMULATION</div>
  <h1>🐒 猿の人生</h1>
  <div class="sub">森で生き、働き、稼ぎ、自分だけの一生を作ろう</div>
</header>

<section id="start">
  <h2>🐒 運命の転生ルーレット</h2>
  <input type="text" id="nameInput" placeholder="名前を入力（空欄ならコタロウ）" maxlength="10">
  <div class="roulette-box">
    <div id="rouletteStatus" style="font-size:12px;color:#6c7a6e;margin-bottom:4px">🎰 あなたの猿種を抽選中...</div>
    <div id="speciesDisplay" style="font-size:24px;font-weight:bold;margin:6px 0">🐒 ???</div>
    <p id="speciesDescription" style="font-size:13px;min-height:38px;margin:4px 0 0">運命のルーレットが回転しています！</p>
  </div>
  <button class="primary" id="startButton" type="button" disabled>決定中...</button>
  <button id="rerollBtn" type="button" style="display:none;background:#e2e6df">🔄 もう一回ルーレットを回す</button>
</section>

<div id="game" style="display:none">
  <div class="scene">
    <div class="sun"></div><div class="cloud">☁️</div>
    <div class="tree t1">🌳</div><div class="tree t2">🌲</div>
    <div class="ground"></div>
    <div class="monkey" id="monkey">🐒</div>
    <div class="weather" id="weather"></div>
  </div>

  <section class="panel">
    <div style="display:flex;justify-content:space-between;gap:8px">
      <b id="name">コタロウ</b><span id="age">0歳</span>
    </div>
    <div class="sub" id="speciesName"></div>
    <div style="display:flex;justify-content:space-between;margin-top:8px">
      <span id="season">春</span><b id="turn">1 / 20ターン</b>
    </div>
    <div class="progress"><div id="progress" style="width:5%"></div></div>
  </section>

  <section class="panel">
    <h2>🍌 バナナ経済</h2>
    <div class="money" id="money">🍌 20 バナナ</div>
    <div class="moneyrow"><span>今年の年収</span><b id="salary">0 バナナ</b></div>
    <div class="moneyrow"><span>今年の支出</span><b id="expenses">0 バナナ</b></div>
    <div class="moneyrow"><span>生涯収入</span><b id="lifetime">0 バナナ</b></div>
    <div class="moneyrow"><span>職業・役割</span><b id="job">見習い</b></div>
    <div class="moneyrow"><span>群れでの地位</span><b id="rank">一員</b></div>
    <div class="sub">年収は現在の役割で1年間に稼ぐ想定額。所持金とは別だよ。</div>
  </section>

  <section class="panel">
    <h2>現在の能力</h2>
    <div class="stats" id="stats"></div>
  </section>

  <section class="panel">
    <h2>どう生きる？</h2>
    <div class="actions" id="actionButtons">
      <button type="button" data-act="food">🍎 食料を探す</button>
      <button type="button" data-act="work">🍌 仕事をする</button>
      <button type="button" data-act="help">🤝 仲間を手伝う</button>
      <button type="button" data-act="explore">🌳 探検する</button>
      <button type="button" data-act="train">💪 鍛える</button>
      <button type="button" data-act="rest">💤 休む</button>
      <button type="button" data-act="watch">👀 警戒する</button>
      <button type="button" data-act="social">🐒 仲間と過ごす</button>
    </div>
    <div id="event"></div>
  </section>

  <section class="panel">
    <h2>人生の記録</h2>
    <div class="log" id="log"></div>
  </section>
</div>

<div id="result">
  <h2 id="ending">人生の終わり</h2>
  <p id="resultText"></p>
  <button class="primary" id="shareBtn" type="button" style="width:100%;margin-bottom:8px">📋 結果をコピーしてLINEに貼る</button>
  <button id="reloadBtn" type="button" style="width:100%">もう一度生きる</button>
</div>
</main>

<script>
const $=id=>document.getElementById(id);
const MAX_TURN=20;
const seasons=["春","夏","秋","冬"];
const species=[
  {name:"ニホンザル",emoji:"🐒",desc:"寒さにも比較的強い。仲間との協力が得意。",stats:{health:5,social:8,skill:0,wisdom:2},job:"採食係"},
  {name:"チンパンジー",emoji:"🐵",desc:"知恵と器用さに優れる。道具を使う能力が高い。",stats:{health:0,social:3,skill:8,wisdom:10},job:"道具係"},
  {name:"ボノボ",emoji:"🐵",desc:"仲間との関係を築くのが得意。",stats:{health:0,social:12,skill:2,wisdom:5},job:"交流係"},
  {name:"マンドリル",emoji:"🙉",desc:"体力に恵まれ、存在感がある。",stats:{health:12,social:0,skill:5,wisdom:0},job:"警備係"},
  {name:"クモザル",emoji:"🐒",desc:"木の上での移動が得意。器用さが高い。",stats:{health:0,social:2,skill:12,wisdom:3},job:"探索係"},
  {name:"テングザル",emoji:"🐒",desc:"泳ぎや移動に特徴がある。環境への適応が得意。",stats:{health:5,social:3,skill:5,wisdom:4},job:"水辺係"},
  {name:"アカゲザル",emoji:"🐒",desc:"環境への適応力が高い。学習と探索が得意。",stats:{health:3,social:3,skill:3,wisdom:8},job:"学習係"}
];
let chosen=null,g=null,waiting=false,current=[];

function startRoulette(){
  $("startButton").disabled=true;
  $("startButton").textContent="抽選中...";
  $("rerollBtn").style.display="none";
  $("rouletteStatus").textContent="🎰 あなたの猿種を抽選中...";
  $("speciesDescription").textContent="運命のルーレットが回転しています！";

  let count=0;
  let idx=Math.floor(Math.random()*species.length);
  const maxSteps=22;

  function spin(){
    idx=(idx+1)%species.length;
    const item=species[idx];
    $("speciesDisplay").textContent=item.emoji+" "+item.name;
    count++;
    if(count<maxSteps){
      setTimeout(spin, 55 + count*10);
    }else{
      chosen=item;
      $("rouletteStatus").textContent="✨ 決定しました！";
      $("speciesDescription").textContent=chosen.desc;
      $("startButton").disabled=false;
      $("startButton").textContent="この猿で人生を始める ▶";
      $("rerollBtn").style.display="block";
    }
  }
  spin();
}

function startGame(){
  if(!chosen)return;
  const inputName=$("nameInput").value.trim();
  g={
    name:inputName||"コタロウ",age:0,turn:1,season:0,
    health:90+chosen.stats.health,energy:80,hunger:75,
    social:50+chosen.stats.social,wisdom:10+chosen.stats.wisdom,
    skill:10+chosen.stats.skill,
    money:20,income:0,lifetime:0,expenses:0,
    baseJob:chosen.job,rank:0,alive:true
  };
  $("start").style.display="none";
  $("game").style.display="block";
  log("森の中で生まれた。母ザルと群れに守られている。");
  render();
}

const statNames={health:"健康",energy:"体力",hunger:"満腹度",social:"仲間との信頼",wisdom:"知恵",skill:"器用さ"};
function clamp(x){return Math.max(0,Math.min(100,Math.round(x)))}
function rand(a,b){return Math.floor(Math.random()*(b-a+1))+a}
function annualSalary(){return 20+g.rank*30+Math.floor(g.wisdom/10)*5+Math.floor(g.skill/10)*5;}
function rankName(){return ["一員","頼られる仲間","熟練者","群れの中心","リーダー"].at(g.rank);}
function jobTitle(){
  if(g.rank===0)return "見習い"+g.baseJob;
