<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Midnight Hospital</title>
<style>
body{
  background:#000;
  color:white;
  font-family:monospace;
  padding:20px;
}
#game{
  width:600px;
  margin:auto;
  margin-top:60px;
}
button{
  background:#222;
  color:white;
  border:1px solid #555;
  padding:10px 20px;
  margin-top:10px;
  width:100%;
  cursor:pointer;
}
button:hover{
  background:#444;
}
</style>
</head>
<body>
<div id="game">
  <h2 id="sceneTitle"></h2>
  <p id="text"></p>
  <button id="btn1"></button>
  <button id="btn2"></button>
</div>

<script>
let scene="Lobby";

function play(){
  switch(scene){
    
    case "Lobby":
      show(
        "醫院突然停電，只剩月光透過窗邊照入，你聽到微弱的腳步聲……",
        "去病房",
        "去地下室",
        ()=>scene="Ward",
        ()=>scene="Basement"
      );
      break;

    case "Ward":
      show(
        "空蕩的病房中，突然傳來喘息聲…像是在你的耳邊……",
        "往深處走",
        "逃回大廳",
        ()=>scene="ICU",
        ()=>scene="Lobby"
      );
      break;

    case "ICU":
      show(
        "ICU 裡似乎有人在呼吸，可是病床都是空的……",
        "查看儀器間",
        "逃回病房",
        ()=>scene="RedRoom",
        ()=>scene="Ward"
      );
      break;

    case "Basement":
      show(
        "地下室完全沒有燈光，你只能聽到滴水聲……跟腳步……",
        "往黑暗走",
        "回病房",
        ()=>scene="RedRoom",
        ()=>scene="Ward"
      );
      break;

    case "RedRoom":
      show(
        "你到了醫院最深的地方，牆壁變成紅色…你看到『她』……",
        "接受她",
        "嘗試解放",
        ()=>scene="BadEnd",
        ()=>scene="GoodEnd"
      );
      break;

    case "BadEnd":
      show(
        "你成為醫院的一部分…永遠無法離開。",
        "重新開始",
        "關閉",
        ()=>location.reload(),
        ()=>window.close()
      );
      break;

    case "GoodEnd":
      show(
        "你解放她，她竟含著淚微笑……醫院恢復正常。",
        "重新開始",
        "關閉",
        ()=>location.reload(),
        ()=>window.close()
      );
      break;
  }
}

function show(text,b1,b2,f1,f2){
  document.getElementById("text").innerText=text;
  document.getElementById("btn1").innerText=b1;
  document.getElementById("btn2").innerText=b2;
  document.getElementById("btn1").onclick=function(){ f1(); play(); };
  document.getElementById("btn2").onclick=function(){ f2(); play(); };
  document.getElementById("sceneTitle").innerText = scene;
}

play();
</script>

</body>
</html>
