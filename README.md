<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>謎の生物育成アプリ</title>
<style>
  body {
    font-family: "Hiragino Kaku Gothic ProN", sans-serif;
    background: linear-gradient(120deg, #a1c4fd, #c2e9fb);
    text-align: center;
    padding: 40px;
  }
  #creature {
    font-size: 120px;
    cursor: pointer;
    transition: transform 0.2s;
  }
  #creature:active {
    transform: scale(0.9);
  }
  #message {
    margin-top: 20px;
    font-size: 20px;
  }
  #level {
    margin-top: 10px;
    font-weight: bold;
  }
</style>
</head>
<body>

<h1>🧪 謎の生物育成</h1>
<p>クリックして育てよう</p>

<div id="creature">🥚</div>

<div id="level">Lv.0</div>
<div id="message">……</div>

<script>
let level = 0;

const stages = [
  { emoji: "🥚", msg: "まだ何も起きていない…" },
  { emoji: "🐣", msg: "殻が割れた！" },
  { emoji: "🐥", msg: "ちょっと歩けるようになった" },
  { emoji: "🐤", msg: "こっちを見るようになった" },
  { emoji: "🦆", msg: "別の生き物になった気がする" },
  { emoji: "🦅", msg: "空を見上げている…" },
  { emoji: "🐉", msg: "進化の方向おかしくない？" }
];

const creature = document.getElementById("creature");
const message = document.getElementById("message");
const levelText = document.getElementById("level");

creature.addEventListener("click", () => {
  if (level < stages.length - 1) {
    level++;
  } else {
    level = 0; // ループ
  }

  creature.textContent = stages[level].emoji;
  message.textContent = stages[level].msg;
  levelText.textContent = `Lv.${level}`;
});
</script>

</body>
</html>
# animal-app
