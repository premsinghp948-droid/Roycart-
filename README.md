<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Roycart - Reselling Website</title>
<style>
body{font-family:'Poppins',sans-serif;background:#f7f8fa;margin:0}
header{background:#ff6600;color:#fff;text-align:center;padding:15px;font-size:22px}
button{background:#ff6600;color:#fff;border:none;padding:8px 12px;border-radius:8px;cursor:pointer}
button:hover{background:#e65c00}
.container{max-width:900px;margin:auto;padding:20px}
input,textarea{width:100%;padding:10px;margin:8px 0;border:1px solid #ccc;border-radius:10px}
.product{background:white;border-radius:10px;box-shadow:0 0 10px rgba(0,0,0,0.1);padding:10px;margin:10px 0;display:flex;align-items:center;justify-content:space-between}
.product img{width:80px;height:80px;object-fit:cover;border-radius:10px}
#cartItems .item{display:flex;justify-content:space-between;margin:5px 0;border-bottom:1px solid #eee;padding:5px}
.upiBox{background:white;padding:15px;border-radius:10px;text-align:center;box-shadow:0 0 10px rgba(0,0,0,0.1)}
</style>
</head>
<body>

<header>🛍️ Roycart - Reselling Website</header>
<div class="container">

<!-- Login Section -->
<div id="loginBox">
  <h2>🔐 Admin Login</h2>
  <input type="text" id="user" placeholder="Username">
  <input type="password" id="pass" placeholder="Password">
  <button onclick="login()">Login</button>
</div>

<!-- Admin Upload Section -->
<div id="adminBox" style="display:none;">
  <h2>📦 Add Product</h2>
  <input id="pname" placeholder="Product Name">
  <input id="pprice" type="number" placeholder="Price (₹)">
  <input id="pimage" placeholder="Image URL">
  <button onclick="addProduct()">Add Product</button>
  <hr>
  <h3>🛍️ All Products</h3>
  <div id="adminProducts"></div>
  <button onclick="logout()">Logout</button>
</div>

<!-- Product Display Section -->
<div id="shopBox" style="display:none;">
  <h2>🛒 Shop Products</h2>
  <input placeholder="Search product..." id="searchBox" onkeyup="filterProducts()">
  <div id="shopProducts"></div>
  <hr>
  <h3>🧺 My Cart</h3>
  <div id="cartItems"></div>
  <h3 id="total"></h3>
  <button onclick="showUPI()">Pay via UPI</button>
</div>

<!-- UPI Payment -->
<div id="upiBox" style="display:none;" class="upiBox">
  <h3>Pay via UPI</h3>
  <p>UPI ID: <b>9783177552@upi</b></p>
  <p>Total Amount: <b id="upiAmt">₹0</b></p>
  <img id="upiQR" width="200">
  <br><br>
  <button onclick="donePay()">✅ Payment Done</button>
</div>

</div>

<script>
// 🔐 Login System
function login(){
  const u=document.getElementById("user").value.trim();
  const p=document.getElementById("pass").value.trim();
  if(u==="admin" && p==="Anil.9783"){
    localStorage.setItem("isAdmin","true");
    alert("Welcome Admin 👋");
    document.getElementById("loginBox").style.display="none";
    document.getElementById("adminBox").style.display="block";
  } else {
    alert("Invalid login");
  }
}
function logout(){
  localStorage.removeItem("isAdmin");
  location.reload();
}

// 🛍️ Product System (LocalStorage Based)
let products=JSON.parse(localStorage.getItem("products"))||[];
let cart=JSON.parse(localStorage.getItem("cart"))||[];

function addProduct(){
  const n=document.getElementById("pname").value;
  const p=document.getElementById("pprice").value;
  const i=document.getElementById("pimage").value;
  if(!n||!p||!i)return alert("Please fill all fields");
  products.push({name:n,price:p,image:i});
  localStorage.setItem("products",JSON.stringify(products));
  alert("✅ Product added!");
  showProducts();
}
function showProducts(){
  const adminDiv=document.getElementById("adminProducts");
  const shopDiv=document.getElementById("shopProducts");
  adminDiv.innerHTML=""; shopDiv.innerHTML="";
  products.forEach((p,idx)=>{
    adminDiv.innerHTML+=`<div class='product'><img src='${p.image}'><div>${p.name}<br>₹${p.price}</div></div>`;
    shopDiv.innerHTML+=`<div class='product'><img src='${p.image}'><div>${p.name}<br>₹${p.price}</div><button onclick="addToCart(${idx})">Add to Cart</button></div>`;
  });
}

// 🧺 Cart
function addToCart(idx){
  cart.push(products[idx]);
  localStorage.setItem("cart",JSON.stringify(cart));
  alert("Added to cart!");
  showCart();
}
function showCart(){
  const c=document.getElementById("cartItems");
  c.innerHTML="";
  let total=0;
  cart.forEach((p,i)=>{
    total+=Number(p.price);
    c.innerHTML+=`<div class='item'><div>${p.name}</div><div>₹${p.price}</div><button onclick="removeItem(${i})">❌</button></div>`;
  });
  document.getElementById("total").innerText="Total: ₹"+total;
}
function removeItem(i){
  cart.splice(i,1);
  localStorage.setItem("cart",JSON.stringify(cart));
  showCart();
}

// 🔍 Search
function filterProducts(){
  const q=document.getElementById("searchBox").value.toLowerCase();
  const shopDiv=document.getElementById("shopProducts");
  shopDiv.innerHTML="";
  products.filter(p=>p.name.toLowerCase().includes(q)).forEach((p,idx)=>{
    shopDiv.innerHTML+=`<div class='product'><img src='${p.image}'><div>${p.name}<br>₹${p.price}</div><button onclick="addToCart(${idx})">Add</button></div>`;
  });
}

// 💰 UPI Payment
function showUPI(){
  const total=cart.reduce((a,b)=>a+Number(b.price),0);
  if(total===0)return alert("Empty cart!");
  document.getElementById("upiAmt").innerText="₹"+total;
  const qrLink="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data="+
    encodeURIComponent(`upi://pay?pa=9783177552@upi&pn=Roycart&am=${total}&cu=INR`);
  document.getElementById("upiQR").src=qrLink;
  document.getElementById("upiBox").style.display="block";
}
function donePay(){
  alert("✅ Payment successful (manual confirmation)");
  localStorage.removeItem("cart");
  cart=[];
  showCart();
  document.getElementById("upiBox").style.display="none";
}

// 🟢 Auto Load
window.onload=()=>{
  showProducts();
  showCart();
  if(localStorage.getItem("isAdmin")==="true"){
    document.getElementById("loginBox").style.display="none";
    document.getElementById("adminBox").style.display="block";
  }else{
    document.getElementById("shopBox").style.display="block";
  }
}
</script>

</body>
</html>
