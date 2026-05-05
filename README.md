# Tes-fastfood-menu3
<html lang="ku" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nation Digital Menu</title>

<style>
:root{
--bg:#ffffff;
--text:#111;
--card:#f5f5f5;
--primary:#ff6b00;
}

body.dark{
--bg:#111;
--text:#fff;
--card:#1e1e1e;
}

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:sans-serif;
background:var(--bg);
color:var(--text);
transition:.3s;
}

header{
position:sticky;
top:0;
z-index:999;
background:var(--bg);
padding:12px;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:1px solid #ddd;
}

.logo{
font-size:22px;
font-weight:bold;
color:var(--primary);
}

.controls{
display:flex;
gap:8px;
}

button{
border:none;
padding:8px 12px;
border-radius:8px;
cursor:pointer;
background:var(--card);
color:var(--text);
}

.categories{
display:flex;
overflow:auto;
gap:10px;
padding:12px;
}

.categories button{
white-space:nowrap;
border-radius:20px;
}

.map{
display:block;
margin:0 15px 15px;
text-align:center;
background:var(--primary);
color:#fff;
padding:12px;
border-radius:12px;
text-decoration:none;
font-weight:bold;
}

section{
padding:15px;
}

h2{
margin-bottom:12px;
padding-bottom:6px;
border-bottom:2px solid var(--primary);
}

.grid{
display:grid;
grid-template-columns:1fr;
gap:12px;
}

.item{
background:var(--card);
border-radius:14px;
overflow:hidden;
}

.item img{
width:100%;
height:180px;
object-fit:cover;
}

.info{
padding:12px;
}

.info h3{
margin-bottom:6px;
}

.info p{
font-size:14px;
opacity:.8;
margin-bottom:8px;
line-height:1.6;
}

.price{
color:var(--primary);
font-weight:bold;
font-size:18px;
}

@media(min-width:700px){
.grid{
grid-template-columns:1fr 1fr;
}
}
</style>
</head>

<body>

<header>
<div class="logo">Nation</div>

<div class="controls">
<button onclick="toggleTheme()">🌙</button>
<button onclick="setLang('ku')">KU</button>
<button onclick="setLang('ar')">AR</button>
<button onclick="setLang('en')">EN</button>
</div>
</header>

<div class="categories">
<button onclick="go('burger')">🍔 Burger</button>
<button onclick="go('pizza')">🍕 Pizza</button>
<button onclick="go('sandwich')">🥪 Sandwich</button>
<button onclick="go('appetizers')">🍟 Appetizers</button>
</div>

<a class="map" href="https://maps.app.goo.gl/MazeHm9sUXPYyTVs6" target="_blank">📍 Location</a>

<!-- BURGER -->
<section id="burger">
<h2 data-ku="بەرگەر" data-en="Burger" data-ar="برغر">بەرگەر</h2>

<div class="grid">

<div class="item">
<img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=800">
<div class="info">
<h3 data-ku="کلاسیک بەرگەر" data-en="Classic Burger" data-ar="برغر كلاسيك">کلاسیک بەرگەر</h3>
<p data-ku="گوشت، پەنیر، کاهوو، سۆس تایبەت" data-en="Beef, cheese, lettuce and special sauce" data-ar="لحم، جبن، خس، صوص خاص">گوشت، پەنیر، کاهوو، سۆس تایبەت</p>
<div class="price">$5</div>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1550547660-d9450f859349?w=800">
<div class="info">
<h3 data-ku="چییز بەرگەر" data-en="Cheese Burger" data-ar="تشيز برغر">چییز بەرگەر</h3>
<p data-ku="گوشت و دوو جۆر پەنیر" data-en="Beef with double cheese" data-ar="لحم مع جبن مزدوج">گوشت و دوو جۆر پەنیر</p>
<div class="price">$6</div>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1571091718767-18b5b1457add?w=800">
<div class="info">
<h3 data-ku="چیکن بەرگەر" data-en="Chicken Burger" data-ar="برغر دجاج">چیکن بەرگەر</h3>
<p data-ku="مریشکی برژاو، سۆس و کاهوو" data-en="Crispy chicken, sauce and lettuce" data-ar="دجاج مقرمش وصوص وخس">مریشکی برژاو، سۆس و کاهوو</p>
<div class="price">$5</div>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1606755962773-d324e0a13086?w=800">
<div class="info">
<h3 data-ku="سپایسی بەرگەر" data-en="Spicy Burger" data-ar="برغر حار">سپایسی بەرگەر</h3>
<p data-ku="گوشت توند و سۆسی حار" data-en="Hot beef burger with spicy sauce" data-ar="لحم حار مع صوص حار">گوشت توند و سۆسی حار</p>
<div class="price">$6</div>
</div>
</div>

<div class="item">
<img src="https://images.unsplash.com/photo-1594212699903-ec8a3eca50f5?w=800">
<div class="info">
<h3 data-ku="دەبل بەرگەر" data-en="Double Burger" data-ar="دبل برغر">دەبل بەرگەر</h3>
<p data-ku="دوو پارچە گوشت و پەنیر" data-en="Double beef patty with cheese" data-ar="قطعتين لحم مع جبن">دوو پارچە گوشت و پەنیر</p>
<div class="price">$8</div>
</div>
</div>

</div>
</section>

<!-- PIZZA -->
<section id="pizza">
<h2 data-ku="پیتزا" data-en="Pizza" data-ar="بيتزا">پیتزا</h2>

<div class="grid">

<div class="item"><img src="https://images.unsplash.com/photo-1604382355076-af4b0eb60143?w=800"><div class="info"><h3 data-ku="مارگاریتا" data-en="Margherita" data-ar="مارغريتا">مارگاریتا</h3><p data-ku="تەماتە و پەنیر" data-en="Tomato sauce and mozzarella" data-ar="طماطم وجبن">تەماتە و پەنیر</p><div class="price">$7</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=800"><div class="info"><h3 data-ku="پێپرۆنی" data-en="Pepperoni" data-ar="بيبروني">پێپرۆنی</h3><p data-ku="گوشت و پەنیر" data-en="Pepperoni with cheese" data-ar="بيبروني مع جبن">گوشت و پەنیر</p><div class="price">$8</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1594007654729-407eedc4be65?w=800"><div class="info"><h3 data-ku="ڤێجی" data-en="Veggie Pizza" data-ar="بيتزا خضار">ڤێجی</h3><p data-ku="سەوزە و پەنیر" data-en="Fresh vegetables and cheese" data-ar="خضار طازجة وجبن">سەوزە و پەنیر</p><div class="price">$7</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1548365328-9f547fb0953b?w=800"><div class="info"><h3 data-ku="چیکن پیتزا" data-en="Chicken Pizza" data-ar="بيتزا دجاج">چیکن پیتزا</h3><p data-ku="مریشک و پەنیر" data-en="Chicken pieces with cheese" data-ar="قطع دجاج مع جبن">مریشک و پەنیر</p><div class="price">$9</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1628840042765-356cda07504e?w=800"><div class="info"><h3 data-ku="میکس پیتزا" data-en="Mix Pizza" data-ar="بيتزا مشكلة">میکس پیتزا</h3><p data-ku="گوشت، مریشک، سەوزە" data-en="Beef, chicken and vegetables" data-ar="لحم ودجاج وخضار">گوشت، مریشک، سەوزە</p><div class="price">$10</div></div></div>

</div>
</section>

<!-- SANDWICH -->
<section id="sandwich">
<h2 data-ku="سەندویچ" data-en="Sandwich" data-ar="ساندويش">سەندویچ</h2>

<div class="grid">

<div class="item"><img src="https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=800"><div class="info"><h3 data-ku="چیکن سەندویچ" data-en="Chicken Sandwich" data-ar="ساندويش دجاج">چیکن سەندویچ</h3><p data-ku="مریشک و سۆس تایبەت" data-en="Chicken with special sauce" data-ar="دجاج مع صوص خاص">مریشک و سۆس تایبەت</p><div class="price">$4</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1553909489-cd47e0907980?w=800"><div class="info"><h3 data-ku="تونا" data-en="Tuna Sandwich" data-ar="ساندويش تونا">تونا</h3><p data-ku="تونا و کاهوو" data-en="Tuna with lettuce" data-ar="تونا مع خس">تونا و کاهوو</p><div class="price">$4</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1482049016688-2d3e1b311543?w=800"><div class="info"><h3 data-ku="کلوب" data-en="Club Sandwich" data-ar="كلب ساندويش">کلوب</h3><p data-ku="مریشک، تۆخم، کاهوو" data-en="Chicken, egg and lettuce" data-ar="دجاج وبيض وخس">مریشک، تۆخم، کاهوو</p><div class="price">$5</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1509722747041-616f39b57569?w=800"><div class="info"><h3 data-ku="بیف سەندویچ" data-en="Beef Sandwich" data-ar="ساندويش لحم">بیف سەندویچ</h3><p data-ku="گوشت و سۆس" data-en="Beef slices with sauce" data-ar="شرائح لحم مع صوص">گوشت و سۆس</p><div class="price">$5</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1628191010210-a59de33e5941?w=800"><div class="info"><h3 data-ku="هات داگ" data-en="Hot Dog" data-ar="هوت دوغ">هات داگ</h3><p data-ku="سوسیس و سۆس" data-en="Sausage with ketchup" data-ar="نقانق مع كاتشب">سوسیس و سۆس</p><div class="price">$3</div></div></div>

</div>
</section>

<!-- APP -->
<section id="appetizers">
<h2 data-ku="موقەبیلات" data-en="Appetizers" data-ar="مقبلات">موقەبیلات</h2>

<div class="grid">

<div class="item"><img src="https://images.unsplash.com/photo-1576107232684-1279f390859f?w=800"><div class="info"><h3 data-ku="فرایز" data-en="Fries" data-ar="بطاطا">فرایز</h3><p data-ku="پەتاتەی برژاو" data-en="Crispy french fries" data-ar="بطاطا مقلية">پەتاتەی برژاو</p><div class="price">$2</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=800"><div class="info"><h3 data-ku="ئۆنیۆن ڕینگ" data-en="Onion Rings" data-ar="حلقات بصل">ئۆنیۆن ڕینگ</h3><p data-ku="پیاز برژاو" data-en="Fried onion rings" data-ar="بصل مقلي">پیاز برژاو</p><div class="price">$3</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5?w=800"><div class="info"><h3 data-ku="ناگێتس" data-en="Nuggets" data-ar="ناغتس">ناگێتس</h3><p data-ku="پارچە مریشکی برژاو" data-en="Crispy chicken nuggets" data-ar="قطع دجاج مقرمشة">پارچە مریشکی برژاو</p><div class="price">$4</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1515003197210-e0cd71810b5f?w=800"><div class="info"><h3 data-ku="مۆزارێلا" data-en="Mozzarella Sticks" data-ar="موزاريلا">مۆزارێلا</h3><p data-ku="پەنیر برژاو" data-en="Fried mozzarella cheese" data-ar="جبن موزاريلا مقلي">پەنیر برژاو</p><div class="price">$4</div></div></div>

<div class="item"><img src="https://images.unsplash.com/photo-1550547660-efe0b8c3f0d5?w=800"><div class="info"><h3 data-ku="کۆڵسلا" data-en="Coleslaw" data-ar="كولسلو">کۆڵسلا</h3><p data-ku="سالادی کەلم و مایۆنیز" data-en="Cabbage salad with mayo" data-ar="سلطة ملفوف مع مايونيز">سالادی کەلم و مایۆنیز</p><div class="price">$2</div></div></div>

</div>
</section>

<script>
function go(id){
document.getElementById(id).scrollIntoView({behavior:"smooth"});
}

function toggleTheme(){
document.body.classList.toggle("dark");
}

function setLang(lang){

document.querySelectorAll("[data-"+lang+"]").forEach(el=>{
el.textContent = el.getAttribute("data-"+lang);
});

if(lang=="en"){
document.body.dir="ltr";
}else{
document.body.dir="rtl";
}
}
</script>

</body>
</html>
