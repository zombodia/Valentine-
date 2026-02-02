# Valentine.html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Be My Valentine 💖</title>  
<style>  
  body {  
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
    height: 100vh;  
    margin: 0;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    font-family: 'Comic Sans MS', cursive;  
    text-align: center;  
  }  
  
  .card {  
    background: white;  
    padding: 30px;  
    border-radius: 20px;  
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
    width: 300px;  
  }  
  
  h1 {  
    color: #ff4d6d;  
  }  
  
  button {  
    padding: 12px 20px;  
    border: none;  
    border-radius: 12px;  
    font-size: 16px;  
    cursor: pointer;  
    margin: 10px;  
  }  
  
  #yes {  
    background: #ff4d6d;  
    color: white;  
  }  
  
  #no {  
    background: #ccc;  
    position: absolute;  
  }  
</style>  
</head>  
  
<body>  
  <div class="card">  
    <h1>💖 Will you be my Valentine? 💖</h1>  
    <p>I promise love, laughs, and annoying you forever 😌</p>  
    <button id="yes" onclick="yesClick()">YES 💕</button>  
    <button id="no" onmouseover="moveNo()">NO 🙃</button>  
  </div>  
  
<script>  
  function yesClick() {  
    document.body.innerHTML = `  
      <h1 style="color:white;">  
        YAYYY 💞💞<br>  
        I LOVE YOU ❤️<br>  
        Happy Valentine’s 💌  
      </h1>`;  
  }  
  
  function moveNo() {  
    const no = document.getElementById("no");  
    const x = Math.random() * (window.innerWidth - 100);  
    const y = Math.random() * (window.innerHeight - 50);  
    no.style.left = x + "px";  
    no.style.top = y + "px";  
  }  
</script>  
</body>  
</html>  
