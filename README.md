
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#101820">
<title>Gold AI</title>
<style>
:root{color-scheme:dark;--bg:#101820;--panel:#1b2a34;--line:#344650;--gold:#e4bd62;--muted:#aab7bf}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#f5f6f7;font-family:Tahoma,Arial,sans-serif}
header{padding:24px 20px 18px;background:#17242d;border-bottom:1px solid var(--line)}
h1{margin:0;color:var(--gold);font-size:27px}header p{margin:8px 0 0;color:var(--muted);font-size:13px}
main{max-width:680px;margin:auto;padding:16px}.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:17px;margin:0 0 15px}
h2{font-size:17px;color:var(--gold);margin:0 0 14px}
label{display:block;color:#c5cdd2;font-size:13px;margin:13px 0 7px}
input{width:100%;padding:13px;border-radius:10px;border:1px solid #52636c;background:#101820;color:white;font-size:17px}
button{border:0;border-radius:10px;padding:13px 16px;background:var(--gold);color:#17202a;font-size:15px;font-weight:bold}
button.secondary{background:#30434f;color:white;border:1px solid #52636c}
.actions{display:flex;gap:9px;margin-top:13px}.actions button{flex:1}
.big{font-size:27px;color:var(--gold);font-weight:bold;text-align:center;direction:ltr;padding:10px 0}
.row{display:flex;justify-content:space-between;gap:10px;padding:10px 0;border-bottom:1px solid #344650;font-size:14px}
.row:last-child{border:0}.muted,.note{color:var(--muted);font-size:12px;line-height:1.9}
.good{color:#5bd69a}.bad{color:#ff8585}.status{font-size:12px;color:var(--muted);line-height:1.8}
footer{text-align:center;color:#71818a;font-size:11px;padding:12px 0 28px}
a{color:var(--gold)}
</style>
</head>
<body>
<header><h1>✦ GOLD AI</h1><p>پایشگر بازار طلا و محاسبه ارزش ذاتی</p></header>
<main>
<section class="card">
<h2>اطلاعات بازار</h2>
<label for="ounce">انس جهانی طلا (دلار)</label>
<input id="ounce" type="number" inputmode="decimal" value="4300" min="0">
<div class="actions"><button class="secondary" id="refresh">دریافت انس آنلاین</button><button class="secondary" id="auto">به‌روزرسانی خودکار: خاموش</button></div>
<p class="status" id="feedStatus">برای دریافت قیمت آنلاین، دکمه دریافت انس را بزنید. در صورت در دسترس نبودن سرویس، عدد را دستی وارد کنید.</p>
<label for="usd">دلار آزاد (تومان)</label>
<input id="usd" type="number" inputmode="decimal" placeholder="قیمت دلار را وارد کنید">
<div class="actions"><button class="secondary" id="refreshUsd">دریافت دلار آزاد آنلاین</button></div>
<p class="status" id="usdStatus">نرخ دلار آزاد از منبع عمومی دریافت می‌شود؛ زمان به‌روزرسانی و کهنگی داده نمایش داده خواهد شد.</p>
<label for="market">قیمت بازار هر گرم طلای ۱۸ عیار (تومان، اختیاری)</label>
<input id="market" type="number" inputmode="numeric" placeholder="برای مقایسه وارد کنید">
<div class="actions"><button id="calc">محاسبه</button></div>
</section>
<section class="card">
<h2>ارزش محاسباتی هر گرم ۱۸ عیار</h2><div class="big" id="intrinsic">—</div>
<div class="row"><span>قیمت بازار</span><strong id="marketOut">—</strong></div>
<div class="row"><span>اختلاف بازار با محاسبه</span><strong id="diff">—</strong></div>
<div class="row"><span>درصد اختلاف</span><strong id="pct">—</strong></div>
<p class="note">فرمول تقریبی: انس × دلار آزاد ÷ ۳۱٫۱۰۳۴۷۶۸ × ۰٫۷۵. این عدد ارزش نظری فلز است و اجرت، مالیات، حباب، اختلاف خریدوفروش و هزینه‌های بازار را شامل نمی‌شود.</p>
</section>
<section class="card">
<h2>ملاحظات</h2><p class="note">نرخ دلار، نرخ بازار آزاد تهران و بر حسب تومان است. منبع عمومی ممکن است با تأخیر به‌روزرسانی شود؛ اگر داده قدیمی یا سرویس قطع باشد، نرخ را دستی وارد کنید. قبل از معامله، نرخ را با منبع معاملاتی خود تطبیق دهید.</p>
<p class="note">منبع نرخ دلار: <a href="https://nerkhara.com/dollar/" target="_blank" rel="noopener">نرخ‌آرا</a> — داده‌ها معمولاً هر ۱۰ دقیقه بازسازی می‌شوند.</p>
</section>
<footer>GOLD AI · نسخه آزمایشی</footer>
</main>
<script>
const $=id=>document.getElementById(id);
const fmt=n=>Number(n).toLocaleString('en-US',{maximumFractionDigits:0})+' تومان';
function calculate(){
 const x=Number($('ounce').value), d=Number($('usd').value), m=Number($('market').value);
 if(!(x>0&&d>0)){ $('feedStatus').textContent='لطفاً قیمت انس و دلار را با عدد معتبر وارد کنید.'; return; }
 const v=x*d/31.1034768*.75;
 $('intrinsic').textContent=fmt(v);
 $('marketOut').textContent=m>0?fmt(m):'وارد نشده';
 if(m>0){const diff=m-v,p=diff/v*100;$('diff').textContent=(diff>0?'+':'')+fmt(diff);$('diff').className=diff>0?'bad':'good';$('pct').textContent=p.toFixed(2)+'٪';}
 else{$('diff').textContent='—';$('pct').textContent='—';}
}
async function refresh(){
 $('feedStatus').textContent='در حال دریافت قیمت انس…';
 try{
  const r=await fetch('https://api.gold-api.com/price/XAU',{cache:'no-store'});
  if(!r.ok) throw new Error('HTTP '+r.status);
  const j=await r.json(); const p=Number(j.price);
  if(!(p>0)) throw new Error('داده نامعتبر');
  $('ounce').value=p.toFixed(2);$('feedStatus').textContent='قیمت انس دریافت شد: '+p.toFixed(2)+' دلار. زمان دریافت: '+new Date().toLocaleTimeString('fa-IR');calculate();
 }catch(e){$('feedStatus').textContent='دریافت آنلاین ناموفق بود؛ اتصال اینترنت یا محدودیت سرویس را بررسی کنید و قیمت انس را دستی وارد کنید.';}
}
async function refreshUsd(){
 $('usdStatus').textContent='در حال دریافت نرخ دلار آزاد…';
 try{
  const r=await fetch('https://nerkhara.com/api/v1/latest/usd.json',{cache:'no-store'});
  if(!r.ok) throw new Error('HTTP '+r.status);
  const j=await r.json(), item=j.item, p=Number(item?.price);
  if(!(p>0) || item?.unit!=='IRT') throw new Error('داده نامعتبر یا واحد نامشخص');
  $('usd').value=Math.round(p);
  const updated=item.updated_utc?new Date(item.updated_utc+'Z'):null;
  const time=updated&&!isNaN(updated)?updated.toLocaleString('fa-IR'):'نامشخص';
  $('usdStatus').textContent='دلار آزاد: '+fmt(p)+' | آخرین به‌روزرسانی منبع: '+time+(item.stale?' | هشدار: داده ممکن است قدیمی باشد.':' | وضعیت داده: تازه');
  calculate();
 }catch(e){$('usdStatus').textContent='دریافت دلار آنلاین ناموفق بود؛ اتصال را بررسی کنید یا نرخ را دستی وارد کنید.';}
}
let timer=null;
$('refresh').addEventListener('click',refresh);
$('refreshUsd').addEventListener('click',refreshUsd);
$('calc').addEventListener('click',calculate);
$('auto').addEventListener('click',()=>{
 if(timer){clearInterval(timer);timer=null;$('auto').textContent='به‌روزرسانی خودکار: خاموش';}
 else{refresh();refreshUsd();timer=setInterval(()=>{refresh();refreshUsd();},60000);$('auto').textContent='به‌روزرسانی خودکار: روشن';}
});
calculate();
</script>
</body></html>
