# dxy.github.io[zjm好好吃饭.html](https://github.com/user-attachments/files/23813997/zjm.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>今天吃什么？大转盘</title>
    <style>
        * { margin:0; padding:0; box-sizing:border-box; }
        body { font-family: "Microsoft YaHei", sans-serif; background: linear-gradient(135deg,#ff9a9e,#fad0c4); min-height:100vh; overflow:hidden; }
        .container { width:100vw; height:100vh; display:flex; flex-direction:column; align-items:center; justify-content:center; padding:20px; }
        h1 { color:#fff; font-size:28px; margin-bottom:20px; text-shadow:0 2px 10px rgba(0,0,0,0.3); }
        #wheel-container { position:relative; width:320px; height:320px; margin:20px auto; }
        #wheel { width:100%; height:100%; transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99); }
        #pointer { position:absolute; top:-10px; left:50%; transform:translateX(-50%); width:0; height:0; border-left:20px solid transparent; border-right:20px solid transparent; border-bottom:40px solid #fff; z-index:10; filter:drop-shadow(0 4px 6px rgba(0,0,0,0.4)); }
        .btn-group { margin:20px 0; display:flex; gap:20px; }
        button { padding:12px 30px; font-size:18px; border:none; border-radius:50px; background:#fff; color:#ff6b6b; font-weight:bold; box-shadow:0 4px 15px rgba(0,0,0,0.2); }
        button:active { transform:scale(0.95); }
        #startBtn { background:#ff6b6b; color:#fff; }
        #addBtn { background:#4ecdc4; color:#fff; }
        #result { margin-top:20px; font-size:24px; color:#fff; font-weight:bold; min-height:36px; text-shadow:0 2px 8px rgba(0,0,0,0.4); }
        .modal { display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.7); align-items:center; justify-content:center; z-index:100; }
        .modal-content { background:#fff; width:90%; max-width:400px; border-radius:20px; padding:20px; max-height:80vh; overflow-y:auto; }
        textarea { width:100%; height:120px; margin:10px 0; padding:10px; border:1px solid #ddd; border-radius:8px; font-size:14px; }
        .close { float:right; font-size:24px; cursor:pointer; }
    </style>
</head>
<body>
    <div class="container">
        <h1>今天吃什么？</h1>
        <div id="wheel-container">
            <img id="wheel" src="" alt="转盘">
            <div id="pointer"></div>
        </div>
        <div class="btn-group">
            <button id="startBtn">开始转</button>
            <button id="stopBtn" disabled>停止</button>
            <button id="addBtn">自定义</button>
        </div>
        <div id="result"></div>
    </div>

    <!-- 自定义弹窗 -->
    <div class="modal" id="editModal">
        <div class="modal-content">
            <span class="close">×</span>
            <h2>编辑美食列表（每行一个）</h2>
            <p>默认已有 158 种美食，你可以增删改，保存后永久生效</p>
            <textarea id="foodListText"></textarea>
            <button id="saveList" style="width:100%;padding:12px;background:#ff6b6b;color:#fff;border:none;border-radius:8px;margin-top:10px;">保存并重新生成转盘</button>
        </div>
    </div>

    <script>
        // 超丰富默认美食列表（158个）
        const defaultFoods = [
            "陕西羊肉泡馍","西安肉夹馍","油泼BiángBiáng面","甑糕","胡辣汤+油饼","葫芦鸡","西安凉皮","肉丸糊辣汤",
            "兰州牛肉面","甘南牦牛酸奶","手抓羊肉","新疆大盘鸡","椒麻鸡","烤包子","馕坑肉","羊肉串","拉条子",
            "北京烤鸭","炸酱面","驴打滚","卤煮火烧","豆汁儿","糖葫芦","爆肚","炒肝",
            "上海生煎","小笼包","红烧肉","糖醋排骨","阳春面","排骨年糕","南翔小笼",
            "广东早茶","肠粉","云吞面","白切鸡","烧鹅","叉烧","牛杂","煲仔饭","姜撞奶",
            "重庆火锅","酸辣粉","毛血旺","辣子鸡","抄手","烤鱼","泉水鸡","胖嫂烤兔",
            "成都担担面","钟水饺","夫妻肺片","串串香","钵钵鸡","龙抄手","担担面","叶儿粑",
            "湖南剁椒鱼头","臭豆腐","米粉","糖油粑粑","刮凉粉","姊妹团子","口味虾",
            "东北锅包肉","鸡架","小鸡炖蘑菇","酸菜白肉","猪肉炖粉条","李连贵熏肉大饼",
            "川菜：水煮鱼","宫保鸡丁","麻婆豆腐","回锅肉","鱼香肉丝","夫妻肺片","口水鸡",
            "粤菜：白切鸡","烧腊拼盘","白云猪手","脆皮烧鹅","避风塘炒蟹",
            "日料：寿司拼盘","拉面","日式烤肉","天妇罗","鳗鱼饭",
            "韩料：韩式烤肉","部队锅","石锅拌饭","炸鸡+啤酒","辣炒年糕",
            "西式：牛排","意面","披萨","汉堡","墨西哥卷","芝士焗饭",
            "火锅：清油火锅","番茄锅","菌菇锅","椰子鸡","海鲜锅",
            "烧烤：烤串","烤生蚝","烤茄子","烤韭菜","烤脑花",
            "小吃：煎饼果子","鸡蛋灌饼","烤冷面","臭豆腐","狼牙土豆","章鱼小丸子",
            "网红零食：螺蛳粉","脏脏包","螺狮粉","奶茶螺蛳粉","爆浆芝士饭团",
            "甜品：榴莲酥","老婆饼","蛋黄酥","奶油泡芙","芋泥啵啵",
            "饮品：杨枝甘露","椰奶冻","霸王奶茶","芝士奶盖","鸳鸯奶茶","水果茶","冰镇酸梅汤",
            "麦当劳","肯德基","华莱士","塔斯汀","汉堡王","必胜客","海底捞","呷哺呷哺",
            "砂锅粥","鸭血粉丝汤","小笼包","生煎包","锅贴","馄饨","云吞",
            "螺蛳粉","桂林米粉","长沙米粉","南昌拌粉","武汉热干面","山西刀削面",
            "潮汕牛肉丸","沙县小吃","黄焖鸡米饭","麻辣烫","铁板烧","石锅拌饭",
            "自助餐","日料放题","烧烤自助","小火锅","烤肉自助",
            "螺蛳粉加蛋","酸辣粉双倍辣","牛肉面加大份","炒饭加腊肠","盖码饭","黄焖鸡大份",
            "奶茶全糖少冰","杨枝甘露多芒果","草莓啵啵","奥利奥奶昔","脏脏茶",
            "螺蛳粉+鸭脚煲","钵钵鸡冷锅","冒菜","串串香外卖","酸菜鱼外卖",
            "随便吃点","今天减肥（喝粥）","叫外卖随机","让别人决定","吃泡面","自己做饭"
        ];

        let foods = [...defaultFoods];
        let isSpinning = false;
        let currentAngle = 0;

        // 从本地读取自定义列表
        function loadCustomList() {
            const saved = localStorage.getItem('customFoodList');
            if (saved) {
                foods = saved.split('\n').map(s=>s.trim()).filter(s=>s);
                if (foods.length === 0) foods = [...defaultFoods];
            }
        }

        // 生成转盘图片（纯前端 Canvas）
        function generateWheel() {
            const canvas = document.createElement('canvas');
            const size = 640;
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
            const center = size / 2;
            const radius = size / 2 - 20;

            const angleStep = (Math.PI * 2) / foods.length;

            foods.forEach((food, i) => {
                const startAngle = i * angleStep - Math.PI/2;
                const endAngle = (i+1) * angleStep - Math.PI/2;

                // 扇形颜色（交替）
                ctx.fillStyle = i % 2 === 0 ? '#ff6b6b' : '#ff9a9e';
                ctx.beginPath();
                ctx.moveTo(center, center);
                ctx.arc(center, center, radius, startAngle, endAngle);
                ctx.closePath();
                ctx.fill();

                // 边框
                ctx.strokeStyle = '#fff';
                ctx.lineWidth = 4;
                ctx.stroke();

                // 文字
                ctx.save();
                ctx.translate(center, center);
                ctx.rotate(startAngle + angleStep / 2);
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillStyle = '#fff';
                ctx.font = foods.length > 80 ? 'bold 18px Microsoft YaHei' : 'bold 22px Microsoft YaHei';
                ctx.shadowColor = 'rgba(0,0,0,0.6)';
                ctx.shadowBlur = 4;
                ctx.fillText(food.length > 8 ? food.slice(0,7)+'..' : food, radius * 0.65, 0);
                ctx.restore();
            });

            // 中心圆
            ctx.fillStyle = '#fff';
            ctx.beginPath();
            ctx.arc(center, center, 50, 0, Math.PI*2);
            ctx.fill();
            ctx.strokeStyle = '#ff6b6b';
            ctx.lineWidth = 6;
            ctx.stroke();

            document.getElementById('wheel').src = canvas.toDataURL();
        }

        // 开始旋转
        document.getElementById('startBtn').onclick = () => {
            if (isSpinning || foods.length < 2) return;
            isSpinning = true;
            document.getElementById('startBtn').disabled = true;
            document.getElementById('stopBtn').disabled = false;
            document.getElementById('result').textContent = '转盘转动中…';

            const spinAngle = 360 * 5 + Math.random() * 360;
            currentAngle += spinAngle;
            document.getElementById('wheel').style.transform = `rotate(${currentAngle}deg)`;
        };

        // 停止并计算结果
        document.getElementById('stopBtn').onclick = () => {
            if (!isSpinning) return;
            isSpinning = false;
            document.getElementById('startBtn').disabled = false;
            document.getElementById('stopBtn').disabled = true;

            const normalized = ((currentAngle % 360) + 360) % 360;
            const index = Math.floor(((360 - normalized + 90) % 360) / 360 * foods.length);
            const result = foods[index] || foods[0];

            document.getElementById('result').textContent = '今晚吃：' + result + '！';
        };

        // 自定义弹窗
        document.getElementById('addBtn').onclick = () => {
            document.getElementById('foodListText').value = foods.join('\n');
            document.getElementById('editModal').style.display = 'flex';
        };
        document.querySelector('.close').onclick = () => {
            document.getElementById('editModal').style.display = 'none';
        };
        document.getElementById('saveList').onclick = () => {
            const text = document.getElementById('foodListText').value;
            foods = text.split('\n').map(s=>s.trim()).filter(s=>s);
            if (foods.length === 0) {
                alert('不能全删光哦~');
                return;
            }
            localStorage.setItem('customFoodList', foods.join('\n'));
            generateWheel();
            document.getElementById('editModal').style.display = 'none';
            document.getElementById('result').textContent = '自定义列表已保存！';
        };

        // 初始化
        loadCustomList();
        generateWheel();

        // 微信分享提示
        document.addEventListener('WeixinJSBridgeReady', function () {
            document.title = '今天吃啥？转盘帮你决定！';
        });
    </script>
</body>
</html>
