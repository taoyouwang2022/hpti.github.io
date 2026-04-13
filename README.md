[测试.html](https://github.com/user-attachments/files/26676962/default.html)
# hpti.github.io<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🔮 霍格沃茨命运启示录 🔮</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700&family=Spectral:ital,wght@0,400;0,700;1,400&display=swap');

        :root {
            --gold-primary: #d4af37;
            --gold-light: #f9eac3;
            --magic-dark: #05080f;
            --glass-bg: rgba(10, 15, 25, 0.7);
            --border-color: rgba(212, 175, 55, 0.3);
            --text-main: #e8e6e3;
            --text-sub: #8b9bb4;
        }

        body {
            background-color: var(--magic-dark);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            color: var(--text-main);
            font-family: 'Spectral', serif;
            box-sizing: border-box;
            overflow-x: hidden;
            position: relative;
        }

        /* 动态星空粒子背景 */
        body::before, body::after {
            content: "";
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background-image: 
                radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px),
                radial-gradient(white, rgba(255,255,255,.15) 1px, transparent 2px),
                radial-gradient(white, rgba(255,255,255,.1) 2px, transparent 3px);
            background-size: 550px 550px, 350px 350px, 250px 250px;
            background-position: 0 0, 40px 60px, 130px 270px;
            z-index: -1;
            opacity: 0.4;
            animation: backgroundFly 60s linear infinite;
        }

        body::after {
            background-size: 300px 300px, 200px 200px, 150px 150px;
            background-position: 100px 100px, 10px 10px, 50px 50px;
            animation: backgroundFly 30s linear infinite reverse;
            opacity: 0.2;
        }

        @keyframes backgroundFly {
            from { background-position: 0 0, 40px 60px, 130px 270px; }
            to { background-position: 550px 1100px, 40px 1160px, 130px 1370px; }
        }

        /* 玻璃拟态主容器 */
        #app {
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            border: 1px solid var(--border-color);
            padding: 50px 40px;
            width: 100%;
            max-width: 680px;
            border-radius: 20px;
            text-align: center;
            position: relative;
            box-shadow: 0 15px 35px rgba(0,0,0,0.5), inset 0 0 15px rgba(212,175,55,0.1);
            overflow: hidden;
            animation: appAppear 1s ease-out forwards;
            opacity: 0;
            transform: translateY(20px);
        }

        @keyframes appAppear {
            to { opacity: 1; transform: translateY(0); }
        }

        #app::before {
            content: "";
            position: absolute;
            top: 0; left: -100%;
            width: 100%; height: 2px;
            background: linear-gradient(90deg, transparent, var(--gold-primary), transparent);
            animation: magicLine 4s linear infinite;
        }

        @keyframes magicLine {
            to { left: 100%; }
        }

        h1 {
            font-family: 'Cinzel Decorative', cursive;
            color: var(--gold-primary);
            font-weight: 700;
            font-size: 2.4em;
            margin-bottom: 10px;
            letter-spacing: 3px;
            text-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
        }

        .subtitle {
            color: var(--text-sub);
            font-size: 1.1em;
            margin-bottom: 50px;
            font-style: italic;
            letter-spacing: 1px;
        }
        
        .question-container {
            position: relative;
            margin-bottom: 40px;
            transition: transform 0.6s ease, opacity 0.6s ease;
        }

        .question-fade-out {
            opacity: 0;
            transform: translateX(-100px) scale(0.9);
            pointer-events: none;
            position: absolute;
            width: 100%;
        }

        .question-fade-in {
            animation: questionFlyIn 0.6s ease-out forwards;
        }

        @keyframes questionFlyIn {
            from { opacity: 0; transform: translateX(100px) scale(0.9); }
            to { opacity: 1; transform: translateX(0) scale(1); }
        }

        .question-text {
            font-size: 1.4em;
            line-height: 1.6;
            color: #fff;
            background: rgba(0,0,0,0.3);
            padding: 25px;
            border-radius: 10px;
            border-left: 3px solid var(--gold-primary);
            text-align: left;
        }
        
        #options-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .option-btn {
            display: block;
            width: 100%;
            padding: 18px 25px;
            background: rgba(255, 255, 255, 0.03);
            color: #dcdcdc;
            border: 1px solid rgba(74, 85, 104, 0.5);
            border-radius: 12px;
            font-size: 1.1em;
            font-family: 'Spectral', serif;
            cursor: pointer;
            text-align: left;
            line-height: 1.5;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            box-sizing: border-box;
        }

        .option-btn:hover {
            border-color: var(--gold-primary);
            color: #fff;
            background: rgba(212, 175, 55, 0.08);
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.3);
            transform: translateY(-2px);
        }

        .option-btn::after {
            content: "";
            position: absolute;
            top: 0; left: -100%;
            width: 50%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            transition: none;
        }

        .option-btn:hover::after {
            left: 100%;
            transition: left 0.6s ease-in-out;
        }

        .option-btn:active {
            transform: scale(0.97) translateY(1px);
            box-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
            background: rgba(212, 175, 55, 0.15);
        }
        
        #progress-container {
            margin-top: 40px;
            border-top: 1px solid rgba(255,255,255,0.1);
            padding-top: 20px;
            display: flex;
            justify-content: flex-end;
            align-items: center;
            gap: 10px;
        }

        #progress-bar-bg {
            width: 150px;
            height: 6px;
            background: rgba(255,255,255,0.1);
            border-radius: 3px;
            overflow: hidden;
        }

        #progress-bar-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #aa8222, var(--gold-primary));
            transition: width 0.4s ease;
            box-shadow: 0 0 10px rgba(212, 175, 55, 0.5);
        }

        #progress-text {
            font-size: 0.9em;
            color: var(--text-sub);
            font-style: italic;
        }

        /* 结果页特效 */
        .result-nickname {
            font-family: 'Cinzel Decorative', cursive;
            font-size: 3.2em;
            font-weight: 700;
            margin: 25px 0 10px 0;
            letter-spacing: 4px;
            background: linear-gradient(90deg, #b08d45 0%, var(--gold-light) 25%, var(--gold-primary) 50%, var(--gold-light) 75%, #b08d45 100%);
            background-size: 200% auto;
            color: transparent;
            -webkit-background-clip: text;
            background-clip: text;
            animation: goldShine 3s linear infinite;
            filter: drop-shadow(0 0 15px rgba(212, 175, 55, 0.7));
        }

        @keyframes goldShine {
            to { background-position: 200% center; }
        }

        .result-name {
            font-size: 1.4em;
            color: #a0aec0;
            margin-bottom: 30px;
            letter-spacing: 2px;
        }
        
        .result-desc {
            font-size: 1.2em;
            line-height: 1.9;
            text-align: justify;
            background-color: #f4e9cd;
            background-image: url('https://www.transparenttextures.com/patterns/dark-parchment.png');
            color: #2c2111;
            padding: 30px;
            border-radius: 15px;
            margin-bottom: 40px;
            box-shadow: inset 0 0 30px rgba(0,0,0,0.2), 0 5px 15px rgba(0,0,0,0.3);
            border: 1px solid #d2b48c;
            animation: descReveal 1s ease-out 0.5s forwards;
            opacity: 0;
            transform: translateY(10px);
        }

        @keyframes descReveal {
            to { opacity: 1; transform: translateY(0); }
        }
        
        .primary-btn {
            background: linear-gradient(135deg, #e7c361, #aa8222);
            color: #000;
            font-weight: bold;
            font-family: 'spectral', serif;
            border: none;
            padding: 16px 45px;
            font-size: 1.25em;
            border-radius: 40px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.4);
            letter-spacing: 1px;
        }

        .primary-btn:hover {
            transform: translateY(-3px) scale(1.03);
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.6);
        }

        .hidden { display: none !important; }
    </style>
</head>
<body>

<div id="app">
    <div id="start-screen">
        <h1>霍格沃茨命运启示录</h1>
        <p class="subtitle">"你的每一次心动选择，都通向一个截然不同的灵魂。"</p>
        <button class="primary-btn" onclick="startTest()">推开校门，开启启示</button>
    </div>

    <div id="question-screen" class="hidden">
        <div id="question-active-container" class="question-container">
            <div class="question-text" id="question-text">问题加载中...</div>
        </div>
        
        <div id="options-container"></div>
        
        <div id="progress-container">
            <div id="progress-text">冥想进度: 1 / 20</div>
            <div id="progress-bar-bg">
                <div id="progress-bar-fill"></div>
            </div>
        </div>
    </div>

    <div id="result-screen" class="hidden">
        <h2>命运昭示，你的映射是：</h2>
        <div class="result-nickname" id="result-nickname">加载中</div>
        <div class="result-name" id="result-name">真实身份：加载中...</div>
        <div class="result-desc" id="result-desc">加载中...</div>
        <button class="primary-btn" onclick="location.reload()">再次冥想，寻求启示</button>
    </div>
</div>

<script>
    const questions = [
        { text: "1. 霍格莫德村迎来了难得的周末开放日，你会如何安排这一天？", options: [
            { text: "叫上一大群朋友去三把扫帚酒吧狂欢，越热闹越好。", trait: "E" },
            { text: "独自去蜂蜜公爵或风雅牌巫师服装店，享受淘货的乐趣。", trait: "I" }
        ]},
        { text: "2. 你的宿舍或者个人空间，通常是什么样子的？", options: [
            { text: "非常注重实用和舒适，东西收纳得整整齐齐，随时能找到。", trait: "S" },
            { text: "充满个人风格的混乱，灵感来了随时随地都在搞新发明或创作。", trait: "N" }
        ]},
        { text: "3. 在公共休息室，你的两个好朋友因为对某条校规的看法不同而大吵一架，你会？", options: [
            { text: "站在客观的角度分析谁对谁错，帮他们理清逻辑。", trait: "T" },
            { text: "赶紧打圆场，安抚双方的情绪，把话题岔开。", trait: "F" }
        ]},
        { text: "4. 教授突然宣布下周要进行一场没有任何准备的随堂突击测验。", options: [
            { text: "立刻开始制定复习计划，把重点章节重新划一遍。", trait: "J" },
            { text: "觉得有点刺激，喜欢这种不确定性，打算考前一晚突击。", trait: "P" }
        ]},
        { text: "5. 意外获得了一笔丰厚的加隆（意外之财），你会怎么花？", options: [
            { text: "买最新款的飞天扫帚或者最顶级的坩埚，追求实实在在的体验。", trait: "S" },
            { text: "投资给双子星那样的恶作剧商店，或者拿去进行一场未知的旅行。", trait: "N" }
        ]},
        { text: "6. 参加一场魔法部的官方晚宴，满屋子都是大人物，你的状态是？", options: [
            { text: "游刃有余，主动去结交对未来有帮助的巫师。", trait: "E" },
            { text: "只跟自己认识的小圈子待在一起，默默观察其他人。", trait: "I" }
        ]},
        { text: "7. 面对学校里那些繁文缛节（比如宵禁、特定的着装要求）：", options: [
            { text: "认为规矩是为了安全和秩序，严格遵守并反感破坏者。", trait: "J" },
            { text: "只要不被抓住，规矩就是用来打破的。", trait: "P" }
        ]},
        { text: "8. 伴侣送了你一件礼物，但完全不是你的风格，你会？", options: [
            { text: "委婉地表达感谢，但以后可能会建议对方买点实用的。", trait: "T" },
            { text: "感动于对方的心意，虽然不会常穿，但会小心珍藏。", trait: "F" }
        ]},
        { text: "9. 理想中的魔法界约会，你更倾向于哪种场景？", options: [
            { text: "一起参加一场盛大的魁地奇世界杯，在人群中欢呼拥吻。", trait: "E" },
            { text: "在黑湖边铺一张毯子，两个人静静地看巨乌贼游泳。", trait: "I" }
        ]},
        { text: "10. 伴侣因为准备 N.E.W.T. 考试压力极大，连续几天冷落了你。", options: [
            { text: "帮TA整理复习资料，制定时间表，做TA最坚实的后勤。", trait: "J" },
            { text: "自己也去找点乐子，给彼此留出空间，等TA考完再说。", trait: "P" }
        ]},
        { text: "11. 如果你发现伴侣对你隐瞒了一件小事（虽然出发点是为了你好），你的第一反应是？", options: [
            { text: "冷静分析TA为什么隐瞒，评估这件事对未来的实际影响。", trait: "T" },
            { text: "试图理解TA的苦衷，主动找机会温和地沟通解开结。", trait: "F" }
        ]},
        { text: "12. 你最容易对什么样的人产生不可救药的心动？", options: [
            { text: "踏实可靠、细节拉满，能在你生病时熬好魔药端到床前的人。", trait: "S" },
            { text: "充满神秘感、带着一点危险气息，让人捉摸不透的人。", trait: "N" }
        ]},
        { text: "13. 当你们的恋情遭到家人（比如传统的纯血统家族）的强烈反对时：", options: [
            { text: "冷静思考对策，试图用实力或利益去说服家人。", trait: "J" },
            { text: "认为爱情大过天，走一步看一步，不管未来的阻碍。", trait: "P" }
        ]},
        { text: "14. 在感情中，你最害怕出现哪种情况？", options: [
            { text: "双方的物质生活或现实目标出现了不可调和的分歧。", trait: "S" },
            { text: "对方不再能跟上你的精神世界，两人变得无话可说。", trait: "N" }
        ]},
        { text: "15. 毕业在即，面临职业选择，你更看重什么？", options: [
            { text: "稳定的收入和受人尊敬的社会地位（如魔法部官员）。", trait: "S" },
            { text: "自由自在，探索世界未知秘密的职业（如解咒员或神奇动物学家）。", trait: "N" }
        ]},
        { text: "16. 当你在学习一个极难的高级魔咒时经历了无数次失败：", options: [
            { text: "重新翻阅理论书籍，分析自己挥舞魔杖的动作和发音哪里不对。", trait: "T" },
            { text: "换个心情，去回忆最快乐的事情，寻找内心情感的共鸣。", trait: "F" }
        ]},
        { text: "17. 对于“魔法力量的极限”，你的看法是？", options: [
            { text: "知识和力量是用来探索真理的，不应该被世俗的偏见限制。", trait: "T" },
            { text: "追求力量是为了更好地保护自己和身边的人。", trait: "F" }
        ]},
        { text: "18. 新学期开始了，你会如何设定你的年度目标？", options: [
            { text: "列出详细的必读书单和考试目标分数，严格执行。", trait: "J" },
            { text: "走到哪算哪，我相信直觉和机遇会带我找到方向。", trait: "P" }
        ]},
        { text: "19. 你的导师对你的作业进行了非常严厉且刻薄的批评：", options: [
            { text: "过滤掉刻薄的语气，只提取里面有用的学术建议去修改。", trait: "T" },
            { text: "感到非常失落甚至怀疑自己的能力，需要朋友的安慰。", trait: "F" }
        ]},
        { text: "20. 对你来说，什么才是真正意义上的“成功”？", options: [
            { text: "为魔法界留下了属于自己的传说或发明，被后人铭记。", trait: "N" },
            { text: "拥有三五知己，一段美好的爱情，平静且安稳地度过一生。", trait: "S" }
        ]}
    ];

    const characterResults = {
        "ESTJ": [
            { nickname: "卷王之王", name: "赫敏·格兰杰", desc: "聪明、自律，偶尔的自卑只会转化为你拼命变强的动力。在感情中，你同样追求共同进步，是个理智与情感并重的实干派，渴望用实力证明自己的价值。" },
            { nickname: "傲娇少爷", name: "德拉科·马尔福", desc: "你自尊心极高，喜欢用毒舌和傲慢来掩饰内心的不安。但在命运的关键时刻，你其实有着自己不可触碰的良知底线。" },
            { nickname: "粉红教导主任", name: "乌姆里奇", desc: "你喜欢用规矩和纪律来包装控制欲。在感情中，你要求对方绝对服从。一旦偏离了你设定的路线，你会毫不留情地施加惩罚。" },
            { nickname: "墙头草贵族", name: "卢修斯·马尔福", desc: "利益和体面往往重于一切。你精于算计。但在面临绝对危机时，你心底对家人的在乎会战胜傲慢。" },
            { nickname: "礼仪导师", name: "巴克比克", desc: "你极度看重‘规矩’与尊重。自尊心强，恩怨分明。只要对方带着诚意，你会回报以绝对忠诚。" }
        ],
        "ISFJ": [
            { nickname: "命运刺客", name: "哈利·波特", desc: "你极度重视感情与羁绊，责任心极强。情绪波动明显，但你有自己的主见，愿意为了心中纯粹的爱去对抗整个世界的恶意。" },
            { nickname: "逆袭草药王", name: "纳威·隆巴顿", desc: "害羞和笨拙只是表象，你的内心远比外表强大。对生命和感情有着细致入微的关怀，总能在最关键时刻爆发出惊人力量。" },
            { nickname: "暴击红莲", name: "金妮·韦斯莱", desc: "活泼开朗，幽默且极度独立。敢爱敢恨，战斗力爆表，像一朵充满生命力的带刺红莲，谁也别想控制你。" }
        ],
        "ESFP": [
            { nickname: "破防忠犬", name: "罗恩·韦斯莱", desc: "虽然偶尔自卑和莽撞，但在大是大非面前，你永远是那个为了保护伴侣和朋友挺身而出的人。你的爱真诚且充满烟火味。" },
            { nickname: "疯批迷妹", name: "贝拉特里克斯", desc: "对感情的追求近乎病态与狂热。一旦爱上，对方就是绝对的信仰。你享受那种为了爱人摧毁一切的危险快感。" },
            { nickname: "记忆裁缝", name: "洛哈特", desc: "自恋且爱慕虚荣。擅长用华丽的人设包装自己来讨好伴侣。但面具一旦被戳破，你会显得十分脆弱。" },
            { nickname: "吞金兽", name: "嗅嗅", desc: "活在当下，随心所欲，行动力极强。虽然偶尔会为了追求浪漫而把生活搞得天翻地覆，但你本性呆萌黏人。" }
        ],
        "INFP": [
            { nickname: "灵境漫游者", name: "卢娜·洛夫古德", desc: "天马行空，生活在自己清澈的哲学世界里。不在乎世俗眼光，你能看见别人忽略的美好，像一阵抓不住的风，独特且自由。" },
            { nickname: "自由家政王", name: "多比", desc: "你把‘自由’看得比生命还重。对认定的朋友或爱人有着极致的忠诚与纯真，为了保护对方，你愿意打破自身所有禁锢。" },
            { nickname: "微醺神棍", name: "特里劳妮", desc: "感情世界充满了神经质的浪漫与不安全感。喜欢用神秘主义来掩盖脆弱，但在纷乱的迷雾中，你偶尔能精准地看透宿命。" }
        ],
        "INTJ": [
            { nickname: "纯爱战神", name: "西弗勒斯·斯内普", desc: "爱隐忍、深沉且偏执。表面毒舌冷酷，内心深处却能为了守护那份不可触及的感情奉献出一切，甘愿背负所有的误解与黑暗。" },
            { nickname: "完美伪装者", name: "汤姆·里德尔", desc: "极具魅力的危险情人。 精心构建完美人设来吸引所有人，但你内心深处缺乏共情，只是在用掌控他人的心来填补空虚。" },
            { nickname: "灵魂收割机", name: "摄魂怪", desc: "对感情有一种吞噬感。常陷入情感黑洞，不自觉地吸走伴侣快乐。渴望被温暖，却习惯于用冷酷和理智将周围冰冻。" }
        ],
        "INFJ": [
            { nickname: "执棋老叟", name: "阿不思·邓布利多", desc: "同理心和全局观极强。温柔、包容，但也保持着绝对清醒。害怕自己过度干预别人的命运，所以有时会显得过于克制。" },
            { nickname: "魅惑演说家", name: "盖勒特·格林德沃", desc: "预见未来的直觉与宏伟理想并存。极度自我中心，你寻找的不是互补伴侣，而是能与你并肩改变世界的‘另一个自己’。" }
        ],
        "ENTJ": [
            { nickname: "无鼻暴君", name: "伏地魔", desc: "感情观充满占有欲与毁灭欲。你不相信平等的感情，只相信力量与控制。爱情只是达成目的的工具或是不值一提的软肋。" }
        ],
        "ESTP": [
            { nickname: "越狱狂徒", name: "小天狼星·布莱克", desc: "爱憎分明，骨子里充满反叛。在感情和友情中忠诚到了极点，为了知己宁愿承受无尽折磨。爱得热烈且毫无保留。" }
        ],
        "ISFP": [
            { nickname: "巨物控野林汉", name: "鲁伯·海格", desc: "笨拙却无比纯粹。不求回报地付出真心，能发现‘怪兽’最可爱的一面。只要是你认定的人，拼了命也会去守护。" }
        ],
        "ISTJ": [
            { nickname: "铁血猫娘", name: "米勒娃·麦格", desc: "外冷内热，极度讲究原则与公平。虽然平时严厉刻板，但只要伴侣或朋友遇到危险，你会第一时间亮出爪子护犊子。" }
        ],
        "ESFJ": [
            { nickname: "绝版白月光", name: "塞德里克", desc: "正直、善良、谦逊，完美伴侣的代名词。在感情中提供绝对的情绪稳定和公平尊重，你的美好和纯粹让人如沐春风。" }
        ],
        "ENTP": [
            { nickname: "易容千面人", name: "小巴蒂·克劳奇", desc: "感情带有强烈的献身精神和狂热执念。由于原生家庭的冷漠，极度渴望被认可。为了爱人，你可以完美伪装成任何样子。" },
            { nickname: "恶作剧大王", name: "弗雷德·韦斯莱", desc: "拒绝循规蹈矩，将幽默视为对抗平庸的武器。在感情里是个欢乐制造机，类似玩世不恭，实则勇敢无畏。" },
            { nickname: "独耳笑匠", name: "乔治·韦斯莱", desc: "和兄弟一样灵动反叛，但在喧闹之下隐藏着更深沉的责任感。面对失去和痛苦，你依然能选择用笑容去面对爱人。" },
            { nickname: "读心皮帽", name: "分院帽", desc: "有一双能看透人心的毒辣眼睛。懂得变通，虽然平时嘴碎吐槽，但在关键时刻总能给出最切中要害的建议。" }
        ],
        "ISTP": [
            { nickname: "破咒潮男", name: "比尔·韦斯莱", desc: "胆大心细，洒脱且极具魅力。对待感情有着成熟实用主义，即使生活留下无法抹去的伤痕，也能用极强的心理素质化解。" }
        ]
    };

    let currentIndex = 0;
    let scores = { E: 0, I: 0, S: 0, N: 0, T: 0, F: 0, J: 0, P: 0 };

    function startTest() {
        document.getElementById('start-screen').classList.add('hidden');
        document.getElementById('question-screen').classList.remove('hidden');
        document.getElementById('question-screen').classList.add('question-fade-in');
        renderQuestion(false); 
    }

    function renderQuestion(withAnimation = true) {
        const q = questions[currentIndex];
        
        document.getElementById('progress-text').innerText = `冥想进度: ${currentIndex + 1} / 20`;
        const progressPercentage = (currentIndex / 20) * 100;
        document.getElementById('progress-bar-fill').style.width = `${progressPercentage}%`;

        const renderContent = () => {
            document.getElementById('question-text').innerText = q.text;
            const container = document.getElementById('options-container');
            container.innerHTML = ''; 
            q.options.forEach(option => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.innerText = option.text;
                btn.onclick = () => selectOption(option.trait);
                container.appendChild(btn);
            });
        };

        if (withAnimation) {
            const questionBox = document.getElementById('question-active-container');
            const optionsBox = document.getElementById('options-container');
            
            questionBox.classList.add('question-fade-out');
            optionsBox.style.opacity = '0'; 
            optionsBox.style.pointerEvents = 'none';

            setTimeout(() => {
                renderContent(); 
                questionBox.classList.remove('question-fade-out'); 
                questionBox.classList.add('question-fade-in'); 
                optionsBox.style.opacity = '1'; 
                optionsBox.style.pointerEvents = 'auto';

                setTimeout(() => {
                    questionBox.classList.remove('question-fade-in');
                }, 600);
            }, 600);
        } else {
            renderContent();
        }
    }

    function selectOption(trait) {
        scores[trait]++; 
        currentIndex++;
        
        if (currentIndex < questions.length) {
            renderQuestion(true); 
        } else {
            document.getElementById('progress-bar-fill').style.width = `100%`;
            document.getElementById('progress-text').innerText = `冥想完成 (20 / 20)`;
            setTimeout(calculateResult, 800);
        }
    }

    function calculateResult() {
        let finalMBTI = "";
        finalMBTI += (scores.E >= scores.I) ? "E" : "I";
        finalMBTI += (scores.S >= scores.N) ? "S" : "N";
        finalMBTI += (scores.T >= scores.F) ? "T" : "F";
        finalMBTI += (scores.J >= scores.P) ? "J" : "P";
        
        const possibleCharacters = characterResults[finalMBTI];
        const randomIndex = Math.floor(Math.random() * possibleCharacters.length);
        const finalCharacter = possibleCharacters[randomIndex];

        document.getElementById('question-screen').classList.add('hidden');
        document.getElementById('result-screen').classList.remove('hidden');
        document.getElementById('result-screen').classList.add('question-fade-in');

        document.getElementById('result-nickname').innerText = finalCharacter.nickname;
        document.getElementById('result-name').innerText = `真實身份：${finalCharacter.name}`;
        document.getElementById('result-desc').innerText = finalCharacter.desc;
    }
</script>

</body>
</html>
