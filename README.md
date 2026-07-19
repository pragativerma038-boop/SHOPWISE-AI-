<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ShopWise AI - Intelligent Shopping Agent</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,Helvetica,sans-serif;
}

body{
background:linear-gradient(135deg,#07152b,#12284c);
color:white;
}

header{
padding:20px;
text-align:center;
background:#0b1f3f;
box-shadow:0 4px 10px rgba(0,0,0,.5);
}

header h1{
font-size:38px;
color:#00e5ff;
}

header p{
margin-top:10px;
color:#ddd;
}

.hero{
display:flex;
flex-wrap:wrap;
justify-content:center;
align-items:center;
padding:50px;
gap:30px;
}

.left{
flex:1;
min-width:320px;
}

.left h2{
font-size:42px;
margin-bottom:20px;
}

.left span{
color:#00e5ff;
}

.left p{
line-height:28px;
color:#ddd;
}

.right{
flex:1;
min-width:320px;
background:white;
color:black;
padding:25px;
border-radius:15px;
box-shadow:0 0 20px cyan;
}

input,select{
width:100%;
padding:13px;
margin-top:15px;
border-radius:8px;
border:1px solid #aaa;
font-size:16px;
}

button{
width:100%;
padding:14px;
margin-top:20px;
background:#00bcd4;
color:white;
font-size:18px;
border:none;
border-radius:8px;
cursor:pointer;
transition:.3s;
}

button:hover{
background:#0097a7;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
padding:40px;
}

.card{
background:white;
color:black;
padding:20px;
border-radius:15px;
transition:.4s;
box-shadow:0 5px 15px rgba(0,0,0,.4);
}

.card:hover{
transform:translateY(-8px);
}

.price{
font-size:24px;
color:#009688;
font-weight:bold;
margin:10px 0;
}

.rating{
color:orange;
font-size:18px;
}

.dashboard{
padding:40px;
background:#091a35;
}

.dashboard h2{
text-align:center;
margin-bottom:30px;
color:#00e5ff;
}

.stats{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}

.box{
background:#12325d;
padding:25px;
border-radius:15px;
text-align:center;
}

.box h3{
font-size:30px;
color:#00e5ff;
}

footer{
padding:20px;
text-align:center;
background:#05101f;
margin-top:30px;
}

</style>
</head>

<body>

<header>
<h1>🛒 ShopWise AI</h1>
<p>Your Intelligent Shopping Companion</p>
</header>

<section class="hero">

<div class="left">
<h2>Find the <span>Best Products</span> with AI</h2>

<p>
Compare prices, detect fake reviews,
track discounts, discover trending products,
and receive personalized recommendations instantly.
</p>

</div>

<div class="right">

<h2>Search Product</h2>

<input type="text" id="product" placeholder="Enter Product Name">

<input type="number" id="budget" placeholder="Enter Budget">

<select id="category">

<option>Electronics</option>
<option>Fashion</option>
<option>Books</option>
<option>Home Appliances</option>
<option>Sports</option>

</select>

<button onclick="recommend()">
Find Best Product
</button>

</div>

</section>

<section class="cards" id="results">

<div class="card">
<h2>Apple iPhone 15</h2>

<div class="price">₹69,999</div>

<div class="rating">
★★★★★ 4.8
</div>

<p>
✔ Trusted Reviews<br>
✔ Best Camera<br>
✔ Price Drop Expected
</p>

</div>

<div class="card">

<h2>Samsung Galaxy S24</h2>

<div class="price">₹64,999</div>

<div class="rating">
★★★★☆ 4.7
</div>

<p>
✔ Excellent Display<br>
✔ Great Battery<br>
✔ Best Value
</p>

</div>

<div class="card">

<h2>OnePlus 13</h2>

<div class="price">₹54,999</div>

<div class="rating">
★★★★☆ 4.6
</div>

<p>
✔ Fast Charging<br>
✔ Flagship Performance<br>
✔ Trending Product
</p>

</div>

</section>

<section class="dashboard">

<h2>📊 Shopping Intelligence Dashboard</h2>

<div class="stats">

<div class="box">
<h3>95%</h3>
<p>Recommendation Accuracy</p>
</div>

<div class="box">
<h3>150+</h3>
<p>Products Compared</p>
</div>

<div class="box">
<h3>98%</h3>
<p>Trusted Reviews</p>
</div>

<div class="box">
<h3>₹12,500</h3>
<p>Average Savings</p>
</div>

</div>

</section>

<footer>

Developed using HTML • CSS • JavaScript

</footer>

<script>

function recommend(){

let product=document.getElementById("product").value;

let budget=document.getElementById("budget").value;

if(product==""){
alert("Please enter a product.");
return;
}

alert(
"Searching best "+product+
" under ₹"+budget+
" using ShopWise AI..."
);

}

</script>

</body>
<script>
  window.wxOConfiguration = {
    orchestrationID: "c4701f95dfb443cc9a0ac28e62ae0aac_89b29d2e-f658-4ff7-b5ae-369e4c42c6ec",
    hostURL: "https://au-syd.watson-orchestrate.cloud.ibm.com",
    rootElementID: "root",
    deploymentPlatform: "ibmcloud",
    crn: "crn:v1:bluemix:public:watsonx-orchestrate:au-syd:a/c4701f95dfb443cc9a0ac28e62ae0aac:89b29d2e-f658-4ff7-b5ae-369e4c42c6ec::",
    chatOptions: {
        agentId: "1a251e21-bf02-4d17-8f90-fd8a8a2c3f18", 
    }
  };
  setTimeout(function () {
    const script = document.createElement('script');
    script.src = `${window.wxOConfiguration.hostURL}/wxochat/wxoLoader.js?embed=true`;
    script.addEventListener('load', function () {
        wxoLoader.init();
    });
    document.head.appendChild(script);
  }, 0);                     
</script>
</html>
