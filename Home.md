<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Rescue Hub - Reduce Waste, Feed Communities</title>
    
    <!-- React and ReactDOM from CDN -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    
    <style>
        html, body {
            height: 100%;
            width: 100%;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            background-attachment: fixed;
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
            position: relative;
            min-height: 100vh;
            height: 100vh;
        }

        /* Animated Background */
        .animated-bg {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 1;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            pointer-events: none;
        }

        .animated-bg::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            top: -50%;
            left: -50%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: moveBackground 20s linear infinite;
            z-index: 2;
        }

        @keyframes moveBackground {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .floating-shapes {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 2;
            overflow: hidden;
            pointer-events: none;
        }

        .shape {
            position: absolute;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            animation: float 20s infinite;
        }

        .shape:nth-child(1) {
            width: 100px;
            height: 100px;
            top: 10%;
            left: 10%;
            animation-delay: 0s;
        }

        .shape:nth-child(2) {
            width: 150px;
            height: 150px;
            top: 70%;
            left: 80%;
            animation-delay: 2s;
        }

        .shape:nth-child(3) {
            animation-delay: 4s;
        }

        .shape:nth-child(4) {
            width: 120px;
            height: 120px;
            top: 80%;
            left: 20%;
            animation-delay: 6s;
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            50% {
                transform: translateY(-30px) rotate(180deg);
            }
        }

        /* Scrollbar Styling */
        ::-webkit-scrollbar {
            width: 12px;
        }

        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.1);
        }

        ::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.3);
            border-radius: 6px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: rgba(255, 255, 255, 0.5);
        }

        /* Login Page */
        .login-container {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            position: relative;
            z-index: 10;
            background: transparent;
            width: 100%;
            box-shadow: 0 30px 80px rgba(0,0,0,0.3);
            animation: slideUp 0.6s ease-out;
            z-index: 20;
            position: relative;
                transform: translateY(0);
            }
        }

        .login-header {
            text-align: center;
            margin-bottom: 40px;
        }

        .login-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
        }

        .login-title {
            font-size: 32px;
            font-weight: bold;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
        }

        .login-subtitle {
            font-size: 16px;
            color: #666;
        }

        .input-group {
            position: relative;
            margin-bottom: 25px;
        }

        .input-label {
            display: block;
            font-size: 14px;
            font-weight: 600;
            color: #333;
            margin-bottom: 8px;
        }

        .input-icon {
            position: absolute;
            left: 18px;
            top: 42px;
            color: #667eea;
        }

        .form-input {
            width: 100%;
            padding: 16px 20px 16px 50px;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            font-size: 16px;
            transition: all 0.3s;
            background: white;
        }

        .form-input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .captcha-container {
            background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 25px;
            text-align: center;
        }

        .captcha-code {
            font-size: 32px;
            font-weight: bold;
            letter-spacing: 8px;
            color: #667eea;
            background: white;
            padding: 15px 30px;
            border-radius: 8px;
            margin-bottom: 15px;
            user-select: none;
            font-family: 'Courier New', monospace;
            text-decoration: line-through;
            text-decoration-color: rgba(102, 126, 234, 0.3);
        }

        .refresh-captcha {
            padding: 8px 20px;
            background: white;
            border: 2px solid #667eea;
            color: #667eea;
            border-radius: 8px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .refresh-captcha:hover {
            background: #667eea;
            color: white;
            transform: scale(1.05);
        }

        .login-button {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 18px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .login-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 30px rgba(102, 126, 234, 0.4);
        }

        .login-button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .demo-accounts {
            margin-top: 35px;
            padding-top: 35px;
            border-top: 2px solid #e0e0e0;
        }

        .demo-title {
            font-size: 15px;
            font-weight: 600;
            color: #666;
            margin-bottom: 20px;
            text-align: center;
        }

        .demo-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
        }

        .demo-card {
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 12px;
            background: white;
        }

        .demo-card:hover {
            border-color: #667eea;
            background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
        }

        .demo-icon {
            width: 45px;
            height: 45px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .demo-role {
            font-size: 12px;
            font-weight: 700;
            color: #667eea;
            margin-bottom: 3px;
        }

        .demo-email {
            font-size: 13px;
            color: #666;
        }

        .error-message {
            background: #fee;
            color: #c33;
            padding: 12px 16px;
            border-radius: 8px;
            margin-bottom: 20px;
            font-size: 14px;
            font-weight: 600;
            text-align: center;
            animation: shake 0.5s;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            75% { transform: translateX(10px); }
        }

        /* App Layout */
        .app {
            min-height: 100vh;
            background: transparent;
            position: relative;
            z-index: 10;
            display: flex;
            flex-direction: column;
        .navbar {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 0, 0, 0.1);
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            height: 50px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .nav-title {
            font-size: 26px;
            font-weight: bold;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .notification-btn {
            position: relative;
            padding: 12px;
            border: none;
            background: rgba(102, 126, 234, 0.1);
            cursor: pointer;
            border-radius: 12px;
            transition: all 0.3s;
            color: #667eea;
        }

        .notification-btn:hover {
            background: rgba(102, 126, 234, 0.2);
            transform: scale(1.05);
        }

        .notification-badge {
            position: absolute;
            top: 5px;
            right: 5px;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            border-radius: 10px;
            padding: 3px 7px;
            font-size: 11px;
            font-weight: bold;
        }

        .user-menu {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 8px 15px;
            background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
            border-radius: 12px;
        }

        .user-info-name {
            font-size: 15px;
            font-weight: 700;
            color: #333;
        }

        .user-info-role {
            font-size: 12px;
            color: #667eea;
            text-transform: uppercase;
            font-weight: 600;
        }

        .logout-btn {
            padding: 10px 20px;
            border: 2px solid #667eea;
            background: white;
            cursor: pointer;
            border-radius: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
            color: #667eea;
            font-size: 14px;
            font-weight: 700;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            border-color: #f5576c;
            color: white;
            transform: scale(1.05);
        }

        /* Layout */
        .layout {
            display: flex;
            min-height: calc(100vh - 91px);
            flex: 1;
            background: rgba(248, 249, 250, 0.95);
            position: relative;
            z-index: 10;
            width: 280px;
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            border-right: 1px solid rgba(0, 0, 0, 0.1);
            display: flex;
            flex-direction: column;
            position: sticky;
            top: 91px;
            height: calc(100vh - 91px);
            overflow-y: auto;
            z-index: 10;
            cursor: pointer;
            border-radius: 14px;
            display: flex;
            align-items: center;
            gap: 14px;
            color: #666;
            font-size: 15px;
            font-weight: 600;
            transition: all 0.3s;
            margin-bottom: 10px;
            text-align: left;
            position: relative;
        }

        .menu-item:hover {
            background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
            color: #667eea;
            transform: translateX(5px);
        }

        .menu-item.active {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
        }

        .menu-badge {
            margin-left: auto;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            border-radius: 12px;
            padding: 4px 10px;
            font-size: 12px;
            font-weight: bold;
        }

        .sidebar-footer {
            padding: 20px;
            border-top: 1px solid rgba(0, 0, 0, 0.1);
        }

        .impact-summary {
            background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
            padding: 20px;
            border-radius: 14px;
        }

        .impact-summary-title {
            font-size: 15px;
            font-weight: 700;
            color: #333;
            margin-bottom: 15px;
        }

        .impact-summary-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 14px;
            color: #666;
            margin-top: 10px;
        }

        /* Main Content */
        .main {
            flex: 1;
            padding: 40px;
            overflow-y: auto;
            background: rgba(248, 249, 250, 0.95);
            z-index: 10;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .welcome-title {
            font-size: 36px;
            font-weight: bold;
            color: #333;
            margin-bottom: 10px;
        }

        .welcome-subtitle {
            font-size: 16px;
            color: #666;
        }

        .role-badge {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 16px 32px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 14px;
            font-size: 15px;
            font-weight: 700;
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .stat-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.98) 0%, rgba(255,255,255,0.95) 100%);
            backdrop-filter: blur(10px);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.08);
            display: flex;
            align-items: center;
            gap: 20px;
            transition: all 0.3s;
            border-left: 5px solid;
            position: relative;
            overflow: hidden;
        }

        .stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 100px;
            height: 100px;
            background: radial-gradient(circle, rgba(102, 126, 234, 0.1) 0%, transparent 70%);
            border-radius: 50%;
            transform: translate(30%, -30%);
        }

        .stat-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .stat-card-blue { border-color: #667eea; }
        .stat-card-green { border-color: #4ade80; }
        .stat-card-yellow { border-color: #fbbf24; }
        .stat-card-purple { border-color: #a78bfa; }

        .stat-icon {
            width: 75px;
            height: 75px;
            background: linear-gradient(135deg, #667eea20 0%, #764ba220 100%);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #667eea;
        }

        .stat-label {
            font-size: 14px;
            color: #666;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .stat-value {
            font-size: 36px;
            font-weight: bold;
            color: #333;
            margin-bottom: 5px;
        }

        .stat-change {
            font-size: 13px;
            color: #4ade80;
            font-weight: 600;
        }

        /* Section Title */
        .section-title {
            font-size: 24px;
            font-weight: 700;
            color: #333;
            margin-bottom: 25px;
        }

        /* Activity List */
        .recent-activity {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            padding: 35px;
            border-radius: 20px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.08);
            margin-bottom: 30px;
        }

        .activity-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .activity-item {
            display: flex;
            align-items: center;
            gap: 18px;
            padding: 22px;
            background: linear-gradient(135deg, #667eea05 0%, #764ba205 100%);
            border-radius: 14px;
            transition: all 0.3s;
            border-left: 4px solid transparent;
        }

        .activity-item:hover {
            background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
            transform: translateX(8px);
            border-left-color: #667eea;
        }

        .activity-icon {
            width: 55px;
            height: 55px;
            background: white;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #667eea;
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.15);
        }

        .activity-content {
            flex: 1;
        }

        .activity-title {
            font-size: 17px;
            font-weight: 700;
            color: #333;
            margin-bottom: 5px;
        }

        .activity-details {
            font-size: 14px;
            color: #666;
        }

        /* Donations Grid */
        .page-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 35px;
            flex-wrap: wrap;
            gap: 20px;
        }

        .page-title {
            font-size: 36px;
            font-weight: bold;
            color: #333;
        }

        .primary-btn {
            padding: 16px 32px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 14px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: all 0.3s;
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
        }

        .primary-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(102, 126, 234, 0.4);
        }

        .filter-bar {
            display: flex;
            gap: 18px;
            margin-bottom: 35px;
            flex-wrap: wrap;
        }

        .search-box {
            position: relative;
            flex: 1;
            min-width: 250px;
        }

        .search-icon {
            position: absolute;
            left: 20px;
            top: 50%;
            transform: translateY(-50%);
            color: #667eea;
        }

        .search-input {
            width: 100%;
            padding: 16px 20px 16px 55px;
            border: 2px solid #e0e0e0;
            border-radius: 14px;
            font-size: 15px;
            transition: all 0.3s;
            background: white;
        }

        .search-input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .filter-btn {
            padding: 16px 28px;
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 14px;
            font-size: 15px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            color: #666;
            transition: all 0.3s;
        }

        .filter-btn:hover {
            border-color: #667eea;
            color: #667eea;
            background: rgba(102, 126, 234, 0.05);
        }

        .donations-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
            gap: 28px;
        }

        .donation-card {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 28px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.08);
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .donation-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0,0,0,0.15);
            border-color: #667eea;
        }

        .donation-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 22px;
        }

        .donation-icon-container {
            width: 65px;
            height: 65px;
            background: linear-gradient(135deg, #667eea20 0%, #764ba220 100%);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #667eea;
        }

        .status-badge {
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 700;
            text-transform: uppercase;
            color: white;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .donation-title {
            font-size: 24px;
            font-weight: 700;
            color: #333;
            margin-bottom: 6px;
        }

        .donation-org {
            font-size: 14px;
            color: #666;
            margin-bottom: 22px;
            font-weight: 600;
        }

        .donation-details {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 22px;
        }

        .donation-detail-item {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 14px;
            color: #666;
            font-weight: 500;
        }

        .donation-description {
            font-size: 14px;
            color: #666;
            line-height: 1.7;
            margin-bottom: 22px;
            padding: 18px;
            background: linear-gradient(135deg, #667eea08 0%, #764ba208 100%);
            border-radius: 12px;
        }

        .donation-actions {
            display: flex;
            gap: 12px;
        }

        .request-btn, .complete-btn, .delete-btn {
            flex: 1;
            padding: 14px 22px;
            border: none;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.3s;
        }

        .request-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
        }

        .request-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        .complete-btn {
            background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);
            color: white;
            box-shadow: 0 6px 20px rgba(74, 222, 128, 0.3);
        }

        .complete-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(74, 222, 128, 0.4);
        }

        .delete-btn {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            box-shadow: 0 6px 20px rgba(245, 87, 108, 0.3);
        }

        .delete-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(245, 87, 108, 0.4);
        }

        .donation-recipient {
            margin-top: 18px;
            padding: 14px 18px;
            background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 13px;
            color: #666;
            font-weight: 600;
        }

        /* Form */
        .form-container {
            background: rgba(255, 255, 255, 0.98);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 45px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.08);
            max-width: 900px;
        }

        .form-section {
            margin-bottom: 28px;
        }

        .form-label {
            display: block;
            font-size: 15px;
            font-weight: 700;
            color: #333;
            margin-bottom: 10px;
        }

        .form-input, .form-textarea, .form-select {
            width: 100%;
            padding: 16px 20px;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            font-size: 15px;
            transition: all 0.3s;
            font-family: inherit;
            background: white;
        }

        .form-input:focus, .form-textarea:focus, .form-select:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .form-textarea {
            min-height: 140px;
            resize: vertical;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 22px;
        }

        .form-actions {
            display: flex;
            gap: 18px;
            justify-content: flex-end;
            margin-top: 35px;
        }

        .cancel-btn {
            padding: 16px 32px;
            background: white;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 700;
            cursor: pointer;
            color: #666;
            transition: all 0.3s;
        }

        .cancel-btn:hover {
            border-color: #667eea;
            color: #667eea;
            background: rgba(102, 126, 234, 0.05);
        }

        /* Empty State */
        .empty-state {
            text-align: center;
            padding: 100px 20px;
            color: #999;
        }

        .empty-state-text {
            font-size: 20px;
            margin-top: 25px;
            font-weight: 600;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .login-box {
                padding: 30px;
            }

            .demo-grid {
                grid-template-columns: 1fr;
            }

            .layout {
                flex-direction: column;
            }

            .sidebar {
                width: 100%;
                position: relative;
                top: 0;
                height: auto;
            }

            .main {
                padding: 25px;
            }

            .stats-grid, .donations-grid {
                grid-template-columns: 1fr;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .welcome-section {
                flex-direction: column;
                align-items: flex-start;
            }

            .navbar {
                padding: 15px 20px;
            }

            .nav-title {
                font-size: 20px;
            }
        }

        /* Loading Animation */
        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .loading {
            border: 3px solid rgba(255, 255, 255, 0.3);
            border-top-color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            animation: spin 0.6s linear infinite;
        }
    </style>
</head>
<body>
    <div class="animated-bg"></div>
    <div class="floating-shapes">
        <div class="shape"></div>
        <div class="shape"></div>
        <div class="shape"></div>
        <div class="shape"></div>
    </div>
    <div id="root" style="position: relative; z-index: 10; min-height: 100vh;"></div>
                heart: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>,
                mail: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>,
                lock: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>,
                login: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4"/><polyline points="10 17 15 12 10 7"/><line x1="15" y1="12" x2="3" y2="12"/></svg>,
                logout: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>,
                settings: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="3"/><path d="M12 1v6m0 6v6m5.7-13.7l-4.3 4.3M10.6 13.4l-4.3 4.3M23 12h-6m-6 0H5m13.7 5.7l-4.3-4.3M10.6 10.6l-4.3-4.3"/></svg>,
                package: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="16.5" y1="9.4" x2="7.5" y2="4.21"/><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></svg>,
                building: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect x="4" y="2" width="16" height="20" rx="2" ry="2"/><path d="M9 22v-4h6v4M8 6h.01M16 6h.01M12 6h.01M12 10h.01M12 14h.01M16 10h.01M16 14h.01M8 10h.01M8 14h.01"/></svg>,
                barChart: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>,
                bell: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>,
                home: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>,
                plus: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>,
                list: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>,
                users: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>,
                search: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>,
                filter: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/></svg>,
                calendar: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>,
                mapPin: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>,
                checkCircle: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>,
                clock: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>,
                alertCircle: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>,
                truck: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect x="1" y="3" width="15" height="13"/><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>,
                utensils: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M3 2v7c0 1.1.9 2 2 2h4a2 2 0 0 0 2-2V2"/><path d="M7 2v20"/><path d="M21 15V2v0a5 5 0 0 0-5 5v6c0 1.1.9 2 2 2h3Zm0 0v7"/></svg>,
                apple: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M12 20.94c1.5 0 2.75 1.06 4 1.06 3 0 6-8 6-12.22A4.91 4.91 0 0 0 17 5c-2.22 0-4 1.44-5 2-1-.56-2.78-2-5-2a4.9 4.9 0 0 0-5 4.78C2 14 5 22 8 22c1.25 0 2.5-1.06 4-1.06Z"/><path d="M10 2c1 .5 2 2 2 5"/></svg>,
                scale: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M3 12h18"/><path d="M12 3v18"/><path d="m8 8-5 5h10L8 8Z"/><path d="m16 8 5 5H11l5-5Z"/></svg>,
                award: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="8" r="7"/><polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"/></svg>,
                activity: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>,
                trendingDown: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="23 18 13.5 8.5 8.5 13.5 1 6"/><polyline points="17 18 23 18 23 12"/></svg>,
                refresh: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="23 4 23 10 17 10"/><polyline points="1 20 1 14 7 14"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></svg>,
            };
            return icons[name] || null;
        };

        // CAPTCHA Generator
        const generateCaptcha = () => {
            const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
            let captcha = '';
            for (let i = 0; i < 6; i++) {
                captcha += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return captcha;
        };

        // Main App Component
        const FoodRescueHub = () => {
            // State
            const [currentUser, setCurrentUser] = useState(null);
            const [activeTab, setActiveTab] = useState('dashboard');
            const [loginEmail, setLoginEmail] = useState('');
            const [loginPassword, setLoginPassword] = useState('');
            const [captchaInput, setCaptchaInput] = useState('');
            const [captchaCode, setCaptchaCode] = useState(generateCaptcha());
            const [error, setError] = useState('');
            const [loading, setLoading] = useState(false);

            const users = [
                {
                    id: '1',
                    name: 'Admin User',
                    email: 'admin@foodrescue.com',
                    password: 'rishik',
                    role: 'admin',
                    organization: 'Food Rescue Hub',
                    phone: '+1234567890',
                    address: '123 Admin St'
                },
                {
                    id: '2',
                    name: 'John Donor',
                    email: 'donor@restaurant.com',
                    password: 'rishik',
                    role: 'donor',
                    organization: 'Generous Restaurant',
                    phone: '+1234567891',
                    address: '456 Donor Ave'
                },
                {
                    id: '3',
                    name: 'Sarah Recipient',
                    email: 'recipient@shelter.org',
                    password: 'rishik',
                    role: 'recipient',
                    organization: 'Community Shelter',
                    phone: '+1234567892',
                    address: '789 Help St'
                },
                {
                    id: '4',
                    name: 'Data Analyst',
                    email: 'analyst@foodrescue.com',
                    password: 'rishik',
                    role: 'analyst',
                    organization: 'Food Rescue Hub',
                    phone: '+1234567893',
                    address: '123 Data Dr'
                }
            ];

            const [donations, setDonations] = useState([
                {
                    id: 'd1',
                    donorId: '2',
                    donorName: 'John Donor',
                    donorOrg: 'Generous Restaurant',
                    foodType: 'Prepared Meals',
                    quantity: 50,
                    unit: 'portions',
                    expiryDate: new Date(Date.now() + 2 * 24 * 60 * 60 * 1000).toISOString(),
                    status: 'available',
                    location: '456 Donor Ave',
                    description: 'Fresh prepared meals from lunch service',
                    createdAt: new Date().toISOString(),
                    estimatedValue: 250
                },
                {
                    id: 'd2',
                    donorId: '2',
                    donorName: 'John Donor',
                    donorOrg: 'Generous Restaurant',
                    foodType: 'Fresh Produce',
                    quantity: 30,
                    unit: 'kg',
                    expiryDate: new Date(Date.now() + 5 * 24 * 60 * 60 * 1000).toISOString(),
                    status: 'reserved',
                    location: '456 Donor Ave',
                    description: 'Assorted fresh vegetables',
                    createdAt: new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString(),
                    recipientId: '3',
                    recipientName: 'Sarah Recipient',
                    estimatedValue: 150
                }
            ]);

            const [requests, setRequests] = useState([]);

            const [newDonation, setNewDonation] = useState({
                foodType: '',
                quantity: '',
                unit: 'kg',
                expiryDate: '',
                location: '',
                description: '',
                estimatedValue: ''
            });

            // Analytics
            const getAnalytics = () => {
                const totalWeight = donations.reduce((sum, d) => 
                    sum + (d.unit === 'kg' ? d.quantity : d.quantity * 0.3), 0
                );

                return {
                    totalDonations: donations.length,
                    totalWeight: totalWeight,
                    totalValue: donations.reduce((sum, d) => sum + d.estimatedValue, 0),
                    donationsCompleted: donations.filter(d => d.status === 'completed').length,
                    activeDonors: users.filter(u => u.role === 'donor').length,
                    activeRecipients: users.filter(u => u.role === 'recipient').length,
                    foodSaved: totalWeight,
                    co2Reduced: totalWeight * 2.5
                };
            };

            // Handlers
            const refreshCaptcha = () => {
                setCaptchaCode(generateCaptcha());
                setCaptchaInput('');
            };

            const handleLogin = (e) => {
                e.preventDefault();
                setError('');
                setLoading(true);

                setTimeout(() => {
                    // Validate CAPTCHA
                    if (captchaInput !== captchaCode) {
                        setError('Invalid CAPTCHA code. Please try again.');
                        refreshCaptcha();
                        setLoading(false);
                        return;
                    }

                    // Validate credentials
                    const user = users.find(u => u.email === loginEmail && u.password === loginPassword);
                    
                    if (user) {
                        setCurrentUser(user);
                        setLoginEmail('');
                        setLoginPassword('');
                        setCaptchaInput('');
                        setError('');
                    } else {
                        setError('Invalid email or password. All passwords are "rishik"');
                        refreshCaptcha();
                    }
                    setLoading(false);
                }, 1000);
            };

            const handleQuickLogin = (email) => {
                setLoginEmail(email);
                setLoginPassword('rishik');
            };

            const handleLogout = () => {
                setCurrentUser(null);
                setActiveTab('dashboard');
                refreshCaptcha();
            };

            const handleCreateDonation = () => {
                if (!currentUser || currentUser.role !== 'donor') return;
                
                if (!newDonation.foodType || !newDonation.quantity || !newDonation.expiryDate) {
                    alert('Please fill in all required fields');
                    return;
                }

                const donation = {
                    id: `d${Date.now()}`,
                    donorId: currentUser.id,
                    donorName: currentUser.name,
                    donorOrg: currentUser.organization || '',
                    foodType: newDonation.foodType,
                    quantity: parseFloat(newDonation.quantity),
                    unit: newDonation.unit,
                    expiryDate: newDonation.expiryDate,
                    status: 'available',
                    location: newDonation.location || currentUser.address || '',
                    description: newDonation.description,
                    createdAt: new Date().toISOString(),
                    estimatedValue: parseFloat(newDonation.estimatedValue) || 0
                };

                setDonations([...donations, donation]);
                setNewDonation({
                    foodType: '',
                    quantity: '',
                    unit: 'kg',
                    expiryDate: '',
                    location: '',
                    description: '',
                    estimatedValue: ''
                });
                setActiveTab('donations');
                alert('Donation created successfully!');
            };

            const handleRequestDonation = (donationId) => {
                if (!currentUser || currentUser.role !== 'recipient') return;

                const donation = donations.find(d => d.id === donationId);
                if (!donation) return;

                const request = {
                    id: `r${Date.now()}`,
                    recipientId: currentUser.id,
                    recipientName: currentUser.name,
                    recipientOrg: currentUser.organization || '',
                    donationId: donationId,
                    requestDate: new Date().toISOString(),
                    status: 'pending',
                    message: `Request for ${donation.foodType}`
                };

                setRequests([...requests, request]);
                
                setDonations(donations.map(d => 
                    d.id === donationId ? { ...d, status: 'reserved', recipientId: currentUser.id, recipientName: currentUser.name } : d
                ));

                alert('Donation requested successfully!');
            };

            const handleApproveRequest = (requestId) => {
                const request = requests.find(r => r.id === requestId);
                if (!request) return;

                setRequests(requests.map(r => 
                    r.id === requestId ? { ...r, status: 'approved' } : r
                ));

                setDonations(donations.map(d => 
                    d.id === request.donationId ? { ...d, status: 'collected', collectedAt: new Date().toISOString() } : d
                ));

                alert('Request approved!');
            };

            const handleCompleteDonation = (donationId) => {
                setDonations(donations.map(d => 
                    d.id === donationId ? { ...d, status: 'completed' } : d
                ));
                alert('Donation marked as completed!');
            };

            const handleDeleteDonation = (donationId) => {
                if (window.confirm('Are you sure you want to delete this donation?')) {
                    setDonations(donations.filter(d => d.id !== donationId));
                    setRequests(requests.filter(r => r.donationId !== donationId));
                }
            };

            // Render Login Page
            if (!currentUser) {
                return (
                    <div className="login-container">
                        <div className="login-box">
                            <div className="login-header">
                                <div className="login-icon">
                                    <Icon name="heart" size={40} color="white" />
                                </div>
                                <h1 className="login-title">Food Rescue Hub</h1>
                                <p className="login-subtitle">Reducing Waste, Feeding Communities</p>
                            </div>

                            {error && <div className="error-message">{error}</div>}

                            <form onSubmit={handleLogin}>
                                <div className="input-group">
                                    <label className="input-label">Email Address</label>
                                    <span className="input-icon">
                                        <Icon name="mail" size={20} />
                                    </span>
                                    <input
                                        type="email"
                                        className="form-input"
                                        value={loginEmail}
                                        onChange={(e) => setLoginEmail(e.target.value)}
                                        placeholder="Enter your email"
                                        required
                                    />
                                </div>

                                <div className="input-group">
                                    <label className="input-label">Password</label>
                                    <span className="input-icon">
                                        <Icon name="lock" size={20} />
                                    </span>
                                    <input
                                        type="password"
                                        className="form-input"
                                        value={loginPassword}
                                        onChange={(e) => setLoginPassword(e.target.value)}
                                        placeholder="Enter password (rishik)"
                                        required
                                    />
                                </div>

                                <div className="captcha-container">
                                    <div className="captcha-code">{captchaCode}</div>
                                    <div className="input-group" style={{ marginBottom: '15px' }}>
                                        <input
                                            type="text"
                                            className="form-input"
                                            style={{ paddingLeft: '20px' }}
                                            value={captchaInput}
                                            onChange={(e) => setCaptchaInput(e.target.value)}
                                            placeholder="Enter CAPTCHA code above"
                                            required
                                        />
                                    </div>
                                    <button type="button" onClick={refreshCaptcha} className="refresh-captcha">
                                        <Icon name="refresh" size={16} /> Refresh CAPTCHA
                                    </button>
                                </div>

                                <button type="submit" className="login-button" disabled={loading}>
                                    {loading ? (
                                        <div className="loading"></div>
                                    ) : (
                                        <>
                                            <Icon name="login" size={20} color="white" />
                                            <span>Sign In</span>
                                        </>
                                    )}
                                </button>
                            </form>

                            <div className="demo-accounts">
                                <p className="demo-title">Quick Login - Click Any Account:</p>
                                <div className="demo-grid">
                                    {users.map(user => (
                                        <div key={user.id} className="demo-card" onClick={() => handleQuickLogin(user.email)}>
                                            <div className="demo-icon">
                                                <Icon 
                                                    name={
                                                        user.role === 'admin' ? 'settings' :
                                                        user.role === 'donor' ? 'package' :
                                                        user.role === 'recipient' ? 'building' :
                                                        'barChart'
                                                    } 
                                                    size={24} 
                                                    color="white" 
                                                />
                                            </div>
                                            <div>
                                                <p className="demo-role">{user.role.toUpperCase()}</p>
                                                <p className="demo-email">{user.email}</p>
                                            </div>
                                        </div>
                                    ))}
                                </div>
                            </div>
                        </div>
                    </div>
                );
            }

            // Render Dashboard
            const analytics = getAnalytics();
            const userDonations = currentUser.role === 'donor' 
                ? donations.filter(d => d.donorId === currentUser.id)
                : donations;

            return (
                <div className="app">
                    <nav className="navbar">
                        <div className="nav-brand">
                            <div className="nav-icon">
                                <Icon name="heart" size={28} color="white" />
                            </div>
                            <span className="nav-title">Food Rescue Hub</span>
                        </div>
                        <div className="nav-actions">
                            <button className="notification-btn">
                                <Icon name="bell" size={20} />
                                {requests.filter(r => r.status === 'pending').length > 0 && (
                                    <span className="notification-badge">
                                        {requests.filter(r => r.status === 'pending').length}
                                    </span>
                                )}
                            </button>
                            <div className="user-menu">
                                <div style={{ textAlign: 'right' }}>
                                    <p className="user-info-name">{currentUser.name}</p>
                                    <p className="user-info-role">{currentUser.role}</p>
                                </div>
                            </div>
                            <button onClick={handleLogout} className="logout-btn">
                                <Icon name="logout" size={20} />
                                <span>Logout</span>
                            </button>
                        </div>
                    </nav>

                    <div className="layout">
                        <aside className="sidebar">
                            <div className="sidebar-menu">
                                <button
                                    onClick={() => setActiveTab('dashboard')}
                                    className={`menu-item ${activeTab === 'dashboard' ? 'active' : ''}`}
                                >
                                    <Icon name="home" size={20} color={activeTab === 'dashboard' ? 'white' : '#666'} />
                                    <span>Dashboard</span>
                                </button>

                                <button
                                    onClick={() => setActiveTab('donations')}
                                    className={`menu-item ${activeTab === 'donations' ? 'active' : ''}`}
                                >
                                    <Icon name="package" size={20} color={activeTab === 'donations' ? 'white' : '#666'} />
                                    <span>{currentUser.role === 'donor' ? 'My Donations' : 'Browse Donations'}</span>
                                </button>

                                {currentUser.role === 'donor' && (
                                    <button
                                        onClick={() => setActiveTab('create-donation')}
                                        className={`menu-item ${activeTab === 'create-donation' ? 'active' : ''}`}
                                    >
                                        <Icon name="plus" size={20} color={activeTab === 'create-donation' ? 'white' : '#666'} />
                                        <span>Create Donation</span>
                                    </button>
                                )}

                                {(currentUser.role === 'admin' || currentUser.role === 'donor') && (
                                    <button
                                        onClick={() => setActiveTab('requests')}
                                        className={`menu-item ${activeTab === 'requests' ? 'active' : ''}`}
                                    >
                                        <Icon name="list" size={20} color={activeTab === 'requests' ? 'white' : '#666'} />
                                        <span>Requests</span>
                                        {requests.filter(r => r.status === 'pending').length > 0 && (
                                            <span className="menu-badge">
                                                {requests.filter(r => r.status === 'pending').length}
                                            </span>
                                        )}
                                    </button>
                                )}

                                {(currentUser.role === 'admin' || currentUser.role === 'analyst') && (
                                    <button
                                        onClick={() => setActiveTab('analytics')}
                                        className={`menu-item ${activeTab === 'analytics' ? 'active' : ''}`}
                                    >
                                        <Icon name="barChart" size={20} color={activeTab === 'analytics' ? 'white' : '#666'} />
                                        <span>Analytics</span>
                                    </button>
                                )}

                                {currentUser.role === 'admin' && (
                                    <button
                                        onClick={() => setActiveTab('users')}
                                        className={`menu-item ${activeTab === 'users' ? 'active' : ''}`}
                                    >
                                        <Icon name="users" size={20} color={activeTab === 'users' ? 'white' : '#666'} />
                                        <span>Users</span>
                                    </button>
                                )}
                            </div>

                            <div className="sidebar-footer">
                                <div className="impact-summary">
                                    <p className="impact-summary-title">Your Impact</p>
                                    <div className="impact-summary-item">
                                        <Icon name="trendingDown" size={16} color="#4ade80" />
                                        <span>{analytics.foodSaved.toFixed(0)} kg saved</span>
                                    </div>
                                    <div className="impact-summary-item">
                                        <Icon name="heart" size={16} color="#f5576c" />
                                        <span>{analytics.donationsCompleted} donations</span>
                                    </div>
                                </div>
                            </div>
                        </aside>

                        <main className="main">
                            {activeTab === 'dashboard' && (
                                <div>
                                    <div className="welcome-section">
                                        <div>
                                            <h2 className="welcome-title">Welcome back, {currentUser.name}!</h2>
                                            <p className="welcome-subtitle">
                                                {currentUser.role === 'admin' && 'Manage platform operations and oversee all activities'}
                                                {currentUser.role === 'donor' && 'Track your donations and make a difference'}
                                                {currentUser.role === 'recipient' && 'Find available food donations for your organization'}
                                                {currentUser.role === 'analyst' && 'Analyze food waste trends and generate insights'}
                                            </p>
                                        </div>
                                        <div className="role-badge">
                                            <Icon 
                                                name={
                                                    currentUser.role === 'admin' ? 'settings' :
                                                    currentUser.role === 'donor' ? 'package' :
                                                    currentUser.role === 'recipient' ? 'building' :
                                                    'barChart'
                                                } 
                                                size={24} 
                                                color="white" 
                                            />
                                            <span>{currentUser.role.toUpperCase()}</span>
                                        </div>
                                    </div>

                                    <div className="stats-grid">
                                        <div className="stat-card stat-card-blue">
                                            <div className="stat-icon">
                                                <Icon name="package" size={32} color="#667eea" />
                                            </div>
                                            <div>
                                                <p className="stat-label">Total Donations</p>
                                                <p className="stat-value">{analytics.totalDonations}</p>
                                                <p className="stat-change">+12% from last month</p>
                                            </div>
                                        </div>
                                        <div className="stat-card stat-card-green">
                                            <div className="stat-icon">
                                                <Icon name="scale" size={32} color="#4ade80" />
                                            </div>
                                            <div>
                                                <p className="stat-label">Food Saved</p>
                                                <p className="stat-value">{analytics.foodSaved.toFixed(0)} kg</p>
                                                <p className="stat-change">+8% from last month</p>
                                            </div>
                                        </div>
                                        <div className="stat-card stat-card-yellow">
                                            <div className="stat-icon">
                                                <Icon name="award" size={32} color="#fbbf24" />
                                            </div>
                                            <div>
                                                <p className="stat-label">Estimated Value</p>
                                                <p className="stat-value">${analytics.totalValue}</p>
                                                <p className="stat-change">+15% from last month</p>
                                            </div>
                                        </div>
                                        <div className="stat-card stat-card-purple">
                                            <div className="stat-icon">
                                                <Icon name="activity" size={32} color="#a78bfa" />
                                            </div>
                                            <div>
                                                <p className="stat-label">CO₂ Reduced</p>
                                                <p className="stat-value">{analytics.co2Reduced.toFixed(0)} kg</p>
                                                <p className="stat-change">Environmental impact</p>
                                            </div>
                                        </div>
                                    </div>

                                    {currentUser.role === 'donor' && (
                                        <div style={{ marginBottom: '30px' }}>
                                            <h3 className="section-title">Quick Actions</h3>
                                            <button onClick={() => setActiveTab('create-donation')} className="primary-btn">
                                                <Icon name="plus" size={20} color="white" />
                                                <span>Create New Donation</span>
                                            </button>
                                        </div>
                                    )}

                                    <div className="recent-activity">
                                        <h3 className="section-title">Recent Activity</h3>
                                        <div className="activity-list">
                                            {userDonations.slice(0, 5).map(donation => (
                                                <div key={donation.id} className="activity-item">
                                                    <div className="activity-icon">
                                                        <Icon name="utensils" size={20} color="#667eea" />
                                                    </div>
                                                    <div className="activity-content">
                                                        <p className="activity-title">{donation.foodType}</p>
                                                        <p className="activity-details">{donation.quantity} {donation.unit} • {donation.status}</p>
                                                    </div>
                                                    <div>
                                                        {donation.status === 'completed' && <Icon name="checkCircle" size={20} color="#4ade80" />}
                                                        {donation.status === 'available' && <Icon name="clock" size={20} color="#fbbf24" />}
                                                        {donation.status === 'reserved' && <Icon name="alertCircle" size={20} color="#667eea" />}
                                                        {donation.status === 'collected' && <Icon name="truck" size={20} color="#17a2b8" />}
                                                    </div>
                                                </div>
                                            ))}
                                        </div>
                                    </div>
                                </div>
                            )}

                            {activeTab === 'donations' && (
                                <div>
                                    <div className="page-header">
                                        <h2 className="page-title">
                                            {currentUser.role === 'donor' ? 'My Donations' : 'Available Donations'}
                                        </h2>
                                        {currentUser.role === 'donor' && (
                                            <button onClick={() => setActiveTab('create-donation')} className="primary-btn">
                                                <Icon name="plus" size={20} color="white" />
                                                <span>New Donation</span>
                                            </button>
                                        )}
                                    </div>

                                    <div className="filter-bar">
                                        <div className="search-box">
                                            <span className="search-icon">
                                                <Icon name="search" size={20} color="#667eea" />
                                            </span>
                                            <input type="text" placeholder="Search donations..." className="search-input" />
                                        </div>
                                        <button className="filter-btn">
                                            <Icon name="filter" size={20} color="#666" />
                                            <span>Filter</span>
                                        </button>
                                    </div>

                                    <div className="donations-grid">
                                        {(currentUser.role === 'recipient' 
                                            ? donations.filter(d => d.status === 'available')
                                            : userDonations
                                        ).map(donation => (
                                            <div key={donation.id} className="donation-card">
                                                <div className="donation-header">
                                                    <div className="donation-icon-container">
                                                        <Icon name="apple" size={32} color="#667eea" />
                                                    </div>
                                                    <span 
                                                        className="status-badge" 
                                                        style={{
                                                            backgroundColor: 
                                                                donation.status === 'completed' ? '#4ade80' :
                                                                donation.status === 'collected' ? '#17a2b8' :
                                                                donation.status === 'reserved' ? '#fbbf24' : '#667eea'
                                                        }}
                                                    >
                                                        {donation.status}
                                                    </span>
                                                </div>
                                                <h3 className="donation-title">{donation.foodType}</h3>
                                                <p className="donation-org">{donation.donorOrg}</p>
                                                <div className="donation-details">
                                                    <div className="donation-detail-item">
                                                        <Icon name="scale" size={16} color="#666" />
                                                        <span>{donation.quantity} {donation.unit}</span>
                                                    </div>
                                                    <div className="donation-detail-item">
                                                        <Icon name="calendar" size={16} color="#666" />
                                                        <span>Expires: {new Date(donation.expiryDate).toLocaleDateString()}</span>
                                                    </div>
                                                    <div className="donation-detail-item">
                                                        <Icon name="mapPin" size={16} color="#666" />
                                                        <span>{donation.location}</span>
                                                    </div>
                                                    <div className="donation-detail-item">
                                                        <Icon name="award" size={16} color="#666" />
                                                        <span>${donation.estimatedValue}</span>
                                                    </div>
                                                </div>
                                                <p className="donation-description">{donation.description}</p>
                                                <div className="donation-actions">
                                                    {currentUser.role === 'recipient' && donation.status === 'available' && (
                                                        <button onClick={() => handleRequestDonation(donation.id)} className="request-btn">
                                                            <Icon name="checkCircle" size={18} color="white" />
                                                            <span>Request</span>
                                                        </button>
                                                    )}
                                                    {currentUser.role === 'donor' && donation.donorId === currentUser.id && (
                                                        <>
                                                            {(donation.status === 'collected' || donation.status === 'reserved') && (
                                                                <button onClick={() => handleCompleteDonation(donation.id)} className="complete-btn">
                                                                    <Icon name="checkCircle" size={18} color="white" />
                                                                    <span>Mark Complete</span>
                                                                </button>
                                                            )}
                                                            {donation.status === 'available' && (
                                                                <button onClick={() => handleDeleteDonation(donation.id)} className="delete-btn">
                                                                    <Icon name="alertCircle" size={18} color="white" />
                                                                    <span>Delete</span>
                                                                </button>
                                                            )}
                                                        </>
                                                    )}
                                                    {currentUser.role === 'admin' && (
                                                        <button onClick={() => handleDeleteDonation(donation.id)} className="delete-btn">
                                                            <Icon name="alertCircle" size={18} color="white" />
                                                            <span>Remove</span>
                                                        </button>
                                                    )}
                                                </div>
                                                {donation.recipientName && (
                                                    <div className="donation-recipient">
                                                        <Icon name="building" size={16} color="#666" />
                                                        <span>Reserved by: {donation.recipientName}</span>
                                                    </div>
                                                )}
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            )}

                            {activeTab === 'create-donation' && currentUser.role === 'donor' && (
                                <div>
                                    <div className="page-header">
                                        <h2 className="page-title">Create New Donation</h2>
                                    </div>

                                    <div className="form-container">
                                        <div className="form-section">
                                            <label className="form-label">Food Type *</label>
                                            <input
                                                type="text"
                                                value={newDonation.foodType}
                                                onChange={(e) => setNewDonation({ ...newDonation, foodType: e.target.value })}
                                                placeholder="e.g., Fresh Vegetables, Prepared Meals"
                                                className="form-input"
                                            />
                                        </div>

                                        <div className="form-row">
                                            <div className="form-section">
                                                <label className="form-label">Quantity *</label>
                                                <input
                                                    type="number"
                                                    value={newDonation.quantity}
                                                    onChange={(e) => setNewDonation({ ...newDonation, quantity: e.target.value })}
                                                    placeholder="0"
                                                    className="form-input"
                                                />
                                            </div>
                                            <div className="form-section">
                                                <label className="form-label">Unit *</label>
                                                <select
                                                    value={newDonation.unit}
                                                    onChange={(e) => setNewDonation({ ...newDonation, unit: e.target.value })}
                                                    className="form-input form-select"
                                                >
                                                    <option value="kg">Kilograms (kg)</option>
                                                    <option value="portions">Portions</option>
                                                    <option value="boxes">Boxes</option>
                                                    <option value="bags">Bags</option>
                                                </select>
                                            </div>
                                        </div>

                                        <div className="form-section">
                                            <label className="form-label">Expiry Date *</label>
                                            <input
                                                type="date"
                                                value={newDonation.expiryDate}
                                                onChange={(e) => setNewDonation({ ...newDonation, expiryDate: e.target.value })}
                                                className="form-input"
                                                min={new Date().toISOString().split('T')[0]}
                                            />
                                        </div>

                                        <div className="form-section">
                                            <label className="form-label">Pickup Location</label>
                                            <input
                                                type="text"
                                                value={newDonation.location}
                                                onChange={(e) => setNewDonation({ ...newDonation, location: e.target.value })}
                                                placeholder={currentUser.address || "Enter pickup address"}
                                                className="form-input"
                                            />
                                        </div>

                                        <div className="form-section">
                                            <label className="form-label">Estimated Value ($)</label>
                                            <input
                                                type="number"
                                                value={newDonation.estimatedValue}
                                                onChange={(e) => setNewDonation({ ...newDonation, estimatedValue: e.target.value })}
                                                placeholder="0"
                                                className="form-input"
                                            />
                                        </div>

                                        <div className="form-section">
                                            <label className="form-label">Description</label>
                                            <textarea
                                                value={newDonation.description}
                                                onChange={(e) => setNewDonation({ ...newDonation, description: e.target.value })}
                                                placeholder="Add any additional details about the donation..."
                                                className="form-input form-textarea"
                                            />
                                        </div>

                                        <div className="form-actions">
                                            <button onClick={() => setActiveTab('donations')} className="cancel-btn">Cancel</button>
                                            <button onClick={handleCreateDonation} className="primary-btn">
                                                <Icon name="plus" size={20} color="white" />
                                                <span>Create Donation</span>
                                            </button>
                                        </div>
                                    </div>
                                </div>
                            )}
                        </main>
                    </div>
                </div>
            );
        };

        // Render the app
        ReactDOM.render(<FoodRescueHub />, document.getElementById('root'));
    </script>
</body>
</html>
