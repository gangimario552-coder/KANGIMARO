<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090b12">
<title>VOIDCTRL — Control Center v0.4.1</title>
<style>
:root{--bg:#090b12;--panel:#111522;--panel2:#171d2d;--line:#252d40;--text:#edf1ff;--muted:#8993ad;--violet:#8b6cff;--cyan:#55d8e8;--green:#58dfaa;--red:#ff6e86}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 18% 0%,#242044 0,transparent 38%),radial-gradient(ellipse at 100% 25%,#102b3a 0,transparent 32%),var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,"Segoe UI",sans-serif;min-height:100vh}
button,input{font:inherit}button{cursor:pointer;border:0;color:inherit}.shell{max-width:1180px;margin:auto;padding:24px}.top{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:26px}.brand{display:flex;align-items:center;gap:12px}.mark{width:42px;height:42px;border-radius:14px;background:linear-gradient(135deg,var(--violet),var(--cyan));display:grid;place-items:center;color:#080b14;font-weight:1000;box-shadow:0 0 30px #8b6cff55}.brand h1{font-size:18px;letter-spacing:.16em;margin:0}.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:.22em}.topright{display:flex;align-items:center;gap:10px}.pill{border:1px solid var(--line);border-radius:999px;padding:8px 12px;color:var(--muted);font-size:12px;background:#101522bb}.dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--green);margin-right:7px;box-shadow:0 0 10px var(--green)}
.layout{display:grid;grid-template-columns: minmax(0,1.5fr) minmax(280px,.8fr);gap:18px}.card{background:linear-gradient(145deg,#151b2aee,#0f1420ee);border:1px solid var(--line);border-radius:20px;padding:22px;box-shadow:0 18px 50px #0004;animation:rise .65s both;backdrop-filter:blur(12px)}.card:nth-child(2){animation-delay:.08s}.card:nth-child(3){animation-delay:.16s}.card:nth-child(4){animation-delay:.22s}.wide{grid-column:1/-1}@keyframes rise{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}.eyebrow{font-size:10px;letter-spacing:.2em;color:var(--cyan);font-weight:800}.title{font-size:22px;margin:6px 0 5px}.sub{color:var(--muted);font-size:13px;margin:0}.authbox{display:grid;grid-template-columns:54px minmax(0,1fr);grid-template-rows:auto auto;align-items:center;gap:14px 16px;margin-top:22px;padding:16px;border:1px solid var(--line);border-radius:16px;background:#0b101b}.avatar{width:54px;height:54px;border-radius:50%;background:linear-gradient(135deg,#343d5a,#171d2d);display:grid;place-items:center;font-size:22px;overflow:hidden;flex-shrink:0}.avatar img{width:100%;height:100%;object-fit:cover}.usercopy{min-width:0}.username{font-weight:800;overflow-wrap:anywhere;word-break:break-word}.userhint{font-size:12px;color:var(--muted);overflow-wrap:anywhere;word-break:break-word;line-height:1.5}.authbox .avatar{grid-column:auto;grid-row:auto}.authbox #loginBtn,.authbox #logoutBtn{grid-column:auto;grid-row:auto;width:auto;min-width:0;white-space:normal}.primary{background:linear-gradient(100deg,var(--violet),#5c9dff);padding:12px 17px;border-radius:12px;font-weight:800;box-shadow:0 8px 24px #735dff33;transition:.2s}.primary:hover{transform:translateY(-2px);filter:brightness(1.12)}.ghost{background:#1b2334;border:1px solid var(--line);padding:10px 14px;border-radius:11px;color:#cbd3e9}.ghost:hover{border-color:#63739a}.danger{color:#ff9bab}.status{margin-top:14px;color:var(--muted);font-size:12px;min-height:20px}.status.error{color:var(--red)}.status.ok{color:var(--green)}.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:20px}.stat{padding:15px;border-radius:14px;background:#0b101b;border:1px solid var(--line)}.stat b{display:block;font-size:22px}.stat span{color:var(--muted);font-size:11px}.list{display:grid;gap:10px;margin-top:17px}.row{display:flex;justify-content:space-between;gap:12px;padding:12px 13px;border:1px solid var(--line);border-radius:12px;background:#0c111d;font-size:13px}.tag{font-size:10px;color:var(--cyan);border:1px solid #2a5362;padding:3px 8px;border-radius:99px;white-space:nowrap}.terminal{background:#080c14;border:1px solid #273047;border-radius:14px;overflow:hidden;margin-top:16px}.termhead{padding:10px 13px;border-bottom:1px solid #222b3e;color:var(--muted);font-size:11px;display:flex;justify-content:space-between}.output{padding:14px;min-height:120px;max-height:220px;overflow:auto;font:12px/1.8 ui-monospace,monospace;color:#aebbd7}.output .good{color:var(--green)}.output .warn{color:#ffc66d}.command{display:flex;border-top:1px solid #222b3e}.command span{padding:12px;color:var(--cyan);font-family:monospace}.command input{min-width:0;flex:1;background:transparent;border:0;outline:0;color:var(--text);padding:12px 8px}.command button{background:#202941;padding:0 17px;color:#dce5ff}.note{font-size:12px;color:var(--muted);line-height:1.7;margin-top:13px}.server-toolbar{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:18px 0 12px}.guild-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:10px}.guild-card{display:flex;align-items:center;gap:12px;padding:12px;background:#0b101b;border:1px solid var(--line);border-radius:14px;text-align:left;min-width:0;transition:.18s}.guild-card:hover{border-color:#6572a0;transform:translateY(-2px)}.guild-card.selected{border-color:var(--cyan);box-shadow:0 0 0 1px #55d8e855,0 0 22px #55d8e81a}.guild-icon{width:42px;height:42px;border-radius:13px;flex-shrink:0;display:grid;place-items:center;background:linear-gradient(135deg,#333b59,#1b2336);font-weight:800;overflow:hidden}.guild-icon img{width:100%;height:100%;object-fit:cover}.guild-meta{min-width:0;flex:1}.guild-name{font-weight:750;font-size:13px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.guild-sub{font-size:10px;color:var(--muted);margin-top:3px}.empty{grid-column:1/-1;border:1px dashed #34405a;border-radius:14px;padding:22px;text-align:center;color:var(--muted);font-size:13px}.footer{text-align:center;color:#66718b;font-size:11px;padding:24px 0 8px}.hide{display:none!important}
@media(max-width:760px){.shell{padding:15px}.layout{grid-template-columns:1fr}.wide{grid-column:auto}.top{align-items:flex-start}.topright{flex-direction:column;align-items:flex-end}.card{padding:18px}.authbox{gap:12px;padding:13px}.authbox #loginBtn,.authbox #logoutBtn{font-size:13px;padding:11px 8px}.title{font-size:20px}}
@media(max-width:420px){.authbox{grid-template-columns:46px minmax(0,1fr);gap:10px}.authbox .avatar{width:46px;height:46px}.authbox #loginBtn,.authbox #logoutBtn{font-size:12px;padding:10px 6px}.userhint{font-size:11px}}\n 
.authbox{display:flex;flex-direction:column;align-items:stretch;gap:15px}
.profile-row{display:flex;align-items:center;gap:15px;min-width:0}
.profile-row .avatar{flex:0 0 54px}
.profile-row .usercopy{flex:1;min-width:0}
.username{font-size:15px;line-height:1.45;overflow-wrap:anywhere;word-break:normal}
.userhint{overflow-wrap:anywhere;word-break:break-word}
.auth-actions{display:flex;gap:10px;width:100%}
.auth-actions button{flex:1;min-width:0;white-space:normal;word-break:keep-all}
.server-search{width:100%;margin:0 0 13px;padding:12px 14px;border-radius:12px;border:1px solid var(--line);outline:none;background:#0b101b;color:var(--text)}
.server-search:focus{border-color:var(--cyan);box-shadow:0 0 0 3px #55d8e81c}
.server-detail{margin-top:14px;padding:15px;border:1px solid var(--line);border-radius:14px;background:#0b101b;min-height:76px}
.detail-title{font-weight:800;margin-bottom:5px}
.detail-meta{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.detail-chip{font-size:11px;color:#cbd3e9;border:1px solid #303b54;border-radius:999px;padding:5px 9px}
@media(max-width:420px){.profile-row .avatar{flex-basis:46px;width:46px;height:46px}.auth-actions button{font-size:13px;padding:11px 8px}}

/* v0.4.1 layout reset: prevent old grid rules from collapsing profile text */
.authbox{display:flex!important;flex-direction:column!important;align-items:stretch!important;width:100%;min-width:0}
.profile-row{display:grid!important;grid-template-columns:54px minmax(0,1fr)!important;align-items:center!important;column-gap:14px!important;width:100%!important;min-width:0!important}
.profile-row .avatar{grid-column:1!important;grid-row:1!important;width:54px!important;height:54px!important;min-width:54px!important}
.profile-row .usercopy{grid-column:2!important;grid-row:1!important;display:block!important;width:auto!important;min-width:0!important;max-width:100%!important}
.profile-row .username,.profile-row .userhint{display:block!important;width:auto!important;max-width:100%!important;white-space:normal!important;overflow-wrap:anywhere!important;word-break:normal!important}
.auth-actions{display:grid!important;grid-template-columns:repeat(2,minmax(0,1fr))!important;gap:10px!important;width:100%!important;min-width:0!important}
.auth-actions button{display:block!important;width:100%!important;min-width:0!important;white-space:normal!important;word-break:normal!important}
@media(max-width:420px){.profile-row{grid-template-columns:46px minmax(0,1fr)!important;column-gap:10px!important}.profile-row .avatar{width:46px!important;height:46px!important;min-width:46px!important}.auth-actions button{font-size:13px!important;padding:11px 6px!important}}
</style>
</head>
<body>
<div class="shell">
<header class="top">
 <div class="brand"><div class="mark">V</div><div><h1>VOIDCTRL</h1><small>PERSONAL CONTROL CENTER</small></div></div>
 <div class="topright"><div class="pill"><i class="dot"></i>FRONTEND ONLINE</div><div class="pill">BUILD 0.4.1</div></div>
</header>
<main class="layout">
<section class="card">
 <div class="eyebrow">ACCOUNT / AUTHENTICATION</div><h2 class="title">Discord Connection</h2><p class="sub">Discordアカウントを安全に接続して、プロフィールを表示します。</p>
 <div class="authbox">
  <div class="profile-row">
   <div class="avatar" id="avatar">V</div>
   <div class="usercopy"><div class="username" id="username">未接続</div><div class="userhint" id="userhint">Discordアカウントが接続されていません</div></div>
  </div>
  <div class="auth-actions">
   <button class="primary" id="loginBtn">権限を更新</button>
   <button class="ghost hide" id="logoutBtn">ログアウト</button>
  </div>
 </div>
 <div class="status" id="authStatus">接続すると、Discordのユーザー名とアイコンがここに表示されます。</div>
 <div class="note">取得する権限：<b>identify / guilds</b>（基本プロフィールと参加サーバーの基本情報）。パスワードやClient Secretを入力する必要はありません。</div>
</section>
<section class="card">
 <div class="eyebrow">SYSTEM OVERVIEW</div><h2 class="title">Control Status</h2><p class="sub">現在の接続状態</p>
 <div class="stats"><div class="stat"><b id="connectionStat">OFFLINE</b><span>DISCORD AUTH</span></div><div class="stat"><b>READY</b><span>VOIDCTRL CORE</span></div></div>
 <div class="list"><div class="row"><span>OAuth2</span><span class="tag">PKCE / S256</span></div><div class="row"><span>Scopes</span><span class="tag">IDENTIFY + GUILDS</span></div><div class="row"><span>Server data</span><span class="tag">READ ONLY</span></div></div>
</section>
<section class="card wide">
 <div class="eyebrow">DISCORD / YOUR SERVERS</div><h2 class="title">Server Browser</h2>
 <p class="sub">あなたが参加しているサーバーの基本情報を表示します。サーバーを選択すると現在の選択状態に反映されます。</p>
 <div class="server-toolbar"><span class="sub" id="guildCount">未取得</span><button class="ghost" id="refreshGuilds">一覧を更新</button></div>
 <input class="server-search" id="serverSearch" type="search" placeholder="サーバー名で検索…" autocomplete="off">
 <div class="guild-grid" id="guildGrid"><div class="empty">Discordに接続して「権限を更新」を押してください。</div></div>
 <div class="server-detail" id="serverDetail"><div class="detail-title">サーバー未選択</div><div class="sub">一覧からサーバーを選択すると詳細が表示されます。</div></div>
 <div class="status" id="guildStatus"></div>
 <div class="note">この一覧は表示・選択用です。ここからサーバー内のメッセージを読み取ったり、通常アカウントを自動操作したりはしません。</div>
</section>
<section class="card wide">
 <div class="eyebrow">COMMAND CONSOLE</div><h2 class="title">Terminal</h2><p class="sub">コマンドを入力してVOIDCTRLの状態を確認できます。</p>
 <div class="terminal"><div class="termhead"><span>VOIDCTRL TERMINAL</span><span>LOCAL SESSION</span></div><div class="output" id="output"><div><span class="good">[SYSTEM]</span> VOIDCTRL initialized.</div><div>[INFO] Type <b>/help</b> to view available commands.</div></div><form class="command" id="commandForm"><span>›</span><input id="commandInput" autocomplete="off" placeholder="コマンドを入力…"><button>実行</button></form></div>
 <p class="note">現在はログインとプロフィール表示の土台です。Discordの通常アカウントを自動操作する機能は含まれていません。</p>
</section>
<section class="card wide">
 <div class="eyebrow">NEXT MODULES</div><h2 class="title">Development Pipeline</h2><div class="list">
  <div class="row"><span>01 — Discord OAuth2 login</span><span class="tag">THIS BUILD</span></div>
  <div class="row"><span>02 — Profile display</span><span class="tag">THIS BUILD</span></div>
  <div class="row"><span>03 — Server list via authorized API scope</span><span class="tag">PLANNED</span></div>
  <div class="row"><span>04 — Further API features</span><span class="tag">REVIEW REQUIRED</span></div>
 </div>
</section>
</main><footer class="footer">VOIDCTRL © 2026 · BUILT FOR PERSONAL PROJECTS</footer>
</div>
<script>
const CLIENT_ID = "1578989202706534490";
const REDIRECT_URI = "https://gangimario552-coder.github.io/KANGIMARO/";
const API = "https://discord.com/api/v10";
const OAUTH_SCOPES = "identify guilds";
let guilds = [];
let selectedGuild = null;
const $ = id => document.getElementById(id);
let accessToken = sessionStorage.getItem("voidctrl_access_token") || "";

function setStatus(message, type="") { $("authStatus").textContent=message; $("authStatus").className="status "+type; }
function log(message, cls="") { const d=document.createElement("div"); if(cls){const s=document.createElement("span");s.className=cls;s.textContent="[SYSTEM] ";d.append(s);} d.append(document.createTextNode(message));$("output").append(d);$("output").scrollTop=$("output").scrollHeight; }
function b64url(bytes){return btoa(String.fromCharCode(...new Uint8Array(bytes))).replace(/\+/g,"-").replace(/\//g,"_").replace(/=+$/,"");}
function randomString(n=64){const a=new Uint8Array(n);crypto.getRandomValues(a);return b64url(a);}
async function sha256(s){return await crypto.subtle.digest("SHA-256",new TextEncoder().encode(s));}
async function startLogin(){
 try{
  setStatus("Discordの認証画面へ移動しています…");
  if(!crypto.subtle) throw new Error("安全な接続（HTTPS）が必要です。GitHub PagesのURLから開いてください。");
  const verifier=randomString(64), state=randomString(24), challenge=b64url(await sha256(verifier));
  sessionStorage.setItem("voidctrl_pkce_verifier",verifier);
  sessionStorage.setItem("voidctrl_oauth_state",state);
  const u=new URL("https://discord.com/oauth2/authorize");
  u.search=new URLSearchParams({client_id:CLIENT_ID,response_type:"code",redirect_uri:REDIRECT_URI,scope:OAUTH_SCOPES,state,code_challenge:challenge,prompt:"consent",code_challenge_method:"S256"});
  location.href=u.toString();
 }catch(e){setStatus(e.message,"error");}
}
async function handleCallback(){
 const q=new URLSearchParams(location.search), code=q.get("code"), returnedState=q.get("state"), err=q.get("error");
 if(err){setStatus("Discordログインがキャンセルされたか、承認されませんでした。","error");history.replaceState({},document.title,REDIRECT_URI);return;}
 if(!code)return;
 const savedState=sessionStorage.getItem("voidctrl_oauth_state"), verifier=sessionStorage.getItem("voidctrl_pkce_verifier");
 history.replaceState({},document.title,REDIRECT_URI);
 if(!savedState||!returnedState||savedState!==returnedState){setStatus("認証確認に失敗しました。最初から接続し直してください。","error");return;}
 if(!verifier){setStatus("認証情報が見つかりません。もう一度接続してください。","error");return;}
 try{
  setStatus("Discordと接続しています…");
  const body=new URLSearchParams({client_id:CLIENT_ID,grant_type:"authorization_code",code,redirect_uri:REDIRECT_URI,code_verifier:verifier});
  const response=await fetch("https://discord.com/api/oauth2/token",{method:"POST",headers:{"Content-Type":"application/x-www-form-urlencoded"},body});
  const tokenData=await response.json();
  if(!response.ok)throw new Error(tokenData.error_description||tokenData.error||"トークン取得に失敗しました。");
  accessToken=tokenData.access_token;
  sessionStorage.setItem("voidctrl_access_token",accessToken);
  sessionStorage.removeItem("voidctrl_pkce_verifier");sessionStorage.removeItem("voidctrl_oauth_state");
  await loadProfile();
  await loadGuilds();
 }catch(e){setStatus("接続できませんでした: "+e.message,"error");log("OAuth error: "+e.message,"warn");}
}
async function loadProfile(){
 if(!accessToken)return;
 try{
  const r=await fetch(API+"/users/@me",{headers:{Authorization:"Bearer "+accessToken}});
  const user=await r.json();
  if(!r.ok)throw new Error(user.message||"プロフィールを取得できませんでした。");
  $("username").textContent=user.username||"Discordユーザー";
  $("userhint").textContent="@"+user.username+" · ID "+user.id;
  $("avatar").innerHTML="";
  if(user.avatar){const img=document.createElement("img");img.alt="Discord avatar";img.src=`https://cdn.discordapp.com/avatars/${user.id}/${user.avatar}.png?size=128`;$("avatar").append(img);}
  else $("avatar").textContent=(user.username||"D").slice(0,1).toUpperCase();
  $("loginBtn").classList.remove("hide");$("loginBtn").textContent="権限を更新";$("logoutBtn").classList.remove("hide");
  $("connectionStat").textContent="ONLINE";setStatus("Discordアカウントに接続しました。プロフィールを取得できました。","ok");
  log("Discord profile connected: @"+user.username,"good");
 }catch(e){sessionStorage.removeItem("voidctrl_access_token");accessToken="";$("connectionStat").textContent="OFFLINE";setStatus("プロフィール取得に失敗しました。再接続してください。","error");}
}
async function loadGuilds(){
 if(!accessToken){$("guildCount").textContent="未接続";return;}
 $("guildStatus").textContent="サーバー一覧を取得しています…";
 try{
  const r=await fetch(API+"/users/@me/guilds?limit=200",{headers:{Authorization:"Bearer "+accessToken}});
  const data=await r.json();
  if(!r.ok)throw new Error(data.message||"サーバー一覧を取得できませんでした。");
  guilds=Array.isArray(data)?data:[];
  if(selectedGuild&&!guilds.some(g=>g.id===selectedGuild.id))selectedGuild=null;
  renderGuilds();
  $("guildCount").textContent=`${guilds.length} 件のサーバー`;
  $("guildStatus").textContent=guilds.length?"サーバー一覧を取得しました。":"参加サーバーが見つかりませんでした。";
  log(`Guild list loaded: ${guilds.length} server(s).`,"good");
 }catch(e){
  $("guildStatus").textContent="取得できませんでした。権限が更新されているか確認して、再接続してください。";
  $("guildCount").textContent="取得失敗";
  log("Guild list error: "+e.message,"warn");
 }
}
function renderGuilds(){
 const grid=$("guildGrid");grid.innerHTML="";
 const query=($("serverSearch")?.value||"").trim().toLocaleLowerCase();
 const visible=guilds.filter(g=>(g.name||"").toLocaleLowerCase().includes(query));
 if(!guilds.length){const empty=document.createElement("div");empty.className="empty";empty.textContent="表示できるサーバーがありません。";grid.append(empty);renderServerDetail();return;}
 if(!visible.length){const empty=document.createElement("div");empty.className="empty";empty.textContent="一致するサーバーがありません。";grid.append(empty);renderServerDetail();return;}
 visible.forEach(g=>{
  const btn=document.createElement("button");btn.className="guild-card"+(selectedGuild?.id===g.id?" selected":"");btn.type="button";
  const icon=document.createElement("div");icon.className="guild-icon";
  if(g.icon){const img=document.createElement("img");img.alt="";img.src=`https://cdn.discordapp.com/icons/${g.id}/${g.icon}.png?size=96`;img.onerror=()=>{icon.textContent=(g.name||"?").slice(0,1);};icon.append(img);}
  else icon.textContent=(g.name||"?").slice(0,1).toUpperCase();
  const meta=document.createElement("div");meta.className="guild-meta";
  const name=document.createElement("div");name.className="guild-name";name.textContent=g.name||"名称不明";
  const sub=document.createElement("div");sub.className="guild-sub";sub.textContent=(g.owner?"オーナー":"参加メンバー")+" · ID "+g.id;
  meta.append(name,sub);btn.append(icon,meta);
  btn.addEventListener("click",()=>{selectedGuild=g;render
