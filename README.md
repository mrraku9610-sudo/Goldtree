<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Facebook Monetization Workshop</title>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
    <style>
        /* ===== RESET & BASE ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --fb-blue: #1877f2;
            --fb-dark: #1b1f24;
            --fb-card: #242a30;
            --fb-border: #3a4048;
            --fb-text: #e4e6eb;
            --fb-text-muted: #b0b3b8;
            --fb-green: #31a24c;
            --fb-gold: #f7b731;
            --fb-purple: #7c3aed;
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
            --radius: 16px;
            --transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: #0e1217;
            color: var(--fb-text);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* ===== SCROLLBAR ===== */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: var(--fb-dark);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--fb-blue);
            border-radius: 10px;
        }

        /* ===== APP CONTAINER ===== */
        #app {
            width: 100%;
            max-width: 1200px;
            min-height: 100vh;
            padding: 20px;
            position: relative;
        }

        /* ===== LOGIN PAGE ===== */
        .login-page {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 80vh;
        }

        .login-card {
            background: var(--fb-card);
            border-radius: var(--radius);
            padding: 48px 40px;
            width: 100%;
            max-width: 420px;
            box-shadow: var(--shadow);
            border: 1px solid var(--fb-border);
            text-align: center;
        }

        .login-card .logo {
            font-size: 42px;
            font-weight: 800;
            color: var(--fb-blue);
            margin-bottom: 6px;
        }
        .login-card .logo span {
            color: var(--fb-text);
        }
        .login-card .subtitle {
            color: var(--fb-text-muted);
            font-size: 14px;
            margin-bottom: 28px;
        }

        .login-card .icon-wrap {
            font-size: 60px;
            color: var(--fb-blue);
            margin-bottom: 16px;
            display: block;
        }

        .login-card label {
            display: block;
            text-align: left;
            font-size: 14px;
            font-weight: 600;
            color: var(--fb-text-muted);
            margin-bottom: 6px;
        }

        .login-card input {
            width: 100%;
            padding: 14px 18px;
            background: #1e252b;
            border: 2px solid var(--fb-border);
            border-radius: 12px;
            color: var(--fb-text);
            font-size: 16px;
            transition: var(--transition);
            outline: none;
            margin-bottom: 18px;
        }
        .login-card input:focus {
            border-color: var(--fb-blue);
            box-shadow: 0 0 0 4px rgba(24, 119, 242, 0.15);
        }

        .login-card .btn-login {
            width: 100%;
            padding: 14px;
            background: var(--fb-blue);
            border: none;
            border-radius: 12px;
            color: #fff;
            font-size: 18px;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        .login-card .btn-login:hover {
            background: #1b6bd6;
            transform: scale(1.01);
        }
        .login-card .btn-login:active {
            transform: scale(0.97);
        }

        .login-card .demo-hint {
            margin-top: 18px;
            font-size: 13px;
            color: var(--fb-text-muted);
        }
        .login-card .demo-hint strong {
            color: var(--fb-blue);
            cursor: pointer;
        }

        /* ===== MAIN DASHBOARD ===== */
        .dashboard {
            display: none;
            animation: fadeUp 0.5s ease;
        }
        .dashboard.active {
            display: block;
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* -- HEADER -- */
        .dash-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 16px;
            padding: 16px 24px;
            background: var(--fb-card);
            border-radius: var(--radius);
            border: 1px solid var(--fb-border);
            margin-bottom: 24px;
        }

        .dash-header .brand {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .dash-header .brand h1 {
            font-size: 24px;
            font-weight: 800;
            color: var(--fb-blue);
        }
        .dash-header .brand h1 span {
            color: var(--fb-text);
        }
        .dash-header .brand i {
            font-size: 28px;
            color: var(--fb-blue);
        }

        .dash-header .user-info {
            display: flex;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .user-badge {
            display: flex;
            align-items: center;
            gap: 12px;
            background: #1e252b;
            padding: 8px 16px 8px 12px;
            border-radius: 40px;
            border: 1px solid var(--fb-border);
        }
        .user-badge .avatar {
            width: 38px;
            height: 38px;
            border-radius: 50%;
            background: var(--fb-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 16px;
            color: #fff;
            flex-shrink: 0;
        }
        .user-badge .name {
            font-weight: 600;
            font-size: 14px;
        }
        .user-badge .id {
            font-size: 12px;
            color: var(--fb-text-muted);
        }

        .coin-display {
            display: flex;
            align-items: center;
            gap: 8px;
            background: #1e252b;
            padding: 8px 18px;
            border-radius: 40px;
            border: 1px solid var(--fb-gold);
            font-weight: 700;
            font-size: 18px;
            color: var(--fb-gold);
        }
        .coin-display i {
            font-size: 20px;
        }

        .btn-logout {
            background: transparent;
            border: 1px solid var(--fb-border);
            color: var(--fb-text-muted);
            padding: 8px 16px;
            border-radius: 40px;
            cursor: pointer;
            transition: var(--transition);
            font-size: 14px;
        }
        .btn-logout:hover {
            background: #ff4d4d20;
            border-color: #ff4d4d;
            color: #ff6b6b;
        }

        /* -- TABS -- */
        .tabs {
            display: flex;
            gap: 6px;
            background: var(--fb-card);
            padding: 6px;
            border-radius: var(--radius);
            border: 1px solid var(--fb-border);
            margin-bottom: 24px;
            flex-wrap: wrap;
        }
        .tabs .tab {
            flex: 1;
            min-width: 100px;
            padding: 12px 20px;
            text-align: center;
            border-radius: 12px;
            cursor: pointer;
            font-weight: 600;
            color: var(--fb-text-muted);
            transition: var(--transition);
            background: transparent;
            border: none;
            font-size: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .tabs .tab:hover {
            background: #2a323a;
            color: var(--fb-text);
        }
        .tabs .tab.active {
            background: var(--fb-blue);
            color: #fff;
            box-shadow: 0 4px 16px rgba(24, 119, 242, 0.3);
        }
        .tabs .tab i {
            font-size: 16px;
        }

        /* -- TAB CONTENT -- */
        .tab-content {
            display: none;
            animation: fadeUp 0.4s ease;
        }
        .tab-content.active {
            display: block;
        }

        /* -- CARDS GRID -- */
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 18px;
            margin-top: 16px;
        }

        .member-card {
            background: var(--fb-card);
            border-radius: var(--radius);
            padding: 20px;
            border: 1px solid var(--fb-border);
            transition: var(--transition);
            position: relative;
        }
        .member-card:hover {
            border-color: var(--fb-blue);
            transform: translateY(-4px);
            box-shadow: var(--shadow);
        }

        .member-card .mc-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 12px;
        }
        .member-card .mc-avatar {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: var(--fb-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 20px;
            color: #fff;
        }
        .member-card .mc-coins {
            background: #1e252b;
            padding: 4px 14px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 600;
            color: var(--fb-gold);
            border: 1px solid #3a4048;
        }
        .member-card .mc-name {
            font-weight: 700;
            font-size: 17px;
            margin-bottom: 2px;
        }
        .member-card .mc-id {
            font-size: 13px;
            color: var(--fb-text-muted);
            margin-bottom: 12px;
        }

        .member-card .mc-video {
            background: #1e252b;
            border-radius: 10px;
            padding: 12px 14px;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 12px;
            border: 1px solid transparent;
            transition: var(--transition);
            word-break: break-all;
        }
        .member-card .mc-video i {
            color: var(--fb-blue);
            font-size: 18px;
            flex-shrink: 0;
        }
        .member-card .mc-video .url {
            font-size: 13px;
            color: var(--fb-text-muted);
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }
        .member-card .mc-video .url a {
            color: var(--fb-blue);
            text-decoration: none;
        }
        .member-card .mc-video .url a:hover {
            text-decoration: underline;
        }

        .member-card .mc-actions {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-watch {
            flex: 1;
            padding: 10px 16px;
            background: var(--fb-green);
            border: none;
            border-radius: 10px;
            color: #fff;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            font-size: 14px;
        }
        .btn-watch:hover {
            background: #2b8d44;
            transform: scale(1.02);
        }
        .btn-watch:active {
            transform: scale(0.95);
        }
        .btn-watch:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .btn-watch-small {
            padding: 8px 14px;
            background: var(--fb-blue);
            border: none;
            border-radius: 8px;
            color: #fff;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            font-size: 13px;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .btn-watch-small:hover {
            background: #1b6bd6;
        }

        /* -- CAMPAIGN SECTION -- */
        .campaign-form {
            background: var(--fb-card);
            border-radius: var(--radius);
            padding: 24px;
            border: 1px solid var(--fb-border);
            margin-bottom: 24px;
        }
        .campaign-form h3 {
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 20px;
        }
        .campaign-form h3 i {
            color: var(--fb-purple);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
        }
        @media (max-width: 600px) {
            .form-row {
                grid-template-columns: 1fr;
            }
        }

        .campaign-form input,
        .campaign-form textarea,
        .campaign-form select {
            width: 100%;
            padding: 12px 16px;
            background: #1e252b;
            border: 2px solid var(--fb-border);
            border-radius: 10px;
            color: var(--fb-text);
            font-size: 14px;
            transition: var(--transition);
            outline: none;
        }
        .campaign-form input:focus,
        .campaign-form textarea:focus,
        .campaign-form select:focus {
            border-color: var(--fb-purple);
            box-shadow: 0 0 0 4px rgba(124, 58, 237, 0.15);
        }
        .campaign-form textarea {
            resize: vertical;
            min-height: 70px;
        }
        .campaign-form select option {
            background: #1e252b;
        }

        .btn-create {
            padding: 12px 28px;
            background: var(--fb-purple);
            border: none;
            border-radius: 10px;
            color: #fff;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            font-size: 16px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            margin-top: 10px;
        }
        .btn-create:hover {
            background: #6d2de8;
            transform: scale(1.02);
        }
        .btn-create:active {
            transform: scale(0.96);
        }

        .campaign-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 18px;
            margin-top: 16px;
        }

        .campaign-card {
            background: var(--fb-card);
            border-radius: var(--radius);
            padding: 20px;
            border: 1px solid var(--fb-border);
            transition: var(--transition);
        }
        .campaign-card:hover {
            border-color: var(--fb-purple);
            transform: translateY(-3px);
        }

        .campaign-card .cc-title {
            font-weight: 700;
            font-size: 18px;
            margin-bottom: 6px;
        }
        .campaign-card .cc-desc {
            font-size: 14px;
            color: var(--fb-text-muted);
            margin-bottom: 12px;
        }
        .campaign-card .cc-meta {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            color: var(--fb-text-muted);
            flex-wrap: wrap;
            gap: 6px;
        }
        .campaign-card .cc-status {
            padding: 4px 14px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 12px;
            text-transform: uppercase;
        }
        .campaign-card .cc-status.active {
            background: var(--fb-green);
            color: #fff;
        }
        .campaign-card .cc-status.completed {
            background: #3a4048;
            color: var(--fb-text-muted);
        }
        .campaign-card .cc-status.pending {
            background: #f7b73130;
            color: var(--fb-gold);
        }

        /* -- LEADERBOARD -- */
        .leaderboard {
            background: var(--fb-card);
            border-radius: var(--radius);
            border: 1px solid var(--fb-border);
            overflow: hidden;
        }
        .leaderboard .lb-header {
            display: grid;
            grid-template-columns: 60px 1fr 120px 100px;
            padding: 16px 24px;
            background: #1e252b;
            font-weight: 700;
            font-size: 14px;
            color: var(--fb-text-muted);
            border-bottom: 1px solid var(--fb-border);
        }
        .leaderboard .lb-row {
            display: grid;
            grid-template-columns: 60px 1fr 120px 100px;
            padding: 14px 24px;
            align-items: center;
            border-bottom: 1px solid var(--fb-border);
            transition: var(--transition);
        }
        .leaderboard .lb-row:hover {
            background: #1e252b;
        }
        .leaderboard .lb-row:last-child {
            border-bottom: none;
        }
        .leaderboard .lb-rank {
            font-weight: 700;
            font-size: 18px;
            color: var(--fb-text-muted);
        }
        .leaderboard .lb-rank.gold {
            color: var(--fb-gold);
        }
        .leaderboard .lb-rank.silver {
            color: #c0c0c0;
        }
        .leaderboard .lb-rank.bronze {
            color: #cd7f32;
        }
        .leaderboard .lb-name {
            font-weight: 600;
        }
        .leaderboard .lb-coins {
            font-weight: 700;
            color: var(--fb-gold);
        }
        .leaderboard .lb-id {
            font-size: 13px;
            color: var(--fb-text-muted);
        }

        /* -- EMPTY STATE -- */
        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: var(--fb-text-muted);
        }
        .empty-state i {
            font-size: 48px;
            margin-bottom: 12px;
            opacity: 0.4;
        }
        .empty-state h4 {
            font-size: 18px;
            color: var(--fb-text);
            margin-bottom: 6px;
        }

        /* -- TOAST -- */
        .toast {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--fb-card);
            border: 1px solid var(--fb-border);
            border-radius: 12px;
            padding: 16px 24px;
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            gap: 14px;
            transform: translateY(120px);
            opacity: 0;
            transition: 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            z-index: 999;
            max-width: 400px;
        }
        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }
        .toast .t-icon {
            font-size: 28px;
        }
        .toast .t-icon.success {
            color: var(--fb-green);
        }
        .toast .t-icon.error {
            color: #ff6b6b;
        }
        .toast .t-icon.info {
            color: var(--fb-blue);
        }
        .toast .t-icon.coin {
            color: var(--fb-gold);
        }
        .toast .t-msg {
            font-size: 15px;
        }
        .toast .t-msg strong {
            color: var(--fb-gold);
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 768px) {
            .dash-header {
                flex-direction: column;
                align-items: stretch;
                text-align: center;
            }
            .dash-header .user-info {
                justify-content: center;
            }
            .tabs .tab {
                min-width: 70px;
                font-size: 13px;
                padding: 10px 12px;
            }
            .tabs .tab span {
                display: none;
            }
            .leaderboard .lb-header,
            .leaderboard .lb-row {
                grid-template-columns: 40px 1fr 80px 70px;
                padding: 12px 16px;
                font-size: 13px;
            }
            .login-card {
                padding: 32px 20px;
            }
            .card-grid {
                grid-template-columns: 1fr;
            }
            .campaign-list {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 480px) {
            .dash-header .brand h1 {
                font-size: 18px;
            }
            .user-badge .name {
                font-size: 12px;
            }
            .coin-display {
                font-size: 15px;
                padding: 6px 14px;
            }
            .btn-watch {
                font-size: 12px;
                padding: 8px 12px;
            }
        }

        /* ===== UTILITY ===== */
        .text-center {
            text-align: center;
        }
        .mt-8 {
            margin-top: 8px;
        }
        .mt-16 {
            margin-top: 16px;
        }
        .gap-8 {
            gap: 8px;
        }
        .flex {
            display: flex;
        }
        .flex-center {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>

    <div id="app">
        <!-- ===== LOGIN PAGE ===== -->
        <div id="loginPage" class="login-page">
            <div class="login-card">
                <span class="icon-wrap"><i class="fab fa-facebook"></i></span>
                <div class="logo">Workshop<span>Hub</span></div>
                <p class="subtitle">Monetization · Watch · Earn</p>

                <label for="fbIdInput"><i class="fas fa-id-badge"></i> Facebook ID</label>
                <input type="text" id="fbIdInput" placeholder="e.g. 1000123456789 or john.doe" />

                <label for="fbNameInput"><i class="fas fa-user"></i> Display Name</label>
                <input type="text" id="fbNameInput" placeholder="Your full name" />

                <button class="btn-login" id="loginBtn">
                    <i class="fab fa-facebook"></i> Log in with Facebook
                </button>

                <p class="demo-hint">
                    <i class="fas fa-info-circle"></i> Demo: use any ID &amp; name, or click
                    <strong id="demoFillBtn">fill demo</strong>
                </p>
            </div>
        </div>

        <!-- ===== DASHBOARD ===== -->
        <div id="dashboard" class="dashboard">

            <!-- HEADER -->
            <header class="dash-header">
                <div class="brand">
                    <i class="fab fa-facebook"></i>
                    <h1>Workshop<span>Hub</span></h1>
                </div>
                <div class="user-info">
                    <div class="user-badge">
                        <div class="avatar" id="dashAvatar">J</div>
                        <div>
                            <div class="name" id="dashName">John Doe</div>
                            <div class="id" id="dashId">ID: 12345</div>
                        </div>
                    </div>
                    <div class="coin-display">
                        <i class="fas fa-coins"></i>
                        <span id="dashCoins">0</span>
                    </div>
                    <button class="btn-logout" id="logoutBtn">
                        <i class="fas fa-sign-out-alt"></i>
                    </button>
                </div>
            </header>

            <!-- TABS -->
            <div class="tabs" id="tabNav">
                <button class="tab active" data-tab="members">
                    <i class="fas fa-users"></i> <span>Members</span>
                </button>
                <button class="tab" data-tab="campaigns">
                    <i class="fas fa-bullhorn"></i> <span>Campaigns</span>
                </button>
                <button class="tab" data-tab="leaderboard">
                    <i class="fas fa-trophy"></i> <span>Leaderboard</span>
                </button>
            </div>

            <!-- TAB: MEMBERS -->
            <div class="tab-content active" id="tabMembers">
                <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px; margin-bottom:8px;">
                    <h2 style="font-size:22px;"><i class="fas fa-users" style="color:var(--fb-blue);"></i> Community Members</h2>
                    <span style="color:var(--fb-text-muted); font-size:14px;">
                        <i class="fas fa-info-circle"></i> Watch videos &amp; earn <strong style="color:var(--fb-gold);">+5 coins</strong> each
                    </span>
                </div>
                <div class="card-grid" id="memberList"></div>
            </div>

            <!-- TAB: CAMPAIGNS -->
            <div class="tab-content" id="tabCampaigns">
                <h2 style="font-size:22px; margin-bottom:16px;">
                    <i class="fas fa-bullhorn" style="color:var(--fb-purple);"></i> Campaigns
                </h2>

                <!-- Create Campaign -->
                <div class="campaign-form">
                    <h3><i class="fas fa-plus-circle"></i> Start a New Campaign</h3>
                    <div class="form-row">
                        <input type="text" id="campTitle" placeholder="Campaign title..." />
                        <input type="text" id="campVideo" placeholder="Video URL (Facebook watch link)" />
                    </div>
                    <textarea id="campDesc" placeholder="Describe your campaign..."></textarea>
                    <button class="btn-create" id="createCampBtn">
                        <i class="fas fa-rocket"></i> Launch Campaign
                    </button>
                </div>

                <div class="campaign-list" id="campaignList"></div>
            </div>

            <!-- TAB: LEADERBOARD -->
            <div class="tab-content" id="tabLeaderboard">
                <h2 style="font-size:22px; margin-bottom:16px;">
                    <i class="fas fa-trophy" style="color:var(--fb-gold);"></i> Leaderboard
                </h2>
                <div class="leaderboard" id="leaderboardContainer">
                    <div class="lb-header">
                        <span>#</span>
                        <span>Member</span>
                        <span>Coins</span>
                        <span>ID</span>
                    </div>
                    <div id="leaderboardBody"></div>
                </div>
            </div>

        </div>
    </div>

    <!-- ===== TOAST ===== -->
    <div class="toast" id="toast">
        <span class="t-icon" id="toastIcon"><i class="fas fa-check-circle"></i></span>
        <span class="t-msg" id="toastMsg">Success!</span>
    </div>

    <script>
        // ============================================================
        //  DATA LAYER
        // ============================================================
        const STORAGE_KEY = 'fb_workshop_data';

        function getDefaultData() {
            return {
                members: [
                    { id: '1000123456789', name: 'Alex Rivera', coins: 120, video: 'https://www.facebook.com/watch/?v=123456789' },
                    { id: '1000987654321', name: 'Jamie Chen', coins: 85, video: 'https://www.facebook.com/watch/?v=987654321' },
                    { id: '1000567890123', name: 'Taylor Smith', coins: 210, video: 'https://www.facebook.com/watch/?v=456789012' },
                    { id: '1000345678901', name: 'Morgan Lee', coins: 45, video: 'https://www.facebook.com/watch/?v=345678901' },
                    { id: '1000789012345', name: 'Jordan Patel', coins: 160, video: 'https://www.facebook.com/watch/?v=789012345' },
                ],
                campaigns: [
                    { id: 1, title: 'Summer Boost', description: 'Watch 10 videos this week!', video: 'https://www.facebook.com/watch/?v=111111', status: 'active' },
                    { id: 2, title: 'New Member Drive', description: 'Welcome new creators with a watch party.', video: 'https://www.facebook.com/watch/?v=222222', status: 'pending' },
                ],
                watchedLog: [], // { viewerId, targetId, timestamp }
                coinLog: [], // { userId, amount, reason, timestamp }
                currentUser: null,
                nextCampaignId: 3,
            };
        }

        function loadData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const data = JSON.parse(raw);
                    // ensure all fields exist
                    const def = getDefaultData();
                    for (const key in def) {
                        if (!(key in data)) data[key] = def[key];
                    }
                    // ensure each member has a video
                    data.members.forEach(m => {
                        if (!m.video) m.video = 'https://www.facebook.com/watch/?v=' + Math.floor(Math.random() * 999999999);
                    });
                    return data;
                }
            } catch (_) { /* ignore */ }
            return getDefaultData();
        }

        function saveData(data) {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
        }

        function getMemberById(data, id) {
            return data.members.find(m => m.id === id);
        }

        function getMemberIndex(data, id) {
            return data.members.findIndex(m => m.id === id);
        }

        function generateId() {
            return 'fb_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6);
        }

        // ============================================================
        //  APP STATE
        // ============================================================
        let appData = loadData();
        let currentUser = appData.currentUser || null;

        // ============================================================
        //  DOM REFS
        // ============================================================
        const $ = (sel) => document.querySelector(sel);
        const $$ = (sel) => document.querySelectorAll(sel);

        const loginPage = $('#loginPage');
        const dashboard = $('#dashboard');
        const fbIdInput = $('#fbIdInput');
        const fbNameInput = $('#fbNameInput');
        const loginBtn = $('#loginBtn');
        const demoFillBtn = $('#demoFillBtn');
        const logoutBtn = $('#logoutBtn');

        const dashAvatar = $('#dashAvatar');
        const dashName = $('#dashName');
        const dashId = $('#dashId');
        const dashCoins = $('#dashCoins');

        const memberList = $('#memberList');
        const campaignList = $('#campaignList');
        const leaderboardBody = $('#leaderboardBody');

        const campTitle = $('#campTitle');
        const campVideo = $('#campVideo');
        const campDesc = $('#campDesc');
        const createCampBtn = $('#createCampBtn');

        const toast = $('#toast');
        const toastIcon = $('#toastIcon');
        const toastMsg = $('#toastMsg');
        let toastTimer = null;

        // ============================================================
        //  TOAST
        // ============================================================
        function showToast(message, type = 'success') {
            const icons = {
                success: '<i class="fas fa-check-circle"></i>',
                error: '<i class="fas fa-exclamation-circle"></i>',
                info: '<i class="fas fa-info-circle"></i>',
                coin: '<i class="fas fa-coins"></i>',
            };
            toastIcon.className = 't-icon ' + type;
            toastIcon.innerHTML = icons[type] || icons.info;
            toastMsg.innerHTML = message;
            toast.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.remove('show'), 4000);
        }

        // ============================================================
        //  RENDER FUNCTIONS
        // ============================================================
        function renderMembers() {
            if (!memberList) return;
            const me = currentUser;
            const others = appData.members.filter(m => m.id !== me?.id);

            if (others.length === 0) {
                memberList.innerHTML = `
                    <div class="empty-state" style="grid-column:1/-1;">
                        <i class="fas fa-users"></i>
                        <h4>No other members yet</h4>
                        <p>Invite friends to join the workshop!</p>
                    </div>
                `;
                return;
            }

            memberList.innerHTML = others.map(m => {
                const watched = appData.watchedLog.some(
                    log => log.viewerId === me?.id && log.targetId === m.id
                );
                return `
                    <div class="member-card">
                        <div class="mc-top">
                            <div class="mc-avatar">${m.name.charAt(0).toUpperCase()}</div>
                            <div class="mc-coins"><i class="fas fa-coins"></i> ${m.coins || 0}</div>
                        </div>
                        <div class="mc-name">${m.name}</div>
                        <div class="mc-id"><i class="fas fa-id-badge"></i> ${m.id}</div>
                        <div class="mc-video">
                            <i class="fas fa-play-circle"></i>
                            <span class="url">
                                <a href="${m.video}" target="_blank" rel="noopener">${m.video}</a>
                            </span>
                        </div>
                        <div class="mc-actions">
                            <button class="btn-watch" data-target="${m.id}" ${watched ? 'disabled' : ''}>
                                <i class="fas fa-eye"></i> ${watched ? '✓ Watched' : 'Watch & Earn +5'}
                            </button>
                            <button class="btn-watch-small" onclick="window.open('${m.video}', '_blank')">
                                <i class="fas fa-external-link-alt"></i> Open
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            // Attach watch events
            memberList.querySelectorAll('.btn-watch').forEach(btn => {
                btn.addEventListener('click', function(e) {
                    const targetId = this.dataset.target;
                    handleWatch(targetId);
                });
            });
        }

        function renderCampaigns() {
            if (!campaignList) return;
            const camps = appData.campaigns || [];
            if (camps.length === 0) {
                campaignList.innerHTML = `
                    <div class="empty-state" style="grid-column:1/-1;">
                        <i class="fas fa-bullhorn"></i>
                        <h4>No campaigns yet</h4>
                        <p>Start your first campaign above!</p>
                    </div>
                `;
                return;
            }
            campaignList.innerHTML = camps.map(c => {
                const statusClass = c.status === 'active' ? 'active' : c.status === 'completed' ? 'completed' :
                'pending';
                return `
                    <div class="campaign-card">
                        <div class="cc-title">${c.title}</div>
                        <div class="cc-desc">${c.description || 'No description'}</div>
                        <div class="cc-meta">
                            <span><i class="fas fa-link"></i> <a href="${c.video}" target="_blank" style="color:var(--fb-blue);">Watch</a></span>
                            <span class="cc-status ${statusClass}">${c.status}</span>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function renderLeaderboard() {
            if (!leaderboardBody) return;
            const sorted = [...appData.members].sort((a, b) => (b.coins || 0) - (a.coins || 0));

            if (sorted.length === 0) {
                leaderboardBody.innerHTML = `
                    <div class="empty-state">
                        <i class="fas fa-trophy"></i>
                        <h4>No members yet</h4>
                    </div>
                `;
                return;
            }

            const top3 = sorted.slice(0, 3);
            leaderboardBody.innerHTML = sorted.map((m, i) => {
                let rankClass = '';
                if (i === 0) rankClass = 'gold';
                else if (i === 1) rankClass = 'silver';
                else if (i === 2) rankClass = 'bronze';
                const isMe = currentUser && m.id === currentUser.id;
                return `
                    <div class="lb-row" style="${isMe ? 'background: #1877f220; border-color: var(--fb-blue);' : ''}">
                        <span class="lb-rank ${rankClass}">${i + 1}</span>
                        <span class="lb-name">${m.name} ${isMe ? '⭐' : ''}</span>
                        <span class="lb-coins"><i class="fas fa-coins"></i> ${m.coins || 0}</span>
                        <span class="lb-id">${m.id}</span>
                    </div>
                `;
            }).join('');
        }

        function renderAll() {
            renderMembers();
            renderCampaigns();
            renderLeaderboard();
            updateUserBadge();
        }

        function updateUserBadge() {
            if (!currentUser) return;
            const m = getMemberById(appData, currentUser.id);
            if (!m) return;
            dashAvatar.textContent = m.name.charAt(0).toUpperCase();
            dashName.textContent = m.name;
            dashId.textContent = 'ID: ' + m.id;
            dashCoins.textContent = m.coins || 0;
        }

        // ============================================================
        //  WATCH LOGIC
        // ============================================================
        function handleWatch(targetId) {
            if (!currentUser) {
                showToast('Please log in first.', 'error');
                return;
            }
            const me = currentUser;
            if (me.id === targetId) {
                showToast('You cannot watch your own video!', 'error');
                return;
            }

            // Check if already watched
            const already = appData.watchedLog.some(
                log => log.viewerId === me.id && log.targetId === targetId
            );
            if (already) {
                showToast('You already watched this video!', 'info');
                return;
            }

            const target = getMemberById(appData, targetId);
            if (!target) {
                showToast('Member not found.', 'error');
                return;
            }

            // Open video in new tab
            window.open(target.video, '_blank');

            // Award coins to viewer
            const viewer = getMemberById(appData, me.id);
            if (viewer) {
                viewer.coins = (viewer.coins || 0) + 5;
                appData.watchedLog.push({
                    viewerId: me.id,
                    targetId: targetId,
                    timestamp: new Date().toISOString()
                });
                appData.coinLog.push({
                    userId: me.id,
                    amount: 5,
                    reason: `Watched ${target.name}'s video`,
                    timestamp: new Date().toISOString()
                });
                saveData(appData);
                updateUserBadge();
                renderAll();
                showToast(`🎉 You earned <strong>+5 coins</strong> watching ${target.name}'s video!`, 'coin');
            } else {
                showToast('Error updating coins.', 'error');
            }
        }

        // ============================================================
        //  CAMPAIGN LOGIC
        // ============================================================
        function createCampaign() {
            if (!currentUser) {
                showToast('Please log in first.', 'error');
                return;
            }
            const title = campTitle.value.trim();
            const video = campVideo.value.trim();
            const desc = campDesc.value.trim();

            if (!title || !video) {
                showToast('Please fill in title and video URL.', 'error');
                return;
            }
            if (!video.includes('facebook.com') && !video.includes('fb.watch')) {
                showToast('Please enter a valid Facebook video URL.', 'error');
                return;
            }

            appData.campaigns.push({
                id: appData.nextCampaignId++,
                title,
                video,
                description: desc || 'No description',
                status: 'active',
                createdBy: currentUser.id,
                createdAt: new Date().toISOString(),
            });
            saveData(appData);
            renderCampaigns();
            campTitle.value = '';
            campVideo.value = '';
            campDesc.value = '';
            showToast('🚀 Campaign launched successfully!', 'success');
        }

        // ============================================================
        //  AUTH
        // ============================================================
        function login(fbId, fbName) {
            const id = fbId.trim();
            const name = fbName.trim() || 'User';

            if (!id) {
                showToast('Please enter a Facebook ID.', 'error');
                return;
            }

            // Check if member exists, if not create
            let member = getMemberById(appData, id);
            if (!member) {
                member = {
                    id: id,
                    name: name,
                    coins: 0,
                    video: 'https://www.facebook.com/watch/?v=' + Math.floor(Math.random() * 999999999),
                };
                appData.members.push(member);
                saveData(appData);
            } else {
                // Update name if changed
                member.name = name;
                saveData(appData);
            }

            currentUser = member;
            appData.currentUser = currentUser;
            saveData(appData);

            // Show dashboard
            loginPage.style.display = 'none';
            dashboard.classList.add('active');
            renderAll();
            showToast(`Welcome back, ${member.name}! 👋`, 'success');
        }

        function logout() {
            currentUser = null;
            appData.currentUser = null;
            saveData(appData);
            dashboard.classList.remove('active');
            loginPage.style.display = 'flex';
            fbIdInput.value = '';
            fbNameInput.value = '';
            showToast('Logged out.', 'info');
        }

        // ============================================================
        //  TAB SWITCHING
        // ============================================================
        function switchTab(tabId) {
            $$('.tab').forEach(t => t.classList.toggle('active', t.dataset.tab === tabId));
            $$('.tab-content').forEach(tc => tc.classList.toggle('active', tc.id === 'tab' + tabId.charAt(0).toUpperCase() +
                tabId.slice(1)));
            // Re-render leaderboard when switching to it
            if (tabId === 'leaderboard') renderLeaderboard();
            if (tabId === 'campaigns') renderCampaigns();
            if (tabId === 'members') renderMembers();
        }

        // ============================================================
        //  DEMO FILL
        // ============================================================
        function fillDemo() {
            const demoIds = ['1000123456789', '1000987654321', '1000567890123'];
            const demoNames = ['Alex Rivera', 'Jamie Chen', 'Taylor Smith'];
            const randomIdx = Math.floor(Math.random() * demoIds.length);
            fbIdInput.value = demoIds[randomIdx];
            fbNameInput.value = demoNames[randomIdx];
            showToast('Demo credentials filled! Click login.', 'info');
        }

        // ============================================================
        //  EVENT BINDING
        // ============================================================
        loginBtn.addEventListener('click', () => {
            login(fbIdInput.value, fbNameInput.value);
        });

        fbIdInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') login(fbIdInput.value, fbNameInput.value);
        });
        fbNameInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') login(fbIdInput.value, fbNameInput.value);
        });

        demoFillBtn.addEventListener('click', fillDemo);

        logoutBtn.addEventListener('click', logout);

        // Tab switching
        $$('.tab').forEach(tab => {
            tab.addEventListener('click', () => {
                switchTab(tab.dataset.tab);
            });
        });

        // Create campaign
        createCampBtn.addEventListener('click', createCampaign);

        // ============================================================
        //  INIT
        // ============================================================
        function init() {
            // If user is already logged in (from storage)
            if (appData.currentUser) {
                const stored = appData.currentUser;
                const member = getMemberById(appData, stored.id);
                if (member) {
                    currentUser = member;
                    appData.currentUser = currentUser;
                    saveData(appData);
                    loginPage.style.display = 'none';
                    dashboard.classList.add('active');
                    renderAll();
                    return;
                }
            }
            // Show login
            loginPage.style.display = 'flex';
            dashboard.classList.remove('active');
        }

        init();

        // ============================================================
        //  EXTRA: Auto-refresh leaderboard when tab is shown
        // ============================================================
        // Also re-render members after watch via mutation observer not needed

        console.log('🚀 Facebook Monetization Workshop loaded!');
        console.log('📊 Data:', appData);
        console.log('👤 Current user:', currentUser);

        // ============================================================
        //  KEYBOARD SHORTCUT: Escape to logout (dev)
        // ============================================================
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape' && dashboard.classList.contains('active')) {
                if (confirm('Log out?')) logout();
            }
        });
    </script>

</body>
</html>
