```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="بازار تخصصی طلا؛ بررسی محصولات، تأمین‌کنندگان و قیمت روز طلا.">
<title>بازار طلا | بازار تخصصی طلا</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap');

*{box-sizing:border-box}
body{
 margin:0;
 font-family:'Vazirmatn',sans-serif;
 color:#222;
 background:#fff;
}
a{text-decoration:none;color:inherit}
header{
 padding:20px 6%;
 display:flex;
 justify-content:space-between;
 align-items:center;
 border-bottom:1px solid #eee;
}
.logo{font-size:23px;font-weight:800}
.logo span{color:#bd9345}
nav{display:flex;gap:25px;font-size:13px}
button{
 padding:12px 20px;
 border:0;
 border-radius:6px;
 cursor:pointer;
 font-family:inherit;
}
.gold-btn{background:#c39a4c;color:white}
.hero{
 background:#171717;
 color:white;
 padding:75px 7%;
}
.hero-content{
 max-width:1200px;
 margin:auto;
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:45px;
 align-items:center;
}
.hero h1{font-size:43px;line-height:1.8}
.hero h1 span{color:#d7b66e}
.hero p{color:#bbb;line-height:2.2;font-size:14px}
.price-box{
 background:#25231f;
 border:1px solid #80652f;
 padding:25px;
 border-radius:12px;
}
.price-box h3{color:#e4c47d}
.price{
 font-size:32px;
 color:#e4c47d;
 font-weight:bold;
 margin:20px 0;
}
.price-row{
 display:flex;
 justify-content:space-between;
 padding:13px 0;
 border-top:1px solid #444;
 font-size:13px;
}
.note{font-size:10px;color:#c5a96c;margin-top:15px}
.container{max-width:1200px;margin:auto;padding:55px 6%}
.heading{margin-bottom:28px}
.heading h2{font-size:23px}
.heading p{color:#888;font-size:12px}
.categories{
 display:grid;
 grid-template-columns:repeat(6,1fr);
 gap:13px;
}
.category{
 background:#f7f5f0;
 padding:23px 10px;
 text-align:center;
 border-radius:10px;
}
.category .icon{
 font-size:30px;
 color:#b68a3d;
 margin-bottom:10px;
}
.category b{font-size:12px}
.products{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:18px;
}
.product{
 border:1px solid #eee;
 border-radius:10px;
 overflow:hidden;
}
.product-image{
 height:170px;
 background:#f1ede5;
 display:grid;
 place-items:center;
 color:#bd9345;
 font-size:55px;
}
.product-info{padding:15px}
.product-info h3{font-size:13px}
.product-info p{font-size:11px;color:#888}
.label{
 background:#f5eddd;
 color:#96702f;
 padding:5px 8px;
 border-radius:4px;
 font-size:10px;
}
.suppliers{
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:18px;
}
.supplier{
 border:1px solid #eee;
 padding:25px;
 border-radius:10px;
}
.supplier h3{font-size:15px}
.supplier p{font-size:12px;color:#888;line-height:2}
.banner{
 background:#191919;
 color:white;
 padding:35px;
 margin:0 6% 60px;
 border-radius:12px;
}
.banner h2{font-size:20px}
.banner p{font-size:12px;color:#bbb;line-height:2}
footer{
 background:#111;
 color:white;
 padding:45px 7% 20px;
}
.footer-content{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:30px;
}
footer h3{color:#d5b46d;font-size:14px}
footer p,footer a{
 color:#aaa;
 font-size:12px;
 line-height:2.2;
 display:block;
}
.copyright{
 border-top:1px solid #333;
 margin-top:30px;
 padding-top:20px;
 font-size:10px;
 color:#777;
}
@media(max-width:800px){
 nav{display:none}
 .hero-content{grid-template-columns:1fr}
 .hero h1{font-size:32px}
 .categories{grid-template-columns:repeat(3,1fr)}
 .products{grid-template-columns:repeat(2,1fr)}
 .suppliers{grid-template-columns:1fr}
}
@media(max-width:480px){
 .categories{grid-template-columns:repeat(2,1fr)}
 .footer-content{grid-template-columns:1fr}
}
</style>
</head>

<body>

<header>
 <div class="logo">بازار <span>طلا</span></div>
 <nav>
  <a href="#">صفحه اصلی</a>
  <a href="#categories">محصولات</a>
  <a href="#prices">قیمت طلا</a>
  <a href="#suppliers">تأمین‌کنندگان</a>
  <a href="#contact">تماس با ما</a>
 </nav>
 <button class="gold-btn" onclick="location.href='#categories'">مشاهده بازار</button>
</header>

<section class="hero">
 <div class="hero-content">

  <div>
   <p style="color:#d5b46d">بازار تخصصی خرید و فروش طلا</p>
   <h1>دنیای طلا،<br><span>در یک بازار هوشمند</span></h1>
   <p>
    محصولات طلا، تأمین‌کنندگان و اطلاعات بازار را
    در یک مجموعه بررسی کنید. از خریدهای عمده
    تا محصولات متنوع طلا برای مشتریان.
   </p>
   <button class="gold-btn" onclick="location.href='#categories'">
    ورود به بازار
   </button>
  </div>

  <div class="price-box" id="prices">
   <h3>تابلو قیمت طلا</h3>
   <p style="color:#aaa;font-size:12px">هر گرم طلای ۱۸ عیار</p>
   <div class="price">۷,۲۵۰,۰۰۰ تومان</div>

   <div class="price-row">
    <span>مظنه بازار</span>
    <b>۳۱,۴۲۰,۰۰۰</b>
   </div>

   <div class="price-row">
    <span>طلای آب‌شده</span>
    <b>۷,۱۸۰,۰۰۰</b>
   </div>

   <div class="price-row">
    <span>سکه امامی</span>
    <b>۸۴,۵۰۰,۰۰۰</b>
   </div>

   <div class="note">
    ارقام صرفاً نمونه نمایشی هستند و قیمت واقعی بازار نیستند.
   </div>

   <div class="price-row">
    <span>آخرین به‌روزرسانی</span>
    <b id="clock">---</b>
   </div>
  </div>

 </div>
</section>

<section class="container" id="categories">
 <div class="heading">
  <h2>دسته‌بندی محصولات</h2>
  <p>گروه‌های مختلف محصولات بازار طلا</p>
 </div>

 <div class="categories">
  <div class="category"><div class="icon">◇</div><b>زنجیر طلا</b></div>
  <div class="category"><div class="icon">♧</div><b>دستبند و النگو</b></div>
  <div class="category"><div class="icon">✧</div><b>انگشتر</b></div>
  <div class="category"><div class="icon">♢</div><b>پلاک و آویز</b></div>
  <div class="category"><div class="icon">◈</div><b>طلای آب‌شده</b></div>
  <div class="category"><div class="icon">◎</div><b>سکه و شمش</b></div>
 </div>
</section>

<section class="container" style="background:#faf9f6;max-width:none" id="products">
 <div style="max-width:1200px;margin:auto">
  <div class="heading">
   <h2>محصولات منتخب</h2>
   <p>نمونه‌ای از نمایش محصولات در بازار</p>
  </div>

  <div class="products">
   <div class="product">
    <div class="product-image">〰</div>
    <div class="product-info">
     <span class="label">نمونه نمایشی</span>
     <h3>زنجیر طلای ۱۸ عیار</h3>
     <p>وزن نمونه: ۵ گرم</p>
     قیمت: پس از استعلام
    </div>
   </div>

   <div class="product">
    <div class="product-image">♧</div>
    <div class="product-info">
     <span class="label">نمونه نمایشی</span>
     <h3>دستبند طلای ۱۸ عیار</h3>
     <p>وزن نمونه: ۳ گرم</p>
     قیمت: پس از استعلام
    </div>
   </div>

   <div class="product">
    <div class="product-image">✧</div>
    <div class="product-info">
     <span class="label">نمونه نمایشی</span>
     <h3>انگشتر طلای ۱۸ عیار</h3>
     <p>وزن نمونه: ۲ گرم</p>
     قیمت: پس از استعلام
    </div>
   </div>

   <div class="product">
    <div class="product-image">◈</div>
    <div class="product-info">
     <span class="label">نمونه نمایشی</span>
     <h3>شمش طلا</h3>
     <p>وزن نمونه: ۱ گرم</p>
     قیمت: پس از استعلام
    </div>
   </div>
  </div>
 </div>
</section>

<section class="container" id="suppliers">
 <div class="heading">
  <h2>شبکه تأمین‌کنندگان</h2>
  <p>ارتباط میان تولیدکنندگان، عمده‌فروشان و فروشندگان</p>
 </div>

 <div class="suppliers">
  <div class="supplier">
   <h3>تأمین‌کنندگان عمده</h3>
   <p>معرفی مجموعه‌های فعال در تأمین محصولات طلا برای واحدهای صنفی.</p>
  </div>
  <div class="supplier">
   <h3>تولیدکنندگان و فروشندگان</h3>
   <p>فضایی برای معرفی محصولات، مشخصات و راه‌های ارتباطی فروشندگان.</p>
  </div>
 </div>
</section>

<section class="banner" id="about">
 <h2>بازار طلا؛ یک نقطه شروع برای ارتباط بهتر</h2>
 <p>
  هدف ما گردآوری اطلاعات محصولات و تأمین‌کنندگان
  و ساده‌تر کردن بررسی و مقایسه در بازار طلاست.
 </p>
</section>

<footer id="contact">
 <div class="footer-content">
  <div>
   <h3>بازار طلا</h3>
   <p>یک طرح اولیه برای بازار تخصصی چندفروشنده‌ای طلا.</p>
  </div>

  <div>
   <h3>دسترسی سریع</h3>
   <a href="#categories">دسته‌بندی محصولات</a>
   <a href="#prices">تابلو قیمت</a>
   <a href="#suppliers">تأمین‌کنندگان</a>
  </div>

  <div>
   <h3>ارتباط با ما</h3>
   <p>شماره تماس: به‌زودی</p>
   <p>ایمیل: به‌زودی</p>
   <p>این وب‌سایت فعلاً نمایشی است و امکان خرید و پرداخت ندارد.</p>
  </div>
 </div>

 <div class="copyright">
  © تمامی حقوق این طرح محفوظ است.
 </div>
</footer>

<script>
function updateClock(){
 const now = new Date();
 document.getElementById("clock").textContent =
 new Intl.DateTimeFormat("fa-IR",{
  dateStyle:"short",
  timeStyle:"short",
  timeZone:"Asia/Tehran"
 }).format(now);
}
updateClock();
setInterval(updateClock,30000);
</script>

</body>
</html>
```
