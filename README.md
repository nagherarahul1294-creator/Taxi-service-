*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Arial,Helvetica,sans-serif;
    background:#ffffff;
    color:#333;
    line-height:1.6;
}

header{
    background:#FFD700;
    color:#000;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 8%;
    position:sticky;
    top:0;
    z-index:1000;
    box-shadow:0 2px 10px rgba(0,0,0,.2);
}

.logo h1{
    font-size:28px;
}

nav ul{
    list-style:none;
    display:flex;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    color:#000;
    text-decoration:none;
    font-weight:bold;
    transition:.3s;
}

nav ul li a:hover{
    color:#fff;
}

.hero{
    background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
    url("../images/hero.jpg") center/cover no-repeat;
    min-height:90vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    color:#fff;
}

.hero h2{
    font-size:48px;
    margin-bottom:20px;
}

.hero p{
    font-size:20px;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    background:#FFD700;
    color:#000;
    padding:14px 28px;
    text-decoration:none;
    border-radius:30px;
    margin:10px;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    background:#000;
    color:#FFD700;
}

.call{
    background:#28a745;
    color:#fff;
}

.services{
    padding:70px 8%;
    text-align:center;
}

.services h2{
    margin-bottom:40px;
    font-size:36px;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:#fff;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,.1);
    transition:.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card i{
    font-size:45px;
    color:#FFD700;
    margin-bottom:15px;
}

.about,
.reviews{
    padding:70px 8%;
    background:#f9f9f9;
}

.about ul{
    margin-top:20px;
}

.about li{
    margin:12px 0;
    list-style:none;
}

.review{
    background:#fff;
    padding:30px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,.1);
}

footer{
    background:#111;
    color:#fff;
    text-align:center;
    padding:40px 20px;
}

.whatsapp{
    position:fixed;
    right:20px;
    bottom:20px;
    width:60px;
    height:60px;
    background:#25D366;
    color:#fff;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    text-decoration:none;
    font-size:28px;
    box-shadow:0 5px 15px rgba(0,0,0,.3);
}

@media(max-width:768px){

header{
    flex-direction:column;
}

nav ul{
    flex-direction:column;
    text-align:center;
}

nav ul li{
    margin:10px 0;
}

.hero h2{
    font-size:32px;
}

.hero p{
    font-size:18px;
}

}
