<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 산불 예측 시뮬레이션 (SDGs 13, 15)</title>
    <style>
        :root {
            --primary-color: #2E7D32;
            --bg-color: #F1F8E9;
            --card-bg: #FFFFFF;
        }
        body {
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .container {
            background-color: var(--card-bg);
            border-radius: 16px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            padding: 40px;
            max-width: 500px;
            width: 100%;
            text-align: center;
        }
        h1 {
            color: var(--primary-color);
            font-size: 1.5rem;
            margin-bottom: 10px;
        }
        p.description {
            color: #555;
            font-size: 0.95rem;
            margin-bottom: 30px;
            line-height: 1.5;
        }
        .slider-group {
            margin-bottom: 25px;
            text-align: left;
        }
        .slider-group label {
            display: flex;
            justify-content: space-between;
            font-weight: bold;
            color: #333;
            margin-bottom: 8px;
        }
        input[type="range"] {
            width: 100%;
            cursor: pointer;
        }
        .btn-predict {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1rem;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
            transition: background-color 0.3s;
        }
        .btn-predict:hover {
            background-color: #1B5E20;
        }
        #result-box {
            margin-top: 30px;
            padding: 20px;
            border-radius: 8px;
            background-color: #f5f5f5;
            display: none;
            animation: fadeIn 0.5s;
        }
        .risk-level {
            font-size: 2rem;
            font-weight: 900;
            margin: 10px 0;
        }
        .sdg-tags {
            margin-top: 20px;
            display: flex;
            gap: 10px;
            justify-content: center;
        }
        .sdg-badge {
            background-color: #eee;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
            color: #333;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<div class="container">
    <h1>🌍 AI 산불 위험도 예측 모델</h1>
    <p class="description">
        기후 변화로 인해 전 세계적으로 산불이 증가하고 있습니다.<br>
        가상의 AI 모델에 기상 데이터를 입력하여 산불 발생 위험도를 예측해 보세요.
    </p>

    <div class="slider-group">
        <label>🌡️ 온도 (°C) <span id="temp-val">25</span></label>
        <input type="range" id="temp" min="-10" max="45" value="25" oninput="updateValues()">
    </div>

    <div class="slider-group">
        <label>💧 습도 (%) <span id="humid-val">50</span></label>
        <input type="range" id="humid" min="0" max="100" value="50" oninput="updateValues()">
    </div>

    <div class="slider-group">
        <label>💨 풍속 (m/s) <span id="wind-val">5</span></label>
        <input type="range" id="wind" min="0" max="30" value="5" oninput="updateValues()">
    </div>

    <button class="btn-predict" onclick="predictRisk()">인공지능으로 예측하기</button>

    <div id="result-box">
        <p style="margin:0; color:#666;">AI 분석 결과</p>
        <div id="risk-display" class="risk-level">대기 중...</div>
        <p id="risk-msg" style="font-size: 0.9rem; color: #444; margin-top: 5px;"></p>
        
        <div class="sdg-tags">
            <span class="sdg-badge">SDG 13: 기후변화 대응</span>
            <span class="sdg-badge">SDG 15: 육상생태계 보전</span>
        </div>
    </div>
</div>

<script>
    function updateValues() {
        document.getElementById('temp-val').innerText = document.getElementById('temp').value;
        document.getElementById('humid-val').innerText = document.getElementById('humid').value;
        document.getElementById('wind-val').innerText = document.getElementById('wind').value;
    }

    function predictRisk() {
        const temp = parseFloat(document.getElementById('temp').value);
        const humid = parseFloat(document.getElementById('humid').value);
        const wind = parseFloat(document.getElementById('wind').value);

        // 간단한 예측 알고리즘 (온도 높고, 습도 낮고, 바람 강할수록 위험)
        // 실제 인공지능 회귀 모델의 결과를 시뮬레이션한 수식입니다.
        let riskScore = (temp * 1.5) - (humid * 0.8) + (wind * 2.5);
        
        const resultBox = document.getElementById('result-box');
        const riskDisplay = document.getElementById('risk-display');
        const riskMsg = document.getElementById('risk-msg');
        
        resultBox.style.display = 'block';

        if (riskScore > 30) {
            riskDisplay.innerText = "🚨 매우 위험 (Danger)";
            riskDisplay.style.color = "#D32F2F";
            resultBox.style.borderTop = "5px solid #D32F2F";
            riskMsg.innerText = "산불 발생 확률이 매우 높습니다! 즉각적인 대비가 필요합니다. AI가 산림청에 경고 알림을 전송합니다.";
        } else if (riskScore > 0) {
            riskDisplay.innerText = "⚠️ 주의 (Caution)";
            riskDisplay.style.color = "#F57C00";
            resultBox.style.borderTop = "5px solid #F57C00";
            riskMsg.innerText = "건조한 날씨로 인해 주의가 필요합니다. 드론을 활용한 예방 순찰을 강화해야 합니다.";
        } else {
            riskDisplay.innerText = "✅ 안전 (Safe)";
            riskDisplay.style.color = "#388E3C";
            resultBox.style.borderTop = "5px solid #388E3C";
            riskMsg.innerText = "산불 발생 확률이 낮습니다. 현재의 기상 조건은 쾌적한 상태입니다.";
        }
    }
</script>

</body>
</html>
