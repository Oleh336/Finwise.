# Finwise.
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FinWise – Дорожня карта розвитку (Модель Кано)</title>
    <style>
        * {margin: 0; padding: 0; box-sizing: border-box;}
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #eef2f3 0%, #8e9eab 100%);
            padding: 40px 20px;
            min-height: 100vh;
        }
        .container {max-width: 1600px; margin: 0 auto;}
        header {text-align: center; margin-bottom: 50px; animation: fadeInDown 0.8s ease;}
        h1 {font-size: 3em; color: #2c3e50; margin-bottom: 10px;}
        .subtitle {font-size: 1.3em; color: #7f8c8d;}
        .kano-chart {
            background: white; border-radius: 20px; padding: 60px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
            position: relative; height: 800px; margin-bottom: 60px;
            animation: fadeInUp 0.8s ease;
        }
        .axis {position: absolute; background: #2c3e50;}
        .axis-y {left: 50%; top: 40px; bottom: 40px; width: 3px; transform: translateX(-50%);}
        .axis-x {left: 40px; right: 40px; top: 50%; height: 3px; transform: translateY(-50%);}
        .arrow {position: absolute; width: 0; height: 0;}
        .arrow-up {top: 30px; left: 50%; transform: translateX(-50%);
            border-left: 10px solid transparent; border-right: 10px solid transparent;
            border-bottom: 15px solid #2c3e50;}
        .arrow-right {right: 30px; top: 50%; transform: translateY(-50%);
            border-top: 10px solid transparent; border-bottom: 10px solid transparent;
            border-left: 15px solid #2c3e50;}
        .axis-label {position: absolute; font-weight: bold; font-size: 1.1em; color: #2c3e50;}
        .label-y {top: 10px; left: 50%; transform: translateX(-50%);}
        .label-x {right: 10px; top: 50%; transform: translateY(-50%);}
        .curve {position: absolute; stroke-width: 4; fill: none; stroke-linecap: round;}
        .curve-excitement {stroke: #e67e22;}
        .curve-performance {stroke: #3498db;}
        .curve-threshold {stroke: #95a5a6;}
        .legend {
            position: absolute; bottom: 60px; right: 80px;
            background: #f8f9fa; padding: 20px; border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .legend-item {display: flex; align-items: center; margin-bottom: 10px; font-size: 0.95em;}
        .legend-color {width: 30px; height: 4px; margin-right: 12px; border-radius: 2px;}
        .feature-point {
            position: absolute; width: 16px; height: 16px; border-radius: 50%;
            border: 3px solid white; cursor: pointer; transition: all 0.3s ease;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2);
        }
        .feature-point:hover {transform: scale(1.3);}
        .feature-label {
            position: absolute; background: rgba(0,0,0,0.85); color: white;
            padding: 8px 12px; border-radius: 6px; font-size: 0.85em;
            white-space: nowrap; pointer-events: none; opacity: 0; transition: opacity 0.3s ease;
        }
        .feature-point:hover .feature-label {opacity: 1;}
        .timeline-section {
            background: white; border-radius: 20px; padding: 40px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1); animation: fadeInUp 1s ease;
        }
        .timeline-header {text-align: center; margin-bottom: 40px;}
        .timeline-header h2 {font-size: 2em; color: #2c3e50;}
        .timeline {display: grid; grid-template-columns: repeat(4, 1fr); gap: 30px;}
        .stage-card {
            background: linear-gradient(135deg, #00b09b 0%, #96c93d 100%);
            border-radius: 15px; padding: 25px; color: white; position: relative;
            transition: transform 0.3s ease;
        }
        .stage-card:hover {transform: translateY(-5px);}
        .stage-number {font-size: 2.5em; font-weight: bold; opacity: 0.3; position: absolute; top: 10px; right: 15px;}
        .stage-title {font-size: 1.4em; font-weight: bold; margin-bottom: 8px;}
        .stage-dates {font-size: 0.9em; opacity: 0.9; margin-bottom: 15px;}
        .stage-goal {background: rgba(255,255,255,0.2); padding: 12px; border-radius: 8px; margin-bottom: 15px; font-size: 0.9em;}
        .stage-feature {font-size: 0.85em; margin-bottom: 6px; padding-left: 15px; position: relative;}
        .stage-feature::before {content: '✓'; position: absolute; left: 0; font-weight: bold;}
        .stage-launch {margin-top: 15px; padding: 10px; background: rgba(255,255,255,0.3);
            border-radius: 8px; text-align: center; font-weight: bold; font-size: 0.9em;}
        @keyframes fadeInDown {from{opacity:0;transform:translateY(-30px);}to{opacity:1;transform:translateY(0);}}
        @keyframes fadeInUp {from{opacity:0;transform:translateY(30px);}to{opacity:1;transform:translateY(0);}}
        @media (max-width: 1200px){.timeline{grid-template-columns:repeat(2,1fr);}}
        @media (max-width: 768px){.timeline{grid-template-columns:1fr;}}
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>💰 FinWise</h1>
            <p class="subtitle">Дорожня карта розвитку на основі моделі Кано</p>
        </header>

        <!-- KANO CHART -->
        <div class="kano-chart">
            <svg width="100%" height="100%" style="position: absolute; top: 0; left: 0;">
                <path class="curve curve-excitement" d="M 100 400 Q 300 380, 500 300 T 900 100"/>
                <path class="curve curve-performance" d="M 100 650 L 850 150"/>
                <path class="curve curve-threshold" d="M 100 550 Q 300 520, 500 500 T 900 480"/>
            </svg>

            <div class="axis axis-y"></div>
            <div class="axis axis-x"></div>
            <div class="arrow arrow-up"></div>
            <div class="arrow arrow-right"></div>

            <div class="axis-label label-y">Задоволеність користувачів</div>
            <div class="axis-label label-x">Рівень реалізації</div>

            <div class="legend">
                <div class="legend-item"><div class="legend-color" style="background:#e67e22;"></div>Excitement – WOW-ефекти</div>
                <div class="legend-item"><div class="legend-color" style="background:#3498db;"></div>Performance – очікувані функції</div>
                <div class="legend-item"><div class="legend-color" style="background:#95a5a6;"></div>Threshold – обов’язкові функції</div>
            </div>

            <!-- Feature points -->
            <div class="feature-point" style="left:25%; top:70%; background:#95a5a6;">
                <div class="feature-label">MVP: Управління витратами</div>
            </div>
            <div class="feature-point" style="left:30%; top:60%; background:#3498db;">
                <div class="feature-label">Мікроінвестування (демо)</div>
            </div>
            <div class="feature-point" style="left:40%; top:55%; background:#3498db;">
                <div class="feature-label">Онлайн-консультації</div>
            </div>
            <div class="feature-point" style="left:50%; top:50%; background:#e67e22;">
                <div class="feature-label">Маркетплейс цифрових продуктів</div>
            </div>
            <div class="feature-point" style="left:60%; top:40%; background:#3498db;">
                <div class="feature-label">Рейтинг консультантів</div>
            </div>
            <div class="feature-point" style="left:65%; top:35%; background:#e67e22;">
                <div class="feature-label">AI-аналітика</div>
            </div>
            <div class="feature-point" style="left:75%; top:28%; background:#e67e22;">
                <div class="feature-label">Автоматичне інвестування</div>
            </div>
            <div class="feature-point" style="left:85%; top:25%; background:#e67e22;">
                <div class="feature-label">Преміум-підписка</div>
            </div>
        </div>

        <!-- TIMELINE -->
        <div class="timeline-section">
            <div class="timeline-header">
                <h2>📆 Дорожня карта реалізації</h2>
                <p style="color:#7f8c8d;">Жовтень 2025 – Грудень 2026</p>
            </div>
            <div class="timeline">
                <div class="stage-card">
                    <div class="stage-number">01</div>
                    <div class="stage-title">MVP</div>
                    <div class="stage-dates">📅 Жовтень 2025 – Січень 2026</div>
                    <div class="stage-goal">🎯 Перевірка гіпотези FinWise</div>
                    <div class="stage-feature">Реєстрація та авторизація</div>
                    <div class="stage-feature">Профіль користувача</div>
                    <div class="stage-feature">Управління витратами</div>
                    <div class="stage-feature">Мікроінвестування (демо)</div>
                    <div class="stage-feature">Онлайн-консультації</div>
                    <div class="stage-feature">Маркетплейс цифрових продуктів</div>
                    <div class="stage-launch">🚀 Запуск: 31.01.2026</div>
                </div>

                <div class="stage-card">
                    <div class="stage-number">02</div>
                    <div class="stage-title">MVP+</div>
                    <div class="stage-dates">📅 Лютий – Квітень 2026</div>
                    <div class="stage-goal">🎯 Підвищення зручності</div>
                    <div class="stage-feature">Рейтинг консультантів</div>
                    <div class="stage-feature">Інтеграція з Google Sheets</div>
                    <div class="stage-feature">Фінансова аналітика</div>
                    <div class="stage-feature">Панель адміністратора</div>
                    <div class="stage-launch">🚀 Реліз: 30.04.2026</div>
                </div>

                <div class="stage-card">
                    <div class="stage-number">03</div>
                    <div class="stage-title">Масштабування</div>
                    <div class="stage-dates">📅 Травень – Вересень 2026</div>
                    <div class="stage-goal">🎯 Підготовка до монетизації</div>
                    <div class="stage-feature">AI-аналітика фінансів</div>
                    <div class="stage-feature">Автоматичне інвестування</div>
                    <div class="stage-feature">Преміум-підписка</div>
                    <div class="stage-launch">🚀 Реліз: 30.09.2026</div>
                </div>

                <div class="stage-card">
                    <div class="stage-number">04</div>
                    <div class="stage-title">Інновації</div>
                    <div class="stage-dates">📅 Жовтень – Грудень 2026</div>
                    <div class="stage-goal">🎯 Міжнародне розширення</div>
                    <div class="stage-feature">Мобільний додаток</div>
                    <div class="stage-feature">Інтеграція з банками</div>
                    <div class="stage-feature">Міжнародний маркетплейс</div>
                    <div class="stage-launch">🚀 Реліз: Грудень 2026</div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
