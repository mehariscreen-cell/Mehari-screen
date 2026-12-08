https://github.com/mehariscreen-cell/Mehari-screen.git# Mehari-screen<!DOCTYPE html>
<html lang="am"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mehari Screen</title>
<style>
:root{--bg:#f5f6f8;--card:#fff;--tx:#1b1f24;--mu:#6b7380;--ac:#1a73e8;--rd:#d93025;--gr:#188038;--bd:#dde1e6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121417;--card:#1d2127;--tx:#eceff3;--mu:#9aa3af;--bd:#30363d;--ac:#6ea8fe}}
*{box-sizing:border-box}html,body{margin:0}body{background:var(--bg);color:var(--tx);font:16px system-ui,sans-serif;padding:12px;max-width:640px;margin:auto}
h1{font-size:20px;margin:4px 0 10px}.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:12px;margin-bottom:10px}
input,select,textarea{width:100%;padding:10px;margin:4px 0 8px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx);font:inherit}
button{padding:10px 14px;border:0;border-radius:8px;background:var(--ac);color:#fff;font:inherit;cursor:pointer}
button.s{background:var(--bd);color:var(--tx)}button.r{background:var(--rd)}button.g{background:var(--gr)}
.tabs{display:flex;gap:6px;overflow-x:auto;margin-bottom:10px}.tabs button{background:var(--card);color:var(--tx);border:1px solid var(--bd);white-space:nowrap}.tabs button.on{background:var(--ac);color:#fff}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}.row>*{flex:1}.mu{color:var(--mu);font-size:13px}.warn{border-color:var(--rd)}
.b{display:inline-block;padding:2px 8px;border-radius:99px;font-size:12px;background:var(--bd)}
.hide{display:none}.tbl{overflow-x:auto}
</style></head><body>
<div id="app"></div>
<script>
var K='mehari_v1',D;
function load(){try{D=JSON.parse(localStorage.getItem(K))}catch(e){D=null}
 if(!D)D={pw:'',items:[],notif:{}}}
function save(){try{localStorage.setItem(K,JSON.stringify(D))}catch(e){alert('ማስቀመጥ አልተቻለም')}}
load();
var tab='stock',unlocked=false,q='',sellId=null;
var $=function(s){return document.querySelector(s)};
var money=function(n){return (Math.round(n*100)/100).toLocaleString()+' ብር'};
var esc=function(s){return String(s==null?'':s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})};
function key(i){return (i.brand+'|'+i.model+'|'+i.grade).toLowerCase()}
function stockCount(k){return D.items.filter(function(i){return i.status==='stock'&&key(i)===k}).length}
function lowGroups(){var m={};D.items.forEach(function(i){var k=key(i);if(!m[k])m[k]={n:i.brand+' '+i.model+' ('+i.grade+')',c:0};});
 for(var k in m)m[k].c=stockCount(k);return Object.keys(m).filter(function(k){return m[k].c<=3}).map(function(k){return m[k]})}
function owed(i){return i.pay==='credit'?Math.max(0,i.sell-(i.paid||0)):0}
function render(){
 var a=$('#app');
 if(!unlocked){
  a.innerHTML='<h1>Mehari Screen</h1><div class="card">'+(D.pw?'<b>የይለፍ ቃል ያስገቡ</b>':'<b>አዲስ የይለፍ ቃል ይፍጠሩ</b>')+
  '<input id="pw" type="password" placeholder="የይለፍ ቃል"><button onclick="unlock()">ግባ</button></div>';return}
 var t=[['stock','ቀሪ እቃ'],['add','እቃ ጨምር'],['sold','የተሸጡ'],['miss','የሌሉ ሞዴሎች'],['cap','ካፒታል'],['out','አልቀዋል'],['rep','ሪፖርት'],['credit','ክሬዲት'],['ret','ተመላሽ'],['sup','ወደ አስመጪ'],['more','ሌላ']];
 var h='<h1>Mehari Screen</h1><div class="tabs">'+t.map(function(x){return '<button class="'+(tab===x[0]?'on':'')+'" onclick="tab=\''+x[0]+'\';render()">'+x[1]+'</button>'}).join('')+'</div>';
 var low=lowGroups().filter(function(g){return D.items.length});
 if(low.length)h+='<div class="card warn"><b>⚠ ሊያልቅ ነው (3 ወይም ከዚያ በታች)</b>'+low.map(function(g){return '<div>'+esc(g.n)+': '+g.c+' ቀርቷል</div>'}).join('')+'</div>';
 var cr=D.items.filter(function(i){return isCr(i)});
 if(cr.length)h+='<div class="card warn"><b>💳 ያልተከፈለ ክሬዲት: '+money(cr.reduce(function(s,i){return s+owed(i)},0))+'</b></div>';
 h+=views[tab]();a.innerHTML=h}
var views={
stock:function(){
 var l=D.items.filter(function(i){return i.status==='stock'&&(i.brand+' '+i.model+' '+i.mno).toLowerCase().indexOf(q.toLowerCase())>-1});
 var h='<input placeholder="ፈልግ (ብራንድ/ሞዴል)" value="'+esc(q)+'" oninput="q=this.value;render();var e=document.querySelector(\'input\');e.focus();e.setSelectionRange(q.length,q.length)">';
 var sm={},tot=0;D.items.forEach(function(i){if(i.status==='stock'){var k=key(i);sm[k]=sm[k]||{n:i.brand+' '+i.model+' ('+i.grade+')',c:0};sm[k].c++;tot++}});
 h+='<div class="card"><b>ጠቅላላ ቀሪ: '+tot+' እቃ</b>'+Object.keys(sm).map(function(k){return '<div class="row" style="margin-top:4px"><span>'+esc(sm[k].n)+'</span><b style="text-align:right;flex:0 0 auto;color:'+(sm[k].c<=3?'var(--rd)':'inherit')+'">'+sm[k].c+'</b></div>'}).join('')+'</div>';
 if(!l.length)return h+'<div class="card mu">ምንም እቃ የለም</div>';
 return h+l.map(function(i){return '<div class="card"><b>'+esc(i.brand)+' '+esc(i.model)+'</b> <span class="b">'+esc(i.grade)+'</span><div class="mu">ሞዴል ቁ: '+esc(i.mno)+' · ግዢ: '+money(i.buy)+' · '+esc(i.date)+'</div>'+
  (i.defect?'<div class="mu">ችግር: '+esc(i.defect)+'</div>':'')+'<div class="mu">ከ: '+esc(i.seller)+' '+esc(i.sphone)+'</div>'+
  (sellId===i.id?sellForm(i):'<div class="row" style="margin-top:8px"><button class="g" onclick="sellId=\''+i.id+'\';render()">ሽጥ</button><button class="r" onclick="del(\''+i.id+'\')">ሰርዝ</button></div>')+'</div>'}).join('')},
add:function(){
 var models=[],seen={};D.items.forEach(function(i){var k=key(i);if(!seen[k]){seen[k]=1;models.push(i)}});
 return '<div class="card"><b>አዲስ እቃ</b><input id="s" placeholder="🔍 ሞዴል ፈልግ (ቀድሞ የተመዘገበ ይሞላል)" oninput="sugg()"><div id="sg"></div>'+
 '<input id="brand" placeholder="ብራንድ"><input id="model" placeholder="ሞዴል"><input id="mno" placeholder="ሞዴል ቁጥር"><input id="grade" placeholder="ደረጃ (A / B / C)">'+
 '<input id="buy" type="number" placeholder="የግዢ ዋጋ"><input id="date" type="date" value="'+new Date().toISOString().slice(0,10)+'">'+
 '<input id="defect" placeholder="ችግር ያለበት (ካለ)"><input id="seller" placeholder="ከተገዛበት ሰው ስም"><input id="sphone" placeholder="ስልክ"><input id="qty" type="number" value="1" min="1" placeholder="ብዛት">'+
 '<button onclick="addItem()">አስቀምጥ</button></div>'},
sold:function(){
 var l=D.items.filter(function(i){return i.status==='sold'}).reverse();
 var profit=l.reduce(function(s,i){return s+(i.sell-i.buy)},0);
 return '<div class="card"><b>ጠቅላላ ትርፍ: '+money(profit)+'</b></div>'+l.map(function(i){return '<div class="card"><b>'+esc(i.brand)+' '+esc(i.model)+'</b> <span class="b">'+esc(i.pay)+'</span><div class="mu">ገዢ: '+esc(i.buyer)+' · '+esc(i.sdate)+'</div><div>ሽያጭ '+money(i.sell)+' · ትርፍ <b style="color:var(--gr)">'+money(i.sell-i.buy)+'</b></div>'+
  (owed(i)>0?'<div style="color:var(--rd)">ቀሪ: '+money(owed(i))+'</div><div class="row"><input id="p'+i.id+'" type="number" placeholder="የተከፈለ"><button class="g" onclick="pay(\''+i.id+'\')">ክፍያ ጨምር</button></div>':'')+
  '<button class="s" style="margin-top:6px" onclick="ret(\''+i.id+'\')">ተመላሽ አድርግ</button></div>'}).join('')||'<div class="card mu">ምንም አልተሸጠም</div>'},
credit:function(){
 var l=D.items.filter(function(i){return i.status==='sold'&&owed(i)>0});
 return l.map(function(i){return '<div class="card warn"><b>'+esc(i.buyer)+'</b> — '+esc(i.brand)+' '+esc(i.model)+'<div>ቀሪ: <b>'+money(owed(i))+'</b></div><div class="row"><input id="p'+i.id+'" type="number" placeholder="የተከፈለ"><button class="g" onclick="pay(\''+i.id+'\')">ክፍያ ጨምር</button></div></div>'}).join('')||'<div class="card mu">ክሬዲት የለም</div>'},
ret:function(){
 var l=D.items.filter(function(i){return i.returned});
 return l.map(function(i){return '<div class="card"><b>'+esc(i.brand)+' '+esc(i.model)+'</b><div class="mu">ተመላሽ ምክንያት: '+esc(i.rreason)+' · '+esc(i.rdate)+'</div><div class="mu">ሁኔታ: '+(i.status==='stock'?'ወደ ቀሪ እቃ ተመልሷል':'ተሽጧል')+'</div></div>'}).join('')||'<div class="card mu">ተመላሽ የለም</div>'},
more:function(){
 return '<div class="card"><b>ማሳወቂያ</b><div class="mu">ማሳወቂያ ለመቀበል ፍቀድ። መተግበሪያው ክፍት ሲሆን በየ 12 ሰዓት ይነግራል።</div><button onclick="askNotif()">ማሳወቂያ ፍቀድ</button></div>'+
 '<div class="card"><b>የይለፍ ቃል ቀይር</b><input id="np" type="password" placeholder="አዲስ የይለፍ ቃል"><button onclick="D.pw=$(\'#np\').value;save();alert(\'ተቀይሯል\')">ቀይር</button></div>'+
 '<div class="card"><b>ባክአፕ</b><div class="row"><button class="s" onclick="exp()">አውርድ</button><button class="s" onclick="$(\'#f\').click()">መልስ</button></div><input id="f" type="file" class="hide" onchange="imp(this)"></div>'+
 '<div class="card"><button class="s" onclick="unlocked=false;render()">ቆልፍ</button></div>'}
};
views.stock=function(){
 var sm={},tot=0,ql=q.toLowerCase();
 D.items.forEach(function(i){if(i.status==='loan')return;var k=key(i);sm[k]=sm[k]||{n:i.brand+' '+i.model+' ('+i.grade+')',c:0,first:i};if(i.status==='stock'){sm[k].c++;tot++;if(sm[k].first.status!=='stock')sm[k].first=i}});
 var ks=Object.keys(sm).filter(function(k){return (sm[k].n+' '+sm[k].first.mno).toLowerCase().indexOf(ql)>-1});
 var h='<input placeholder="ፈልግ (ብራንድ/ሞዴል)" value="'+esc(q)+'" oninput="q=this.value;render();var e=document.querySelector(\'input\');e.focus();e.setSelectionRange(q.length,q.length)">';
 h+='<div class="card"><b>ጠቅላላ ቀሪ: '+tot+' እቃ</b></div>';
 if(!ks.length)return h+'<div class="card mu">ምንም እቃ የለም</div>';
 return h+ks.map(function(k){var g=sm[k],i=g.first;return '<div class="card"><div class="row"><b>'+esc(g.n)+'</b><b style="text-align:right;flex:0 0 auto;color:'+(g.c<=3?'var(--rd)':'inherit')+'">'+g.c+'</b></div>'+(g.c===0?'<div class="mu" style="margin-top:6px">አልቋል</div><button style="margin-top:8px" onclick="prefill(\''+i.id+'\')">+ ጨምር</button>':sellId===i.id?sellForm(i):'<button class="g" style="margin-top:8px" onclick="sellId=\''+i.id+'\';render()">ሽጥ</button>')+'</div>'}).join('')};
var addKey=null,KS=[];
views.stock=function(){
 var sm={},tot=0,ql=q.toLowerCase();
 D.items.forEach(function(i){if(i.status==='loan')return;var k=key(i);if(!sm[k])sm[k]={n:i.brand+' '+i.model+' ('+i.grade+')',c:0,t:i,first:null};sm[k].t=i;if(i.status==='stock'){sm[k].c++;tot++;if(!sm[k].first)sm[k].first=i}});
 KS=Object.keys(sm).filter(function(k){return (sm[k].n+' '+sm[k].t.mno).toLowerCase().indexOf(ql)>-1});
 var h='<input placeholder="ፈልግ (ብራንድ/ሞዴል)" value="'+esc(q)+'" oninput="q=this.value;render();var e=document.querySelector(\'input\');e.focus();e.setSelectionRange(q.length,q.length)">';
 h+='<div class="card"><b>ጠቅላላ ቀሪ: '+tot+' እቃ</b></div>';
 if(!KS.length)return h+'<div class="card mu">ምንም እቃ የለም</div>';
 var card=function(k,x){var g=sm[k],f=g.first;
  var btn=(f&&sellId!==f.id?'<button class="g" onclick="sellId=\''+f.id+'\';render()">ሽጥ</button>':'')+(addKey!==k?'<button class="s" onclick="addKey=KS['+x+'];render()">+ እቃ ጨምር</button>':'')+(wrongKey!==k?'<button class="r" onclick="wrongKey=KS['+x+'];render()">🗑 ሰርዝ</button>':'');
  var form=addKey===k?'<div style="margin-top:8px"><input id="qa" type="number" min="1" value="1" placeholder="ብዛት"><input id="ba" type="number" value="'+g.t.buy+'" placeholder="የግዢ ዋጋ"><input id="sa" placeholder="ከተገዛበት ሰው ስም (ካለ)"><div class="row"><button class="g" onclick="quickAdd()">አስቀምጥ</button><button class="s" onclick="addKey=null;render()">ተው</button></div></div>':'';
  var wform=wrongKey===k?'<div style="margin-top:8px"><div class="mu">በስህተት የተመዘገበ ስንት ይሰረዝ? (ከ '+g.c+')</div><input type="number" min="1" max="'+g.c+'" value="'+Math.min(g.c,Math.max(1,parseInt(WQ)||1))+'" oninput="WQ=this.value"><div class="row"><button class="r" onclick="askDel(\'w'+x+'\')">'+(cd==='w'+x?'እርግጠኛ ነህ? ሰርዝ':'🗑 ሰርዝ')+'</button><button class="s" onclick="wrongKey=null;render()">ተው</button></div></div>':'';
  return '<div class="card'+(g.c===0?' warn':'')+'"><div class="row"><b>'+esc(g.n)+'</b><b style="text-align:right;flex:0 0 auto;color:'+(g.c<=3?'var(--rd)':'inherit')+'">'+g.c+'</b></div>'+(g.c===0?'<div class="mu">አልቀዋል</div>':'')+'<div class="row" style="margin-top:8px">'+btn+'</div>'+form+wform+(f&&sellId===f.id?sellForm(f):'')+'</div>'};
 var z=[],a=[];KS.forEach(function(k,x){(sm[k].c===0?z:a).push(card(k,x))});
 return h+(z.length?'<button class="s" style="width:100%;margin-bottom:8px" onclick="tab=\'out\';render()">አልቀዋል ('+z.length+') — ለብቻ ይመልከቱ</button>':'')+(a.length?'<div class="mu" style="margin:8px 0 4px"><b>ቀሪ ያላቸው ('+a.length+')</b></div>'+a.join(''):'')};
function quickAdd(){var t=null,k=addKey;D.items.forEach(function(i){if(key(i)===k)t=i});if(!t)return;var n=parseInt($('#qa').value)||1,b=parseFloat($('#ba').value);if(isNaN(b))return alert('የግዢ ዋጋ አስገባ');
 for(var j=0;j<n;j++)D.items.push({id:Date.now()+''+j,brand:t.brand,model:t.model,mno:t.mno,grade:t.grade,buy:b,date:new Date().toISOString().slice(0,10),defect:'',seller:$('#sa').value.trim(),sphone:'',status:'stock'});
 save();addKey=null;render()}
function sellForm(i){return '<div style="margin-top:8px"><input id="buyer" placeholder="የገዢ ስም"><input id="sell" type="number" placeholder="የሚሸጥበት ዋጋ"><select id="pay" onchange="$(\'#pd\').classList.toggle(\'hide\',this.value!==\'credit\')"><option value="cash">ካሽ</option><option value="transfer">ትራንስፈር</option><option value="credit">ክሬዲት</option></select><input id="pd" class="hide" type="number" placeholder="አሁን የተከፈለ (ካለ)"><div class="row"><button class="g" onclick="doSell(\''+i.id+'\')">ሽያጭ አረጋግጥ</button><button class="s" onclick="sellId=null;render()">ተው</button></div></div>'}
function unlock(){var v=$('#pw').value;if(!D.pw){if(!v)return alert('የይለፍ ቃል ያስገቡ');D.pw=v;save()}
 if(v!==D.pw)return alert('የይለፍ ቃል ልክ አይደለም');unlocked=true;render();checkNotifs()}
function addItem(){var g=function(x){return $('#'+x).value.trim()},n=parseInt(g('qty'))||1,b=parseFloat(g('buy'));
 if(!g('brand')||!g('model')||isNaN(b))return alert('ብራንድ፣ ሞዴል እና የግዢ ዋጋ ያስፈልጋሉ');
 for(var j=0;j<n;j++)D.items.push({id:Date.now()+''+j,brand:g('brand'),model:g('model'),mno:g('mno'),grade:g('grade')||'-',buy:b,date:g('date'),defect:g('defect'),seller:g('seller'),sphone:g('sphone'),status:g('defect')?'supplier':'stock',sreason:g('defect'),sdate2:g('defect')?new Date().toLocaleDateString():''});
 save();tab=g('defect')?'sup':'stock';render()}
function sugg(){var v=$('#s').value.toLowerCase(),seen={},h='';if(!v){$('#sg').innerHTML='';return}
 D.items.forEach(function(i){if(i.status==='loan')return;var k=key(i);if(seen[k])return;seen[k]=1;if((i.brand+' '+i.model+' '+i.mno).toLowerCase().indexOf(v)>-1)h+='<button class="s" style="margin:2px" onclick="fill(\''+i.id+'\')">'+esc(i.brand+' '+i.model)+'</button>'});
 $('#sg').innerHTML=h}
function fill(id){var i=D.items.filter(function(x){return x.id===id})[0];['brand','model','mno','grade'].forEach(function(f){$('#'+f).value=i[f]});$('#buy').value=i.buy;$('#sg').innerHTML=''}
function prefill(id){tab='add';render();fill(id);window.scrollTo(0,0)}
function doSell(id){var i=D.items.filter(function(x){return x.id===id})[0],s=parseFloat($('#sell').value),p=$('#pay').value;
 if(!$('#buyer').value.trim()||isNaN(s))return alert('የገዢ ስም እና ዋጋ ያስገቡ');
 i.buyer=$('#buyer').value.trim();i.sell=s;i.pay=p;i.paid=p==='credit'?(parseFloat($('#pd').value)||0):s;i.sdate=new Date().toLocaleDateString();i.sdi=dkey(new Date());i.status='sold';i.lastCr=Date.now();
 save();sellId=null;notify('ተሸጠ ✅',i.brand+' '+i.model+' → '+i.buyer+' ('+money(s)+')');
 if(stockCount(key(i))<=3)notify('ሊያልቅ ነው ⚠',i.brand+' '+i.model+': '+stockCount(key(i))+' ቀርቷል');render()}
function pay(id){var i=D.items.filter(function(x){return x.id===id})[0],v=parseFloat($('#p'+id).value);if(isNaN(v)||v<=0)return;i.paid=(i.paid||0)+v;save();render()}
function ret(id){var r=prompt('የመመለስ ምክንያት?');if(r===null)return;var i=D.items.filter(function(x){return x.id===id})[0];
 i.returned=true;i.rreason=r;i.rdate=new Date().toLocaleDateString();i.status='stock';delete i.sell;delete i.buyer;delete i.pay;delete i.paid;save();tab='ret';render()}
function del(id){if(confirm('ይሰረዝ?')){D.items=D.items.filter(function(x){return x.id!==id});save();render()}}
function askNotif(){if(!('Notification' in window))return alert('ይህ አሳሽ ማሳወቂያ አይደግፍም');Notification.requestPermission().then(function(){alert('ተፈቅዷል')})}
function notify(t,b){try{if('Notification' in window&&Notification.permission==='granted')new Notification(t,{body:b})}catch(e){}}
function checkNotifs(){if(!unlocked)return;var now=Date.now(),H=12*3600e3;
 D.items.forEach(function(i){if(i.status==='sold'&&owed(i)>0&&now-(i.lastCr||0)>=H){i.lastCr=now;notify('ክሬዲት ቀሪ 💳',i.buyer+': '+money(owed(i)))}});
 var lg=lowGroups();if(lg.length&&now-(D.notif.low||0)>=H){D.notif.low=now;notify('ሊያልቅ ነው ⚠',lg.map(function(g){return g.n+' ('+g.c+')'}).join(', '))}
 save()}
var CK=[];
views.credit=function(){
 var g={};D.items.forEach(function(i){if(isCr(i)&&(!cq||(i.buyer||'').toLowerCase().indexOf(cq.toLowerCase())>-1)){var k=(i.buyer||'').trim().toLowerCase();g[k]=g[k]||{n:i.buyer,l:[]};g[k].l.push(i)}});
 CK=Object.keys(g);
 if(!CK.length)return '<div class="card mu">ክሬዲት የለም</div>';
 return CK.map(function(k,x){var c=g[k],t=c.l.reduce(function(s,i){return s+owed(i)},0);
  return '<div class="card warn"><b>'+esc(c.n)+'</b> <span class="b">'+c.l.length+' እቃ</span><div>ጠቅላላ ቀሪ: <b>'+money(t)+'</b></div>'+
  c.l.map(function(i){return '<div class="mu">• '+esc(i.brand)+' '+esc(i.model)+' — '+money(owed(i))+'</div>'}).join('')+
  '<div class="row" style="margin-top:6px"><input id="cp'+x+'" type="number" placeholder="የተከፈለ"><button class="g" onclick="payCust('+x+')">ክፍያ ጨምር</button></div></div>'}).join('')};
function payCust(x){var v=parseFloat($('#cp'+x).value);if(isNaN(v)||v<=0)return;var k=CK[x];
 D.items.filter(function(i){return isCr(i)&&(i.buyer||'').trim().toLowerCase()===k}).sort(function(a,b){return a.id<b.id?-1:1}).forEach(function(i){var a=Math.min(owed(i),v);i.paid=(i.paid||0)+a;v-=a});
 save();render()}
function checkNotifs(){if(!unlocked)return;var now=Date.now(),H=12*3600e3,g={};
 D.items.forEach(function(i){if(isCr(i)){var k=(i.buyer||'').trim().toLowerCase();g[k]=g[k]||{n:i.buyer,t:0,c:0};g[k].t+=owed(i);g[k].c++}});
 Object.keys(g).forEach(function(k){var nk='c_'+k;if(now-(D.notif[nk]||0)>=H){D.notif[nk]=now;notify('ክሬዲት ቀሪ 💳',g[k].n+' ('+g[k].c+' እቃ): '+money(g[k].t))}});
 var lg=lowGroups();if(lg.length&&now-(D.notif.low||0)>=H){D.notif.low=now;notify('ሊያልቅ ነው ⚠',lg.map(function(x){return x.n+' ('+x.c+')'}).join(', '))}
 try{localStorage.setItem(K,JSON.stringify(D))}catch(e){}}
var DB=null,S={},synced=false,SY='';
function syncFail(e){SY='err';if(DB){DB=null;alert('ማመሳሰል አልተቻለም'+(e&&e.code?' ('+e.code+')':'')+'። እቃው በዚህ ስልክ ብቻ ተቀምጧል።')}}
var retId=null;
function ret(id){retId=id;render();window.scrollTo(0,0)}
function doRet(){var i=D.items.filter(function(x){return x.id===retId})[0];if(!i){retId=null;return render()}
 i.returned=true;i.rreason=($('#rr').value||'').trim();i.rdate=new Date().toLocaleDateString();i.status='stock';
 delete i.sell;delete i.buyer;delete i.pay;delete i.paid;delete i.sdate;delete i.lastCr;
 save();retId=null;tab='ret';render()}
var _sold=views.sold;views.sold=function(){var h='';
 if(retId){var i=D.items.filter(function(x){return x.id===retId})[0];
  if(i)h='<div class="card warn"><b>ተመላሽ: '+esc(i.brand)+' '+esc(i.model)+' — '+esc(i.buyer)+'</b><input id="rr" placeholder="የመመለሻ ምክንያት"><div class="row"><button class="r" onclick="doRet()">አረጋግጥ</button><button class="s" onclick="retId=null;render()">ተው</button></div></div>'}
 return h+_sold()};
var supOpen=false,SK=[];
var _stock=views.stock;
views.stock=function(){var h='';
 if(!supOpen)h='<button class="s" style="width:100%;margin-bottom:8px" onclick="supOpen=true;render()">↩ ወደ አስመጪ መልስ</button>';
 else{var sm={};D.items.forEach(function(i){if(i.status==='stock'){var k=key(i);sm[k]=sm[k]||{n:i.brand+' '+i.model+' ('+i.grade+')',c:0};sm[k].c++}});SK=Object.keys(sm);
  h='<div class="card"><b>ወደ አስመጪ መመለስ</b>'+(SK.length?'<select id="sm">'+SK.map(function(k,x){return '<option value="'+x+'">'+esc(sm[k].n)+' — '+sm[k].c+' ቀሪ</option>'}).join('')+'</select><input id="sq" type="number" min="1" value="1" placeholder="ብዛት"><input id="sr" placeholder="ምክንያት (ችግር)"><input id="sa" type="number" placeholder="የተመለሰ ገንዘብ (ከለው)"><div class="row"><button class="r" onclick="doSup()">መልስ</button><button class="s" onclick="supOpen=false;render()">ተው</button></div>':'<div class="mu">ቀሪ እቃ የለም</div><button class="s" onclick="supOpen=false;render()">ዝጋ</button>')+'</div>'}
 return h+_stock()};
function doSup(){var k=SK[parseInt($('#sm').value)],n=parseInt($('#sq').value)||1,a=parseFloat($('#sa').value)||0,r=($('#sr').value||'').trim();
 var l=D.items.filter(function(i){return i.status==='stock'&&key(i)===k}).slice(0,n);
 if(!l.length)return;
 l.forEach(function(i){i.status='supplier';i.sreason=r;i.sdate2=new Date().toLocaleDateString();i.srefund=a/l.length});
 save();supOpen=false;tab='sup';render()}
views.sup=function(){var l=D.items.filter(function(i){return i.status==='supplier'}).reverse(),t=l.reduce(function(s,i){return s+(i.srefund||0)},0);
 return '<div class="card"><b>ወደ አስመጪ የተመለሰ: '+l.length+' እቃ</b><div class="mu">የተመለሰ ገንዘብ ዝምብ: '+money(t)+'</div></div>'+
  (l.map(function(i){return '<div class="card"><b>'+esc(i.brand)+' '+esc(i.model)+'</b> <span class="b">'+esc(i.grade)+'</span><div class="mu">ከ: '+esc(i.seller)+' '+esc(i.sphone)+' · ግኢ: '+money(i.buy)+'</div><div class="mu">ምክንያት: '+esc(i.sreason)+' · '+esc(i.sdate2)+'</div>'+(i.srefund?'<div class="mu">የተመለሰ: '+money(i.srefund)+'</div>':'')+'</div>'}).join('')||'<div class="card mu">ምንም የለም</div>')};
var NL=[];try{NL=JSON.parse(localStorage.getItem('mehari_nl'))||[]}catch(e){}
function toast(m){var d=document.createElement('div');d.textContent=m;d.style.cssText='position:fixed;left:10px;right:10px;top:calc(env(safe-area-inset-top,0px) + 8px);z-index:99;background:var(--ac);color:#fff;padding:12px;border-radius:10px;box-shadow:0 2px 10px rgba(0,0,0,.3)';document.body.appendChild(d);setTimeout(function(){d.remove()},7000)}
function notify(t,b){NL.unshift({t:t,b:b,d:new Date().toLocaleString()});NL=NL.slice(0,30);try{localStorage.setItem('mehari_nl',JSON.stringify(NL))}catch(e){}
 try{if(navigator.vibrate)navigator.vibrate([200,100,200])}catch(e){}
 toast(t+' — '+b);
 try{if('Notification' in window&&Notification.permission==='granted')new Notification(t,{body:b})}catch(e){}}
function askNotif(){if(!('Notification' in window))return alert('ይህ አሳራፍ ማሳወቂያ አይደግፍም። ማሳወቂያዎች በመተግበሪያው ውስጥ ይታያሉ።');
 try{Promise.resolve(Notification.requestPermission()).then(function(r){alert(r==='granted'?'ተፈቅዷል':'አልተፈቀደም ('+r+')። ማሳወቂያዎች በመተግበሪያው ውስጥ ይታያሉ።');render()})}catch(e){alert('አልተረዳም። ማሳወቂያዎች በመተግበሪያው ውስጥ ይታያሉ።')}}
var _m2=views.more;views.more=function(){var ps=('Notification' in window)?Notification.permission:'-';
 return '<div class="card"><b>🔔 ማሳወቂያ: '+(ps==='granted'?'ተፈቅዷል ✅':ps==='denied'?'ተከልክሏል ❌':'አልተፈቀደም')+'</b><div class="mu">መተግበሪያው ክፍት ሲሆን ማሳወቂያ ከላይ ባነር እና ንዘራ ይመጣል።</div></div><div class="card"><b>የቅርብ ማሳወቂያዎች</b>'+(NL.length?NL.slice(0,10).map(function(n){return '<div style="margin-top:6px"><b>'+esc(n.t)+'</b> '+esc(n.b)+'<div class="mu">'+esc(n.d)+'</div></div>'}).join(''):'<div class="mu">ምንም የለም</div>')+'</div>'+_m2()};
var rd='';
function dkey(d){if(isNaN(d.getTime()))return '';var m=d.getMonth()+1,x=d.getDate();return d.getFullYear()+'-'+(m<10?'0':'')+m+'-'+(x<10?'0':'')+x}
function dayOf(i){return i.sdi||(i.sdate?dkey(new Date(i.sdate)):'')}
function sm_(l,f){return l.reduce(function(s,i){return s+f(i)},0)}
views.rep=function(){var d=rd||dkey(new Date()),all=D.items.filter(function(i){return i.status==='sold'}),
 day=all.filter(function(i){return dayOf(i)===d});
 var sales=sm_(day,function(i){return i.sell}),profit=sm_(day,function(i){return i.sell-i.buy}),
 cash=sm_(day,function(i){return i.pay==='cash'?i.sell:0}),tr=sm_(day,function(i){return i.pay==='transfer'?i.sell:0}),
 cs=sm_(day,function(i){return i.pay==='credit'?i.sell:0}),cl=sm_(day,function(i){return owed(i)});
 var row=function(a,b,c){return '<div class="row" style="margin-top:6px"><span>'+a+'</span><b style="text-align:right;flex:0 0 auto'+(c?';color:'+c:'')+'">'+b+'</b></div>'};
 return '<div class="card"><b>የቀን ሪፖርት</b><input type="date" value="'+d+'" onchange="rd=this.value;render()">'+
  row('የተሸጠ እቃ',day.length+' እቃ')+row('ጠቅላላ ሽያጭ',money(sales))+row('ጠቅላላ ትርፍ',money(profit),'var(--gr)')+
  '<hr style="border:0;border-top:1px solid var(--bd);margin:10px 0">'+row('ካሽ',money(cash))+row('ትራንስፈር',money(tr))+row('ክሬዲት ሽያጭ',money(cs))+row('የዚህ ቀን ክሬዲት ቀሪ',money(cl),cl>0?'var(--rd)':'')+'</div>'+
  '<div class="card"><b>ጠቅላላ (ሁሉም ቀን)</b>'+row('ጠቅላላ ሽያጭ',money(sm_(all,function(i){return i.sell})))+row('ጠቅላላ ትርፍ',money(sm_(all,function(i){return i.sell-i.buy})),'var(--gr)')+
  row('ጠቅላላ ያልተከፈለ ክሬዲት',money(sm_(all,function(i){return owed(i)})),'var(--rd)')+'</div>'};
var rm='';
var _rep=views.rep;
views.rep=function(){var m=rm||dkey(new Date()).slice(0,7),
 l=D.items.filter(function(i){return i.status==='sold'&&dayOf(i).slice(0,7)===m});
 var sales=sm_(l,function(i){return i.sell}),profit=sm_(l,function(i){return i.sell-i.buy}),
 cash=sm_(l,function(i){return i.pay==='cash'?i.sell:0}),tr=sm_(l,function(i){return i.pay==='transfer'?i.sell:0}),
 cs=sm_(l,function(i){return i.pay==='credit'?i.sell:0}),cl=sm_(l,function(i){return owed(i)});
 var days={};l.forEach(function(i){var d=dayOf(i);days[d]=days[d]||{s:0,p:0,c:0};days[d].s+=i.sell;days[d].p+=i.sell-i.buy;days[d].c++});
 var row=function(a,b,c){return '<div class="row" style="margin-top:6px"><span>'+a+'</span><b style="text-align:right;flex:0 0 auto'+(c?';color:'+c:'')+'">'+b+'</b></div>'};
 var dl=Object.keys(days).sort().reverse().map(function(d){return row(d+' ('+days[d].c+' እቃ)',money(days[d].s)+' · ትርፍ '+money(days[d].p))}).join('');
 return _rep()+'<div class="card"><b>ወርሃዊ ሪፖርት</b><input type="month" value="'+m+'" onchange="rm=this.value;render()">'+
  row('የተሸጠ እቃ',l.length+' እቃ')+row('ጠቅላላ ሽያጭ',money(sales))+row('ጠቅላላ ትርፍ',money(profit),'var(--gr)')+
  '<hr style="border:0;border-top:1px solid var(--bd);margin:10px 0">'+row('ካሽ',money(cash))+row('ትራንስፈር',money(tr))+row('ክሬዲት ሽያጭ',money(cs))+row('የዚህ ወር ክሬዲት ቀሪ',money(cl),cl>0?'var(--rd)':'')+
  (dl?'<hr style="border:0;border-top:1px solid var(--bd);margin:10px 0"><b>በየቀኑ</b>'+dl:'')+'</div>'};
var loanOpen=false;
function isCr(i){return (i.status==='sold'||i.status==='loan')&&owed(i)>0}
function lowGroups(){var m={};D.items.forEach(function(i){if(i.status==='loan')return;var k=key(i);if(!m[k])m[k]={n:i.brand+' '+i.model+' ('+i.grade+')',c:0}});for(var k in m)m[k].c=stockCount(k);return Object.keys(m).filter(function(k){return m[k].c<=3}).map(function(k){return m[k]})}
var _cr=views.credit;views.credit=function(){var h;
 if(!loanOpen)h='<button class="s" style="width:100%;margin-bottom:8px" onclick="loanOpen=true;render()">+ ከሽያጭ ውጪ ክሬዲት ጨምር</button>';
 else{var names={};D.items.forEach(function(i){if(i.buyer)names[i.buyer]=1});
  h='<div class="card"><b>ከሽያጭ ውጪ ክሬዲት</b><input id="ln" list="cn" placeholder="የደንበኛ ስም"><datalist id="cn">'+Object.keys(names).map(function(n){return '<option value="'+esc(n)+'">'}).join('')+'</datalist><input id="la" type="number" placeholder="የገንዘብ መጠን"><input id="lt" placeholder="ማስታወሻ (ለምሳሌ: ገንዘብ)"><div class="row"><button class="g" onclick="addLoan()">አስቀምጥ</button><button class="s" onclick="loanOpen=false;render()">ተው</button></div></div>'}
 return h+_cr()};
function addLoan(){var n=$('#ln').value.trim(),a=parseFloat($('#la').value),t=$('#lt').value.trim();if(!n||isNaN(a)||a<=0)return alert('የደንበኛ ስም እና መጠን ያስገቡ');
 D.items.push({id:Date.now()+'0',status:'loan',brand:t||'ክሬዲት',model:'',grade:'',buyer:n,sell:a,buy:a,paid:0,pay:'credit',sdate:new Date().toLocaleDateString(),sdi:dkey(new Date()),lastCr:Date.now()});
 save();loanOpen=false;render()}
var cq='';var _cr3=views.credit;views.credit=function(){return '<input id="cs" placeholder="🔍 ደንበኛ ፈልግ" value="'+esc(cq)+'" oninput="cq=this.value;render();var e=document.getElementById(\'cs\');e.focus();e.setSelectionRange(cq.length,cq.length)">'+_cr3()};
var cd='';
function askDel(k){if(cd!==k){cd=k;render();setTimeout(function(){if(cd===k){cd='';render()}},5000);return}
 cd='';if(k[0]==='c')delCust(parseInt(k.slice(1)));else if(k[0]==='s')delRec(k.slice(1))}
function delRec(id){D.items=D.items.filter(function(x){return x.id!==id});save();render()}
function delCust(x){var k=CK[x];if(k===undefined)return render();
 var same=function(i){return (i.buyer||'').trim().toLowerCase()===k};
 D.items=D.items.filter(function(i){return !(i.status==='loan'&&same(i))});
 D.items.forEach(function(i){if(i.status==='sold'&&same(i)&&owed(i)>0)i.paid=i.sell});
 save();render()}
function restoreSup(id){var i=D.items.filter(function(x){return x.id===id})[0];if(!i)return;i.status='stock';delete i.sreason;delete i.sdate2;delete i.srefund;save();tab='stock';render()}
views.sup=function(){var l=D.items.filter(function(i){return i.status==='supplier'}).reverse(),t=l.reduce(function(s,i){return s+(i.srefund||0)},0);
 return '<div class="card"><b>ወደ አስመጪ የተመለሰ: '+l.length+' እቃ</b><div class="mu">የተመለሰ ገንዘብ ዝምብ: '+money(t)+'</div></div>'+
  (l.map(function(i){return '<div class="card"><b>'+esc(i.brand)+' '+esc(i.model)+'</b> <span class="b">'+esc(i.grade)+'</span><div class="mu">ከ: '+esc(i.seller)+' '+esc(i.sphone)+' · ግኢ: '+money(i.buy)+'</div><div class="mu">ምክንያት: '+esc(i.sreason)+' · '+esc(i.sdate2)+'</div>'+(i.srefund?'<div class="mu">የተመለሰ: '+money(i.srefund)+'</div>':'')+
   '<div class="row" style="margin-top:6px"><button class="s" onclick="restoreSup(\''+i.id+'\')">↩ ወደ ቀሪ እቃ መልስ</button><button class="r" onclick="askDel(\'s'+i.id+'\')">'+(cd==='s'+i.id?'እርግጠኛ ነህ? ሰርዝ':'🗑 ሰርዝ')+'</button></div></div>'}).join('')||'<div class="card mu">ምንም የለም</div>')};
var _cr4=views.credit;views.credit=function(){return _cr4().replace(/(onclick="payCust\((\d+)\)">[^<]*<\/button><\/div>)<\/div>/g,function(m,a,x){return a+'<button class="r" style="margin-top:6px" onclick="askDel(\'c'+x+'\')">'+(cd==='c'+x?'እርግጠኛ ነህ? ቀሪው ይጥፋ':'🗑 ደንበኛ ሰርዝ')+'</button></div>'})};
var SG=[],GQ={};
views.sup=function(){var g={},l=D.items.filter(function(i){return i.status==='supplier'}),t=sm_(l,function(i){return i.srefund||0});
 l.forEach(function(i){var k=key(i),o=g[k]=g[k]||{n:i.brand+' '+i.model,gr:i.grade,c:0,ref:0,buy:0,rs:{},sl:{},d:''};o.c++;o.ref+=i.srefund||0;o.buy+=i.buy||0;if(i.sreason)o.rs[i.sreason]=1;if(i.seller)o.sl[i.seller]=1;o.d=i.sdate2||o.d});
 SG=Object.keys(g);
 return '<div class="card"><b>ወደ አስመጪ የተመለሰ: '+l.length+' እቃ</b><div class="mu">የተመለሰ ገንዘብ ዝምብ: '+money(t)+'</div></div>'+
 (SG.map(function(k,x){var o=g[k],q=Math.min(o.c,Math.max(1,parseInt(GQ[x])||o.c));
  return '<div class="card"><div class="row"><b>'+esc(o.n)+' <span class="b">'+esc(o.gr)+'</span></b><b style="text-align:right;flex:0 0 auto">'+o.c+' እቃ</b></div><div class="mu">ከ: '+esc(Object.keys(o.sl).join(', '))+'</div><div class="mu">ግኢ ዝምብ: '+money(o.buy)+'</div><div class="mu">ምክንያት: '+esc(Object.keys(o.rs).join(', '))+' · '+esc(o.d)+'</div>'+(o.ref?'<div class="mu">የተመለሰ: '+money(o.ref)+'</div>':'')+
  '<div class="mu" style="margin-top:6px">የሚቀሠሩ ብዛት:</div><input type="number" min="1" max="'+o.c+'" value="'+q+'" oninput="GQ['+x+']=this.value"><div class="row"><button class="s" onclick="restoreGrp('+x+')">↩ ወደ ቀሪ እቃ መልስ</button><button class="r" onclick="askDel(\'g'+x+'\')">'+(cd==='g'+x?'እርግጠኛ ነህ? ሰርዝ':'🗑 ሰርዝ')+'</button></div></div>'}).join('')||'<div class="card mu">ምንም የለም</div>')};
function grpTake(x){var k=SG[x];if(k===undefined)return [];var l=D.items.filter(function(i){return i.status==='supplier'&&key(i)===k});
 var q=Math.min(l.length,Math.max(1,parseInt(GQ[x])||l.length));return l.slice(0,q)}
function delGrp(x){var ids={};grpTake(x).forEach(function(i){ids[i.id]=1});D.items=D.items.filter(function(i){return !ids[i.id]});GQ={};save();render()}
function restoreGrp(x){var l=grpTake(x);if(!l.length)return;l.forEach(function(i){i.status='stock';delete i.sreason;delete i.sdate2;delete i.srefund});GQ={};save();tab='stock';render()}
function askDel(k){if(cd!==k){cd=k;render();setTimeout(function(){if(cd===k){cd='';render()}},5000);return}
 cd='';if(k[0]==='c')delCust(parseInt(k.slice(1)));else if(k[0]==='g')delGrp(parseInt(k.slice(1)));else if(k[0]==='s')delRec(k.slice(1))}
var CAT={
'Samsung':{2020:'A01,A11,A21s,A31,A41,A51,A71,M11,M21,M31,S20,S20 FE,Note 20',2021:'A02,A02s,A12,A22,A32,A52,A72,M12,M22,M32,S21,S21 FE',2022:'A03,A13,A23,A33,A53,A73,M13,M23,M33,S22,S22 Ultra',2023:'A04,A04s,A14,A24,A34,A54,M14,M34,S23,S23 Ultra,S23 FE',2024:'A05,A05s,A15,A25,A35,A55,M15,M35,S24,S24 Ultra,S24 FE',2025:'A06,A16,A26,A36,A56,M16,M36,S25,S25 Ultra,S25 FE'},
'Tecno':{2020:'Spark 5,Spark 5 Pro,Spark 6,Camon 15,Camon 16,Pouvoir 4',2021:'Spark 7,Spark 7 Pro,Spark 8,Spark 8 Pro,Camon 17,Camon 18,Pova 2',2022:'Spark 9,Spark 9 Pro,Camon 19,Camon 19 Pro,Pova 3,Pova 4,Phantom X2',2023:'Spark 10,Spark 10 Pro,Spark Go 2023,Camon 20,Camon 20 Pro,Pova 5,Pova 5 Pro',2024:'Spark 20,Spark 20 Pro,Spark 20C,Spark Go 2024,Camon 30,Camon 30 Pro,Pova 6',2025:'Spark 30,Spark 30C,Spark 40,Camon 40,Pova 7'},
'Infinix':{2020:'Hot 9,Hot 9 Play,Note 7,Note 7 Lite,Smart 4,Smart 5,Zero 8',2021:'Hot 10,Hot 10 Play,Hot 10S,Hot 11,Note 10,Note 10 Pro,Smart 5,Smart 6',2022:'Hot 11S,Hot 12,Hot 12 Play,Note 11,Note 12,Smart 6 Plus,Smart 7,Zero 20',2023:'Hot 20,Hot 30,Hot 30i,Note 30,Note 30 Pro,Smart 7 HD,Smart 8,Zero 30',2024:'Hot 40,Hot 40i,Note 40,Note 40 Pro,Smart 8 Plus,Smart 9,Zero 40',2025:'Hot 50,Hot 50i,Hot 60i,Note 50,Note 50 Pro,Smart 10'},
'Redmi':{2020:'9,9A,9C,Note 9,Note 9 Pro',2021:'9T,Note 10,Note 10 Pro,Note 10S',2022:'10,10A,10C,Note 11,Note 11 Pro,Note 11S,A1',2023:'12,12C,A2,Note 12,Note 12 Pro,Note 12S',2024:'13,13C,14C,A3,Note 13,Note 13 Pro',2025:'A5,15C,Note 14,Note 14 Pro,Note 14S'},
'iPhone':{2020:'11,11 Pro,11 Pro Max,SE 2020,12,12 mini,12 Pro,12 Pro Max',2021:'13,13 mini,13 Pro,13 Pro Max',2022:'SE 2022,14,14 Plus,14 Pro,14 Pro Max',2023:'15,15 Plus,15 Pro,15 Pro Max',2024:'16,16 Plus,16 Pro,16 Pro Max',2025:'16e,17,17 Air,17 Pro,17 Pro Max'}};
function nz(s){return String(s||'').toLowerCase().replace(/[^a-z0-9]/g,'')}
function nb(s){var b=nz(s);return {apple:'iphone',xiaomi:'redmi'}[b]||b}
function nm(s){return nz(s).replace(/^(iphone|galaxy|samsung|tecno|infinix|redmi|xiaomi)/,'')}
function lsave(){try{localStorage.setItem(K,JSON.stringify(D))}catch(e){}}
function catRows(){var r=[];Object.keys(CAT).forEach(function(b){Object.keys(CAT[b]).forEach(function(y){CAT[b][y].split(',').forEach(function(m){r.push({b:b,y:y,m:m.trim()})})})});(D.cat||[]).forEach(function(c){r.push(c)});return r}
function cstat(r){var b=nb(r.b),m=nm(r.m),any=false,st=false;D.items.forEach(function(i){if(i.status==='loan')return;if(nb(i.brand)!==b||nm(i.model)!==m)return;any=true;if(i.status==='stock')st=true});return st?2:any?1:0}
function missList(){var ig=D.ign||{};return catRows().filter(function(r){return !ig[r.b+'|'+r.y+'|'+r.m]&&cstat(r)<2})}
var MQ='',MB='',MY='',MS=[];
views.miss=function(){var all=missList(),rows=catRows(),bs={};rows.forEach(function(r){bs[r.b]=1});
 MS=all.filter(function(r){return (!MB||r.b===MB)&&(!MY||String(r.y)===MY)&&(r.b+' '+r.m).toLowerCase().indexOf(MQ.toLowerCase())>-1}).slice(0,300);
 var h='<div class="card"><b>የሌሉ ሞዴሎች: '+all.length+'</b> <span class="mu">(ከ '+rows.length+')</span><div class="mu">በየ 5 ቀኑ ያስታውስሃል። የማያስፈልግህን ሞዴል ደብቅ።</div></div>';
 h+='<input id="mq" placeholder="🔍 ሞዴል ፈልግ" value="'+esc(MQ)+'" oninput="MQ=this.value;render();var e=document.getElementById(\'mq\');e.focus();e.setSelectionRange(MQ.length,MQ.length)">';
 h+='<div class="row"><select onchange="MB=this.value;render()"><option value="">ሁሉም ብራንድ</option>'+Object.keys(bs).map(function(b){return '<option'+(b===MB?' selected':'')+'>'+esc(b)+'</option>'}).join('')+'</select><select onchange="MY=this.value;render()"><option value="">ሁሉም ዓመት</option>'+['2020','2021','2022','2023','2024','2025','2026'].map(function(y){return '<option'+(y===MY?' selected':'')+'>'+y+'</option>'}).join('')+'</select></div>';
 var last='';MS.forEach(function(r,x){var hd=r.b+' · '+r.y;if(hd!==last){h+='<div class="mu" style="margin:10px 0 4px"><b>'+esc(hd)+'</b></div>';last=hd}
  h+='<div class="card" style="padding:8px"><div class="row"><span>'+(isPop(r)?'🔥 ':'')+esc(r.m)+' <span class="b">'+(cstat(r)===1?'አልቋል':'አልተመዘገበም')+'</span></span><button style="flex:0 0 auto" onclick="prefillCat('+x+')">+ ጨምር</button><button class="s" style="flex:0 0 auto" onclick="hideCat('+x+')">ደብቅ</button></div></div>'});
 if(!MS.length)h+='<div class="card mu">ምንም የለም</div>';
 h+='<div class="card"><b>የራስህን ሞዴል ጨምር</b><input id="cb" placeholder="ብራንድ"><input id="cm" placeholder="ሞዴል"><input id="cy" type="number" placeholder="ዓመት (2026)"><div class="row"><button onclick="addCat()">ጨምር</button><button class="s" onclick="D.ign={};lsave();render()">የተደበቁትን መልስ</button></div></div>';
 return h};
function prefillCat(x){var r=MS[x];if(!r)return;tab='add';render();$('#brand').value=r.b;$('#model').value=r.m;window.scrollTo(0,0)}
function hideCat(x){var r=MS[x];if(!r)return;D.ign=D.ign||{};D.ign[r.b+'|'+r.y+'|'+r.m]=1;lsave();render()}
function addCat(){var b=$('#cb').value.trim(),m=$('#cm').value.trim(),y=$('#cy').value.trim()||'2026';if(!b||!m)return;D.cat=D.cat||[];D.cat.push({b:b,m:m,y:y});lsave();render()}
function missCheck(){if(!unlocked)return;D.notif=D.notif||{};var now=Date.now();if(now-(D.notif.miss||0)<5*24*3600e3)return;var m=missList();if(!m.length)return;D.notif.miss=now;lsave();
 notify('📋 የሌሉ ሞዴሎች',m.length+' ሞዴሎች የሉም (ለምሳሌ: '+m.slice(0,3).map(function(r){return r.b+' '+r.m}).join(', ')+')')}
setInterval(missCheck,60000);
Object.assign(CAT,{
'Nokia':{2020:'1.3,2.3,2.4,3.4,5.3,5.4,8.3',2021:'C01 Plus,C10,C20,C30,G10,G20,X10,X20,XR20',2022:'C2 2nd Edition,C21,C21 Plus,G11,G21,G60,X30',2023:'C12,C22,C32,G22,G42,G310'},
'Motorola':{2020:'E7,E7 Plus,G8 Power,G9 Play,G9 Plus',2021:'E7 Power,E7i Power,G10,G20,G30,G50,G60,G100',2022:'E20,E32,G22,G42,G52,G62,G72,G82',2023:'E13,E22,G13,G23,G53,G73,G84',2024:'E14,G04,G14,G24,G34,G54',2025:'G05,G15,G35,G55,G75'},
'Wiko':{2020:'Y50,Power U10',2021:'T10,Power U20,Power U30',2022:'Y62',2023:'T50,Y82',2024:'T60'},
'OnePlus':{2020:'8,8 Pro,8T,Nord',2021:'9,9 Pro,Nord 2,Nord CE,Nord N200',2022:'10 Pro,10T,Nord CE 2,Nord 2T',2023:'11,Nord 3,Nord CE 3,Nord N30',2024:'12,12R,Nord CE4,Nord 4',2025:'13,13R,Nord 5,Nord CE5'},
'BLU':{2020:'C5 Plus,View 2',2021:'G50,G70,View 3',2022:'G71,G91,G91 Pro',2023:'View 5,Bold N1'},
'Honor':{2020:'9A,9S,9X,30',2021:'10X Lite,50,X10',2022:'X7,X8,X9,70',2023:'X5,X6,X7a,X8a,X9a,90',2024:'X5 Plus,X6a,X7b,X8b,X9b,200',2025:'X5b,X6c,X7c,X9c,400'},
'Huawei':{2020:'Y5p,Y6p,Y7p,Y8s,Y9s,Nova 7i,Nova 7,P40 lite,P40',2021:'Y7a,Y9a,Nova 8i,Nova 9,P50',2022:'Nova 9 SE,Nova Y60,Nova Y70,P50 Pro',2023:'Nova Y61,Nova Y91,Nova 11,Nova 11i,P60 Pro',2024:'Nova 12,Nova 12i,Pura 70',2025:'Nova 13,Pura 80'},
'Vivo':{2020:'Y1s,Y11,Y12s,Y20,Y30,Y50,V19,V20',2021:'Y15s,Y21,Y33s,V21,V23',2022:'Y01,Y02,Y16,Y22,Y35,V25',2023:'Y02t,Y17s,Y27,Y36,V29',2024:'Y03,Y18,Y28,Y38,V30',2025:'Y04,Y19s,Y29,V50'}});
function nb(s){var b=nz(s);return {apple:'iphone',xiaomi:'redmi',moto:'motorola',oneplus:'oneplus',hmd:'nokia'}[b]||b}
function nm(s){return nz(s).replace(/^(iphone|galaxy|samsung|tecno|infinix|redmi|xiaomi|nokia|motorola|moto|wiko|oneplus|blu|honor|huawei|vivo)/,'')}
var MP=false,POP={};
(function(){var p={samsung:'A01,A02,A02s,A03,A04,A04s,A05,A05s,A06,A11,A12,A13,A14,A15,A16,A21s,A22,A23,A24,A25,A32,A33,A34,A35,A51,A52,A53,A54,A55,S20,S21,S22,S23,S24',tecno:'Spark 5,Spark 6,Spark 7,Spark 8,Spark 9,Spark 10,Spark 20,Spark 30,Camon 16,Camon 17,Camon 18,Camon 19,Camon 20,Pova 2,Pova 3,Pova 4',infinix:'Hot 9,Hot 10,Hot 11,Hot 12,Hot 20,Hot 30,Hot 40,Smart 5,Smart 6,Smart 7,Smart 8,Note 10,Note 11,Note 12,Note 30',redmi:'9,9A,9C,10,10C,12,12C,13C,A3,Note 10,Note 11,Note 12,Note 13',iphone:'11,11 Pro Max,12,13,13 Pro Max,14,14 Pro Max,15,15 Pro Max'};
 Object.keys(p).forEach(function(b){p[b].split(',').forEach(function(m){POP[b+'|'+nm(m)]=1})})})();
function isPop(r){return !!POP[nb(r.b)+'|'+nm(r.m)]}
function missAll(){var ig=D.ign||{};return catRows().filter(function(r){return !ig[r.b+'|'+r.y+'|'+r.m]&&cstat(r)<2})}
function missList(){return missAll().filter(function(r){return !MP||isPop(r)})}
var _vm=views.miss;views.miss=function(){return '<button class="'+(MP?'g':'s')+'" style="width:100%;margin-bottom:8px" onclick="MP=!MP;render()">🔥 ተወዳጅ ብቻ'+(MP?' ✓':'')+'</button>'+_vm()};
function missCheck(){if(!unlocked)return;D.notif=D.notif||{};var now=Date.now();if(now-(D.notif.miss||0)<5*24*3600e3)return;var m=missAll();if(!m.length)return;D.notif.miss=now;lsave();
 var p=m.filter(isPop),l=p.length?p:m;
 notify('📋 የሌሉ ሞዴሎች',(p.length?'🔥 '+p.length+' ተወዳጅ':m.length)+' ሞዴሎች የሉም (ለምሳሌ: '+l.slice(0,3).map(function(r){return r.b+' '+r.m}).join(', ')+')')}
views.cap=function(){var st=D.items.filter(function(i){return i.status==='stock'}),cap=sm_(st,function(i){return i.buy||0}),
 sup=sm_(D.items.filter(function(i){return i.status==='supplier'}),function(i){return i.buy||0}),
 cr=sm_(D.items.filter(function(i){return isCr(i)}),function(i){return owed(i)}),g={};
 st.forEach(function(i){var k=key(i),o=g[k]=g[k]||{n:i.brand+' '+i.model,gr:i.grade,c:0,t:0};o.c++;o.t+=i.buy||0});
 var row=function(a,b,c){return '<div class="row" style="margin-top:6px"><span>'+a+'</span><b style="text-align:right;flex:0 0 auto'+(c?';color:'+c:'')+'">'+b+'</b></div>'};
 var ks=Object.keys(g).sort(function(a,b){return g[b].t-g[a].t});
 return '<div class="card"><b>የሱቅ ካፒታል</b>'+row('ጠቅላላ ካፒታል (ቀሪ እቃ በግዢ ዋጋ)',money(cap),'var(--gr)')+row('ቀሪ እቃ ብዛት',st.length+' እቃ')+'<hr style="border:0;border-top:1px solid var(--bd);margin:10px 0">'+row('በክሬዲት ያልተሰበሰበ',money(cr),cr>0?'var(--rd)':'')+row('ሁሉም ድምር (እቃ + ክሬዲት)',money(cap+cr))+row('ወደ አስመጪ የተመለሰ (የግዢ ዋጋ)',money(sup))+'</div>'+
  '<div class="card"><b>በሞዴል</b>'+(ks.map(function(k){var o=g[k];return row(esc(o.n)+' ('+esc(o.gr)+') × '+o.c,money(o.t))}).join('')||'<div class="mu">ምንም የለም</div>')+'</div>'};
views.out=function(){var g={};D.items.forEach(function(i){if(i.status==='loan')return;var k=key(i),o=g[k]=g[k]||{n:i.brand+' '+i.model,gr:i.grade,st:0,sold:0,id:i.id,buy:i.buy};if(i.status==='stock')o.st++;if(i.status==='sold')o.sold++;o.id=i.id;o.buy=i.buy});
 var ks=Object.keys(g).filter(function(k){return g[k].st===0});
 return '<div class="card"><b>አልቀዋል: '+ks.length+' ሞዴሎች</b></div>'+(ks.map(function(k){var o=g[k];return '<div class="card warn"><div class="row"><b>'+esc(o.n)+' <span class="b">'+esc(o.gr)+'</span></b></div><div class="mu">ተሽጧል: '+o.sold+' · የመጨረሻ ግዢ: '+money(o.buy||0)+'</div><button style="margin-top:8px" onclick="prefill(\''+o.id+'\')">+ ጨምር</button></div>'}).join('')||'<div class="card mu">ምንም አላለቀም</div>')};
var wrongKey=null,WQ=1;
function delWrong(x){var k=KS[x];if(k===undefined)return render();
 var q=Math.max(1,parseInt(WQ)||1),del={},n=0;
 D.items.forEach(function(i){if(n<q&&i.status==='stock'&&key(i)===k){del[i.id]=1;n++}});
 D.items=D.items.filter(function(i){return !del[i.id]});
 wrongKey=null;WQ=1;save();render()}
function askDel(k){if(cd!==k){cd=k;render();setTimeout(function(){if(cd===k){cd='';render()}},5000);return}
 cd='';if(k[0]==='c')delCust(parseInt(k.slice(1)));else if(k[0]==='g')delGrp(parseInt(k.slice(1)));else if(k[0]==='w')delWrong(parseInt(k.slice(1)));else if(k[0]==='s')delRec(k.slice(1))}
var _save=save;save=function(){_save();try{syncOut()}catch(e){syncFail(e)}};
function syncOut(){if(!DB)return;var seen={};
 D.items.forEach(function(i){seen[i.id]=1;var j=JSON.stringify(i);if(S[i.id]!==j){S[i.id]=j;DB.collection('items').doc(String(i.id)).set(JSON.parse(j)).catch(syncFail)}});
 Object.keys(S).forEach(function(id){if(!seen[id]){delete S[id];DB.collection('items').doc(id).delete().catch(syncFail)}})}
try{if(window.claude&&claude.use){claude.use('db').then(function(db){if(!db)return;DB=db;
 db.collection('items').onSnapshot(function(snap){
  if(!DB)return;SY='ok';
  if(!synced){synced=true;if(snap.empty&&D.items.length){D.items.forEach(function(i){S[i.id]=JSON.stringify(i);DB.collection('items').doc(String(i.id)).set(i).catch(syncFail)});return}}
  var arr=snap.docs.map(function(d){return JSON.parse(JSON.stringify(d.data()))});arr.sort(function(a,b){return a.id<b.id?-1:1});
  S={};arr.forEach(function(i){S[i.id]=JSON.stringify(i)});
  D.items=arr;try{localStorage.setItem(K,JSON.stringify(D))}catch(e){}
  var ae=document.activeElement;if(unlocked&&!sellId&&!loanOpen&&tab!=='add'&&!(ae&&/INPUT|SELECT|TEXTAREA/.test(ae.tagName)))render();
 },function(){SY='err'})}).catch(function(){})}}catch(e){}
var _more=views.more;views.more=function(){return '<div class="card"><b>ማመሳሰል: '+(SY==='ok'?'✅ ተገናኝቷል (ሁለት ስልክ)':SY==='err'?'❌ ችግር አለ':'⏳ አልተገናኘም (ይህ ስልክ ብቻ)')+'</b></div>'+_more()};
setInterval(checkNotifs,60000);
function exp(){var a=document.createElement('a');a.href='data:application/json;charset=utf-8,'+encodeURIComponent(JSON.stringify(D));a.download='mehari-backup.json';a.click()}
function imp(el){var f=el.files[0];if(!f)return;var r=new FileReader();r.onload=function(){try{D=JSON.parse(r.result);save();render();alert('ተመልሷል')}catch(e){alert('ፋይሉ ልክ አይደለም')}};r.readAsText(f)}
render();
</script></body></html>
