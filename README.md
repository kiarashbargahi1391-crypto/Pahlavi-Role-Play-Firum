<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PAHLAVI RP FORUM | فروم گیمینگ</title>
    
    <!-- فونت‌های گیمینگ -->
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;700;900&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Exo+2:wght@400;700;900&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Audiowide&display=swap" rel="stylesheet">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #00f7ff;
            --primary-glow: #00ffff;
            --secondary: #ff00ff;
            --secondary-glow: #ff33ff;
            --accent: #ffff00;
            --accent-glow: #ffff33;
            --dark: #030014;
            --darker: #000000;
        }

        body {
            font-family: 'Exo 2', 'Rajdhani', 'Orbitron', sans-serif;
            background: #000;
            color: #fff;
            min-height: 100vh;
            position: relative;
            overflow-x: hidden;
        }

        /* پس زمینه سایبرپانک */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 30%, rgba(0, 255, 255, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 0, 255, 0.15) 0%, transparent 50%),
                repeating-linear-gradient(45deg, 
                    rgba(0, 255, 255, 0.02) 0px,
                    rgba(0, 255, 255, 0.02) 2px,
                    rgba(255, 0, 255, 0.02) 2px,
                    rgba(255, 0, 255, 0.02) 4px,
                    transparent 4px,
                    transparent 8px
                );
            pointer-events: none;
            z-index: 0;
            animation: matrixPulse 8s ease-in-out infinite;
        }

        @keyframes matrixPulse {
            0%, 100% { opacity: 1; filter: hue-rotate(0deg); }
            50% { opacity: 0.8; filter: hue-rotate(30deg); }
        }

        /* ذرات سه‌بعدی */
        .cyber-particle {
            position: fixed;
            width: 4px;
            height: 4px;
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            border-radius: 50%;
            filter: blur(1px);
            pointer-events: none;
            z-index: 1;
            animation: float3D 15s linear infinite;
            box-shadow: 0 0 15px currentColor;
        }

        @keyframes float3D {
            0% { transform: translateY(100vh) translateX(0) rotate(0deg); opacity: 0; }
            10% { opacity: 0.8; }
            90% { opacity: 0.8; }
            100% { transform: translateY(-100vh) translateX(100px) rotate(360deg); opacity: 0; }
        }

        /* خطوط اسکن */
        .scan-line {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--primary), var(--secondary), transparent);
            animation: scan 4s linear infinite;
            z-index: 1;
            opacity: 0.5;
        }

        @keyframes scan {
            0% { transform: translateY(-50%) translateX(-100%); }
            100% { transform: translateY(-50%) translateX(100%); }
        }

        /* ===== Navbar ===== */
        .navbar {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(15px);
            display: flex;
            gap: 15px;
            padding: 15px 30px;
            border-radius: 60px;
            z-index: 1000;
            border: 2px solid var(--primary);
            box-shadow: 0 0 30px var(--primary), 0 0 60px var(--secondary);
            animation: navbarGlow 3s infinite;
        }

        @keyframes navbarGlow {
            0%, 100% { box-shadow: 0 0 30px var(--primary), 0 0 60px var(--secondary); }
            50% { box-shadow: 0 0 50px var(--secondary), 0 0 90px var(--primary); }
        }

        .navbar a {
            text-decoration: none;
            color: #fff;
            padding: 12px 25px;
            border-radius: 40px;
            font-size: 16px;
            font-weight: 700;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            text-transform: uppercase;
            letter-spacing: 1px;
            border: 1px solid rgba(0, 247, 255, 0.3);
        }

        .navbar a::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 247, 255, 0.3), transparent);
            transition: 0.5s;
        }

        .navbar a:hover::before {
            left: 100%;
        }

        .navbar a:hover {
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            color: #000;
            box-shadow: 0 0 30px var(--primary), 0 0 60px var(--secondary);
            transform: scale(1.05) translateY(-2px);
            border-color: transparent;
        }

        /* ===== Main Container ===== */
        .container {
            position: relative;
            z-index: 2;
            padding-top: 120px;
            padding-bottom: 40px;
            max-width: 1400px;
            margin: 0 auto;
        }

        /* ===== Sections ===== */
        .section {
            display: none;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(15px);
            border-radius: 40px;
            padding: 40px;
            margin: 20px;
            border: 2px solid transparent;
            box-shadow: 0 0 40px rgba(0, 247, 255, 0.3);
            animation: sectionAppear 0.5s ease;
            position: relative;
            overflow: hidden;
        }

        .section.active {
            display: block;
            animation: borderGlow 4s infinite;
        }

        @keyframes borderGlow {
            0%, 100% { border-color: var(--primary); box-shadow: 0 0 40px var(--primary); }
            50% { border-color: var(--secondary); box-shadow: 0 0 60px var(--secondary); }
        }

        .section::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, var(--primary), var(--secondary), var(--accent));
            border-radius: 40px;
            z-index: -1;
            opacity: 0.3;
            animation: borderRotate 6s linear infinite;
        }

        @keyframes borderRotate {
            0% { filter: hue-rotate(0deg); }
            100% { filter: hue-rotate(360deg); }
        }

        @keyframes sectionAppear {
            from {
                opacity: 0;
                transform: translateY(30px) scale(0.95);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .section h2 {
            color: #fff;
            font-size: 48px;
            font-weight: 900;
            text-align: center;
            margin-bottom: 40px;
            font-family: 'Audiowide', cursive;
            text-transform: uppercase;
            background: linear-gradient(135deg, var(--primary), var(--secondary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 30px var(--primary), 0 0 60px var(--secondary);
            letter-spacing: 4px;
            animation: titlePulse 3s infinite;
        }

        @keyframes titlePulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .section h3 {
            color: var(--accent);
            font-size: 28px;
            font-weight: 900;
            margin: 30px 0 20px;
            text-shadow: 0 0 20px var(--accent);
            font-family: 'Audiowide', cursive;
        }

        /* ===== Form Grid ===== */
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .form-group {
            margin-bottom: 15px;
            position: relative;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            color: var(--primary);
            font-weight: 700;
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 1px;
            text-shadow: 0 0 10px var(--primary);
        }

        input, select, textarea {
            width: 100%;
            padding: 15px 20px;
            border: 2px solid var(--primary);
            border-radius: 15px;
            background: rgba(0, 0, 0, 0.6);
            color: #fff;
            font-family: 'Exo 2', sans-serif;
            font-size: 16px;
            transition: all 0.3s;
            outline: none;
            box-shadow: 0 0 15px rgba(0, 247, 255, 0.2);
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--secondary);
            box-shadow: 0 0 30px var(--secondary);
            transform: scale(1.02);
            background: rgba(0, 0, 0, 0.8);
        }

        input::placeholder, textarea::placeholder {
            color: rgba(255, 255, 255, 0.4);
            font-size: 14px;
        }

        textarea {
            resize: vertical;
            min-height: 100px;
        }

        input[type="file"] {
            padding: 12px;
            background: rgba(0, 247, 255, 0.1);
            border-style: dashed;
            cursor: pointer;
            border-color: var(--accent);
        }

        input[type="file"]:hover {
            box-shadow: 0 0 30px var(--accent);
        }

        input[type="file"]::-webkit-file-upload-button {
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            color: #000;
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            font-weight: 900;
            cursor: pointer;
            margin-left: 15px;
            transition: 0.3s;
        }

        input[type="file"]::-webkit-file-upload-button:hover {
            transform: scale(1.05);
            box-shadow: 0 0 20px var(--primary);
        }

        select {
            cursor: pointer;
            appearance: none;
            background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='20' height='20' viewBox='0 0 24 24' fill='none' stroke='%2300f7ff' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'><polyline points='6 9 12 15 18 9'/></svg>");
            background-repeat: no-repeat;
            background-position: left 15px center;
            background-size: 16px;
        }

        /* ===== Buttons ===== */
        .btn-group {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        button {
            padding: 16px 40px;
            border: none;
            border-radius: 50px;
            font-weight: 900;
            font-size: 18px;
            cursor: pointer;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            letter-spacing: 2px;
            font-family: 'Orbitron', sans-serif;
            text-transform: uppercase;
            border: 2px solid transparent;
        }

        button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
            transition: 0.5s;
        }

        button:hover::before {
            left: 100%;
        }

        button:hover {
            transform: scale(1.05) translateY(-3px);
            box-shadow: 0 0 30px currentColor;
            border-color: #fff;
        }

        .btn-send {
            background: linear-gradient(45deg, #00ffae, #00ccff);
            color: #000;
            box-shadow: 0 0 20px #00ffae;
        }

        .btn-admin {
            background: linear-gradient(45deg, #1e90ff, #0066ff);
            color: #fff;
            box-shadow: 0 0 20px #1e90ff;
        }

        .btn-ok {
            background: linear-gradient(45deg, #00ff00, #00cc00);
            color: #000;
            box-shadow: 0 0 20px #00ff00;
        }

        .btn-no {
            background: linear-gradient(45deg, #ff004c, #ff0000);
            color: #fff;
            box-shadow: 0 0 20px #ff004c;
        }

        /* ===== Cards ===== */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 30px;
        }

        .card {
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(10px);
            border-radius: 25px;
            padding: 25px;
            border: 2px solid var(--primary);
            box-shadow: 0 0 25px rgba(0, 247, 255, 0.3);
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
            animation: cardFloat 5s infinite;
        }

        .card:nth-child(even) {
            animation-delay: 1s;
        }

        @keyframes cardFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .card:hover {
            transform: translateY(-15px) scale(1.02);
            border-color: var(--secondary);
            box-shadow: 0 0 40px var(--secondary), 0 0 80px var(--primary);
        }

        .card::after {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, var(--primary), var(--secondary), var(--accent));
            border-radius: 25px;
            z-index: -1;
            opacity: 0;
            transition: opacity 0.4s;
        }

        .card:hover::after {
            opacity: 1;
            animation: borderRotate 3s linear infinite;
        }

        .card p {
            margin-bottom: 12px;
            font-size: 14px;
            line-height: 1.7;
            color: #ccc;
        }

        .card strong {
            color: var(--primary);
            font-weight: 900;
            text-shadow: 0 0 10px var(--primary);
        }

        .card-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: linear-gradient(45deg, var(--secondary), var(--accent));
            color: #fff;
            padding: 6px 15px;
            border-radius: 30px;
            font-size: 12px;
            font-weight: 900;
            box-shadow: 0 0 20px var(--secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .card-actions {
            display: flex;
            gap: 12px;
            margin-top: 20px;
        }

        .card-actions button {
            flex: 1;
            padding: 12px;
            font-size: 14px;
        }

        /* ===== Admin Panel ===== */
        #adminBox {
            margin-top: 40px;
        }

        .admin-login {
            max-width: 450px;
            margin: 0 auto;
            text-align: center;
            padding: 30px;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            border: 2px solid var(--secondary);
            box-shadow: 0 0 40px var(--secondary);
        }

        /* ===== Footer ===== */
        footer {
            text-align: center;
            color: var(--primary);
            padding: 40px;
            font-weight: 900;
            font-size: 20px;
            position: relative;
            z-index: 2;
            text-shadow: 0 0 15px var(--primary);
            margin-top: 60px;
            border-top: 2px solid var(--primary);
            box-shadow: 0 -5px 40px rgba(0, 247, 255, 0.3);
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(10px);
        }

        footer span {
            color: var(--secondary);
            text-shadow: 0 0 15px var(--secondary);
        }

        /* ===== Toast Notification ===== */
        .toast {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: rgba(0, 0, 0, 0.95);
            border: 2px solid var(--primary);
            border-radius: 50px;
            padding: 15px 30px;
            color: #fff;
            font-weight: 900;
            box-shadow: 0 0 30px var(--primary);
            z-index: 2000;
            animation: slideIn 0.3s ease;
            font-size: 16px;
            backdrop-filter: blur(10px);
        }

        @keyframes slideIn {
            from {
                transform: translateX(100%) scale(0.8);
                opacity: 0;
            }
            to {
                transform: translateX(0) scale(1);
                opacity: 1;
            }
        }

        /* ===== Loading Animation ===== */
        .loading {
            display: inline-block;
            width: 25px;
            height: 25px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: var(--primary);
            border-right-color: var(--secondary);
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* ===== Responsive ===== */
        @media (max-width: 900px) {
            .navbar {
                width: 95%;
                padding: 10px 15px;
                gap: 8px;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .navbar a {
                padding: 8px 15px;
                font-size: 13px;
            }
            
            .section {
                padding: 25px;
                margin: 10px;
            }
            
            .section h2 {
                font-size: 32px;
            }
            
            .form-grid {
                grid-template-columns: 1fr;
            }
            
            .btn-group {
                flex-direction: column;
            }
            
            button {
                width: 100%;
            }
        }

        @media (max-width: 480px) {
            .section h2 {
                font-size: 26px;
            }
            
            .navbar a {
                padding: 6px 10px;
                font-size: 12px;
            }
        }
    </style>
</head>
<body>

    <!-- ذرات سایبرپانک -->
    <script>
        for (let i = 0; i < 30; i++) {
            const particle = document.createElement('div');
            particle.className = 'cyber-particle';
            particle.style.left = Math.random() * 100 + '%';
            particle.style.animationDelay = Math.random() * 10 + 's';
            particle.style.background = `hsl(${Math.random() * 60 + 180}, 100%, 50%)`;
            document.body.appendChild(particle);
        }

        // خطوط اسکن
        for (let i = 0; i < 3; i++) {
            const line = d
