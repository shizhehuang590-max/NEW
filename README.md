[index (18).html](https://github.com/user-attachments/files/26633673/index.18.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>感恩節晚餐 A* 自動探索全過程</title>
    <script src="https://d3js.org/d3.v7.min.js"></script>
    <style>
        :root {
            --primary: #d97706;
            --primary-light: #fef3c7;
            --success: #16a34a;
            --danger: #dc2626;
            --danger-light: #fef2f2;
            --bg: #f8fafc;
            --text: #1e293b;
            --gray: #94a3b8;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .container {
            width: 100%;
            max-width: 1100px;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
        }
        .header {
            text-align: center;
            margin-bottom: 20px;
        }
        h1 { color: var(--primary); margin: 0 0 10px 0; }
        .controls {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-bottom: 20px;
        }
        button {
            padding: 12px 24px;
            font-size: 1.1rem;
            font-weight: bold;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.2s;
        }
        button:active { transform: scale(0.98); }
        #startBtn {
            background-color: var(--primary);
            box-shadow: 0 4px 6px -1px rgba(217, 119, 6, 0.4);
        }
        #startBtn:hover { background-color: #b45309; }
        #startBtn:disabled { background-color: var(--gray); cursor: not-allowed; box-shadow: none; }
        #resetBtn { background-color: #64748b; }
        #resetBtn:hover { background-color: #475569; }
        
        .status-box {
            background-color: #f1f5f9;
            border-left: 4px solid #3b82f6;
            padding: 15px;
            border-radius: 0 8px 8px 0;
            margin-bottom: 20px;
            font-size: 1.1rem;
            min-height: 60px;
            display: flex;
            align-items: center;
            transition: all 0.3s ease;
        }
        .status-box.success { border-left-color: var(--success); background-color: #dcfce7; }
        .status-box.danger { border-left-color: var(--danger); background-color: var(--danger-light); }

        #tree-container {
            width: 100%;
            height: 500px;
            border: 1px dashed #cbd5e1;
            border-radius: 8px;
            background-color: #ffffff;
            overflow: hidden;
            position: relative;
        }
        svg { width: 100%; height: 100%; }

        /* SVG 樣式 */
        .node rect { stroke-width: 2px; rx: 8; ry: 8; transition: all 0.5s ease; }
        .node text.title { font-weight: bold; font-size: 14px; fill: #1e293b; }
        .node text.cost { font-size: 12px; fill: #475569; font-family: monospace; }
        .link { fill: none; stroke: #cbd5e1; stroke-width: 2px; transition: all 0.5s ease; }
        
        /* 最終排程表 */
        #summary-table {
            display: none;
            margin-top: 20px;
            width: 100%;
            border-collapse: collapse;
            animation: fadeIn 1s;
        }
        #summary-table th, #summary-table td {
            border: 1px solid #e2e8f0;
            padding: 12px;
            text-align: left;
        }
        #summary-table th { background-color: var(--primary-light); color: #92400e; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>感恩節晚餐 A* 自動尋路引擎</h1>
        <p>點擊下方按鈕，觀察演算法如何自動評估 <strong>f(n) = g(n) + h(n)</strong>，剪除無效路徑，並收斂至全局最佳排程。</p>
    </div>

    <div class="controls">
        <button id="resetBtn">重置環境</button>
        <button id="startBtn">開始自動探索全過程</button>
    </div>

    <div class="status-box" id="statusText">
        等待指令... 請點擊「開始自動探索全過程」。
    </div>

    <div id="tree-container"></div>

    <table id="summary-table">
        <thead>
            <tr>
                <th>時間</th>
                <th>任務與決策</th>
                <th>參與者</th>
                <th>狀態</th>
            </tr>
        </thead>
        <tbody id="summary-body">
            </tbody>
    </table>
</div>

<script>
    // --- 狀態樹資料結構 ---
    const treeData = {
        id: "root", name: "13:00 初始狀態", g: 0, h: 150, f: 150, state: "optimal",
        children: [
            {
                id: "n1_idle", name: "閒置等待", g: 50, h: 150, f: 200, state: "pruned",
                desc: "James 選擇在機場閒置，浪費時間且未降低後續成本 (h 值不變)。"
            },
            {
                id: "n1_bag", name: "James 領取行李", g: 10, h: 140, f: 150, state: "optimal",
                desc: "James 迅速完成領取行李，降低了剩餘任務成本。",
                children: [
                    {
                        id: "n2_drive", name: "獨自開車回家", g: 60, h: 120, f: 180, state: "pruned",
                        desc: "James 獨自回家。導致後續必須派人回機場接 Emily，預估成本 (h) 大幅上升！"
                    },
                    {
                        id: "n2_wait", name: "租車 + 等待共乘", g: 25, h: 90, f: 115, state: "optimal",
                        desc: "James 選擇原地等待 Emily。雖然當下花時間，但免去了額外來回機場的趟數，總成本最低！",
                        children: [
                            {
                                id: "n3_grandma_taxi", name: "奶奶自行搭車", g: 50, h: 80, f: 130, state: "pruned",
                                desc: "違反奶奶偏好 (希望 Michael 載)，產生極高的偏好違規懲罰成本。"
                            },
                            {
                                id: "n3_michael", name: "Michael 接奶奶", g: 55, h: 40, f: 95, state: "optimal",
                                desc: "Michael 出發接送奶奶，完美利用 Sarah 看火雞的平行時間。",
                                children: [
                                    { id: "goal", name: "18:00 準時開飯", g: 100, h: 0, f: 100, state: "goal", desc: "所有人抵達，晚餐準備完畢！" }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    };

    const finalSchedule = [
        { time: "13:00 - 14:00", task: "James 抵達、領行李、完成租車", people: "James", status: "✅ 完成" },
        { time: "14:00 - 15:00", task: "Sarah 開始烤火雞 (全程看守) / James 機場等待", people: "Sarah, James", status: "✅ A* 最佳決策" },
        { time: "15:00 - 16:00", task: "Emily 抵達，與 James 共乘返家", people: "James, Emily", status: "✅ 節省車程" },
        { time: "15:30 - 16:30", task: "Michael 出發接奶奶並返回", people: "Michael, Grandma", status: "✅ 滿足偏好" },
        { time: "18:00", task: "晚餐就緒，準時開飯", people: "全員", status: "🎉 目標達成" }
    ];

    // --- D3 繪圖引擎設定 ---
    const margin = {top: 40, right: 120, bottom: 40, left: 120},
          width = document.getElementById('tree-container').clientWidth - margin.left - margin.right,
          height = 500 - margin.top - margin.bottom;

    const svg = d3.select("#tree-container").append("svg")
        .append("g")
        .attr("transform", `translate(${margin.left},${margin.top})`);

    const treeLayout = d3.tree().size([height, width]);
    let rootNode;
    let visibleNodes = [];
    let visibleLinks = [];

    // 初始化渲染
    function initTree() {
        svg.selectAll("*").remove();
        document.getElementById('summary-table').style.display = 'none';
        
        // 解析資料但一開始只顯示 Root
        rootNode = d3.hierarchy(treeData);
        treeLayout(rootNode);
        
        visibleNodes = [rootNode];
        visibleLinks = [];
        renderTree();
    }

    // 核心渲染邏輯
    function renderTree() {
        // --- Links ---
        const link = svg.selectAll(".link")
            .data(visibleLinks, d => d.target.data.id);

        link.enter().insert("path", "g")
            .attr("class", "link")
            .attr("d", d => {
                const o = {x: d.source.x0 || d.source.x, y: d.source.y0 || d.source.y};
                return diagonal(o, o);
            })
            .merge(link)
            .transition().duration(600)
            .attr("d", d => diagonal(d.source, d.target))
            .attr("stroke", d => getLinkColor(d.target.data));

        link.exit().remove();

        // --- Nodes ---
        const node = svg.selectAll(".node")
            .data(visibleNodes, d => d.data.id);

        const nodeEnter = node.enter().append("g")
            .attr("class", "node")
            .attr("transform", d => {
                const o = d.parent ? {x: d.parent.x0 || d.parent.x, y: d.parent.y0 || d.parent.y} : {x: d.x, y: d.y};
                return `translate(${o.y},${o.x})`;
            })
            .style("opacity", 0);

        nodeEnter.append("rect")
            .attr("width", 150)
            .attr("height", 60)
            .attr("x", -75)
            .attr("y", -30)
            .attr("fill", "#ffffff")
            .attr("stroke", "#cbd5e1");

        nodeEnter.append("text")
            .attr("class", "title")
            .attr("y", -5)
            .attr("text-anchor", "middle")
            .text(d => d.data.name);

        nodeEnter.append("text")
            .attr("class", "cost")
            .attr("y", 15)
            .attr("text-anchor", "middle")
            .text(d => `f=${d.data.f} (g=${d.data.g},h=${d.data.h})`);

        const nodeUpdate = nodeEnter.merge(node);
        nodeUpdate.transition().duration(600)
            .attr("transform", d => `translate(${d.y},${d.x})`)
            .style("opacity", d => d.data._faded ? 0.3 : 1); // 剪枝淡化

        nodeUpdate.select("rect").transition().duration(600)
            .attr("fill", d => getNodeBgColor(d.data))
            .attr("stroke", d => getNodeBorderColor(d.data));

        // 記住上一次的位置以供動畫使用
        visibleNodes.forEach(d => { d.x0 = d.x; d.y0 = d.y; });
    }

    function diagonal(s, d) {
        return `M ${s.y} ${s.x}
                C ${(s.y + d.y) / 2} ${s.x},
                  ${(s.y + d.y) / 2} ${d.x},
                  ${d.y} ${d.x}`;
    }

    // --- 樣式計算 ---
    function getNodeBgColor(data) {
        if (data._highlight) return "#fef3c7"; // 正在評估中(黃)
        if (data._faded) return "#f8fafc";     // 被剪枝(灰)
        if (data._goal) return "#dcfce7";      // 抵達目標(綠)
        if (data.state === "pruned" && data._evaluated) return "#fef2f2"; // 評估後淘汰(紅)
        return "#ffffff";
    }
    
    function getNodeBorderColor(data) {
        if (data._highlight) return "#d97706";
        if (data._faded) return "#e2e8f0";
        if (data._goal) return "#16a34a";
        if (data.state === "pruned" && data._evaluated) return "#dc2626";
        return "#cbd5e1";
    }

    function getLinkColor(data) {
        if (data._faded) return "#e2e8f0";
        if (data._goalPath) return "#16a34a"; // 最終最佳路徑
        if (data.state === "pruned" && data._evaluated) return "#fca5a5";
        return "#94a3b8";
    }

    // --- 自動化排程邏輯 ---
    const delay = ms => new Promise(res => setTimeout(res, ms));
    const statusEl = document.getElementById('statusText');

    function updateStatus(text, type = 'normal') {
        statusEl.innerHTML = text;
        statusEl.className = `status-box ${type}`;
    }

    async function runAutoAStar() {
        document.getElementById('startBtn').disabled = true;
        initTree();
        await delay(500);

        // 定義 BFS 層級搜索與評估序列
        const steps = [
            { parent: rootNode, children: rootNode.children, desc: "展開第一層：James 剛抵達。評估『領取行李』與『原地閒置』的成本。" },
            { parent: rootNode.children[1], children: rootNode.children[1].children, desc: "展開第二層：James 取車完畢。此時 A* 發現『獨自回家』會造成後續派車成本暴增(f=180)，因此選擇『等待共乘』(f=115)。" },
            { parent: rootNode.children[1].children[1], children: rootNode.children[1].children[1].children, desc: "展開第三層：安排接送奶奶。『奶奶自行搭車』違反限制導致極高懲罰值，最佳解為『Michael 接送』。" },
        ];

        for (let step of steps) {
            // 1. 展開子節點
            updateStatus(step.desc, 'normal');
            step.children.forEach(c => {
                visibleNodes.push(c);
                visibleLinks.push({source: step.parent, target: c});
                c.data._highlight = true; // 標記為評估中
            });
            renderTree();
            await delay(1500);

            // 2. 評估與剪枝 (標示失敗路徑)
            let prunedNode = step.children.find(c => c.data.state === "pruned");
            let optimalNode = step.children.find(c => c.data.state !== "pruned");
            
            if (prunedNode) {
                prunedNode.data._evaluated = true;
                prunedNode.data._highlight = false;
                updateStatus(`<strong>剪枝觸發：</strong> 拒絕 [${prunedNode.data.name}]，因為 ${prunedNode.data.desc}`, 'danger');
                renderTree();
                await delay(2000);
                
                // 淡化被剪枝的節點
                prunedNode.data._faded = true;
                optimalNode.data._highlight = false; 
                renderTree();
                await delay(800);
            }
        }

        // 3. 展開 Goal 節點
        let finalParent = steps[2].children[1];
        let goalNode = finalParent.children[0];
        visibleNodes.push(goalNode);
        visibleLinks.push({source: finalParent, target: goalNode});
        
        goalNode.data._goal = true;
        
        // 追溯整條最佳路徑變綠色
        let curr = goalNode;
        while(curr.parent) {
            curr.data._goal = true;
            let link = visibleLinks.find(l => l.target === curr);
            if(link) link.target.data._goalPath = true;
            curr = curr.parent;
        }
        curr.data._goal = true; // Root
        
        updateStatus("🎉 <strong>搜尋完成！</strong> 成功找出符合 18:00 開飯且成本最低的完美路徑！", 'success');
        renderTree();
        await delay(1000);

        // 4. 顯示排程表
        renderSummaryTable();
    }

    function renderSummaryTable() {
        const tbody = document.getElementById('summary-body');
        tbody.innerHTML = '';
        finalSchedule.forEach(item => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><strong>${item.time}</strong></td>
                <td>${item.task}</td>
                <td>${item.people}</td>
                <td><span style="color:var(--success); font-weight:bold;">${item.status}</span></td>
            `;
            tbody.appendChild(tr);
        });
        document.getElementById('summary-table').style.display = 'table';
    }

    // --- 綁定事件 ---
    document.getElementById('startBtn').addEventListener('click', runAutoAStar);
    document.getElementById('resetBtn').addEventListener('click', () => {
        document.getElementById('startBtn').disabled = false;
        updateStatus("環境已重置。請點擊「開始自動探索全過程」。");
        initTree();
    });

    // 初始化空狀態
    initTree();

</script>

</body>
</html>
