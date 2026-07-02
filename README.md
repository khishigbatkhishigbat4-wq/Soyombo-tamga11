# Soyombo-tamga11
Store is Coming soon
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Soyombo Tamga Store</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:#f2f2f2;
}

header{
    background:black;
    color:white;
    text-align:center;
    padding:15px;
    font-size:22px;
}

.hero{
    text-align:center;
    padding:15px;
    background:white;
    margin:10px;
    border-radius:10px;
}

.products{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:10px;
    padding:10px;
}

.card{
    background:white;
    border-radius:12px;
    padding:10px;
    text-align:center;
}

.card img{
    width:100%;
    height:120px;
    object-fit:cover;
    border-radius:10px;
}

button{
    margin-top:8px;
    padding:8px;
    border:none;
    background:black;
    color:white;
    border-radius:6px;
}

#cart{
    position:fixed;
    bottom:0;
    left:0;
    right:0;
    background:black;
    color:white;
    text-align:center;
    padding:10px;
}

#login{
    text-align:center;
    margin:10px;
}

input{
    padding:8px;
    margin:5px;
}
</style>
</head>

<body>

<header>🇲🇳 Soyombo Tamga Store</header>

<div class="hero">
    <h2>🔥 Coming Soon Store</h2>
    <p>Бүх бүтээгдэхүүн удахгүй нэмэгдэнэ</p>
</div>

<div id="login">
    <input id="user" placeholder="Username">
    <button onclick="login()">Sign in</button>
    <p id="msg"></p>
</div>

<div class="products">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1520975918313-0f0f0f0f0f0f" alt="">
        <h3>Product 1</h3>
        <p>Coming soon</p>
        <button onclick="add()">Add</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1520975922284-7f6f0d6c2a2d" alt="">
        <h3>Product 2</h3>
        <p>Coming soon</p>
        <button onclick="add()">Add</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1520975682031-ae2a4b5c7f8a" alt="">
        <h3>Product 3</h3>
        <p>Coming soon</p>
        <button onclick="add()">Add</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1520975929999-1a2b3c4d5e6f" alt="">
        <h3>Product 4</h3>
        <p>Coming soon</p>
        <button onclick="add()">Add</button>
    </div>

</div>

<div id="cart">
Cart: <span id="count">0</span>
</div>

<script>
let count = 0;

function add(){
    count++;
    document.getElementById("count").innerText = count;
}

function login(){
    let u = document.getElementById("user").value;
    if(u){
        document.getElementById("msg").innerText = "Welcome " + u;
    }else{
        document.getElementById("msg").innerText = "Enter name!";
    }
}
</script>

</body>
</html>
