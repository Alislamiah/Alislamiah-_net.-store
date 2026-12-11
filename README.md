
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<meta name="theme-color" content="#071326">
<title>Alislamiah Store</title>
<link rel="icon" type="image/png" href="icon.png">

<style>
*{
 margin:0;padding:0;box-sizing:border-box;
 font-family:"Segoe UI",Arial,sans-serif;
}
body{
 min-height:100vh;color:#fff;
 background:
 radial-gradient(ellipse at 10% 0%,#173d78 0%,transparent 43%),
 radial-gradient(ellipse at 95% 85%,#102c59 0%,transparent 40%),
 #071326;
}
header{
 height:76px;padding:0 7%;
 display:flex;align-items:center;justify-content:space-between;
 border-bottom:1px solid rgba(255,255,255,.08);
 background:rgba(5,15,32,.65);
 backdrop-filter:blur(18px);
 position:sticky;top:0;z-index:10;
}
.brand{
 display:flex;align-items:center;gap:12px;
 font-size:20px;font-weight:750;
}
.brand img{
 width:40px;height:40px;object-fit:contain;border-radius:11px;
}
.brand span{color:#79aaff}
.store-tag{font-size:12px;color:#8faedb;letter-spacing:1px}
.container{width:88%;max-width:1050px;margin:48px auto}
.search-box{
 width:100%;height:58px;
 border:1px solid rgba(135,177,255,.2);
 background:rgba(255,255,255,.065);
 border-radius:17px;display:flex;align-items:center;
 padding:0 20px;gap:13px;transition:.25s;
}
.search-box:focus-within{
 border-color:#579bff;box-shadow:0 0 22px rgba(45,125,255,.15);
}
.search-icon{font-size:21px;color:#91b9ff}
.search-box input{
 width:100%;background:none;border:none;outline:none;
 color:white;font-size:15px;
}
.search-box input::placeholder{color:#8192aa}
.section-title{margin-top:55px;margin-bottom:23px}
.section-title h1{font-size:29px;font-weight:750;letter-spacing:-.5px}
.section-title p{color:#849bb9;margin-top:8px;font-size:14px}
.apps-list{display:flex;flex-direction:column;gap:18px}
.app-card{
 width:100%;padding:27px;display:flex;align-items:center;gap:24px;
 background:linear-gradient(125deg,rgba(30,67,119,.65),rgba(13,30,56,.85));
 border:1px solid rgba(125,173,255,.19);border-radius:23px;
 box-shadow:0 15px 45px rgba(0,0,0,.2);transition:.3s;
}
.app-card:hover{
 transform:translateY(-3px);
 border-color:rgba(108,167,255,.5);
 box-shadow:0 18px 50px rgba(0,0,0,.3);
}
.app-icon{
 width:112px;height:112px;min-width:112px;
 border-radius:24px;overflow:hidden;background:#142c4c;
 box-shadow:0 8px 25px rgba(0,0,0,.3);
}
.app-icon img{width:100%;height:100%;object-fit:cover}
.app-info{flex:1;min-width:0}
.app-info h2{font-size:25px;font-weight:750}
.developer{color:#83adf0;font-size:13px;margin-top:8px}
.description{
 color:#c0cde0;font-size:14px;line-height:1.8;
 margin-top:13px;max-width:570px;
}
.app-bottom{
 display:flex;align-items:center;justify-content:space-between;
 gap:15px;margin-top:20px;flex-wrap:wrap;
}
.android-label{color:#9db3d2;font-size:12px}
.download-btn{
 text-decoration:none;display:inline-flex;justify-content:center;
 align-items:center;gap:9px;
 background:linear-gradient(110deg,#2378ed,#3e9bff);
 color:white;padding:13px 24px;border-radius:12px;
 font-size:14px;font-weight:700;
 box-shadow:0 6px 20px rgba(35,120,237,.25);transition:.25s;
}
.download-btn:hover{
 transform:translateY(-2px);
 box-shadow:0 9px 27px rgba(35,120,237,.4);
 background:linear-gradient(110deg,#398aff,#55acff);
}
.download-btn:active{transform:scale(.97)}
.empty{
 display:none;color:#91a8c8;text-align:center;padding:40px 10px;
 border:1px dashed rgba(255,255,255,.15);border-radius:18px;
}
footer{
 margin-top:90px;padding:25px;text-align:center;
 color:#637b9d;font-size:12px;
 border-top:1px solid rgba(255,255,255,.07);
}
@media(max-width:600px){
 header{padding:0 5%;height:68px}
 .brand{font-size:17px}
 .container{width:91%;margin:35px auto}
 .section-title{margin-top:43px}
 .section-title h1{font-size:26px}
 .app-card{padding:19px;gap:15px;flex-direction:column;align-items:flex-start}
 .app-icon{width:90px;height:90px;min-width:90px;border-radius:20px}
 .app-info h2{font-size:23px}
 .app-bottom{width:100%}
 .download-btn{width:100%}
 .store-tag{font-size:10px}
}
</style>
</head>

<body>

<header>
 <div class="brand">
  <img src="icon.png" alt="Alislamiah Store">
  <div>Alislamiah <span>Store</span></div>
 </div>
 <div class="store-tag">APP MARKETPLACE</div>
</header>

<main class="container">

 <div class="search-box">
  <span class="search-icon">⌕</span>
  <input type="search" id="searchInput"
   placeholder="Search apps..." autocomplete="off">
 </div>

 <section class="section-title">
  <h1>Explore apps</h1>
  <p>Discover applications from Alislamiah and its developers.</p>
 </section>

 <div class="apps-list" id="appsList">

  <!-- MIDAD -->
  <article class="app-card"
   data-search="مداد midad nazim10-u منصة تطوير المواقع والتطبيقات وتعلم البرمجة android">
   <div class="app-icon">
    <img src="icon.jpg" alt="Midad">
   </div>
   <div class="app-info">
    <h2>مداد</h2>
    <div class="developer">Nazim10-u</div>
    <p class="description">
     منصة تطوير المواقع والتطبيقات وتعلم البرمجة
    </p>
    <div class="app-bottom">
     <span class="android-label">Android application</span>
     <a class="download-btn"
      href="https://alislamiah.github.io/Alislamiah-_net.-store/base.apk"
      download="base.apk">
      <span>↓</span> Download for Android
     </a>
    </div>
   </div>
  </article>

  <!-- N VISION -->
  <article class="app-card"
   data-search="n vision nvision new vision منصة تعليمية تسويقية education marketing android">
   <div class="app-icon">
    <img src="N-vision.png" alt="N Vision">
   </div>
   <div class="app-info">
    <h2>N Vision for Android</h2>
    <div class="developer">New vision</div>
    <p class="description">
     منصة تعليمية تسويقية
    </p>
    <div class="app-bottom">
     <span class="android-label">Android application</span>
     <a class="download-btn"
      href="https://alislamiah.github.io/Alislamiah-_net.-store/app-nvision.2.apk"
      download="app-nvision.2.apk">
      <span>↓</span> Download for Android
     </a>
    </div>
   </div>
  </article>


  <!-- MICROSOFT STORE -->
  <article class="app-card"
   data-search="microsoft store microsoft corporation مايكروسوفت ستور مايكروسوفت متجر microsoft android">

   <div class="app-icon">
    <img src="Microsoft-store.png" alt="Microsoft Store">
   </div>

   <div class="app-info">

    <h2>Microsoft Store</h2>

    <div class="developer">
     Microsoft corporation
    </div>

    <p class="description">
     Microsoft Store
    </p>

    <div class="app-bottom">

     <span class="android-label">
      Android application
     </span>

     <a class="download-btn"
      href="https://alislamiah.github.io/Alislamiah-_net.-store/Microsoft%20Store.apk"
      download="Microsoft Store.apk">

      <span>↓</span>
      Download for Android

     </a>

    </div>

   </div>
  </article>


 </div>

 <div class="empty" id="emptyMessage">
  No apps found.
 </div>

</main>

<footer>
 © 2026 Alislamiah Store. All rights reserved.
 <br><br>
 الإسلامية دائما الأفضل
</footer>

<script>
const searchInput=document.getElementById("searchInput");
const cards=document.querySelectorAll(".app-card");
const emptyMessage=document.getElementById("emptyMessage");

searchInput.addEventListener("input",function(){
 const query=this.value.trim().toLowerCase();
 let count=0;

 cards.forEach(card=>{
  const data=card.dataset.search.toLowerCase();
  const found=data.includes(query);
  card.style.display=found?"flex":"none";
  if(found)count++;
 });

 emptyMessage.style.display=count===0?"block":"none";
});
</script>

</body>
</html>
