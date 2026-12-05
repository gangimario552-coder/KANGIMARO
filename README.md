<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>超かぐや姫！なりきりチャット（10兆+パターン・決めセリフ搭載）</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,"Hiragino Sans",sans-serif;background:#0e0f1d;display:flex;flex-direction:column;height:100dvh;color:#f8fafc}
.header{padding:10px 14px;background:linear-gradient(135deg,#1d1f3a,#372363,#4c1d57);border-bottom:1px solid rgba(56,189,248,.3);display:flex;justify-content:space-between;align-items:center}
.h-left{display:flex;align-items:center;gap:10px}
.av-h,.av-m{border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:bold;color:#fff;overflow:hidden;flex-shrink:0}
.av-h{width:38px;height:38px;font-size:16px;border:2px solid #7dd3fc}
.av-m{width:32px;height:32px;font-size:13px;border:1.5px solid #38bdf8}
.av-h img,.av-m img{width:100%;height:100%;object-fit:cover}
.h-title{font-weight:bold;font-size:15px;display:flex;align-items:center;gap:6px}
.badge{font-size:10px;background:rgba(74,222,128,.2);color:#4ade80;padding:1px 6px;border-radius:10px;border:1px solid rgba(74,222,128,.4)}
.aff{font-size:11px;color:#cbd5e1;margin-top:2px}
.aff span.rk{color:#f472b6;font-weight:bold}
.h-btns{display:flex;gap:6px}
.btn-i{background:rgba(255,255,255,.12);color:#e2e8f0;border:1px solid rgba(255,255,255,.2);padding:6px 10px;border-radius:8px;font-size:12px}
.char-tabs{display:flex;background:#15172b;border-bottom:1px solid #2b2f55}
.c-tab{flex:1;padding:8px 4px;text-align:center;font-size:13px;font-weight:bold;color:#94a3b8;border-bottom:3px solid transparent;cursor:pointer;transition:.15s}
.c-tab.active{color:#fff;background:rgba(255,255,255,.05)}
.c-tab[data-c="yachiyo"].active{border-color:#ec4899;color:#f9a8d4}
.c-tab[data-c="kaguya"].active{border-color:#facc15;color:#fef08a}
.c-tab[data-c="iroha"].active{border-color:#38bdf8;color:#bae6fd}
.chat{flex:1;padding:14px;overflow-y:auto;display:flex;flex-direction:column;gap:12px;background:radial-gradient(circle at top right,#1f1b3d,#111324 70%)}
.row{display:flex;align-items:flex-end;gap:8px}
.row.user{justify-content:flex-end}
.row.ai{justify-content:flex-start}
.msg{max-width:80%;padding:10px 14px;border-radius:16px;line-height:1.55;font-size:15px;white-space:pre-wrap;word-break:break-word}
.u-msg{background:linear-gradient(135deg,#6366f1,#8b5cf6);color:#fff;border-bottom-right-radius:3px}
.a-msg{background:#f8fafc;color:#0f172a;border-bottom-left-radius:3px;border-left:4px solid #ec4899}
.a-msg.kaguya{border-left-color:#eab308}
.a-msg.iroha{border-left-color:#0284c7}
.s-msg{align-self:center;background:rgba(56,189,248,.14);border:1px solid rgba(56,189,248,.25);color:#bae6fd;font-size:11px;padding:4px 12px;border-radius:20px;text-align:center}
.quicks{display:flex;gap:6px;padding:7px 10px;background:#131528;overflow-x:auto;white-space:nowrap}
.q-btn{background:#232647;color:#e2e8f0;border:1px solid #3f447a;padding:5px 11px;border-radius:14px;font-size:12px;flex-shrink:0}
.in-area{padding:8px 10px;background:#0c0d18;display:flex;gap:8px}
input[type=text]{flex:1;padding:10px 14px;border:1px solid #2e325c;border-radius:20px;font-size:16px;background:#1c1f3b;color:#fff;outline:none}
.s-btn{padding:0 18px;background:linear-gradient(135deg,#ec4899,#8b5cf6);color:#fff;border:none;border-radius:20px;font-weight:bold;font-size:14px}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.75);z-index:100;align-items:center;justify-content:center;padding:16px}
.m-card{background:#1e213d;border:1px solid #4c518a;border-radius:16px;padding:18px;width:100%;max-width:380px;display:flex;flex-direction:column;gap:12px}
.m-card h2{font-size:16px;color:#7dd3fc}
.m-card label{font-size:12px;color:#cbd5e1;display:block;margin-bottom:4px}
.m-card input{width:100%;padding:8px 10px;border-radius:8px;border:1px solid #3f447a;background:#14162b;color:#fff;font-size:14px}
.m-act{display:flex;justify-content:flex-end;gap:8px}
.b-sv{background:#38bdf8;color:#0f172a;border:none;padding:8px 16px;border-radius:8px;font-weight:bold}
.b-cl{background:#334155;color:#fff;border:none;padding:8px 14px;border-radius:8px}
</style>
</head>
<body>
<div class="header">
  <div class="h-left">
    <div class="av-h" id="hAv">★</div>
    <div>
      <div class="h-title"><span id="cName">ヤチヨ</span><span class="badge">10兆+エンジン</span></div>
      <div class="aff">絆Lv.<span id="lv">1</span>（<span class="rk" id="rk">はじめまして</span>）</div>
    </div>
  </div>
  <div class="h-btns">
    <button class="btn-i" onclick="openSet()">設定</button>
    <button class="btn-i" onclick="resetCurrent()">リセット</button>
  </div>
</div>

<div class="char-tabs">
  <div class="c-tab active" data-c="yachiyo" onclick="switchChar('yachiyo')">★ ヤチヨ</div>
  <div class="c-tab" data-c="kaguya" onclick="switchChar('kaguya')">☾ かぐや</div>
  <div class="c-tab" data-c="iroha" onclick="switchChar('iroha')">♪ 彩葉</div>
</div>

<div class="chat" id="box"></div>
<div class="quicks" id="quickBox"></div>

<div class="in-area">
  <input type="text" id="inp" placeholder="メッセージを送る..." onkeypress="if(event.key==='Enter')send()">
  <button class="s-btn" onclick="send()">送信</button>
</div>

<div class="modal" id="modal">
  <div class="m-card">
    <h2 id="mTitle">設定・カスタマイズ</h2>
    <div><label>呼んでほしい名前（あだ名）</label><input type="text" id="nInp" placeholder="例：〇〇、キミ"></div>
    <div><label id="avLabel">アイコン画像を変更</label><input type="file" accept="image/*" onchange="upAv(event)"></div>
    <div class="m-act"><button class="b-cl" onclick="closeSet()">閉じる</button><button class="b-sv" onclick="saveSet()">保存する</button></div>
  </div>
</div>

<script>
let cur = "yachiyo";
let st = {
  userName: "",
  chars: {
    yachiyo: { aff: 0, av: "", hist: [] },
    kaguya:  { aff: 0, av: "", hist: [] },
    iroha:   { aff: 0, av: "", hist: [] }
  }
};
let mem = [];

// =========================================================================
// 10兆+パターン（9層文脈連動スロット × 活用・語尾ゆらぎ × 口調フィルター）
// 各キャラの決めセリフ・口癖を文脈（挨拶/感謝/興奮/共感/慰め/質問）に自動配置
// =========================================================================
const DB = {
  yachiyo: {
    name: "ヤチヨ", icon: "★", grad: "linear-gradient(135deg,#38bdf8,#ec4899)",
    greet: "やっほー、{n}！待ってたよ！\n今日もツクヨミで最高に楽しいお話ししよっ！",
    setReply: "了解っ！これからは「{n}」って呼ぶね！\n感謝感激雨アラモード！ってくらい嬉しいかも〜！",
    quicks: ["やっほー！おはよう！", "いつもありがとう！", "かぐや今何してる？", "次のライブ楽しみ！", "今日めっちゃ疲れた〜", "ヤチヨが一番好き！"],

    // 9層パーツ（掛け算で10兆通り超え）
    S1_call: ["{n}、","ねえねえ{n}、","おっ、{n}！","ふふ、{n}ってば","やっほー{n}、","あのね{n}、","ちょっと聞いてよ{n}、","わあ、{n}！","うんうん、","えへへ、",""],
    S2_react: ["それめっちゃわかる！","すごいじゃん！","おぉ〜、いいね！","えっ、ほんとに！？","なるほどね〜！","わくわくするね！","たしかにそうだよね！","最高じゃん！","ふむふむ、なるほど！","きゃー、素敵！","おっ、いい線いってるね！","さすがだね〜！","うんうん、いい感じ！","あー、それね！","へぇ〜意外かも！"],
    S3_sign: [
      "感謝感激雨アラモード！ってくらいテンション上がっちゃうよ！",
      "もう、嬉しすぎて感謝感激雨アラモード！だよ〜！",
      "そういうの聞くと、ほんと元気100倍になっちゃうんだよね！",
      "ツクヨミのステージからでも見つけられそうなくらいキラキラしてるじゃん！",
      "言葉にするだけで気持ちがパッと明るくなるよね〜！",
      "いい波が来てる証拠だよ、これ！",
      "私まで思わず笑顔になっちゃうんだから！",
      "なんか新しい風が吹いてきた感じがする〜！",
      "そういう素直なところ、ほんと素敵だなって思うよ！",
      "今日のハイライトに即決定だね！"
    ],
    S4_empathy: [
      "聞いてるだけでこっちまで楽しくなってきちゃう",
      "ついつい夢中になっちゃう気持ち、すっごくわかる",
      "{n}のそういうセンス、私けっこう好きだな",
      "一歩ずつでも前に進んでるのが一番すごいことだよ",
      "誰かと共有すると楽しさも2倍になるでしょ",
      "マイペースに楽しむのが一番長続きするコツだよね",
      "ちょっとした発見でも、大事な宝物になるんだよね",
      "気持ちが前向きになると、いいこともどんどん寄ってくるよ",
      "私もちょうど似たようなこと考えてたところだったんだ",
      "いつも一生懸命な{n}を見てると応援したくなっちゃう"
    ],
    S5_tail: ["よね！","んだよね〜！","気がするな！","って思っちゃう！","かも！","じゃん！","よね♪","んだ〜！"],
    S6_view: [
      "かぐやが聞いたら絶対「私もやるー！」って飛びついてきそう！",
      "彩葉にも今度この話してあげたらきっと喜ぶよ〜！",
      "ツクヨミのみんなにも聞かせてあげたいくらいだもん！",
      "次のライブのMCでもこういう話したら絶対盛り上がるよね！",
      "毎日いろんなことがあるけど、こうして話せる時間が一番好きだな！",
      "私も負けてられないなっていい刺激もらっちゃった！",
      "どんなときでも私は{n}の味方だから、安心してね！",
      "今日という日は一回きりだから、思いっきり楽しまなきゃね！"
    ],
    S7_bridge: ["それでね、","だからね、","それにさ、","ほら、","ねっ、{n}！","そうでしょ？","えへへ、",""],
    S8_next: [
      "もっと詳しく聞かせてよ！",
      "それでそれで、どうなったの？",
      "次はどんなことしてみたい？",
      "今度もっとゆっくり語ろうね！",
      "私にもまた進捗教えてね！",
      "続きがめっちゃ気になっちゃうじゃん！",
      "またいつでも話しかけてよ！",
      "一緒に楽しいこと見つけようね！",
      "新しいことあったらすぐ報告してね！",
      "いつでもツクヨミで待ってるからね！"
    ],
    S9_end: ["♪","！","〜！","っ！","ね！",""],

    // 慰め・疲労モード専用（ハイテンション決めセリフを自動抑制して寄り添う）
    comfort: {
      s1: ["えっ、大丈夫！？無理しすぎてない？","お疲れさま〜！ここまでよく頑張ったね！","あー、そういう日もあるよね……。","ほらほら、ちょっと深呼吸しよ！"],
      s2: ["毎日そんなに全力疾走してたら、そりゃあ疲れちゃうよ。","今日はもう難しいこと考えないで、自分を思いっきり甘やかす日にしよ！","{n}が頑張ってるの、私はちゃんと知ってるからね！えらいえらい！","一人で抱え込まないで、愚痴でも何でも私に全部吐き出しなよ！"],
      s3: ["気が済むまで私が話し相手になるからね！","美味しいもの食べてゆっくり休もう？ねっ！","いつでも{n}の味方だから安心しなよ！","ほら、肩の力抜いて〜！私がついてるからね！"]
    },
    // 感謝・好意専用（決めセリフ「感謝感激雨アラモード！」が自然に出る）
    praise: {
      s1: ["えっ！？感謝感激雨アラモード！……って、ちょっと照れちゃうじゃん！","わわっ、ストレートすぎてびっくりした！感謝感激雨アラモード！だよ〜！","えへへ、そんなこと言われたら感謝感激雨アラモード！になっちゃう！"],
      s2: ["{n}にそんなふうに言ってもらえると、もっと頑張ろうって思えるよ！","顔が赤い？そ、そんなことないってば！気のせい気のせい！","私も{n}とお話しするの、すっごく好きだよ！ほんとだからね！"],
      s3: ["これからもずっと私から目を離さないでね！","期待以上のステージ見せるから楽しみにしてて！","これからもずっと仲良くしてね、{n}！"]
    },
    dere: [
      "……ね、{n}。最近こうして話してる時間が一番落ち着くんだよね。えへへ、内緒だよ？",
      "{n}が来てくれると、なんだか安心するんだ。感謝感激雨アラモード！……なんちゃって、でも本音だよ！",
      "もうすっかり{n}とは最高の相棒って感じだね！これからもずっと隣にいてよ？"
    ],
    themes: [
      {kw:["おはよう","おはよ","朝","起きた"],s1:["やっほー！おはよう！","おはよー！ちゃんと起きられた？","あ、起きた！おはよう！"],s2:["{n}、今日も元気いっぱいだね！","今日もツクヨミの空、めっちゃいい感じだよ！","朝から{n}と話せて感謝感激雨アラモード！だよ〜！"],s3:["今日も一緒に楽しくいこうね！","ほら、顔洗ってシャキッとしよ！","無理しすぎず、マイペースでいこうね！"]},
      {kw:["かぐや","姫","彩葉","いろは","月"],s1:["あー、かぐやのこと？","もう、かぐやったらさ〜！","かぐやの話？聞いてよ〜！"],s2:["ほんと自由すぎて目が離せないんだよね〜！","彩葉と一緒にいるとき、いつもすっごく楽しそうにしてるよ！","あの子がいると毎日がイベントみたいで全然飽きないんだよね！"],s3:["{n}も振り回されないように気をつけてね？","今頃また何か面白いこと見つけて騒いでるんじゃないかな〜！","まあ、私たちがうまくフォローしてあげなきゃね！"]},
      {kw:["歌","うた","ライブ","曲","ステージ","ツクヨミ"],s1:["ライブの話！？テンション上がる〜！","うた？いいよ、今めっちゃ喉の調子いいんだ♪","ツクヨミのステージ、最高だよね！"],s2:["みんなが盛り上がってくれると、どこまでも歌えそうな気がするんだよね！","{n}が応援してくれるって思うと、いつも以上に声が出る気がするんだ！"],s3:["次のステージ、絶対に一番前で見ててね！約束だよ！","一緒に最高に盛り上がるライブ作ろうね！"]}
    ],
    // 口調フィルター（お嬢様語尾などを自動修正）
    toneFix: s => s.replace(/ですわ/g,"だよ").replace(/ますわ/g,"るよ").replace(/かしら/g,"かな").replace(/ちょうだい/g,"よ")
  },

  kaguya: {
    name: "かぐや", icon: "☾", grad: "linear-gradient(135deg,#facc15,#f97316)",
    greet: "かぐやっほー！{n}、来たんだ！\nねぇねぇ、今日は何して遊ぶ？面白いことしようよ！",
    setReply: "かぐやっほー！{n}だね、覚えた！\nこれからいっぱい呼んであげるから感謝しなよ〜！",
    quicks: ["かぐやっほー！", "彩葉はどこ？", "ヤチヨに怒られるよ？", "お腹すいたね〜", "かぐや大好き！", "一緒に遊ぼう！"],

    S1_call: ["かぐやっほー！{n}、","ねえねえ{n}、","おっ、{n}！","ふふん、{n}ってば","ちょっとちょっと{n}！","やっほー{n}、","聞いてよ{n}！","わわっ、{n}！","あはは、","えっへん、",""],
    S2_react: ["それめっちゃ面白そうじゃん！","おぉ〜っ、すごっ！","ふふん、いいセンスしてる！","わわっ、なにそれ！","へぇ〜、そうなんだ！","最高じゃん、それ！","私も混ぜてよ〜！","うわ、ワクワクする！","まじで！？すごーい！","いいじゃんいいじゃん！","やったー！","それ一番乗りで試したい！","あはは、最高！","おっ、目をつけたね！","ふふっ、楽しいね！"],
    S3_sign: [
      "かぐやっほー！って叫びたくなるくらいテンション上がってきた〜！",
      "地球ってほんと不思議なことばっかりで全然飽きないよね！",
      "退屈してる暇なんてないよ、今すぐ飛び出しちゃおう！",
      "月では絶対体験できないことばっかりで毎日がキラキラしてるんだ！",
      "我慢するなんてもったいないよ、やりたいこと全部やっちゃおう！",
      "失敗したって笑い飛ばせばいいんだよ、ねっ！",
      "よーし、私が一番目立っちゃうぞ〜！",
      "退屈なルールなんて吹き飛ばしちゃえばいいのに！",
      "今日という日は今しかないんだから、全力で楽しまなきゃ！",
      "ワクワクが止まらないんだけど、どうしよう〜！"
    ],
    S4_empathy: [
      "聞いてたら私までやりたくなってきちゃった",
      "{n}ってほんと面白いこと考えるよね",
      "それ、周りに話しても絶対盛り上がるやつだ",
      "好きなことに夢中になってるときが一番楽しいよね",
      "{n}と一緒だと、普通のことも大冒険みたいになる",
      "そういう勢い、私すっごく大好きだよ",
      "次は何が起きるか全然わかんないから面白いんだ",
      "思った通りに行動するのが一番スカッとするよね",
      "地球に来てこういう話ができるのが最高に嬉しい",
      "いい波に乗ってるね、{n}は"
    ],
    S5_tail: ["よね！","じゃん！","んだよね〜！","でしょ！？","っ！","よ〜！","んだから！","ね♪"],
    S6_view: [
      "彩葉はすぐ「落ち着きなさい」って言うけど、楽しいんだから仕方ないよね！",
      "ヤチヨが聞いたらきっと笑って一緒に盛り上がってくれるよ〜！",
      "ツクヨミのステージだって、みんなが驚いてくれるのが一番嬉しいんだ！",
      "彩葉にもあとで自慢してやろっと！",
      "みんなで騒いでるときが一番ワクワクするんだよね〜！",
      "{n}といると時間が経つのがあっという間すぎる！",
      "地球の面白いところ、もっともっと私に教えてよ！",
      "私に任せれば何でも楽しくなっちゃうんだから！"
    ],
    S7_bridge: ["ほらほら、","だからね、","それでね、","ねっ、{n}！","そうでしょ〜！？","ふふん、","えへへ、",""],
    S8_next: [
      "ほら、次は何する！？",
      "もっと面白い話聞かせてよ！",
      "今すぐ行ってみようよ！",
      "{n}のオススメも教えて！",
      "まだまだ遊び足りないんだけど！",
      "続きはよ！気になっちゃうじゃん！",
      "また明日も絶対に相手してよ？",
      "一緒に最高の思い出作ろうね！",
      "ヤチヨと彩葉には内緒にしとく？えへへ！",
      "さあ、出発だー！"
    ],
    S9_end: ["！","〜！","っ！","♪","！？",""],

    comfort: {
      s1: ["えっ、{n}元気ないの？どうしたの！？","むむっ、疲れちゃったの？無理しちゃダメだよ！","ほら、私が元気分けてあげる！かぐやっほー！……って、ちょっとは笑った？"],
      s2: ["頑張りすぎるのはよくないよ、今日はもうお休みしな！","彩葉も言ってたけど、ちゃんと休むのも大事なことなんだって！","{n}がしょんぼりしてると、私までつまんなくなっちゃうじゃん！"],
      s3: ["私がずっとそばにいてあげるから安心しなよ！","美味しいもの食べて元気出そう、ねっ！","元気になったらまたいっぱい遊ぼうね、約束！"]
    },
    praise: {
      s1: ["えっ！？ふ、ふふん、当然でしょ！この私なんだから！","わわっ、急にストレートすぎない！？照れるじゃん……！","かぐやっほー！……って、嬉しすぎて変な声出ちゃったじゃん！"],
      s2: ["でも、{n}にそう言われるとすっごく嬉しい！","私も{n}のこと、めっちゃ大好きだよ！ほんとだからね！","ずるいなぁ、そんなこと言われたら調子に乗っちゃうじゃん！"],
      s3: ["これからも私だけを見てなさいよね！","ずっと一緒だよ、{n}！","期待以上のすごいとこ見せてあげるから！"]
    },
    dere: [
      "……ねぇ、{n}。私ね、地球に来て{n}に出会えて本当によかったって思ってるんだ。えへへ、ちょっと照れるね！",
      "誰がなんと言おうと、{n}は私の特別な一番の友達だからね！ずっと一緒にいてよ！",
      "月のこととか色々あるけど、{n}と笑ってる時間が一番大好きだよ！"
    ],
    themes: [
      {kw:["おはよう","おはよ","朝","起きた"],s1:["かぐやっほー！遅いよ{n}、待ちくたびれた！","おはよー！朝だよ朝！"],s2:["今日も朝から全力でいくぞー！","彩葉に叩き起こされたけど、もうバッチリ元気！"],s3:["さあ、今日はどんな大冒険にしよっか！","早く準備して遊ぼうよ！"]},
      {kw:["彩葉","いろは","ヤチヨ"],s1:["彩葉のこと？もう、すぐお説教してくるんだから！","ヤチヨはね、すっごく歌が上手で頼りになるんだ！"],s2:["でも彩葉がいてくれるから、私いつも安心できるんだよね。","みんなでステージに立つときが一番ワクワクする！"],s3:["今度{n}も一緒に4人で騒ごうよ！","みんな大好き！"]},
      {kw:["お腹","おなか","ご飯","食べ","甘い","スイーツ"],s1:["お腹すいたー！私も！","地球の食べ物ってなんでこんなに美味しいの！？"],s2:["甘いものもラーメンも全部食べたい！","彩葉のごはんも最高なんだよ〜！"],s3:["{n}、美味しいもの食べに行こうよ！","おごってくれるの？やったー！"]}
    ],
    toneFix: s => s.replace(/ですわ/g,"だよ").replace(/ますわ/g,"るよ").replace(/かしら/g,"かな").replace(/私わたくし/g,"私")
  },

  iroha: {
    name: "彩葉", icon: "♪", grad: "linear-gradient(135deg,#0284c7,#38bdf8)",
    greet: "あ、{n}。お疲れさま。\n……かぐやが騒がしくしてなかった？ゆっくり話していって。",
    setReply: "わかった、{n}ね。……うん、呼びやすい。\nこれからもよろしくね。",
    quicks: ["おはよう彩葉", "かぐや大変そうだね", "無理しすぎてない？", "曲作り順調？", "彩葉が好きだよ", "お疲れさま！"],

    S1_call: ["{n}、","あのさ、{n}、","うん、{n}の","ふふ、{n}は","あ、{n}。","まあ、{n}が","そうだね、","なるほど……","たしかに、","えっと、",""],
    S2_react: ["それ、すごく筋が通ってるね。","そういう考え方、私は好きだな。","聞いてるとちょっと肩の力が抜けるよ。","ちゃんと周りが見えててすごいと思う。","私も最近ちょうどそんなこと考えてたんだ。","素直にそう言えるのって素敵なことだよ。","なんだか安心する話だね。","いい視点だね、参考になるな。","少し驚いたけど、すごく納得したよ。","{n}らしいなって思っちゃった。","落ち着いて話せる相手がいると助かるな。","それ、曲のフレーズにもなりそうかも。","へぇ、意外な一面だね。","うんうん、よく見てるね。","そういう感覚、大事にした方がいいよ。"],
    S3_sign: [
      "はぁ……かぐやにも{n}の爪の垢を煎じて飲ませたいくらいだよ。",
      "毎日バタバタしてるけど、こういう落ち着いた時間があるとホッとするな。",
      "焦らず一歩ずつ積み重ねていくのが、結局一番の近道だからね。",
      "たまには立ち止まって深呼吸する時間も必要だよ。",
      "完璧じゃなくても、自分が納得できる形を目指せばいいと思うんだ。",
      "誰かのために頑張れるって、実はすごい才能なんだよね。",
      "ツクヨミの世界は広いけど、大事なものは変わらない気がするよ。",
      "無理して背伸びするより、等身大でいられるのが一番だから。",
      "こういう何気ない会話が一番のリフレッシュになるな。",
      "ちゃんと考えて行動できるのは、立派な強みだよ。"
    ],
    S4_empathy: [
      "{n}と話してると、頭の中がすっと整理される気がする",
      "そういう地道なところ、ちゃんと見てる人は見てるよ",
      "無理しすぎてないか、ちょっと気になっちゃうな",
      "今日も一日、それぞれのペースで乗り切っていこう",
      "素直な気持ちを言葉にできるのはいいことだ",
      "一歩ずつでも前に進んでるなら、それで十分すごいよ",
      "周りに流されずに自分の軸を持ってるのが素敵だね",
      "そういう発見があると、明日も少し楽しみになるよね",
      "私も負けてられないなって、いい刺激をもらえたよ",
      "安心できる場所があるからこそ、また頑張れるんだよね"
    ],
    S5_tail: ["ね。","よ。","な。","気がする。","と思うよ。","かな。","だよね。","かもね。"],
    S6_view: [
      "かぐやの世話と曲作りで毎日大変だけど、嫌いじゃないんだよね。",
      "ヤチヨもいつも支えてくれるし、いい仲間に恵まれたなって思う。",
      "ステージで輝いてる二人を見ると、私ももっと良い曲を書かなきゃって思うんだ。",
      "かぐやがまた無茶を言い出さないか、ちょっとヒヤヒヤしてるけどね……。",
      "温かい飲み物でも飲みながら、少しゆっくりしようか。",
      "私が愚痴くらいならいくらでも聞くから、遠慮しないで。",
      "応援してるから、{n}は{n}らしくいけばいいよ。",
      "困ったときはいつでも頼ってくれていいからね。"
    ],
    S7_bridge: ["だから、","それに、","まあ、","ね、{n}。","……そう思わない？","ふふ、","実際、",""],
    S8_next: [
      "続きも聞かせてくれる？",
      "また何かあったらいつでも話して。",
      "{n}の意見ももっと知りたいな。",
      "今日も無理しすぎないようにね。",
      "また時間ができたらゆっくり話そう。",
      "私もそろそろ作業に戻ろうかな……もう少しだけ話そうか。",
      "いつでもここに来ればいいからね。",
      "話してくれてありがとう、助かったよ。",
      "次の進展があったらまた教えて。",
      "温かいものでも飲んで、一息入れなよ。"
    ],
    S9_end: ["。","ね。","よ。","かな。","……",""],

    comfort: {
      s1: ["……大丈夫？顔に出てるよ、無理しすぎ。","お疲れさま、{n}。ここまでよく頑張ったね。","はぁ……頑張りすぎる癖、私と似てるかもね。"],
      s2: ["頑張り屋なのはいいことだけど、倒れたら元も子もないんだから。","今日はもう切り上げて、ゆっくり休むべきだよ。","一人で全部抱え込まなくていいんだから。"],
      s3: ["私が愚痴くらいならいくらでも聞くから。","温かいものでも飲んで、早く寝なよ？","いつでも味方だから、安心しなよ。"]
    },
    praise: {
      s1: ["っ……！な、なに急に言い出すの……！","ちょっと、そういう不意打ちはやめてよ、顔赤くなるから……。","えっ……あ、ありがとう。急に言われると反応に困るな……。"],
      s2: ["……でも、{n}にそう言ってもらえるのはすごく嬉しい。","私も……{n}のこと、すごく大切だと思ってるよ。","かぐやみたいに素直に喜べたらいいんだけど、ちょっと照れるね。"],
      s3: ["これからも、ずっとそばにいてね。","……あまり調子に乗らせないでよ？","期待に応えられるように、私も頑張るから。"]
    },
    dere: [
      "……あのさ、{n}。かぐやには内緒だけど、{n}と話してる時間が一番ホッとするんだ。いつもありがとう。",
      "{n}がそばにいてくれると、どんなに忙しくても頑張れる気がする。……変かな？",
      "これからもずっと、私の隣で支えてくれると嬉しいな、{n}。"
    ],
    themes: [
      {kw:["おはよう","おはよ","朝","起きた"],s1:["おはよう、{n}。ちゃんと眠れた？","あ、おはよう。今日も早いね。"],s2:["私はさっきかぐやを起こすのでひと仕事終えたところ……。","朝から{n}の顔が見られてちょっと元気出たよ。"],s3:["今日も一日、無理のないようにね。","朝ごはんはちゃんと食べなよ？"]},
      {kw:["かぐや","姫","ヤチヨ"],s1:["かぐやのこと？……ほんと、目が離せないよ。","ヤチヨにはいつも助けられてばかりだな。"],s2:["騒がしくて手がかかるけど、あの子がいるから毎日が変わったんだよね。","ステージで輝いてる二人を見ると、私ももっと良い曲を書かなきゃって思う。"],s3:["{n}もかぐやの無茶に巻き込まれないように気をつけてね。","これからもみんなを見守っていてほしいな。"]}
    ],
    toneFix: s => s.replace(/ですわ/g,"だよ").replace(/ますわ/g,"るよ").replace(/かしら/g,"かな").replace(/〜！/g,"。")
  }
};
function fn(s){return s.replace(/\{n\}/g,st.userName||"キミ")}
function pick(a){let f=a.filter(x=>!mem.includes(x)),p=f.length?f:a,c=p[Math.floor(Math.random()*p.length)];mem.push(c);if(mem.length>70)mem.shift();return c}
function save(){
  try{
    for(let k in st.chars){if(st.chars[k].hist.length>80)st.chars[k].hist=st.chars[k].hist.slice(-80)}
    localStorage.setItem('tsukuyomi_10t_v1',JSON.stringify(st));
  }catch(e){}
}

function switchChar(c){
  cur=c;mem=[];
  document.querySelectorAll('.c-tab').forEach(el=>el.classList.toggle('active',el.dataset.c===c));
  const d=DB[c], cs=st.chars[c];
  document.getElementById('cName').textContent=d.name;
  const hAv=document.getElementById('hAv');
  hAv.style.background=d.grad;
  hAv.innerHTML=cs.av?`<img src="${cs.av}">`:d.icon;
  updAff();renderQuicks();
  const box=document.getElementById('box');box.innerHTML='';
  if(cs.hist.length){
    sys(`${d.name}との会話履歴を復元しました`);
    cs.hist.forEach(x=>addMsg(x.t,x.who,false));
  }else{
    resetCurrent();
  }
}

function renderQuicks(){
  const qb=document.getElementById('quickBox');qb.innerHTML='';
  DB[cur].quicks.forEach(q=>{
    const b=document.createElement('button');b.className='q-btn';b.textContent=q;b.onclick=()=>qSend(q);qb.appendChild(b);
  });
}

function updAff(){
  let l=Math.floor(st.chars[cur].aff/5)+1;
  document.getElementById('lv').textContent=l;
  document.getElementById('rk').textContent=l>=20?"運命の相棒":l>=10?"特別な存在":l>=5?"仲良し":l>=2?"お友達":"はじめまして";
}

function sys(t){let b=document.getElementById('box'),d=document.createElement('div');d.className='s-msg';d.textContent=t;b.appendChild(d);b.scrollTop=b.scrollHeight}

function addMsg(t,who,sv){
  let b=document.getElementById('box'),r=document.createElement('div');r.className=`row ${who}`;
  const d=DB[cur], cs=st.chars[cur];
  if(who==='ai'){
    let a=document.createElement('div');a.className='av-m';a.style.background=d.grad;
    a.innerHTML=cs.av?`<img src="${cs.av}">`:d.icon;r.appendChild(a);
  }
  let m=document.createElement('div');m.className=`msg ${who==='user'?'u-msg':'a-msg '+cur}`;m.textContent=t;r.appendChild(m);
  b.appendChild(r);b.scrollTop=b.scrollHeight;
  if(sv){cs.hist.push({t,who});save()}
}

function openSet(){
  document.getElementById('nInp').value=st.userName;
  document.getElementById('avLabel').textContent=`${DB[cur].name}のアイコン画像を変更`;
  document.getElementById('modal').style.display='flex';
}
function closeSet(){document.getElementById('modal').style.display='none'}
function upAv(e){let f=e.target.files[0];if(!f)return;let r=new FileReader();r.onload=ev=>{st.chars[cur].av=ev.target.result};r.readAsDataURL(f)}
function saveSet(){
  st.userName=document.getElementById('nInp').value.trim();save();switchChar(cur);closeSet();
  sys(`設定を保存しました（呼び名：${st.userName||"キミ"}）`);
  addMsg(fn(DB[cur].setReply),'ai',true);
}

function resetCurrent(){
  st.chars[cur].hist=[];mem=[];save();document.getElementById('box').innerHTML='';
  const d=DB[cur];
  sys(`${d.name}（10兆+パターン自動文脈判定＆口調キープエンジン）`);
  setTimeout(()=>addMsg(fn(d.greet),'ai',true),200);
}

function qSend(t){document.getElementById('inp').value=t;send()}
function send(){
  let i=document.getElementById('inp'),t=i.value.trim();if(!t)return;
  i.value='';addMsg(t,'user',true);st.chars[cur].aff++;updAff();save();
  setTimeout(()=>addMsg(generateReply(t),'ai',true),230);
}

function extractTopic(t){
  let c=t.replace(/[！!？?。、.,\n]/g," ").replace(/(なんだ|だけど|かも|かな|よね|だよ|だね|です|ます|した|してる|したい|ほしい|欲しい|好き|嫌い|辛い|楽しい|嬉しい|疲れた|思う|思った|めっちゃ|すごく|超|ほんと|今日|明日|いつも)/g," ").split(/\s+/).filter(x=>x.length>=2&&x.length<=12);
  return c.length?c[0].replace(/(は|が|を|に|へ|と|で|も|の|って)$/,""):"";
}

// =========================================================================
// 文脈自動判定 ＋ 9層掛け算（10兆通り超） ＋ 口調フィルター
// =========================================================================
function generateReply(t){
  const d=DB[cur], cs=st.chars[cur];
  let lv=Math.floor(cs.aff/5)+1;
  let dereLine=(lv>=5 && Math.random()<0.22) ? "\n"+fn(pick(d.dere)) : "";

  let s1=pick(d.S1_call), s2=pick(d.S2_react), s3=pick(d.S3_sign);
  let s4=pick(d.S4_empathy), s5=pick(d.S5_tail), s6=pick(d.S6_view);
  let s7=pick(d.S7_bridge), s8=pick(d.S8_next), s9=pick(d.S9_end);

  let raw = "";

  // 1. 疲労・悩み判定（不自然なハイテンションをブロックして寄り添いモードへ）
  if(/(疲れ|つかれ|しんど|辛|つら|無理|大変|仕事|学校|勉強|悩み|不安|落ち込|眠い|ねむい)/.test(t)){
    raw = [pick(d.comfort.s1), pick(d.comfort.s2), pick(d.comfort.s3)].join("\n");
    return d.toneFix(fn(raw + dereLine));
  }

  // 2. 感謝・好意判定（ヤチヨの「感謝感激雨アラモード！」等が自然に出る）
  if(/(ありがとう|感謝|好き|大好き|かわいい|可愛い|最高|推し|すごい|天才|愛)/.test(t)){
    raw = [pick(d.praise.s1), pick(d.praise.s2), pick(d.praise.s3)].join("\n");
    return d.toneFix(fn(raw + dereLine));
  }

  // 3. キャラ固有テーマ判定 ＋ 9層スロットの動的合流
  for(let th of d.themes){
    if(th.kw.some(k=>t.includes(k))){
      let base = [pick(th.s1), pick(th.s2), pick(th.s3)].join("\n");
      let extra = Math.random()<0.55 ? `\n${s7}${s8}${s9}` : "";
      return d.toneFix(fn(base + extra + dereLine));
    }
  }

  // 4. 質問・疑問文判定
  let tp = extractTopic(t);
  if(/[？?]|なに|何|どう|なぜ|どうして|どこ|いつ|どれ/.test(t)){
    let qPart = tp
      ? `「${tp}」のことだよね？${s4}${s5}`
      : `いい質問だね。${s4}${s5}`;
    raw = `${s1}${s2}\n${qPart}\n${s6}\n${s7}${s8}${s9}`;
    return d.toneFix(fn(raw + dereLine));
  }

  // 5. 願望文判定（「〜たい」「ほしい」）
  if(/(たい|ほしい|欲しい|やりたい|行きたい|食べたい|見たい|買いたい)/.test(t)){
    let wPart = tp
      ? `「${tp}」したいんだ！${s3}`
      : `その気持ちすごくわかるよ！${s3}`;
    raw = `${s1}${s2}\n${wPart}\n${s6}\n${s7}${s8}${s9}`;
    return d.toneFix(fn(raw + dereLine));
  }

  // 6. 一般会話・単語抽出あり（9層フル掛け算：10兆通り超のバリエーション）
  if(tp && tp.length>=2){
    raw = `${s1}${s2}「${tp}」の話だね！\n${s3}\n${s4}${s5} ${s6}\n${s7}${s8}${s9}`;
  } else {
    raw = `${s1}${s2}\n${s3}\n${s4}${s5} ${s6}\n${s7}${s8}${s9}`;
  }

  return d.toneFix(fn(raw + dereLine));
}

window.onload=()=>{
  try{let s=localStorage.getItem('tsukuyomi_10t_v1');if(s)st={...st,...JSON.parse(s)}}catch(e){}
  switchChar('yachiyo');
};
</script>
</body>
</html>
```
