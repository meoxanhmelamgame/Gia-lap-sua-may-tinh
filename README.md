Xin chào mọi người đến với dự án trò chơi của mình, mình là một thằng dev đ biết lập trình game
Trò chơi đây đc tạo bởi AI nên nó có một số sai xót nên anh em hãy để lại comment bên dưới nhé
Ủng hộ dự án mình qua đường link kênh tiktok này nhé
tiktok.com/@trungkhoitiktok



Hello everyone, and welcome to my game project—from a developer who actually has no idea how to program games!
Since this game was created using AI, there might be a few glitches or errors, so please feel free to leave your comments below.
If you’d like to support the project, you can check out my TikTok channel here:
tiktok.com/@trungkhoitiktok



Code game:
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Tiệm sửa máy tính - Lắp Ráp, Sửa Chữa & Chống Trộm Ngày Đêm</title>
  <style>
    :root {
      --bg-dark: #070d19;
      --panel-bg: #10192c;
      --panel-elevated: #17233b;
      --border-subtle: rgba(148, 163, 184, 0.22);
      --accent-cyan: #06b6d4;
      --accent-blue: #3b82f6;
      --accent-purple: #8b5cf6;
      --accent-green: #10b981;
      --accent-amber: #f59e0b;
      --accent-red: #ef4444;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --rgb-color: #06b6d4;
    }

    body.day-mode {
      --bg-dark: #dbeafe;
      --panel-bg: #f8fafc;
      --panel-elevated: #e2e8f0;
      --border-subtle: rgba(15, 23, 42, 0.16);
      --text-main: #0f172a;
      --text-muted: #475569;
      background: radial-gradient(circle at 20% 5%, #bae6fd 0%, #e0f2fe 82%);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: "Segoe UI", system-ui, -apple-system, Roboto, sans-serif;
      background: radial-gradient(circle at 20% 5%, #132240 0%, var(--bg-dark) 82%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
      transition: background 0.4s ease, color 0.3s ease;
    }

    /* Cảnh báo khẩn cấp khi có Trộm đột nhập (chỉ vào buổi tối, không giới hạn số lần gọi cảnh sát) */
    .thief-banner {
      position: fixed;
      top: 66px;
      left: 50%;
      transform: translateX(-50%);
      width: min(94vw, 680px);
      background: linear-gradient(135deg, #7f1d1d 0%, #b91c1c 100%);
      border: 2px solid #fca5a5;
      color: #fff;
      border-radius: 16px;
      padding: 12px 16px;
      box-shadow: 0 18px 45px rgba(185, 28, 28, 0.78);
      z-index: 90;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      animation: popIn 0.2s ease;
    }

    .thief-banner.active {
      display: flex;
    }

    .police-btn {
      background: #facc15;
      color: #1e1b4b;
      border: 2px solid #fff;
      border-radius: 11px;
      padding: 9px 14px;
      font-size: 0.86rem;
      font-weight: 800;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
    }

    .police-btn:active {
      transform: scale(0.96);
    }

    /* Header xưởng kỹ thuật */
    .workshop-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      padding: 10px 16px;
      background: rgba(11, 18, 33, 0.94);
      border-bottom: 1px solid var(--border-subtle);
      position: sticky;
      top: 0;
      z-index: 30;
    }

    body.day-mode .workshop-header {
      background: rgba(248, 250, 252, 0.96);
      border-bottom-color: rgba(2, 132, 199, 0.35);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-logo {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-purple));
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 1rem;
      color: #fff;
      box-shadow: 0 0 14px rgba(6, 182, 212, 0.45);
    }

    .brand-title {
      font-size: 1.05rem;
      font-weight: 700;
      display: block;
    }

    .brand-sub {
      font-size: 0.72rem;
      color: var(--text-muted);
      display: block;
    }

    .mode-switch {
      display: flex;
      background: var(--panel-elevated);
      padding: 3px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      flex-wrap: wrap;
      gap: 2px;
    }

    .mode-btn {
      background: transparent;
      border: none;
      color: var(--text-muted);
      padding: 6px 11px;
      border-radius: 8px;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }

    .mode-btn.active {
      background: var(--accent-blue);
      color: #fff;
    }

    .status-strip {
      display: flex;
      align-items: center;
      gap: 7px;
      flex-wrap: wrap;
      position: relative;
      z-index: 35;
    }

    .time-pill {
      background: linear-gradient(135deg, rgba(30, 41, 59, 0.95), rgba(15, 23, 42, 0.98));
      border: 1px solid rgba(250, 204, 21, 0.45);
      color: #fde047;
      padding: 5px 11px;
      border-radius: 999px;
      font-size: 0.79rem;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    body.day-mode .time-pill {
      background: linear-gradient(135deg, #fef08a, #fde047);
      color: #713f12;
      border-color: #eab308;
    }

    .stat-pill {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.79rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .stat-pill.money strong { color: #34d399; }
    body.day-mode .stat-pill.money strong { color: #059669; }
    .stat-pill.rep strong { color: #fbbf24; }
    body.day-mode .stat-pill.rep strong { color: #d97706; }

    .save-badge {
      background: rgba(16, 185, 129, 0.14);
      border: 1px solid rgba(16, 185, 129, 0.4);
      color: #34d399;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      transition: transform 0.2s, background 0.2s;
    }

    body.day-mode .save-badge {
      color: #047857;
    }

    .save-badge.saved-flash {
      background: rgba(16, 185, 129, 0.35);
      transform: scale(1.04);
    }

    .btn-ghost {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      padding: 5px 10px;
      border-radius: 9px;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
      pointer-events: auto;
      position: relative;
      z-index: 36;
    }

    .btn-ghost:hover {
      border-color: var(--accent-cyan);
    }

    .btn-danger-ghost {
      background: rgba(239, 68, 68, 0.14);
      border: 1px solid rgba(239, 68, 68, 0.45);
      color: #fca5a5;
      padding: 5px 10px;
      border-radius: 9px;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
    }

    body.day-mode .btn-danger-ghost {
      color: #b91c1c;
    }

    .btn-danger-ghost:hover {
      background: rgba(239, 68, 68, 0.26);
    }

    /* Bố cục chính 3 cột */
    .workspace-grid {
      display: grid;
      grid-template-columns: 315px 1fr 345px;
      gap: 12px;
      padding: 12px;
      flex: 1;
      max-width: 1520px;
      width: 100%;
      margin: 0 auto;
    }

    .card {
      background: var(--panel-bg);
      border: 1px solid var(--border-subtle);
      border-radius: 16px;
      padding: 13px;
      display: flex;
      flex-direction: column;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.22);
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
      padding-bottom: 7px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .card-title {
      font-size: 0.92rem;
      font-weight: 700;
      color: var(--text-main);
    }

    /* Cột 1: Công việc, Sửa máy tiếp khách & Nâng cấp */
    .sub-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 10px;
    }

    .sub-tab-btn {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-muted);
      padding: 7px;
      border-radius: 9px;
      font-size: 0.78rem;
      font-weight: 600;
      cursor: pointer;
    }

    .sub-tab-btn.active {
      background: rgba(6, 182, 212, 0.16);
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
    }

    body.day-mode .sub-tab-btn.active {
      color: #0369a1;
    }

    .order-list-scroll {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 10px;
      max-height: 170px;
      overflow-y: auto;
      padding-right: 2px;
    }

    .order-tab {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      padding: 7px 8px;
      border-radius: 9px;
      text-align: left;
      cursor: pointer;
      font-size: 0.75rem;
      transition: 0.18s;
      position: relative;
    }

    .order-tab.active {
      border-color: var(--accent-cyan);
      background: rgba(6, 182, 212, 0.16);
    }

    .order-tab.done::after {
      content: "✓";
      position: absolute;
      top: 5px;
      right: 7px;
      color: var(--accent-green);
      font-weight: 800;
    }

    .order-tab.locked {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .order-tab strong {
      display: block;
      margin-bottom: 2px;
      padding-right: 12px;
    }

    .order-tab span {
      font-size: 0.69rem;
      color: var(--text-muted);
    }

    .order-brief {
      background: rgba(9, 15, 29, 0.68);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 10px;
      font-size: 0.81rem;
      line-height: 1.42;
      margin-bottom: 10px;
    }

    body.day-mode .order-brief {
      background: #f1f5f9;
    }

    .order-brief h3 {
      font-size: 0.92rem;
      color: #a78bfa;
      margin-bottom: 4px;
    }

    body.day-mode .order-brief h3 {
      color: #6d28d9;
    }

    .req-list {
      list-style: none;
      margin-top: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .req-list li {
      font-size: 0.76rem;
      color: #cbd5e1;
      display: flex;
      align-items: flex-start;
      gap: 6px;
    }

    body.day-mode .req-list li {
      color: #334155;
    }

    .req-list li::before {
      content: "•";
      color: var(--accent-cyan);
      font-weight: bold;
    }

    /* Giao diện Hội thoại Sửa máy & Tiếp khách */
    .repair-chat-box {
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(6, 182, 212, 0.35);
      border-radius: 12px;
      padding: 9px;
      margin-bottom: 8px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      max-height: 175px;
      overflow-y: auto;
    }

    body.day-mode .repair-chat-box {
      background: #e2e8f0;
    }

    .chat-bubble {
      padding: 6px 9px;
      border-radius: 10px;
      font-size: 0.77rem;
      line-height: 1.38;
      max-width: 94%;
    }

    .chat-bubble.client {
      background: rgba(56, 189, 248, 0.16);
      border: 1px solid rgba(56, 189, 248, 0.4);
      align-self: flex-start;
    }

    .chat-bubble.tech {
      background: rgba(16, 185, 129, 0.18);
      border: 1px solid rgba(16, 185, 129, 0.45);
      align-self: flex-end;
    }

    .dialog-choices {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 10px;
    }

    .dialog-choice-btn {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      border-radius: 9px;
      padding: 6px 9px;
      font-size: 0.75rem;
      text-align: left;
      cursor: pointer;
      font-weight: 600;
    }

    .dialog-choice-btn:hover {
      border-color: var(--accent-cyan);
    }

    /* Danh sách nâng cấp cửa hàng */
    .upgrade-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .upgrade-item {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 11px;
      padding: 9px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .upgrade-item.owned {
      border-color: rgba(16, 185, 129, 0.55);
      background: rgba(16, 185, 129, 0.08);
    }

    .upgrade-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }

    .upgrade-top h4 {
      font-size: 0.81rem;
    }

    .upgrade-desc {
      font-size: 0.73rem;
      color: var(--text-muted);
    }

    .buy-upg-btn {
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      color: #fff;
      border: none;
      border-radius: 7px;
      padding: 5px 10px;
      font-size: 0.74rem;
      font-weight: 700;
      cursor: pointer;
    }

    .buy-upg-btn:disabled {
      opacity: 0.55;
      cursor: default;
      background: #334155;
    }

    /* Lõi thống kê nhanh */
    .metrics-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
      margin-top: auto;
    }

    .metric-box {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 7px;
      text-align: center;
    }

    .metric-label {
      font-size: 0.69rem;
      color: var(--text-muted);
      display: block;
    }

    .metric-value {
      font-size: 0.86rem;
      font-weight: 700;
      margin-top: 2px;
      display: block;
    }

    .metric-value.ok { color: var(--accent-green); }
    .metric-value.warn { color: var(--accent-amber); }
    .metric-value.err { color: var(--accent-red); }

    /* Cột 2: Thùng máy + Màn hình SVG, Kéo thả & Lắp ráp vật lý */
    .case-stage {
      background: radial-gradient(circle at 50% 42%, #182745 0%, #09101f 100%);
      border: 2px dashed rgba(148, 163, 184, 0.25);
      border-radius: 14px;
      padding: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      min-height: 295px;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .case-stage.drag-over {
      border-color: var(--accent-cyan);
      box-shadow: inset 0 0 28px rgba(6, 182, 212, 0.28);
    }

    .case-stage svg {
      width: 100%;
      max-width: 620px;
      height: auto;
      display: block;
    }

    .drop-hint-badge {
      position: absolute;
      top: 8px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(6, 182, 212, 0.92);
      color: #04101f;
      font-weight: 800;
      font-size: 0.74rem;
      padding: 4px 12px;
      border-radius: 999px;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s;
      white-space: nowrap;
      z-index: 4;
    }

    .case-stage.drag-over .drop-hint-badge {
      opacity: 1;
    }

    @keyframes spinFan {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .fan-spinning {
      animation: spinFan 0.65s linear infinite;
    }

    /* Thanh tùy chỉnh LED RGB */
    .rgb-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: 8px;
      padding: 7px 10px;
      background: var(--panel-elevated);
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      flex-wrap: wrap;
    }

    .rgb-swatches {
      display: flex;
      gap: 6px;
      align-items: center;
    }

    .rgb-dot {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.5);
      cursor: pointer;
      transition: transform 0.15s;
    }

    .rgb-dot.active {
      transform: scale(1.2);
      border-color: #fff;
      box-shadow: 0 0 8px #fff;
    }

    /* 5 Bước lắp ráp vật lý */
    .assembly-steps {
      margin-top: 8px;
      background: rgba(9, 15, 29, 0.72);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 9px;
    }

    body.day-mode .assembly-steps {
      background: #f1f5f9;
    }

    .assembly-title {
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--accent-cyan);
      margin-bottom: 6px;
      display: flex;
      justify-content: space-between;
    }

    body.day-mode .assembly-title {
      color: #0369a1;
    }

    .step-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 5px;
    }

    .step-btn {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      border-radius: 8px;
      padding: 6px 7px;
      font-size: 0.72rem;
      font-weight: 600;
      cursor: pointer;
      text-align: left;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 4px;
    }

    .step-btn.done {
      border-color: rgba(16, 185, 129, 0.55);
      background: rgba(16, 185, 129, 0.14);
      color: #34d399;
    }

    body.day-mode .step-btn.done {
      color: #047857;
    }

    .step-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    /* Hộp kiểm tra tương thích */
    .compat-box {
      margin-top: 8px;
      background: rgba(9, 15, 29, 0.75);
      border: 1px solid var(--border-subtle);
      border-radius: 11px;
      padding: 8px 10px;
      font-size: 0.76rem;
      min-height: 54px;
    }

    body.day-mode .compat-box {
      background: #f1f5f9;
    }

    .compat-item {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-bottom: 3px;
    }

    .compat-item.ok { color: #34d399; }
    body.day-mode .compat-item.ok { color: #059669; }
    .compat-item.err { color: #f87171; }
    body.day-mode .compat-item.err { color: #dc2626; }
    .compat-item.warn { color: #fbbf24; }
    body.day-mode .compat-item.warn { color: #d97706; }

    /* Nhóm nút hành động */
    .stage-actions {
      display: grid;
      grid-template-columns: 1fr 1fr 1.2fr;
      gap: 7px;
      margin-top: 9px;
    }

    .btn-action {
      border: none;
      border-radius: 10px;
      padding: 9px 10px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.12s, filter 0.18s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .btn-action:active { transform: scale(0.97); }
    .btn-clear { background: #334155; color: #f8fafc; }
    .btn-os { background: linear-gradient(135deg, #7c3aed, #5b21b6); color: #fff; }
    .btn-power {
      background: linear-gradient(135deg, #059669, #10b981);
      color: #fff;
      box-shadow: 0 4px 14px rgba(16, 185, 129, 0.35);
    }

    /* Cột 3: Kho 9 nhóm linh kiện (Kéo thả & Chạm) */
    .cat-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      margin-bottom: 8px;
    }

    .cat-btn {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-muted);
      padding: 5px 8px;
      border-radius: 8px;
      font-size: 0.73rem;
      font-weight: 600;
      cursor: pointer;
    }

    .cat-btn.active {
      background: rgba(6, 182, 212, 0.18);
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
    }

    body.day-mode .cat-btn.active {
      color: #0369a1;
    }

    .parts-list {
      display: flex;
      flex-direction: column;
      gap: 7px;
      max-height: 540px;
      overflow-y: auto;
      padding-right: 3px;
    }

    .part-card {
      background: var(--panel-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 11px;
      padding: 9px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      cursor: grab;
      transition: border-color 0.18s, transform 0.12s;
      user-select: none;
    }

    .part-card:hover { border-color: var(--accent-blue); }
    .part-card:active { cursor: grabbing; }

    .part-card.installed {
      border-color: var(--accent-green);
      background: rgba(16, 185, 129, 0.12);
    }

    .part-info h4 {
      font-size: 0.82rem;
      margin-bottom: 2px;
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .drag-tag {
      font-size: 0.65rem;
      background: rgba(255, 255, 255, 0.08);
      padding: 1px 5px;
      border-radius: 4px;
      color: var(--text-muted);
    }

    .part-specs {
      font-size: 0.71rem;
      color: var(--text-muted);
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
    }

    .part-price {
      font-size: 0.78rem;
      font-weight: 700;
      color: #34d399;
      margin-top: 3px;
      display: block;
    }

    body.day-mode .part-price {
      color: #059669;
    }

    .part-install-btn {
      background: var(--accent-blue);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 0.74rem;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .part-install-btn.remove { background: #dc2626; }

    /* Modal chung */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(3, 7, 18, 0.84);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 60;
    }

    .modal-backdrop.active { display: flex; }

    .modal-card {
      background: #111b30;
      border: 1px solid rgba(6, 182, 212, 0.45);
      border-radius: 18px;
      max-width: 620px;
      width: 100%;
      padding: 18px;
      color: #f1f5f9;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
      animation: popIn 0.25s ease;
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.95); }
      to { opacity: 1; transform: scale(1); }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 8px;
    }

    .modal-header h2 {
      font-size: 1.08rem;
      color: var(--accent-cyan);
    }

    /* Mini-game bôi keo tản nhiệt */
    .paste-pad-wrap {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
    }

    #pasteCanvas {
      background: #1e293b;
      border: 2px solid #475569;
      border-radius: 14px;
      cursor: crosshair;
      touch-action: none;
    }

    /* Màn hình giả lập Cài đặt Hệ điều hành */
    .monitor-frame {
      background: #050a14;
      border: 8px solid #1e293b;
      border-radius: 14px;
      padding: 14px;
      min-height: 265px;
      font-family: "Consolas", "Courier New", monospace;
      color: #e2e8f0;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .os-options {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin: 10px 0;
    }

    .os-choice {
      background: #17233b;
      border: 1px solid var(--border-subtle);
      color: #f1f5f9;
      padding: 8px;
      border-radius: 9px;
      font-size: 0.76rem;
      cursor: pointer;
      text-align: center;
      font-family: inherit;
    }

    .os-choice.active {
      border-color: var(--accent-cyan);
      background: rgba(6, 182, 212, 0.2);
    }

    .win-setup-window {
      background: linear-gradient(135deg, #1d4ed8 0%, #1e3a8a 100%);
      border: 1px solid #60a5fa;
      border-radius: 8px;
      padding: 10px;
      margin: 8px 0;
      font-family: "Segoe UI", sans-serif;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
    }

    .win-setup-window.ubuntu {
      background: linear-gradient(135deg, #7c2d12 0%, #581c87 100%);
      border-color: #fb923c;
    }

    .win-setup-title {
      font-size: 0.78rem;
      font-weight: 700;
      color: #fff;
      margin-bottom: 6px;
      display: flex;
      justify-content: space-between;
    }

    .win-setup-steps {
      list-style: none;
      font-size: 0.73rem;
      color: #dbeafe;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .desktop-preview-box {
      background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 50%, #064e3b 100%);
      border: 1px solid #38bdf8;
      border-radius: 8px;
      padding: 10px;
      margin: 8px 0;
      font-family: "Segoe UI", sans-serif;
    }

    .desktop-icons-row {
      display: flex;
      gap: 10px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    .desk-icon {
      background: rgba(255, 255, 255, 0.1);
      border-radius: 6px;
      padding: 5px 8px;
      font-size: 0.7rem;
      text-align: center;
    }

    .desktop-taskbar {
      background: rgba(15, 23, 42, 0.92);
      border-radius: 5px;
      padding: 4px 8px;
      font-size: 0.69rem;
      display: flex;
      justify-content: space-between;
      color: #93c5fd;
    }

    .progress-bar-bg {
      width: 100%;
      height: 12px;
      background: #1e293b;
      border-radius: 999px;
      overflow: hidden;
      margin: 8px 0;
    }

    .progress-bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent-cyan), var(--accent-green));
      transition: width 0.2s;
    }

    /* Benchmark Grid */
    .bench-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin: 10px 0;
    }

    .bench-item {
      background: #17233b;
      border-radius: 10px;
      padding: 9px;
      border: 1px solid var(--border-subtle);
    }

    .bench-item span {
      font-size: 0.72rem;
      color: var(--text-muted);
      display: block;
    }

    .bench-item strong {
      font-size: 1rem;
      color: #f1f5f9;
      margin-top: 2px;
      display: block;
    }

    .verdict-banner {
      padding: 11px;
      border-radius: 11px;
      font-size: 0.84rem;
      line-height: 1.45;
      margin-top: 8px;
    }

    .verdict-banner.pass {
      background: rgba(16, 185, 129, 0.16);
      border: 1px solid rgba(16, 185, 129, 0.5);
      color: #a7f3d0;
    }

    .verdict-banner.fail {
      background: rgba(239, 68, 68, 0.16);
      border: 1px solid rgba(239, 68, 68, 0.5);
      color: #fecaca;
    }

    /* Mini-game lái xe giao máy */
    #deliveryCanvas {
      width: 100%;
      height: 230px;
      background: #0b1324;
      border: 2px solid var(--border-subtle);
      border-radius: 12px;
      display: block;
      touch-action: none;
    }

    .delivery-controls {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }

    .modal-footer {
      display: flex;
      justify-content: flex-end;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
    }

    /* Sổ tay Update / Changelog */
    .changelog-scroll {
      max-height: 360px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding-right: 4px;
    }

    .changelog-entry {
      background: #17233b;
      border: 1px solid var(--border-subtle);
      border-left: 4px solid var(--accent-cyan);
      border-radius: 10px;
      padding: 10px 12px;
    }

    .changelog-entry.latest {
      border-left-color: var(--accent-green);
      background: rgba(16, 185, 129, 0.08);
    }

    .changelog-ver-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 5px;
      gap: 8px;
    }

    .changelog-ver {
      font-weight: 800;
      font-size: 0.88rem;
      color: #38bdf8;
    }

    .changelog-entry.latest .changelog-ver {
      color: #34d399;
    }

    .changelog-tag {
      font-size: 0.68rem;
      background: rgba(255, 255, 255, 0.1);
      padding: 2px 7px;
      border-radius: 999px;
      color: #cbd5e1;
      font-weight: 600;
    }

    .changelog-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.79rem;
      color: #e2e8f0;
      line-height: 1.4;
    }

    .changelog-list li::before {
      content: "✦ ";
      color: var(--accent-cyan);
    }

    @media (max-width: 1080px) {
      .workspace-grid { grid-template-columns: 1fr; }
      .parts-list { max-height: 360px; }
    }

    @media (max-width: 480px) {
      .step-grid { grid-template-columns: repeat(2, 1fr); }
      .stage-actions { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <!-- Cảnh báo khẩn cấp khi có Trộm đột nhập (chỉ vào buổi tối, không giới hạn số lần gọi cảnh sát) -->
  <div id="thiefBanner" class="thief-banner" role="alert" aria-live="assertive">
    <div style="display:flex; align-items:center; gap:10px;">
      <span style="font-size:2rem;">🥷</span>
      <div>
        <div id="thiefTitleRow" style="font-weight:800; font-size:0.95rem;">🚨 CẢNH BÁO TRỘM CẮP ĐÊM! (<span id="thiefCaughtBadge">Đã bắt: 0</span>)</div>
        <div id="thiefDescText" style="font-size:0.8rem; color:#fee2e2; margin-top:2px;">
          Tên trộm đang lẻn lấy linh kiện trên bàn! Nhấn phím <strong>[P]</strong> để gọi Cảnh sát trong <strong id="thiefTimerText">12s</strong>!
        </div>
      </div>
    </div>
    <button id="callPoliceBtn" class="police-btn" type="button">🚓 Gọi Cảnh Sát [P]</button>
  </div>

  <!-- Header Xưởng Kỹ Thuật -->
  <header class="workshop-header">
    <div class="brand">
      <div class="brand-logo">PC</div>
      <div>
        <span id="brandTitleText" class="brand-title">Tiệm sửa máy tính</span>
        <span id="brandSubText" class="brand-sub">Lắp Ráp • Sửa Chữa • Cài OS • Chống Trộm Ngày Đêm</span>
      </div>
    </div>

    <div class="mode-switch" role="tablist" aria-label="Chế độ chơi">
      <button id="careerModeBtn" class="mode-btn active" type="button">💼 Hợp Đồng Lắp Mới</button>
      <button id="repairModeBtn" class="mode-btn" type="button">🩺 Sửa Máy & Tiếp Khách</button>
      <button id="sandboxModeBtn" class="mode-btn" type="button">🛠️ Tự Do</button>
    </div>

    <div class="status-strip">
      <span class="time-pill" id="dayNightPill" title="Chu kỳ Ngày / Đêm vô hạn">
        <span id="dayIcon">☀️</span> <span id="dayCounterText">Ngày 1 • 08:00 (Ban Ngày)</span>
      </span>
      <button id="nextDayBtn" class="btn-ghost" type="button" title="Chuyển sang ngày tiếp theo">⏭️ Sang ngày mới</button>
      <span class="stat-pill money">💰 <span id="walletLabelText">Vốn</span>: <strong id="walletDisplay">15.000.000₫</strong></span>
      <span class="stat-pill rep">⭐ <span id="repLabelText">Uy tín</span>: <strong id="repDisplay">100</strong></span>
      <span id="autoSaveBadge" class="save-badge" title="Tiến trình được tự động lưu vào trình duyệt">💾 Lưu tự động</span>
      <button id="changelogBtn" class="btn-ghost" type="button" title="Xem nhật ký các bản cập nhật">📜 Sổ tay Update</button>
      <button id="langToggleBtn" class="btn-ghost" type="button" title="Đổi ngôn ngữ / Switch Language">🌐 VI / EN</button>
      <button id="soundBtn" class="btn-ghost" type="button" aria-pressed="false">🔇 Âm thanh: Tắt</button>
      <button id="resetSaveBtn" class="btn-danger-ghost" type="button" title="Xóa dữ liệu đã lưu và chơi lại từ đầu">🔄 Chơi lại từ đầu</button>
    </div>
  </header>

  <!-- Không gian làm việc 3 cột -->
  <main class="workspace-grid">
    <!-- Cột 1: Công việc, Sửa máy tiếp khách & Cửa hàng nâng cấp -->
    <section class="card orders-col" aria-label="Quản lý hợp đồng, tiếp khách sửa máy và nâng cấp">
      <div class="sub-tabs">
        <button id="tabOrdersBtn" class="sub-tab-btn active" type="button">📋 Công Việc & Khách</button>
        <button id="tabUpgradesBtn" class="sub-tab-btn" type="button">⚡ Nâng Cấp Kỹ Năng</button>
      </div>

      <div id="ordersPanel">
        <div id="orderTabs" class="order-list-scroll"></div>
        <div id="orderBrief" class="order-brief"></div>

        <!-- Khu vực tương tác hội thoại với khách hàng khi sửa máy -->
        <div id="repairInteractionPanel" style="display: none;">
          <div id="repairChatBox" class="repair-chat-box"></div>
          <div id="dialogChoices" class="dialog-choices"></div>
        </div>
      </div>

      <div id="upgradesPanel" style="display: none;">
        <div id="upgradeList" class="upgrade-list"></div>
      </div>

      <div class="metrics-grid">
        <div class="metric-box">
          <span id="lblTotalCost" class="metric-label">Tổng Chi Phí Bộ Máy</span>
          <span id="totalCostMetric" class="metric-value ok">0₫</span>
        </div>
        <div class="metric-box">
          <span id="lblWattMetric" class="metric-label">Tải Điện / Công Suất PSU</span>
          <span id="wattMetric" class="metric-value">0W / 0W</span>
        </div>
        <div class="metric-box">
          <span id="lblTempMetric" class="metric-label">Nhiệt Độ Dự Kiến</span>
          <span id="tempMetric" class="metric-value">-- °C</span>
        </div>
        <div class="metric-box">
          <span id="lblAesMetric" class="metric-label">Thẩm Mỹ & Đi Dây</span>
          <span id="aesMetric" class="metric-value">0%</span>
        </div>
      </div>
    </section>

    <!-- Cột 2: Thùng máy PC + Màn hình SVG, Kéo thả & Lắp ráp vật lý -->
    <section class="card workbench-col" aria-label="Bàn kỹ thuật lắp ráp và sửa chữa">
      <div class="card-header">
        <span id="workbenchHeaderTitle" class="card-title">🖥️ Bàn Kỹ Thuật (Kéo thả linh kiện vào PC & Màn hình)</span>
        <span id="installedCount" style="font-size: 0.77rem; color: var(--accent-cyan);">0/9 đã lắp</span>
      </div>

      <div id="caseStage" class="case-stage">
        <div id="dropHintBadge" class="drop-hint-badge">⬇️ Thả linh kiện vào vùng phát sáng</div>
        <svg id="pcSvg" viewBox="0 0 620 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Sơ đồ thùng máy tính và màn hình">
          <defs>
            <linearGradient id="caseBodyGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#1e293b" />
              <stop offset="100%" stop-color="#0f172a" />
            </linearGradient>
            <linearGradient id="pcbGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#1e1b4b" />
              <stop offset="100%" stop-color="#0f172a" />
            </linearGradient>
            <linearGradient id="screenActiveGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#0284c7" />
              <stop offset="50%" stop-color="#4f46e5" />
              <stop offset="100%" stop-color="#059669" />
            </linearGradient>
            <filter id="rgbGlow" x="-30%" y="-30%" width="160%" height="160%">
              <feGaussianBlur stdDeviation="4" result="blur" />
              <feMerge>
                <feMergeNode in="blur" />
                <feMergeNode in="SourceGraphic" />
              </feMerge>
            </filter>
          </defs>

          <!-- Mặt bàn kỹ thuật -->
          <rect x="10" y="302" width="600" height="14" rx="5" fill="#1e293b" stroke="#334155" stroke-width="1" />

          <!-- === KHU VỰC 1: THÙNG MÁY PC (BÊN TRÁI) === -->
          <g id="svgCaseGroup">
            <rect x="26" y="18" width="296" height="284" rx="14" fill="url(#caseBodyGrad)" stroke="#475569" stroke-width="2.5" />
            <rect x="38" y="30" width="272" height="260" rx="8" fill="#070c17" stroke="#1e293b" stroke-width="1.5" />
            <!-- Khoang nguồn bên dưới -->
            <rect x="38" y="232" width="272" height="58" rx="6" fill="#0d1526" stroke="#334155" stroke-width="1" />
            <text x="50" y="251" fill="#64748b" font-size="8.5" font-family="sans-serif">KHOANG NGUỒN PSU</text>
          </g>

          <!-- Bo mạch chủ (Mainboard) -->
          <g id="svgMbGroup" opacity="0.22">
            <rect x="52" y="42" width="154" height="178" rx="6" fill="url(#pcbGrad)" stroke="#6366f1" stroke-width="1.5" />
            <rect x="56" y="48" width="18" height="44" rx="2" fill="#312e81" />
            <rect x="78" y="42" width="44" height="14" rx="2" fill="#312e81" />
            <text x="60" y="213" fill="#818cf8" font-size="8" font-family="monospace">MAINBOARD</text>
          </g>

          <!-- CPU & lớp keo tản nhiệt -->
          <g id="svgCpuGroup" opacity="0.2">
            <rect x="88" y="76" width="38" height="38" rx="4" fill="#334155" stroke="#94a3b8" stroke-width="1.5" />
            <rect x="94" y="82" width="26" height="26" rx="2" fill="#cbd5e1" />
            <circle id="svgPasteBlob" cx="107" cy="95" r="0" fill="#38bdf8" opacity="0.9" />
            <text x="107" y="98" text-anchor="middle" fill="#0f172a" font-size="7.5" font-weight="bold">CPU</text>
          </g>

          <!-- Thanh RAM -->
          <g id="svgRamGroup" opacity="0.2">
            <rect x="144" y="56" width="8" height="72" rx="2" fill="#1e293b" stroke="#64748b" />
            <rect x="157" y="56" width="8" height="72" rx="2" fill="#1e293b" stroke="#64748b" />
            <rect id="ramRgb1" x="145" y="58" width="6" height="68" rx="1" fill="#06b6d4" />
            <rect id="ramRgb2" x="158" y="58" width="6" height="68" rx="1" fill="#06b6d4" />
          </g>

          <!-- Ổ cứng SSD NVMe -->
          <g id="svgStorageGroup" opacity="0.2">
            <rect x="86" y="130" width="64" height="13" rx="2" fill="#0f766e" stroke="#2dd4bf" stroke-width="1" />
            <text x="118" y="139" text-anchor="middle" fill="#ccfbf1" font-size="7" font-family="monospace">NVMe M.2</text>
          </g>

          <!-- Card đồ họa (GPU) -->
          <g id="svgGpuGroup" opacity="0.2">
            <rect x="56" y="156" width="166" height="36" rx="5" fill="#1e293b" stroke="#94a3b8" stroke-width="1.5" />
            <rect id="gpuRgbStrip" x="60" y="158" width="158" height="3.5" rx="1.5" fill="#06b6d4" />
            <circle cx="96" cy="175" r="11" fill="#090d16" stroke="#475569" />
            <circle cx="138" cy="175" r="11" fill="#090d16" stroke="#475569" />
            <circle cx="180" cy="175" r="11" fill="#090d16" stroke="#475569" />
            <text x="64" y="188" fill="#e2e8f0" font-size="7" font-weight="bold">GRAPHICS CARD</text>
          </g>

          <!-- Tản nhiệt CPU (Air / AIO) -->
          <g id="svgCoolerGroup" opacity="0.2">
            <rect x="83" y="71" width="48" height="48" rx="8" fill="#0f172a" stroke="#38bdf8" stroke-width="1.8" />
            <g id="coolerFanBlades" style="transform-origin: 107px 95px;">
              <circle cx="107" cy="95" r="16" fill="none" stroke="#06b6d4" stroke-width="2.5" stroke-dasharray="7 5" />
              <circle cx="107" cy="95" r="5" fill="#38bdf8" />
            </g>
          </g>

          <!-- Quạt thông gió thùng máy -->
          <g id="svgCaseFans">
            <g id="caseFan1" style="transform-origin: 282px 72px;">
              <circle cx="282" cy="72" r="19" fill="#0f172a" stroke="#334155" stroke-width="1.5" />
              <circle id="fanRing1" cx="282" cy="72" r="15" fill="none" stroke="#06b6d4" stroke-width="2" stroke-dasharray="8 5" />
            </g>
            <g id="caseFan2" style="transform-origin: 282px 128px;">
              <circle cx="282" cy="128" r="19" fill="#0f172a" stroke="#334155" stroke-width="1.5" />
              <circle id="fanRing2" cx="282" cy="128" r="15" fill="none" stroke="#06b6d4" stroke-width="2" stroke-dasharray="8 5" />
            </g>
            <g id="caseFan3" style="transform-origin: 282px 184px;">
              <circle cx="282" cy="184" r="19" fill="#0f172a" stroke="#334155" stroke-width="1.5" />
              <circle id="fanRing3" cx="282" cy="184" r="15" fill="none" stroke="#06b6d4" stroke-width="2" stroke-dasharray="8 5" />
            </g>
          </g>

          <!-- Nguồn PSU -->
          <g id="svgPsuGroup" opacity="0.2">
            <rect x="46" y="255" width="96" height="30" rx="4" fill="#1e293b" stroke="#f59e0b" stroke-width="1.4" />
            <text x="94" y="273" text-anchor="middle" fill="#fbbf24" font-size="8.5" font-weight="bold">PSU POWER</text>
          </g>

          <!-- Dây nguồn ATX & PCIe -->
          <g id="svgCablesGroup" opacity="0">
            <path d="M142 268 Q195 268 195 192" fill="none" stroke="#f59e0b" stroke-width="3" stroke-dasharray="5 3" />
            <path d="M135 260 Q222 250 212 108" fill="none" stroke="#38bdf8" stroke-width="3" />
          </g>

          <!-- Nắp kính cường lực -->
          <g id="svgGlassPanel" opacity="0.32">
            <rect x="38" y="30" width="272" height="260" rx="8" fill="rgba(148, 163, 184, 0.14)" stroke="#94a3b8" stroke-width="1.5" />
            <text x="174" y="45" text-anchor="middle" fill="#cbd5e1" font-size="8.5">KÍNH CƯỜNG LỰC (ĐANG ĐÓNG)</text>
          </g>

          <!-- === KHU VỰC 2: MÀN HÌNH MONITOR (BÊN PHẢI) === -->
          <g id="svgMonitorGroup" opacity="0.25">
            <!-- Chân đế màn hình -->
            <rect x="462" y="228" width="24" height="62" rx="3" fill="#334155" stroke="#475569" />
            <path d="M424 290 L524 290 L514 302 L434 302 Z" fill="#1e293b" stroke="#64748b" stroke-width="1.5" />
            <!-- Khung viền Monitor -->
            <rect x="350" y="48" width="248" height="182" rx="10" fill="#0f172a" stroke="#64748b" stroke-width="3" />
            <!-- Tấm nền hiển thị -->
            <rect id="monitorScreenBg" x="360" y="58" width="228" height="156" rx="5" fill="#060b14" />
            <!-- Đèn nguồn Monitor -->
            <circle id="monitorLed" cx="474" cy="222" r="2.5" fill="#475569" />
            <text id="monitorModelLabel" x="474" y="41" text-anchor="middle" fill="#94a3b8" font-size="8.5" font-weight="bold">CHƯA LẮP MÀN HÌNH</text>

            <!-- Nội dung hiển thị trên màn hình bàn kỹ thuật -->
            <g id="monitorIdleText">
              <text x="474" y="132" text-anchor="middle" fill="#475569" font-size="11" font-family="monospace">NO SIGNAL</text>
              <text x="474" y="148" text-anchor="middle" fill="#334155" font-size="8.5" font-family="sans-serif">Lắp Monitor &amp; Cắm cáp xuất hình</text>
            </g>

            <!-- Màn hình BIOS / Cài OS / Desktop thu nhỏ -->
            <g id="monitorOsScreen" opacity="0">
              <rect x="360" y="58" width="228" height="156" rx="5" fill="url(#screenActiveGrad)" />
              <rect x="372" y="72" width="204" height="114" rx="6" fill="rgba(15, 23, 42, 0.86)" stroke="#38bdf8" stroke-width="1" />
              <text id="monScreenTitle" x="474" y="95" text-anchor="middle" fill="#38bdf8" font-size="10.5" font-weight="bold">UEFI BIOS READY</text>
              <text id="monScreenSub" x="474" y="114" text-anchor="middle" fill="#e2e8f0" font-size="8.5">Đã nhận phần cứng &amp; xuất hình</text>
              <rect x="394" y="128" width="160" height="10" rx="5" fill="#1e293b" />
              <rect id="monScreenBar" x="394" y="128" width="160" height="10" rx="5" fill="#10b981" />
              <text id="monScreenStatus" x="474" y="156" text-anchor="middle" fill="#a7f3d0" font-size="8.5" font-weight="bold">Sẵn sàng cài đặt hệ điều hành</text>
              <!-- Thanh Taskbar bên dưới -->
              <rect x="360" y="198" width="228" height="16" fill="rgba(9, 14, 26, 0.92)" />
              <circle cx="374" cy="206" r="4" fill="#38bdf8" />
              <text id="monTaskbarText" x="580" y="209" text-anchor="end" fill="#94a3b8" font-size="7.5">1080p • 60Hz</text>
            </g>
          </g>

          <!-- Dây cáp DisplayPort / HDMI nối từ GPU sang Monitor -->
          <g id="svgDisplayCable" opacity="0">
            <path d="M222 174 C290 174, 315 266, 395 266 C445 266, 466 245, 470 230" fill="none" stroke="#06b6d4" stroke-width="3.5" stroke-linecap="round" />
            <rect x="218" y="169" width="10" height="10" rx="2" fill="#38bdf8" />
            <text x="334" y="280" text-anchor="middle" fill="#38bdf8" font-size="7.5" font-weight="bold">CÁP DISPLAYPORT / HDMI</text>
          </g>

          <!-- Vùng Drop Zone phát sáng khi kéo thả -->
          <rect id="svgDropZone" x="38" y="30" width="272" height="260" rx="10" fill="rgba(6, 182, 212, 0.14)" stroke="#06b6d4" stroke-width="2.5" stroke-dasharray="8 5" opacity="0" />
        </svg>
      </div>

      <!-- Thanh tùy chỉnh màu LED RGB -->
      <div class="rgb-bar">
        <span id="rgbBarLabel" style="font-size: 0.76rem; font-weight: 600; color: var(--text-muted);">🌈 Màu LED RGB Thùng Máy:</span>
        <div class="rgb-swatches" id="rgbSwatches">
          <button type="button" class="rgb-dot active" data-rgb="#06b6d4" style="background:#06b6d4;" title="Cyan"></button>
          <button type="button" class="rgb-dot" data-rgb="#ec4899" style="background:#ec4899;" title="Neon Pink"></button>
          <button type="button" class="rgb-dot" data-rgb="#10b981" style="background:#10b981;" title="Emerald Green"></button>
          <button type="button" class="rgb-dot" data-rgb="#f59e0b" style="background:#f59e0b;" title="Amber Gold"></button>
          <button type="button" class="rgb-dot" data-rgb="#a855f7" style="background:#a855f7;" title="Cosmic Purple"></button>
          <button type="button" class="rgb-dot" data-rgb="#ef4444" style="background:#ef4444;" title="Gaming Red"></button>
        </div>
      </div>

      <!-- 5 Bước Lắp Ráp Vật Lý -->
      <div class="assembly-steps">
        <div class="assembly-title">
          <span id="assemblyHeaderTitle">🔧 Quy Trình Lắp Ráp Vật Lý (5 Bước)</span>
          <span id="physProgressText">0/5 hoàn tất</span>
        </div>
        <div class="step-grid">
          <button id="stepGlassBtn" class="step-btn" type="button">
            <span id="step1Label">1. Mở kính</span>
            <span id="stepGlassIcon">🔒</span>
          </button>
          <button id="stepCpuLockBtn" class="step-btn" type="button">
            <span id="step2Label">2. Khớp ngàm CPU</span>
            <span id="stepCpuLockIcon">⏳</span>
          </button>
          <button id="stepPasteBtn" class="step-btn" type="button">
            <span id="step3Label">3. Tra keo (<span id="pastePctLabel">0%</span>)</span>
            <span id="stepPasteIcon">💧</span>
          </button>
          <button id="stepCableBtn" class="step-btn" type="button">
            <span id="step4Label">4. Cắm dây nguồn</span>
            <span id="stepCableIcon">🔌</span>
          </button>
          <button id="stepDisplayCableBtn" class="step-btn" type="button">
            <span id="step5Label">5. Cáp màn hình</span>
            <span id="stepDisplayCableIcon">🖥️</span>
          </button>
        </div>
      </div>

      <!-- Kiểm tra tương thích -->
      <div id="compatBox" class="compat-box" aria-live="polite"></div>

      <!-- Nút hành động -->
      <div class="stage-actions">
        <button id="clearBuildBtn" class="btn-action btn-clear" type="button">🗑️ Tháo Hết</button>
        <button id="openOsBtn" class="btn-action btn-os" type="button">💿 Cài OS &amp; Driver</button>
        <button id="powerOnBtn" class="btn-action btn-power" type="button">⚡ Bật Nguồn &amp; Test</button>
      </div>
    </section>

    <!-- Cột 3: Kho 9 nhóm linh kiện (Kéo thả hoặc bấm lắp) -->
    <section class="card parts-col" aria-label="Kho linh kiện phần cứng và màn hình">
      <div class="card-header">
        <span id="partsHeaderTitle" class="card-title">📦 Kho Linh Kiện &amp; Màn Hình</span>
        <span id="partsHeaderHint" style="font-size: 0.72rem; color: var(--text-muted);">Kéo thả hoặc chạm để lắp</span>
      </div>

      <div id="catTabs" class="cat-tabs" role="tablist"></div>
      <div id="partsList" class="parts-list"></div>
    </section>
  </main>

  <!-- MODAL 1: MINI-GAME TRA KEO TẢN NHIỆT CPU -->
  <div id="pasteModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="pasteModalTitle">
    <div class="modal-card" style="max-width: 430px;">
      <div class="modal-header">
        <h2 id="pasteModalTitle">💧 Tra Keo Tản Nhiệt Lên Nắp CPU</h2>
        <button id="closePasteModal" class="btn-ghost" type="button">✕ Đóng</button>
      </div>
      <div class="paste-pad-wrap">
        <p id="pasteGuideText" style="font-size: 0.82rem; color: #cbd5e1; text-align: center;">
          Giữ chuột hoặc rê ngón tay trên bề mặt CPU để phủ đều lớp keo tản nhiệt đạt tối thiểu <strong>75%</strong>!
        </p>
        <canvas id="pasteCanvas" width="240" height="240"></canvas>
        <div style="font-size: 0.9rem; font-weight: 700; color: var(--accent-cyan);">
          <span id="pastePctPrefix">Độ phủ keo hiện tại:</span> <span id="pasteModalPct">0%</span>
        </div>
        <div style="display: flex; gap: 8px; width: 100%; justify-content: center;">
          <button id="resetPasteBtn" class="btn-ghost" type="button">Lau sạch làm lại</button>
          <button id="donePasteBtn" class="btn-action btn-power" type="button" style="padding: 8px 18px;">✓ Hoàn tất tra keo</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 2: MÀN HÌNH MONITOR CÀI HỆ ĐIỀU HÀNH & DRIVER -->
  <div id="osModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="osModalTitle">
    <div class="modal-card">
      <div class="modal-header">
        <h2 id="osModalTitle">💿 Màn Hình Monitor — Cài Đặt Hệ Điều Hành &amp; Driver</h2>
        <button id="closeOsModal" class="btn-ghost" type="button">✕ Đóng</button>
      </div>

      <div class="monitor-frame">
        <div>
          <div style="font-size: 0.76rem; color: #38bdf8; margin-bottom: 6px; display: flex; justify-content: space-between; flex-wrap: wrap; gap: 4px;">
            <span>UEFI BIOS v2026.4 — BOOT MANAGER</span>
            <span id="usbStatusText">USB Boot: Chưa cắm</span>
          </div>
          <div id="osConsoleLog" style="font-size: 0.78rem; line-height: 1.45; color: #cbd5e1;">
            &gt; Đã kiểm tra nhận diện CPU, RAM, Ổ cứng NVMe và Màn hình hiển thị.<br/>
            &gt; Bấm <strong>"1. Cắm USB Boot 32GB"</strong>, chọn hệ điều hành và nhấn <strong>"2. Cài Hệ Điều Hành"</strong>.
          </div>

          <div id="osVisualStage"></div>
        </div>

        <div>
          <div class="os-options" id="osChoices">
            <button type="button" class="os-choice active" data-os="Windows 11 Pro Lite">🪟 Windows 11 Pro Lite<br/><small id="osSub0" style="color:#94a3b8;">Văn phòng / Học tập</small></button>
            <button type="button" class="os-choice" data-os="Windows 11 Gaming Edition">🎮 Win 11 Gaming Ed.<br/><small id="osSub1" style="color:#94a3b8;">Tối ưu FPS &amp; RGB</small></button>
            <button type="button" class="os-choice" data-os="Ubuntu Studio LTS">🐧 Ubuntu Studio LTS<br/><small id="osSub2" style="color:#94a3b8;">Đồ họa &amp; AI Lab</small></button>
          </div>

          <div class="progress-bar-bg">
            <div id="osProgressFill" class="progress-bar-fill"></div>
          </div>

          <div style="display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px;">
            <button id="plugUsbBtn" class="btn-ghost" type="button">🔌 1. Cắm USB Boot 32GB</button>
            <button id="installOsRunBtn" class="btn-action btn-os" type="button" style="padding: 7px 14px;">💿 2. Cài Hệ Điều Hành</button>
            <button id="installDriverBtn" class="btn-action btn-power" type="button" style="padding: 7px 14px;">🚀 3. Cài Driver GPU</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 3: KẾT QUẢ BENCHMARK & NGHIỆM THU -->
  <div id="benchModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="benchTitle">
    <div class="modal-card">
      <div class="modal-header">
        <h2 id="benchTitle">🚀 Kết Quả Khởi Động &amp; Benchmark Hệ Thống</h2>
        <button id="closeBenchBtn" class="btn-ghost" type="button">✕ Đóng</button>
      </div>

      <div id="bootLog" style="font-family: monospace; font-size: 0.78rem; color: #38bdf8; margin-bottom: 10px; line-height: 1.4;"></div>

      <div class="bench-grid">
        <div class="bench-item">
          <span id="lblBenchScore">Điểm Hiệu Năng 3DMark</span>
          <strong id="resScore">0</strong>
        </div>
        <div class="bench-item">
          <span id="lblBenchTemp">Nhiệt Độ Full-Load (Stress Test)</span>
          <strong id="resTemp">0 °C</strong>
        </div>
        <div class="bench-item">
          <span id="lblBenchOs">Hệ Điều Hành &amp; Màn Hình</span>
          <strong id="resOsStatus">Chưa cài</strong>
        </div>
        <div class="bench-item">
          <span id="lblBenchBudget">Chi Phí / Ngân Sách</span>
          <strong id="resBudget">0₫</strong>
        </div>
      </div>

      <div id="verdictBanner" class="verdict-banner"></div>

      <div class="modal-footer">
        <button id="closeBenchFooterBtn" class="btn-ghost" type="button">Quay lại chỉnh máy</button>
        <button id="goDeliveryBtn" class="btn-action btn-power" type="button" style="display: none;">
          🚚 Lái Xe Đi Giao / Trả Máy Cho Khách
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL 4: MINI-GAME LÁI XE GIAO MÁY TẬN TAY KHÁCH HÀNG -->
  <div id="deliveryModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="deliveryTitle">
    <div class="modal-card" style="max-width: 560px;">
      <div class="modal-header">
        <h2 id="deliveryTitle">🚚 Giao Máy Tận Nhà Khách Hàng</h2>
        <span id="deliveryHud" style="font-size: 0.82rem; font-weight: 700; color: #34d399;">Độ an toàn PC: 100%</span>
      </div>
      <p id="deliveryGuideText" style="font-size: 0.8rem; color: #cbd5e1; margin-bottom: 8px;">
        Điều khiển xe tải giao PC + Màn hình tránh ổ gà &amp; cọc tiêu trên phố để giữ độ nguyên vẹn <strong>100%</strong> và nhận trọn tiền công + thưởng!
      </p>
      <canvas id="deliveryCanvas" width="520" height="230"></canvas>
      <div class="delivery-controls">
        <button id="laneUpBtn" class="btn-ghost" type="button">⬆️ Làn Trên</button>
        <div style="text-align: center; font-size: 0.76rem; color: #94a3b8; align-self: center;" id="deliveryDistText">Quãng đường: 0%</div>
        <button id="laneDownBtn" class="btn-ghost" type="button">⬇️ Làn Dưới</button>
      </div>
    </div>
  </div>

  <!-- MODAL 5: XÁC NHẬN CHƠI LẠI TỪ ĐẦU -->
  <div id="resetConfirmModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="resetModalTitle">
    <div class="modal-card" style="max-width: 420px;">
      <div class="modal-header">
        <h2 id="resetModalTitle">🔄 Xác Nhận Chơi Lại Từ Đầu</h2>
        <button id="closeResetModalBtn" class="btn-ghost" type="button">✕ Đóng</button>
      </div>
      <p id="resetConfirmBody" style="font-size: 0.86rem; line-height: 1.5; color: #cbd5e1;">
        Bạn có chắc chắn muốn xóa toàn bộ dữ liệu đã lưu (vốn, điểm uy tín, số ngày đã chơi, kỹ năng nâng cấp, hợp đồng hoàn thành và cấu hình hiện tại) để bắt đầu lại từ đầu không?
      </p>
      <div class="modal-footer">
        <button id="cancelResetBtn" class="btn-ghost" type="button">Hủy bỏ</button>
        <button id="confirmResetBtn" class="btn-action" type="button" style="background: #dc2626; color: #fff;">Xóa dữ liệu &amp; Chơi lại</button>
      </div>
    </div>
  </div>

  <!-- MODAL 6: SỔ TAY UPDATE / NHẬT KÝ PHIÊN BẢN -->
  <div id="changelogModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="changelogModalTitle">
    <div class="modal-card" style="max-width: 580px;">
      <div class="modal-header">
        <h2 id="changelogModalTitle">📜 Sổ Tay Update — Nhật Ký Phiên Bản</h2>
        <button id="closeChangelogBtn" class="btn-ghost" type="button">✕ Đóng</button>
      </div>
      <div id="changelogBody" class="changelog-scroll"></div>
      <div class="modal-footer">
        <button id="closeChangelogFooterBtn" class="btn-action btn-power" type="button" style="padding: 8px 18px;">✓ Đã hiểu</button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      "use strict";

      const STORAGE_KEY = "tiem_sua_may_tinh_save_v2";

      // 1. DANH MỤC 9 NHÓM LINH KIỆN (BAO GỒM MÀN HÌNH MONITOR)
      const CATEGORIES = [
        { id: "cpu", label: "CPU" },
        { id: "mb", label: "Mainboard" },
        { id: "ram", label: "RAM" },
        { id: "cooler", label: "Tản nhiệt" },
        { id: "gpu", label: "GPU (VGA)" },
        { id: "storage", label: "Ổ lưu trữ" },
        { id: "psu", label: "Nguồn PSU" },
        { id: "case", label: "Vỏ Case" },
        { id: "monitor", label: "Màn hình" }
      ];

      // 2. KHO LINH KIỆN PHONG PHÚ ĐA PHÂN KHÚC (40 MÓN)
      const PARTS_DB = {
        cpu: [
          { id: "cpu_i3_12100f", name: "Intel Core i3-12100F", socket: "LGA1700", tdp: 65, score: 24, price: 2150000, specs: "4 Nhân 8 Luồng • LGA1700 • 65W" },
          { id: "cpu_i5_13400f", name: "Intel Core i5-13400F", socket: "LGA1700", tdp: 95, score: 45, price: 4650000, specs: "10 Nhân 16 Luồng • LGA1700 • 95W" },
          { id: "cpu_i7_14700k", name: "Intel Core i7-14700K", socket: "LGA1700", tdp: 190, score: 78, price: 9800000, specs: "20 Nhân 28 Luồng • LGA1700 • 190W" },
          { id: "cpu_u7_265k", name: "Intel Core Ultra 7 265K", socket: "LGA1851", tdp: 175, score: 84, price: 10900000, specs: "20 Nhân AI NPU • LGA1851 • 175W" },
          { id: "cpu_r5_5600", name: "AMD Ryzen 5 5600", socket: "AM4", tdp: 65, score: 34, price: 2950000, specs: "6 Nhân 12 Luồng • AM4 • 65W" },
          { id: "cpu_r7_7800x3d", name: "AMD Ryzen 7 7800X3D", socket: "AM5", tdp: 120, score: 86, price: 9600000, specs: "8 Nhân 3D V-Cache • AM5 • 120W" }
        ],
        mb: [
          { id: "mb_h610", name: "ASUS PRIME H610M-K D4", socket: "LGA1700", ddr: "DDR4", price: 1850000, aes: 8, specs: "LGA1700 • DDR4 • mATX" },
          { id: "mb_b660", name: "MSI MAG B660M MORTAR", socket: "LGA1700", ddr: "DDR4", price: 3250000, aes: 14, specs: "LGA1700 • DDR4 • Tản VRM lớn" },
          { id: "mb_z790", name: "GIGABYTE Z790 AORUS ELITE", socket: "LGA1700", ddr: "DDR5", price: 5900000, aes: 22, specs: "LGA1700 • DDR5 • WiFi 6E" },
          { id: "mb_z890", name: "ASUS ROG STRIX Z890-F", socket: "LGA1851", ddr: "DDR5", price: 8500000, aes: 26, specs: "LGA1851 • DDR5 • PCIe 5.0" },
          { id: "mb_b550", name: "MSI B550M PRO-VDH WIFI", socket: "AM4", ddr: "DDR4", price: 2450000, aes: 12, specs: "AM4 • DDR4 • WiFi" },
          { id: "mb_b650", name: "ASUS TUF GAMING B650-PLUS", socket: "AM5", ddr: "DDR5", price: 4750000, aes: 20, specs: "AM5 • DDR5 • M.2 Gen5" }
        ],
        ram: [
          { id: "ram_16_d4", name: "Kingston Fury 16GB (2x8GB) D4", ddr: "DDR4", gb: 16, score: 12, price: 990000, aes: 8, specs: "DDR4 3200MHz • Tản thép" },
          { id: "ram_32_d4", name: "Corsair Vengeance RGB 32GB D4", ddr: "DDR4", gb: 32, score: 19, price: 1950000, aes: 15, specs: "DDR4 3600MHz • LED RGB" },
          { id: "ram_32_d5", name: "G.Skill Trident Z5 RGB 32GB D5", ddr: "DDR5", gb: 32, score: 26, price: 3250000, aes: 20, specs: "DDR5 6000MHz • LED RGB" },
          { id: "ram_64_d5", name: "Corsair Dominator Titanium 64GB", ddr: "DDR5", gb: 64, score: 34, price: 6400000, aes: 25, specs: "DDR5 6400MHz • Workstation" }
        ],
        cooler: [
          { id: "cool_stock", name: "Tản Nhiệt Khí Tiêu Chuẩn", cooling: 75, height: 65, isAio: false, price: 250000, aes: 4, specs: "Cao 65mm • Phù hợp CPU ≤ 75W" },
          { id: "cool_tower1", name: "ID-COOLING SE-214-XT ARGB", cooling: 135, height: 150, isAio: false, price: 490000, aes: 12, specs: "Cao 150mm • 4 ống đồng • ARGB" },
          { id: "cool_dual_air", name: "DeepCool AK620 Dual Tower", cooling: 210, height: 160, isAio: false, price: 1450000, aes: 16, specs: "Cao 160mm • Tháp đôi hiệu suất cao" },
          { id: "cool_aio240", name: "Tản Nước AIO 240mm ARGB", cooling: 230, height: 55, isAio: true, price: 2250000, aes: 24, specs: "Rad 240mm • Bơm ARGB cực mát" },
          { id: "cool_aio360", name: "NZXT Kraken Elite 360mm LCD", cooling: 290, height: 55, isAio: true, price: 5400000, aes: 32, specs: "Rad 360mm • Màn hình LCD 2.36\"" }
        ],
        gpu: [
          { id: "gpu_gtx1650", name: "NVIDIA GTX 1650 4GB", tdp: 75, length: 205, score: 22, price: 3400000, aes: 8, specs: "Dài 205mm • 75W • Tiết kiệm điện" },
          { id: "gpu_rx6600", name: "AMD Radeon RX 6600 8GB", tdp: 132, length: 240, score: 42, price: 5100000, aes: 12, specs: "Dài 240mm • 132W • Full HD 1080p" },
          { id: "gpu_rtx4060ti", name: "NVIDIA RTX 4060 Ti 8GB", tdp: 160, length: 265, score: 62, price: 9600000, aes: 18, specs: "Dài 265mm • 160W • DLSS 3" },
          { id: "gpu_rtx4070s", name: "NVIDIA RTX 4070 SUPER 12GB", tdp: 220, length: 300, score: 84, price: 15800000, aes: 24, specs: "Dài 300mm • 220W • Gaming 2K" },
          { id: "gpu_rtx4090", name: "ROG Strix RTX 4090 OC 24GB", tdp: 450, length: 358, score: 130, price: 46500000, aes: 34, specs: "Dài 358mm • 450W • 4K & AI" }
        ],
        storage: [
          { id: "ssd_500", name: "SSD NVMe PCIe Gen3 500GB", gb: 500, score: 10, price: 890000, specs: "Đọc 3200MB/s • Khởi động nhanh" },
          { id: "ssd_1tb", name: "Samsung 980 PRO 1TB Gen4", gb: 1000, score: 18, price: 2150000, specs: "Đọc 7000MB/s • NVMe Gen4" },
          { id: "ssd_2tb", name: "WD Black SN850X 2TB Gen4", gb: 2000, score: 25, price: 3950000, specs: "Đọc 7300MB/s • Lưu trữ lớn" }
        ],
        psu: [
          { id: "psu_450", name: "Nguồn 450W 80 Plus", capacity: 450, price: 750000, aes: 4, specs: "Công suất thực 450W" },
          { id: "psu_550", name: "Cooler Master MWE 550W Bronze", capacity: 550, price: 1150000, aes: 8, specs: "550W • 80 Plus Bronze" },
          { id: "psu_650", name: "Corsair CX650 650W Bronze", capacity: 650, price: 1550000, aes: 12, specs: "650W • Dây đen dẹt gọn gàng" },
          { id: "psu_850", name: "MSI MPG A850G PCIE5 850W Gold", capacity: 850, price: 2950000, aes: 18, specs: "850W Gold • Chuẩn ATX 3.0" },
          { id: "psu_1200", name: "ASUS ROG Thor 1200W Platinum", capacity: 1200, price: 7200000, aes: 28, specs: "1200W Platinum • Màn hình OLED" }
        ],
        case: [
          { id: "case_itx", name: "Vỏ Mini-ITX Gọn Nhẹ", maxGpu: 270, maxCooler: 152, support360: false, price: 950000, aes: 12, specs: "GPU ≤ 270mm • Tản khí ≤ 152mm" },
          { id: "case_mid", name: "Vỏ Mid-Tower Lưới Thoáng", maxGpu: 330, maxCooler: 165, support360: false, price: 1450000, aes: 20, specs: "GPU ≤ 330mm • 3 Fan ARGB sẵn" },
          { id: "case_fish", name: "Vỏ Bể Cá Kính Cong Panaroma", maxGpu: 400, maxCooler: 180, support360: true, price: 3100000, aes: 34, specs: "GPU ≤ 400mm • Hỗ trợ AIO 360mm" }
        ],
        monitor: [
          { id: "mon_24_fhd", name: "Màn hình 24\" FHD 100Hz IPS", res: "1080p", hz: 100, sizeLabel: "24\" IPS", price: 2350000, aes: 10, specs: "24 inch • Full HD • 100Hz IPS" },
          { id: "mon_27_qhd", name: "Màn hình Gaming 27\" 2K 180Hz", res: "1440p", hz: 180, sizeLabel: "27\" 2K", price: 5450000, aes: 18, specs: "27 inch • 2K QHD • 180Hz 1ms" },
          { id: "mon_32_oled", name: "Màn hình 32\" 4K QD-OLED 240Hz", res: "4K", hz: 240, sizeLabel: "32\" OLED", price: 19500000, aes: 30, specs: "32 inch • 4K Ultra HD • QD-OLED" },
          { id: "mon_34_uw", name: "Màn hình Cong 34\" UltraWide WQHD", res: "UWQHD", hz: 165, sizeLabel: "34\" Cong", price: 8900000, aes: 24, specs: "34 inch 21:9 • 165Hz • Đồ họa" }
        ]
      };

      // 3. KỸ NĂNG NÂNG CẤP CỬA HÀNG
      const UPGRADES = [
        {
          id: "upg_paste",
          title: "Keo Tản Nhiệt Kim Cương Lỏng",
          desc: "Giảm thêm 6°C nhiệt độ CPU khi chạy Full-Load ở mọi đơn hàng.",
          cost: 2500000
        },
        {
          id: "upg_cable",
          title: "Bộ Dây Nguồn Bọc Dù Cao Cấp",
          desc: "Tăng thêm +15% điểm Thẩm Mỹ & Đi Dây cho mọi thùng máy.",
          cost: 3000000
        },
        {
          id: "upg_bios",
          title: "Chứng Chỉ Ép Xung BIOS Pro",
          desc: "Tăng +10% điểm hiệu năng 3DMark khi chạy Benchmark.",
          cost: 4500000
        }
      ];

      // 4A. HỢP ĐỒNG LẮP MÁY MỚI
      const ORDERS = [
        {
          id: "student_basic",
          shortTitle: "Đơn #1: Sinh Viên",
          title: "PC Học Tập & Lập Trình Kèm Màn Hình",
          client: "Bạn Minh (Sinh viên IT)",
          desc: "Mình cần trọn bộ PC và màn hình học tập, code mượt, ổn định trong ngân sách 14.500.000₫.",
          budget: 14500000,
          minScore: 60,
          minAesthetics: 65,
          requireGpu: false,
          requireAio: false,
          reqRep: 0,
          rewardMoney: 3200000,
          rewardRep: 15,
          reqs: [
            "Ngân sách tối đa: 14.500.000₫ (gồm cả Màn hình)",
            "Điểm hiệu năng 3DMark ≥ 60",
            "Lắp đủ 9 linh kiện, hoàn tất 5 bước vật lý & cài OS"
          ]
        },
        {
          id: "net_cafe",
          shortTitle: "Đơn #2: Tiệm Net",
          title: "Dàn PC Gaming Esports Full Set",
          client: "Anh Tuấn (Chủ Cyber Game)",
          desc: "Lắp trọn bộ chiến Valorant, FC Online và CS2 mượt mà kèm màn hình Gaming, tối đa 22.000.000₫.",
          budget: 22000000,
          minScore: 105,
          minAesthetics: 72,
          requireGpu: true,
          requireAio: false,
          reqRep: 110,
          rewardMoney: 4800000,
          rewardRep: 20,
          reqs: [
            "Ngân sách tối đa: 22.000.000₫",
            "Bắt buộc có Card đồ họa rời (GPU) + Màn hình",
            "Điểm hiệu năng 3DMark ≥ 105 & Thẩm mỹ ≥ 72%"
          ]
        },
        {
          id: "streamer_rgb",
          shortTitle: "Đơn #3: Streamer",
          title: "PC Streamer Bể Cá Kính Cong & Tản Nước",
          client: "Linh Nhi (Streamer)",
          desc: "Cần bộ máy vỏ bể cá lung linh có tản nhiệt nước AIO, RAM 32GB và màn hình sắc nét để livestream.",
          budget: 38000000,
          minScore: 165,
          minAesthetics: 88,
          requireGpu: true,
          requireAio: true,
          reqRep: 125,
          rewardMoney: 7500000,
          rewardRep: 25,
          reqs: [
            "Ngân sách tối đa: 38.000.000₫",
            "Bắt buộc dùng Tản nhiệt nước AIO + GPU rời",
            "Điểm hiệu năng ≥ 165 & Thẩm mỹ đi dây ≥ 88%"
          ]
        },
        {
          id: "ai_workstation",
          shortTitle: "Đơn #4: AI Lab VIP",
          title: "Siêu Máy Trạm Render 4K & AI Deep Learning",
          client: "Studio Đồ Họa 3D Sài Gòn",
          desc: "Cần cấu hình đỉnh cao RTX 4090, 64GB DDR5 và màn hình lớn để render kiến trúc 4K liên tục.",
          budget: 96000000,
          minScore: 265,
          minAesthetics: 92,
          requireGpu: true,
          requireAio: true,
          reqRep: 145,
          rewardMoney: 16000000,
          rewardRep: 40,
          reqs: [
            "Ngân sách tối đa: 96.000.000₫",
            "Điểm hiệu năng ≥ 265 • Nhiệt độ Full-Load ≤ 78°C",
            "Thẩm mỹ & Đi dây đạt từ 92% trở lên"
          ]
        }
      ];

      // 4B. DANH SÁCH CA SỬA MÁY & TƯƠNG TÁC KHÁCH HÀNG
      const REPAIR_CASES = [
        {
          id: "rep_no_boot_ram",
          shortTitle: "Ca #1: Lỗi RAM Đen Màn",
          title: "Sửa Máy Bật Quạt Quay Nhưng Màn Hình Đen",
          client: "Anh Hùng (Kế toán)",
          symptom: "Sáng nay bấm nút nguồn quạt vẫn quay vù vù mà màn hình đen thui, mainboard báo đèn vàng DRAM.",
          faultReason: "Thanh RAM cũ bị oxy hóa chân tiếp xúc & lỗi chip nhớ.",
          rewardMoney: 1650000,
          rewardRep: 18,
          presetBuild: {
            case: "case_mid",
            mb: "mb_b660",
            cpu: "cpu_i5_13400f",
            cooler: "cool_tower1",
            ram: null,
            gpu: "gpu_gtx1650",
            storage: "ssd_500",
            psu: "psu_550",
            monitor: "mon_24_fhd"
          },
          dialogues: [
            {
              ask: "💬 Hỏi: Trước khi tắt hẳn máy có phát tiếng bíp hay hiện màn hình xanh không anh?",
              reply: "Khách: Có nha thợ ơi, hôm qua đang mở file Excel nặng thì đứng hình, nay bật lên không nhận RAM nữa!"
            },
            {
              ask: "💬 Tư vấn: Em sẽ lắp thanh RAM mới chuẩn DDR4 và test lại toàn bộ hệ thống nhé?",
              reply: "Khách: Ok em, miễn chạy ổn định là anh gửi đủ tiền công + thưởng thêm uy tín cho tiệm!"
            }
          ]
        },
        {
          id: "rep_overheat_paste",
          shortTitle: "Ca #2: Quá Nhiệt Sập Nguồn",
          title: "Sửa PC Chơi Game 5 Phút Tự Tắt Nguồn Vì Nóng",
          client: "Em Nam (Học sinh cấp 3)",
          symptom: "Em vừa vào trận Valorant được 5 phút là máy nóng rực rồi tắt phụp luôn ạ.",
          faultReason: "Keo tản nhiệt CPU đã khô cứng 100%, truyền nhiệt kém.",
          rewardMoney: 1450000,
          rewardRep: 16,
          presetBuild: {
            case: "case_mid",
            mb: "mb_b550",
            cpu: "cpu_r5_5600",
            cooler: "cool_tower1",
            ram: "ram_16_d4",
            gpu: "gpu_rx6600",
            storage: "ssd_500",
            psu: "psu_550",
            monitor: "mon_27_qhd"
          },
          needPasteRepair: true,
          dialogues: [
            {
              ask: "💬 Hỏi: Máy này em mua lâu chưa và đã vệ sinh tra keo tản nhiệt lần nào chưa?",
              reply: "Khách: Dạ gần 3 năm rồi em chưa mở nắp kính ra vệ sinh lần nào luôn anh ơi!"
            },
            {
              ask: "💬 Báo giá: Anh sẽ vệ sinh và vẽ lớp keo tản nhiệt mới lên CPU (Bước 3) rồi test stress nhé!",
              reply: "Khách: Dạ vâng, anh làm giúp em để tối nay em kịp leo rank cùng team ạ!"
            }
          ]
        },
        {
          id: "rep_dead_psu",
          shortTitle: "Ca #3: Yếu Nguồn Khi Render",
          title: "Sửa Máy Dựng Phim Sập Nguồn Khi Xuất Video",
          client: "Chị Mai (Editor Freelancer)",
          symptom: "Mỗi lần chị bấm Export video 4K là cả thùng máy tắt ngóm, phải rút dây điện cắm lại mới bật được.",
          faultReason: "Nguồn 450W quá yếu so với tải đỉnh của CPU + RTX 4060 Ti.",
          rewardMoney: 2400000,
          rewardRep: 24,
          presetBuild: {
            case: "case_fish",
            mb: "mb_b660",
            cpu: "cpu_i7_14700k",
            cooler: "cool_aio240",
            ram: "ram_32_d4",
            gpu: "gpu_rtx4060ti",
            storage: "ssd_1tb",
            psu: "psu_450",
            monitor: "mon_27_qhd"
          },
          dialogues: [
            {
              ask: "💬 Kiểm tra: Dàn i7 + RTX 4060 Ti ngốn hơn 470W mà nguồn cũ chỉ có 450W nên bị sập bảo vệ quá tải!",
              reply: "Khách: Thảo nào! Nhờ em thay giúp chị bộ nguồn từ 650W trở lên và cắm lại dây nguồn chắc chắn nhé."
            },
            {
              ask: "💬 Xác nhận: Em sẽ thay PSU công suất thực cao hơn và chạy test 3DMark kiểm tra ổn định.",
              reply: "Khách: Cảm ơn tiệm nhiều, làm xong giao giúp chị đúng hẹn nhé!"
            }
          ]
        },
        {
          id: "rep_corrupt_os",
          shortTitle: "Ca #4: Lỗi Windows BSOD",
          title: "Cứu Dữ Liệu & Cài Lại Hệ Điều Hành Chuẩn",
          client: "Chú Bảy (Chủ tiệm tạp hóa)",
          symptom: "Màn hình cứ hiện chữ xanh lè rồi khởi động lại vòng lặp, không vào được phần mềm bán hàng.",
          faultReason: "Phân vùng khởi động Windows lỗi sau cúp điện, cần cài lại OS & Driver sạch.",
          rewardMoney: 1850000,
          rewardRep: 20,
          presetBuild: {
            case: "case_itx",
            mb: "mb_h610",
            cpu: "cpu_i3_12100f",
            cooler: "cool_stock",
            ram: "ram_16_d4",
            gpu: "gpu_gtx1650",
            storage: "ssd_500",
            psu: "psu_450",
            monitor: "mon_24_fhd"
          },
          needOsReinstall: true,
          dialogues: [
            {
              ask: "💬 Hỏi: Hôm qua nhà chú có bị cúp điện đột ngột lúc máy đang cập nhật Windows không ạ?",
              reply: "Khách: Đúng rồi cháu! Cúp điện cái rụp xong mở lên là bị màn hình xanh tới giờ luôn."
            },
            {
              ask: "💬 Giải pháp: Cháu sẽ cắm USB Boot cài lại hệ điều hành mới và cài đủ Driver cho chú nhé!",
              reply: "Khách: Tốt quá, làm xong cháu chạy kiểm tra ngon lành giúp chú nha!"
            }
          ]
        }
      ];

      // 4C. SỔ TAY UPDATE / NHẬT KÝ PHIÊN BẢN (SONG NGỮ VI / EN)
      const CHANGELOG_DATA = [
        {
          ver: "v1.5 — Latest",
          tagVi: "Mới nhất",
          tagEn: "Latest",
          latest: true,
          itemsVi: [
            "Thêm Sổ tay Update (Changelog) song ngữ Việt – Anh ngay trên thanh công cụ.",
            "Hoàn thiện dịch thuật 100% giao diện, 40 linh kiện, hợp đồng, ca sửa chữa & mini-game.",
            "Tối ưu lưu tự động qua localStorage để triển khai mượt mà trên GitHub Pages."
          ],
          itemsEn: [
            "Added bilingual Vietnamese – English Update Notebook (Changelog) in the top bar.",
            "Completed 100% localization across UI, 40 parts, contracts, repair dialogues & mini-games.",
            "Optimized localStorage auto-save for seamless deployment on GitHub Pages."
          ]
        },
        {
          ver: "v1.4",
          tagVi: "An ninh & Ngày/Đêm",
          tagEn: "Security & Day/Night",
          latest: false,
          itemsVi: [
            "Thêm chu kỳ Ngày & Đêm vô hạn (chơi xuyên suốt từ Ngày 1 tới Ngày 4000+).",
            "Sự kiện trộm đêm chỉ xuất hiện vào buổi tối (19:00 – 05:00) với thời gian giãn cách hợp lý.",
            "Hỗ trợ nhấn phím [P] hoặc bấm nút Gọi Cảnh Sát không giới hạn số lần bắt trộm."
          ],
          itemsEn: [
            "Added infinite Day & Night cycle (play endlessly from Day 1 to Day 4000+).",
            "Night thief break-ins occur strictly during evening hours (19:00 – 05:00) with anti-spam cooldown.",
            "Added unlimited Police calls via [P] hotkey or button to catch thieves and earn rewards."
          ]
        },
        {
          ver: "v1.3",
          tagVi: "Sửa máy & Tiếp khách",
          tagEn: "Repair & Clients",
          latest: false,
          itemsVi: [
            "Bổ sung chế độ Sửa Máy & Tiếp Khách với 4 ca bệnh phần cứng/phần mềm thực tế.",
            "Thêm khung hội thoại tương tác trực tiếp với khách hàng để chẩn đoán và báo giá."
          ],
          itemsEn: [
            "Added Repair & Clients mode featuring 4 realistic hardware/software diagnostic cases.",
            "Added interactive client dialogue box to ask symptoms, advise fixes, and quote repairs."
          ]
        },
        {
          ver: "v1.2",
          tagVi: "Màn hình & Cài OS",
          tagEn: "Monitor & OS Setup",
          latest: false,
          itemsVi: [
            "Thêm danh mục thứ 9: Màn hình (Monitor) hiển thị trực tiếp cạnh thùng máy trên bàn kỹ thuật.",
            "Nâng cấp quy trình vật lý lên 5 bước (thêm bước cắm cáp xuất hình DisplayPort/HDMI).",
            "Mô phỏng cài đặt Windows 11 Pro Lite, Win 11 Gaming Edition & Ubuntu Studio LTS."
          ],
          itemsEn: [
            "Added 9th category: Monitors rendered live next to the PC tower on the workbench.",
            "Expanded physical assembly to 5 steps (added DisplayPort/HDMI cable connection).",
            "Simulated installing Windows 11 Pro Lite, Win 11 Gaming Edition & Ubuntu Studio LTS."
          ]
        },
        {
          ver: "v1.0 – v1.1",
          tagVi: "Nền tảng cốt lõi",
          tagEn: "Core Foundation",
          latest: false,
          itemsVi: [
            "Ra mắt hệ thống kéo thả 40 linh kiện PC, kiểm tra tương thích Socket/DDR/PSU & mini-game vẽ keo tản nhiệt.",
            "Tích hợp âm thanh Web Audio API, tùy chỉnh màu LED RGB và mini-game lái xe giao máy cho khách."
          ],
          itemsEn: [
            "Launched drag-and-drop system for 40 PC components, Socket/DDR/PSU checks & thermal paste mini-game.",
            "Integrated Web Audio API sound effects, customizable RGB lighting & delivery van mini-game."
          ]
        }
      ];

      // 5. TRẠNG THÁI ỨNG DỤNG
      const state = {
        lang: "vi", // "vi" | "en"
        mode: "career", // "career" | "repair" | "sandbox"
        leftTab: "orders",
        wallet: 15000000,
        rep: 100,
        day: 1,
        minuteOfDay: 480, // 08:00 sáng (480 phút), không giới hạn số ngày (có thể chơi tới ngày 4000+...)
        thievesCaught: 0, // Tổng số lần đã gọi cảnh sát bắt trộm (không giới hạn số lần)
        lastThiefGameDay: -20, // Giãn cách ngày trong game giữa các lần trộm để không spam
        lastThiefRealMs: 0, // Giãn cách thời gian thực tối thiểu (ms)
        thiefActive: false,
        thiefCountdown: 12,
        thiefTargetDesc: "",
        activeOrderId: "student_basic",
        activeRepairId: "rep_no_boot_ram",
        repairChatLog: [],
        completedOrders: new Set(),
        completedRepairs: new Set(),
        ownedUpgrades: new Set(),
        activeCategory: "cpu",
        draggedPart: null,
        poweredOn: false,
        rgbColor: "#06b6d4",
        selectedOs: "Windows 11 Pro Lite",
        usbPlugged: false,
        osInstalled: false,
        driverInstalled: false,
        benchCompleted: false,
        lastEvalResult: null,
        build: {
          case: null,
          mb: null,
          cpu: null,
          cooler: null,
          ram: null,
          gpu: null,
          storage: null,
          psu: null,
          monitor: null
        },
        physical: {
          glassOpen: false,
          cpuAligned: false,
          pastePercent: 0,
          cablesConnected: false,
          displayCableConnected: false
        }
      };

      function t(key, vars) {
        const dict = I18N[state.lang] || I18N.vi;
        let str = dict[key] || I18N.vi[key] || key;
        if (vars) {
          Object.keys(vars).forEach((k) => {
            str = str.replace(new RegExp(`\\{${k}\\}`, "g"), String(vars[k]));
          });
        }
        return str;
      }

      // HỆ THỐNG ÂM THANH WEB AUDIO API (TẮT MẶC ĐỊNH)
      const AudioFX = {
        enabled: false,
        ctx: null,
        fanOsc: null,
        fanGain: null,
        ensureCtx() {
          if (!this.ctx) {
            const Ctx = window.AudioContext || window.webkitAudioContext;
            if (Ctx) this.ctx = new Ctx();
          }
          if (this.ctx && this.ctx.state === "suspended") {
            this.ctx.resume();
          }
        },
        toggle() {
          this.enabled = !this.enabled;
          if (this.enabled) {
            this.ensureCtx();
            this.playSelect();
          } else {
            this.stopFanHum();
          }
          return this.enabled;
        },
        tone(freq, dur, type = "sine", vol = 0.07, delay = 0) {
          if (!this.enabled || !this.ctx) return;
          const now = this.ctx.currentTime + delay;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(vol, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + dur);
        },
        playSelect() {
          this.tone(540, 0.08, "sine", 0.05, 0);
        },
        playSnap() {
          this.tone(320, 0.06, "triangle", 0.08, 0);
          this.tone(680, 0.1, "sine", 0.07, 0.05);
        },
        playCablePlug() {
          this.tone(240, 0.08, "square", 0.05, 0);
          this.tone(480, 0.12, "triangle", 0.07, 0.06);
        },
        playOsDoneChime() {
          [523.25, 659.25, 783.99, 1046.5].forEach((f, idx) => {
            this.tone(f, 0.22, "triangle", 0.08, idx * 0.09);
          });
        },
        playBump() {
          this.tone(110, 0.18, "sawtooth", 0.09, 0);
        },
        playPoliceSiren() {
          this.tone(780, 0.18, "sawtooth", 0.09, 0);
          this.tone(580, 0.22, "sawtooth", 0.09, 0.18);
          this.tone(780, 0.18, "sawtooth", 0.09, 0.4);
          this.tone(580, 0.24, "sawtooth", 0.09, 0.58);
        },
        playError() {
          this.tone(175, 0.22, "sawtooth", 0.08, 0);
          this.tone(125, 0.28, "sawtooth", 0.08, 0.18);
        },
        startFanHum() {
          if (!this.enabled || !this.ctx || this.fanOsc) return;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(92, this.ctx.currentTime);
          gain.gain.setValueAtTime(0.022, this.ctx.currentTime);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start();
          this.fanOsc = osc;
          this.fanGain = gain;
        },
        stopFanHum() {
          if (this.fanOsc) {
            try { this.fanOsc.stop(); } catch (e) {}
            this.fanOsc = null;
            this.fanGain = null;
          }
        }
      };

      // DOM REFERENCES
      const careerModeBtn = document.getElementById("careerModeBtn");
      const repairModeBtn = document.getElementById("repairModeBtn");
      const sandboxModeBtn = document.getElementById("sandboxModeBtn");
      const dayIcon = document.getElementById("dayIcon");
      const dayCounterText = document.getElementById("dayCounterText");
      const nextDayBtn = document.getElementById("nextDayBtn");
      const thiefBanner = document.getElementById("thiefBanner");
      const thiefCaughtBadge = document.getElementById("thiefCaughtBadge");
      const thiefDescText = document.getElementById("thiefDescText");
      const thiefTimerText = document.getElementById("thiefTimerText");
      const callPoliceBtn = document.getElementById("callPoliceBtn");
      const walletDisplay = document.getElementById("walletDisplay");
      const repDisplay = document.getElementById("repDisplay");
      const autoSaveBadge = document.getElementById("autoSaveBadge");
      const changelogBtn = document.getElementById("changelogBtn");
      const langToggleBtn = document.getElementById("langToggleBtn");
      const soundBtn = document.getElementById("soundBtn");
      const resetSaveBtn = document.getElementById("resetSaveBtn");

      const tabOrdersBtn = document.getElementById("tabOrdersBtn");
      const tabUpgradesBtn = document.getElementById("tabUpgradesBtn");
      const ordersPanel = document.getElementById("ordersPanel");
      const upgradesPanel = document.getElementById("upgradesPanel");
      const orderTabs = document.getElementById("orderTabs");
      const orderBrief = document.getElementById("orderBrief");
      const repairInteractionPanel = document.getElementById("repairInteractionPanel");
      const repairChatBox = document.getElementById("repairChatBox");
      const dialogChoices = document.getElementById("dialogChoices");
      const upgradeList = document.getElementById("upgradeList");

      const totalCostMetric = document.getElementById("totalCostMetric");
      const wattMetric = document.getElementById("wattMetric");
      const tempMetric = document.getElementById("tempMetric");
      const aesMetric = document.getElementById("aesMetric");

      const installedCount = document.getElementById("installedCount");
      const caseStage = document.getElementById("caseStage");
      const svgDropZone = document.getElementById("svgDropZone");
      const physProgressText = document.getElementById("physProgressText");
      const stepGlassBtn = document.getElementById("stepGlassBtn");
      const stepCpuLockBtn = document.getElementById("stepCpuLockBtn");
      const stepPasteBtn = document.getElementById("stepPasteBtn");
      const stepCableBtn = document.getElementById("stepCableBtn");
      const stepDisplayCableBtn = document.getElementById("stepDisplayCableBtn");
      const compatBox = document.getElementById("compatBox");
      const clearBuildBtn = document.getElementById("clearBuildBtn");
      const openOsBtn = document.getElementById("openOsBtn");
      const powerOnBtn = document.getElementById("powerOnBtn");

      const catTabs = document.getElementById("catTabs");
      const partsList = document.getElementById("partsList");

      const pasteModal = document.getElementById("pasteModal");
      const pasteCanvas = document.getElementById("pasteCanvas");
      const pasteCtx = pasteCanvas.getContext("2d");
      const pasteModalPct = document.getElementById("pasteModalPct");

      const osModal = document.getElementById("osModal");
      const usbStatusText = document.getElementById("usbStatusText");
      const osConsoleLog = document.getElementById("osConsoleLog");
      const osVisualStage = document.getElementById("osVisualStage");
      const osProgressFill = document.getElementById("osProgressFill");

      const benchModal = document.getElementById("benchModal");
      const bootLog = document.getElementById("bootLog");
      const resScore = document.getElementById("resScore");
      const resTemp = document.getElementById("resTemp");
      const resOsStatus = document.getElementById("resOsStatus");
      const resBudget = document.getElementById("resBudget");
      const verdictBanner = document.getElementById("verdictBanner");
      const goDeliveryBtn = document.getElementById("goDeliveryBtn");

      const deliveryModal = document.getElementById("deliveryModal");
      const deliveryCanvas = document.getElementById("deliveryCanvas");
      const deliveryCtx = deliveryCanvas.getContext("2d");
      const deliveryHud = document.getElementById("deliveryHud");
      const deliveryDistText = document.getElementById("deliveryDistText");

      const resetConfirmModal = document.getElementById("resetConfirmModal");
      const changelogModal = document.getElementById("changelogModal");
      const changelogBody = document.getElementById("changelogBody");

      // TỪ ĐIỂN SONG NGỮ VIỆT - ANH (VI / EN) PHỦ KÍN 100% GIAO DIỆN & DỮ LIỆU ĐỘNG
      const I18N = {
        vi: {
          pageTitle: "Tiệm sửa máy tính - Lắp Ráp, Sửa Chữa & Chống Trộm Ngày Đêm",
          brandTitle: "Tiệm sửa máy tính",
          brandSub: "Lắp Ráp • Sửa Chữa • Cài OS • Chống Trộm Ngày Đêm",
          careerMode: "💼 Hợp Đồng Lắp Mới",
          repairMode: "🩺 Sửa Máy & Tiếp Khách",
          sandboxMode: "🛠️ Tự Do",
          dayLabel: "Ngày",
          nightTag: "Ban Đêm",
          dayTag: "Ban Ngày",
          nextDay: "⏭️ Sang ngày mới",
          wallet: "Vốn",
          rep: "Uy tín",
          autoSave: "💾 Lưu tự động",
          savedFlash: "💾 Đã lưu",
          changelogBtn: "📜 Sổ tay Update",
          changelogModalTitle: "📜 Sổ Tay Update — Nhật Ký Phiên Bản",
          gotItBtn: "✓ Đã hiểu",
          soundOff: "🔇 Âm thanh: Tắt",
          soundOn: "🔊 Âm thanh: Bật",
          resetSave: "🔄 Chơi lại từ đầu",
          tabOrders: "📋 Công Việc & Khách",
          tabUpgrades: "⚡ Nâng Cấp Kỹ Năng",
          totalCost: "Tổng Chi Phí Bộ Máy",
          wattMetric: "Tải Điện / Công Suất PSU",
          tempMetric: "Nhiệt Độ Dự Kiến",
          aesMetric: "Thẩm Mỹ & Đi Dây",
          workbenchTitle: "🖥️ Bàn Kỹ Thuật (Kéo thả linh kiện vào PC & Màn hình)",
          dropHint: "⬇️ Thả linh kiện vào vùng phát sáng",
          installedSuffix: "đã lắp",
          rgbLabel: "🌈 Màu LED RGB Thùng Máy:",
          assemblyTitle: "🔧 Quy Trình Lắp Ráp Vật Lý (5 Bước)",
          completedSuffix: "hoàn tất",
          step1: "1. Mở kính",
          step2: "2. Khớp ngàm CPU",
          step3: "3. Tra keo",
          step4: "4. Cắm dây nguồn",
          step5: "5. Cáp màn hình",
          clearBuild: "🗑️ Tháo Hết",
          openOs: "💿 Cài OS & Driver",
          powerOn: "⚡ Bật Nguồn & Test",
          partsTitle: "📦 Kho Linh Kiện & Màn Hình",
          partsHint: "Kéo thả hoặc chạm để lắp",
          dragTag: "Kéo thả",
          installBtn: "Lắp vào",
          removeBtn: "Tháo ra",
          needRep: "🔒 Cần {rep} uy tín",
          budgetTag: "Vốn",
          repairPayTag: "Công sửa",
          clientLabel: "👤 Khách hàng",
          ownedTag: "✓ Đã sở hữu",
          emptyHint: "💡 Hãy chọn hoặc kéo thả linh kiện từ kho bên phải vào Bàn Kỹ Thuật để bắt đầu!",
          compatOk: "✅ Phần cứng tương thích tốt ({count}/9 linh kiện).",
          callPoliceBtn: "🚓 Gọi Cảnh Sát [P]",
          caughtPrefix: "Đã bắt",
          thiefAlertTitle: "🚨 CẢNH BÁO TRỘM CẮP ĐÊM!",
          thiefDescTpl: "Buổi tối có tên trộm lẻn lấy <strong>{target}</strong>! Nhấn phím <strong>[P]</strong> để gọi Cảnh sát trong <strong id=\"thiefTimerText\">{sec}s</strong>!",
          thiefCaughtMsg: "🚓 Bắt trộm lần #{count}! +{reward}",
          thiefEscapedMsg: "⚠️ Trộm đã chạy thoát! Mất {loss}",
          pasteModalTitle: "💧 Tra Keo Tản Nhiệt Lên Nắp CPU",
          closeBtn: "✕ Đóng",
          pasteGuide: "Giữ chuột hoặc rê ngón tay trên bề mặt CPU để phủ đều lớp keo tản nhiệt đạt tối thiểu <strong>75%</strong>!",
          pastePctPrefix: "Độ phủ keo hiện tại:",
          resetPaste: "Lau sạch làm lại",
          donePaste: "✓ Hoàn tất tra keo",
          osModalTitle: "💿 Màn Hình Monitor — Cài Đặt Hệ Điều Hành & Driver",
          osSub0: "Văn phòng / Học tập",
          osSub1: "Tối ưu FPS & RGB",
          osSub2: "Đồ họa & AI Lab",
          usbPlugged: "USB Boot: Đã cắm (32GB)",
          usbPluggedOk: "USB Boot: Đã cắm (32GB) ✔",
          usbUnplugged: "USB Boot: Chưa cắm",
          osConsoleInit: "&gt; Đã kiểm tra nhận diện CPU, RAM, Ổ cứng NVMe và Màn hình hiển thị.<br/>&gt; Bấm <strong>\"1. Cắm USB Boot 32GB\"</strong>, chọn hệ điều hành và nhấn <strong>\"2. Cài Hệ Điều Hành\"</strong>.",
          osConsoleUsbReady: "&gt; Đã nhận ổ đĩa khởi động <strong>USB_BOOT_2026 (32GB)</strong>.<br/>&gt; Sẵn sàng cài đặt <strong>{os}</strong>.",
          osErrNoUsb: "<span style=\"color:#f87171;\">&gt; Lỗi: Chưa phát hiện USB Boot! Hãy bấm \"1. Cắm USB Boot 32GB\" trước.</span>",
          osInstalling: "&gt; Đang định dạng NVMe &amp; giải nén <strong>{os}</strong>...",
          osInstallDone: "<span style=\"color:#34d399;\">&gt; ✔ Cài đặt thành công {os}! Hãy bấm \"3. Cài Driver GPU\" để tối ưu hiệu năng.</span>",
          osErrNoOs: "<span style=\"color:#f87171;\">&gt; Hãy cài đặt hệ điều hành trước khi cài Driver GPU!</span>",
          osDriverDone: "<span style=\"color:#34d399;\">&gt; ✔ Đã cài trọn bộ Chipset, Audio &amp; GPU Driver mới nhất (+12% hiệu năng 3DMark)!</span>",
          osSetupCopying: "Đang sao chép tệp hệ thống...",
          osSetupStep1: "✔ Khởi tạo phân vùng ổ cứng NVMe GPT",
          osSetupStep2: "✔ Giải nén bộ cài đặt {os}",
          osSetupStep3: "⏳ Cấu hình Bootloader &amp; Dịch vụ hệ thống",
          osDeskDriverOk: "Driver GPU: Đã cài ✔",
          osDeskDriverBasic: "Driver: Cơ bản",
          openOsErrParts: "❌ Cần lắp đủ 9 linh kiện (bao gồm Màn hình) và không có lỗi tương thích trước khi mở Monitor cài OS!",
          openOsErrCable: "❌ Màn hình báo NO SIGNAL! Hãy hoàn tất Bước 5: Cắm cáp màn hình trước.",
          plugUsb: "🔌 1. Cắm USB Boot 32GB",
          installOsRun: "💿 2. Cài Hệ Điều Hành",
          installDriver: "🚀 3. Cài Driver GPU",
          benchTitle: "🚀 Kết Quả Khởi Động & Benchmark Hệ Thống",
          lblBenchScore: "Điểm Hiệu Năng 3DMark",
          lblBenchTemp: "Nhiệt Độ Full-Load (Stress Test)",
          lblBenchOs: "Hệ Điều Hành & Màn Hình",
          lblBenchBudget: "Chi Phí / Ngân Sách",
          closeBenchFooter: "Quay lại chỉnh máy",
          goDelivery: "🚚 Lái Xe Đi Giao / Trả Máy Cho Khách",
          deliveryTitle: "🚚 Giao Máy Tận Nhà Khách Hàng",
          deliveryGuide: "Điều khiển xe tải giao PC + Màn hình tránh ổ gà &amp; cọc tiêu trên phố để giữ độ nguyên vẹn <strong>100%</strong> và nhận trọn tiền công + thưởng!",
          laneUp: "⬆️ Làn Trên",
          laneDown: "⬇️ Làn Dưới",
          distLabel: "Quãng đường",
          safetyLabel: "Độ an toàn PC",
          resetModalTitle: "🔄 Xác Nhận Chơi Lại Từ Đầu",
          resetConfirmBody: "Bạn có chắc chắn muốn xóa toàn bộ dữ liệu đã lưu (vốn, điểm uy tín, số ngày đã chơi, kỹ năng nâng cấp, hợp đồng hoàn thành và cấu hình hiện tại) để bắt đầu lại từ đầu không?",
          cancelBtn: "Hủy bỏ",
          confirmResetBtn: "Xóa dữ liệu & Chơi lại",
          svgPsuBay: "KHOANG NGUỒN PSU",
          svgGlassOpen: "KÍNH CƯỜNG LỰC (ĐANG MỞ)",
          svgGlassClosed: "KÍNH CƯỜNG LỰC (ĐANG ĐÓNG)",
          svgNoMonitor: "CHƯA LẮP MÀN HÌNH",
          svgNoSignalSub: "Lắp Monitor & Cắm cáp xuất hình",
          svgDisplayCable: "CÁP DISPLAYPORT / HDMI",
          svgBiosSub: "Đã nhận phần cứng & xuất hình",
          svgGpuDriverReady: "GPU Driver Ready • 3DMark Sẵn Sàng",
          svgStatusBenchDone: "✔ Đã chạy Benchmark nghiệm thu",
          svgStatusOsOk: "✔ Hệ điều hành hoạt động mượt",
          svgStatusNeedOs: "Bấm Cài OS & Driver để cài đặt",
          errSocket: "Sai Socket: CPU ({cpu}) không khớp Mainboard ({mb}).",
          errRamDdr: "Sai chuẩn RAM: RAM ({ram}) không cắm vừa khe Mainboard ({mb}).",
          errGpuLen: "Cấn vỏ Case: Card {gpu} ({len}mm) dài hơn khay Case ({max}mm).",
          errCoolerHeight: "Cấn kính hông: Tản khí cao {h}mm vượt mức Case ({max}mm).",
          errAio360: "Vỏ Case {name} không hỗ trợ Radiator 360mm.",
          errPsuOver: "Quá tải nguồn PSU: Hệ thống cần ~{watt}W nhưng nguồn chỉ có {cap}W.",
          warnPsuNear: "Nguồn PSU ({cap}W) đang chạy sát mức tải ({watt}W).",
          errBudget: "Vượt ngân sách đơn hàng ({cost} / {budget}).",
          warnTemp: "Cảnh báo quá nhiệt CPU ({temp}°C)! Hãy nâng cấp tản nhiệt hoặc bôi đủ keo tản nhiệt.",
          missStep2: "Chưa khớp ngàm CPU (Bước 2)",
          missStep3: "Keo tản nhiệt chưa đủ ({pct}% < 75%, Bước 3)",
          missStep4: "Chưa cắm dây nguồn ATX/PCIe (Bước 4)",
          missStep5: "Chưa cắm cáp màn hình DisplayPort/HDMI (Bước 5)",
          benchStressLine: "Stress Test 3DMark &amp; FurMark hoàn tất trong 15 giây!",
          pointsUnit: "điểm",
          notInstalledOs: "Chưa cài OS",
          unlimitedTag: "Không giới hạn",
          verdictSandbox: "🎉 <strong>Tuyệt vời!</strong> Dàn PC + Màn hình tự do của bạn hoạt động hoàn hảo. Bạn có thể lái xe đi giao thử nghiệm ngay!",
          verdictRepairFailHead: "⚠️ <strong>Chưa xử lý triệt để bệnh của máy:</strong>",
          repFailNoOs: "Chưa cài lại hệ điều hành hoàn chỉnh trên màn hình.",
          repFailWeakPsu: "Nguồn mới vẫn chưa đủ khỏe! Khách yêu cầu nguồn từ 650W trở lên để không sập khi Render.",
          verdictRepairPass: "✅ <strong>Đã sửa dứt điểm lỗi cho {client}!</strong><br/>Bấm nút bên dưới để lái xe trả máy tận nhà khách và nhận <strong>+{reward}</strong>!",
          verdictContractFailHead: "⚠️ <strong>Chưa đạt tiêu chuẩn nghiệm thu hợp đồng:</strong>",
          conFailNoOs: "Chưa cài hệ điều hành cho khách (hãy mở Cài OS & Driver).",
          conFailScore: "Điểm 3DMark ({score}) thấp hơn yêu cầu ({min}).",
          conFailAes: "Thẩm mỹ đi dây ({aes}%) chưa đạt mức khách yêu cầu ({min}%).",
          conFailGpu: "Khách yêu cầu bắt buộc có Card đồ họa rời (GPU).",
          conFailAio: "Khách yêu cầu bắt buộc dùng tản nhiệt nước AIO.",
          conFailTemp: "Nhiệt độ Full-Load ({temp}°C) quá cao (> 82°C).",
          verdictContractPass: "🎉 <strong>Đạt chuẩn 100% yêu cầu của {client}!</strong><br/>Lái xe giao máy an toàn để nhận <strong>+{reward}</strong> và <strong>+{rep} Uy tín</strong>!"
        },
        en: {
          pageTitle: "PC Repair Shop - Build, Fix & Night Security",
          brandTitle: "PC Repair Shop",
          brandSub: "Build • Repair • Install OS • Day/Night Security",
          careerMode: "💼 New Contracts",
          repairMode: "🩺 Repair & Clients",
          sandboxMode: "🛠️ Sandbox",
          dayLabel: "Day",
          nightTag: "Night",
          dayTag: "Daytime",
          nextDay: "⏭️ Next Day",
          wallet: "Cash",
          rep: "Rep",
          autoSave: "💾 Auto-saved",
          savedFlash: "💾 Saved",
          changelogBtn: "📜 Patch Notes",
          changelogModalTitle: "📜 Update Notebook — Patch Notes",
          gotItBtn: "✓ Got it",
          soundOff: "🔇 Sound: Off",
          soundOn: "🔊 Sound: On",
          resetSave: "🔄 Reset Game",
          tabOrders: "📋 Jobs & Clients",
          tabUpgrades: "⚡ Shop Upgrades",
          totalCost: "Total Build Cost",
          wattMetric: "Power Load / PSU Cap",
          tempMetric: "Estimated Temp",
          aesMetric: "Aesthetics & Cabling",
          workbenchTitle: "🖥️ Workbench (Drag & drop parts onto PC & Monitor)",
          dropHint: "⬇️ Drop component onto the glowing zone",
          installedSuffix: "installed",
          rgbLabel: "🌈 Case RGB Lighting:",
          assemblyTitle: "🔧 Physical Assembly Steps (5 Steps)",
          completedSuffix: "done",
          step1: "1. Open Glass",
          step2: "2. Latch CPU",
          step3: "3. Apply Paste",
          step4: "4. Power Cables",
          step5: "5. Display Cable",
          clearBuild: "🗑️ Clear All",
          openOs: "💿 Install OS & Driver",
          powerOn: "⚡ Power On & Test",
          partsTitle: "📦 Hardware & Monitor Inventory",
          partsHint: "Drag & drop or tap to install",
          dragTag: "Drag",
          installBtn: "Install",
          removeBtn: "Remove",
          needRep: "🔒 Need {rep} Rep",
          budgetTag: "Budget",
          repairPayTag: "Repair Fee",
          clientLabel: "👤 Client",
          ownedTag: "✓ Owned",
          emptyHint: "💡 Select or drag components from the inventory on the right onto the Workbench to begin!",
          compatOk: "✅ Hardware fully compatible ({count}/9 parts).",
          callPoliceBtn: "🚓 Call Police [P]",
          caughtPrefix: "Caught",
          thiefAlertTitle: "🚨 NIGHT THIEF BREAK-IN ALERT!",
          thiefDescTpl: "A night thief is sneaking away with <strong>{target}</strong>! Press <strong>[P]</strong> to call Police in <strong id=\"thiefTimerText\">{sec}s</strong>!",
          thiefCaughtMsg: "🚓 Thief #{count} caught! +{reward}",
          thiefEscapedMsg: "⚠️ Thief escaped! Lost {loss}",
          pasteModalTitle: "💧 Apply Thermal Paste on CPU IHS",
          closeBtn: "✕ Close",
          pasteGuide: "Hold mouse or drag finger across the CPU surface to spread at least <strong>75%</strong> thermal paste!",
          pastePctPrefix: "Current coverage:",
          resetPaste: "Wipe Clean",
          donePaste: "✓ Finish Paste",
          osModalTitle: "💿 Monitor Display — OS & Driver Installation",
          osSub0: "Office / Study",
          osSub1: "FPS & RGB Tuned",
          osSub2: "Graphics & AI Lab",
          usbPlugged: "Boot USB: Plugged (32GB)",
          usbPluggedOk: "Boot USB: Plugged (32GB) ✔",
          usbUnplugged: "Boot USB: Unplugged",
          osConsoleInit: "&gt; Detected CPU, RAM, NVMe Storage and Display Monitor.<br/>&gt; Click <strong>\"1. Plug 32GB Boot USB\"</strong>, select an OS and press <strong>\"2. Install OS\"</strong>.",
          osConsoleUsbReady: "&gt; Bootable drive <strong>USB_BOOT_2026 (32GB)</strong> detected.<br/>&gt; Ready to install <strong>{os}</strong>.",
          osErrNoUsb: "<span style=\"color:#f87171;\">&gt; Error: Boot USB not detected! Please click \"1. Plug 32GB Boot USB\" first.</span>",
          osInstalling: "&gt; Formatting NVMe &amp; unpacking <strong>{os}</strong>...",
          osInstallDone: "<span style=\"color:#34d399;\">&gt; ✔ Successfully installed {os}! Click \"3. Install GPU Driver\" to optimize performance.</span>",
          osErrNoOs: "<span style=\"color:#f87171;\">&gt; Please install an Operating System before installing GPU Drivers!</span>",
          osDriverDone: "<span style=\"color:#34d399;\">&gt; ✔ Installed latest Chipset, Audio &amp; GPU Drivers (+12% 3DMark performance)!</span>",
          osSetupCopying: "Copying system files...",
          osSetupStep1: "✔ Initializing NVMe GPT partition",
          osSetupStep2: "✔ Extracting {os} installation package",
          osSetupStep3: "⏳ Configuring Bootloader &amp; system services",
          osDeskDriverOk: "GPU Driver: Installed ✔",
          osDeskDriverBasic: "Driver: Basic",
          openOsErrParts: "❌ Install all 9 components (including Monitor) with zero compatibility errors before opening Monitor OS Setup!",
          openOsErrCable: "❌ Monitor shows NO SIGNAL! Complete Step 5: Connect Display Cable first.",
          plugUsb: "🔌 1. Plug 32GB Boot USB",
          installOsRun: "💿 2. Install OS",
          installDriver: "🚀 3. Install GPU Driver",
          benchTitle: "🚀 Boot & System Benchmark Results",
          lblBenchScore: "3DMark Performance Score",
          lblBenchTemp: "Full-Load Temp (Stress Test)",
          lblBenchOs: "Operating System & Display",
          lblBenchBudget: "Cost / Budget",
          closeBenchFooter: "Back to Workbench",
          goDelivery: "🚚 Drive & Deliver PC to Client",
          deliveryTitle: "🚚 Deliver PC to Client's Door",
          deliveryGuide: "Steer the delivery van around potholes &amp; cones to maintain <strong>100%</strong> PC safety and earn full payment + tip!",
          laneUp: "⬆️ Upper Lane",
          laneDown: "⬇️ Lower Lane",
          distLabel: "Distance",
          safetyLabel: "PC Integrity",
          resetModalTitle: "🔄 Confirm Full Reset",
          resetConfirmBody: "Are you sure you want to wipe all saved progress (cash, reputation, days played, upgrades, completed jobs, and current build) and start fresh?",
          cancelBtn: "Cancel",
          confirmResetBtn: "Wipe Data & Restart",
          svgPsuBay: "PSU POWER BAY",
          svgGlassOpen: "TEMPERED GLASS (OPEN)",
          svgGlassClosed: "TEMPERED GLASS (CLOSED)",
          svgNoMonitor: "NO MONITOR INSTALLED",
          svgNoSignalSub: "Install Monitor & Display Cable",
          svgDisplayCable: "DISPLAYPORT / HDMI CABLE",
          svgBiosSub: "Hardware & Display Signal Detected",
          svgGpuDriverReady: "GPU Driver Ready • 3DMark Ready",
          svgStatusBenchDone: "✔ Benchmark Verification Passed",
          svgStatusOsOk: "✔ OS Running Smoothly",
          svgStatusNeedOs: "Click Install OS & Driver to setup",
          errSocket: "Socket Mismatch: CPU ({cpu}) does not fit Mainboard ({mb}).",
          errRamDdr: "RAM Mismatch: RAM ({ram}) does not fit Mainboard ({mb}).",
          errGpuLen: "Case Clearance: GPU {gpu} ({len}mm) exceeds Case limit ({max}mm).",
          errCoolerHeight: "Side Panel Collision: Air cooler ({h}mm) exceeds Case limit ({max}mm).",
          errAio360: "Case {name} does not support a 360mm Radiator.",
          errPsuOver: "PSU Overload: System draws ~{watt}W but PSU is only {cap}W.",
          warnPsuNear: "PSU ({cap}W) is running close to max load ({watt}W).",
          errBudget: "Over contract budget ({cost} / {budget}).",
          warnTemp: "CPU Overheating Warning ({temp}°C)! Upgrade cooler or apply enough thermal paste.",
          missStep2: "CPU Socket not latched (Step 2)",
          missStep3: "Insufficient thermal paste ({pct}% < 75%, Step 3)",
          missStep4: "ATX/PCIe power cables unplugged (Step 4)",
          missStep5: "DisplayPort/HDMI cable unplugged (Step 5)",
          benchStressLine: "3DMark &amp; FurMark Stress Test completed in 15 seconds!",
          pointsUnit: "pts",
          notInstalledOs: "OS Not Installed",
          unlimitedTag: "Unlimited",
          verdictSandbox: "🎉 <strong>Awesome!</strong> Your custom PC + Monitor rig runs smoothly. You can test-drive delivery right now!",
          verdictRepairFailHead: "⚠️ <strong>Root issue not fully resolved:</strong>",
          repFailNoOs: "Operating system has not been reinstalled on the monitor.",
          repFailWeakPsu: "New PSU is still too weak! Client requires 650W or higher to prevent shutdowns during rendering.",
          verdictRepairPass: "✅ <strong>Successfully fixed {client}'s PC!</strong><br/>Click below to drive and return the PC to earn <strong>+{reward}</strong>!",
          verdictContractFailHead: "⚠️ <strong>Contract acceptance requirements not met:</strong>",
          conFailNoOs: "Operating system not installed for the client (open Install OS & Driver).",
          conFailScore: "3DMark score ({score}) is below target ({min}).",
          conFailAes: "Cabling & aesthetics ({aes}%) is below client target ({min}%).",
          conFailGpu: "Client requires a dedicated Graphics Card (GPU).",
          conFailAio: "Client requires an AIO Liquid Cooler.",
          conFailTemp: "Full-Load temperature ({temp}°C) is too high (> 82°C).",
          verdictContractPass: "🎉 <strong>100% matched {client}'s specs!</strong><br/>Deliver safely to earn <strong>+{reward}</strong> and <strong>+{rep} Reputation</strong>!"
        }
      };

      const CAT_LABELS_EN = {
        cpu: "CPU",
        mb: "Mainboard",
        ram: "RAM",
        cooler: "Cooler",
        gpu: "GPU",
        storage: "Storage",
        psu: "PSU",
        case: "Case",
        monitor: "Monitor"
      };

      // BẢN DỊCH TIẾNG ANH CHO TOÀN BỘ 40 LINH KIỆN, NÂNG CẤP, HỢP ĐỒNG & CA SỬA MÁY
      const EN_DATA = {
        parts: {
          cpu_i3_12100f: { specs: "4 Cores 8 Threads • LGA1700 • 65W" },
          cpu_i5_13400f: { specs: "10 Cores 16 Threads • LGA1700 • 95W" },
          cpu_i7_14700k: { specs: "20 Cores 28 Threads • LGA1700 • 190W" },
          cpu_u7_265k: { specs: "20 Cores AI NPU • LGA1851 • 175W" },
          cpu_r5_5600: { specs: "6 Cores 12 Threads • AM4 • 65W" },
          cpu_r7_7800x3d: { specs: "8 Cores 3D V-Cache • AM5 • 120W" },
          mb_h610: { specs: "LGA1700 • DDR4 • mATX" },
          mb_b660: { specs: "LGA1700 • DDR4 • Heavy VRM Heatsink" },
          mb_z790: { specs: "LGA1700 • DDR5 • WiFi 6E" },
          mb_z890: { specs: "LGA1851 • DDR5 • PCIe 5.0" },
          mb_b550: { specs: "AM4 • DDR4 • WiFi" },
          mb_b650: { specs: "AM5 • DDR5 • M.2 Gen5" },
          ram_16_d4: { specs: "DDR4 3200MHz • Aluminum Heatsink" },
          ram_32_d4: { specs: "DDR4 3600MHz • RGB LED" },
          ram_32_d5: { specs: "DDR5 6000MHz • RGB LED" },
          ram_64_d5: { specs: "DDR5 6400MHz • Workstation" },
          cool_stock: { name: "Standard Stock Air Cooler", specs: "Height 65mm • Fits CPU ≤ 75W" },
          cool_tower1: { specs: "Height 150mm • 4 Heatpipes • ARGB" },
          cool_dual_air: { specs: "Height 160mm • Dual-Tower High Perf" },
          cool_aio240: { name: "AIO 240mm ARGB Liquid Cooler", specs: "240mm Rad • ARGB Pump" },
          cool_aio360: { specs: "360mm Rad • 2.36\" LCD Screen" },
          gpu_gtx1650: { specs: "Length 205mm • 75W • Power Efficient" },
          gpu_rx6600: { specs: "Length 240mm • 132W • Full HD 1080p" },
          gpu_rtx4060ti: { specs: "Length 265mm • 160W • DLSS 3" },
          gpu_rtx4070s: { specs: "Length 300mm • 220W • 2K Gaming" },
          gpu_rtx4090: { specs: "Length 358mm • 450W • 4K & AI" },
          ssd_500: { specs: "Read 3200MB/s • Fast Boot" },
          ssd_1tb: { specs: "Read 7000MB/s • NVMe Gen4" },
          ssd_2tb: { specs: "Read 7300MB/s • High Capacity" },
          psu_450: { name: "450W 80 Plus Power Supply", specs: "450W Continuous Output" },
          psu_550: { specs: "550W • 80 Plus Bronze" },
          psu_650: { specs: "650W • Flat Black Cables" },
          psu_850: { specs: "850W Gold • ATX 3.0 Ready" },
          psu_1200: { specs: "1200W Platinum • OLED Wattage Display" },
          case_itx: { name: "Compact Mini-ITX Case", specs: "GPU ≤ 270mm • Air Cooler ≤ 152mm" },
          case_mid: { name: "High-Airflow Mesh Mid-Tower", specs: "GPU ≤ 330mm • 3x ARGB Fans Included" },
          case_fish: { name: "Panoramic Curved-Glass Fish Tank Case", specs: "GPU ≤ 400mm • Supports 360mm AIO" },
          mon_24_fhd: { name: "24\" FHD 100Hz IPS Monitor", sizeLabel: "24\" IPS", specs: "24 inch • Full HD • 100Hz IPS" },
          mon_27_qhd: { name: "27\" 2K 180Hz Gaming Monitor", sizeLabel: "27\" 2K", specs: "27 inch • 2K QHD • 180Hz 1ms" },
          mon_32_oled: { name: "32\" 4K QD-OLED 240Hz Monitor", sizeLabel: "32\" OLED", specs: "32 inch • 4K Ultra HD • QD-OLED" },
          mon_34_uw: { name: "34\" Curved UltraWide WQHD Monitor", sizeLabel: "34\" Curved", specs: "34 inch 21:9 • 165Hz • Creator" }
        },
        upgrades: {
          upg_paste: {
            title: "Liquid Diamond Thermal Compound",
            desc: "Reduces CPU Full-Load temperature by an extra 6°C across all builds."
          },
          upg_cable: {
            title: "Custom Braided PSU Cable Kit",
            desc: "Adds +15% Aesthetics & Cabling score to every PC build."
          },
          upg_bios: {
            title: "Pro BIOS Overclocking Certificate",
            desc: "Boosts 3DMark performance benchmark score by +10%."
          }
        },
        orders: {
          student_basic: {
            shortTitle: "Job #1: Student",
            title: "Study & Coding PC Bundle with Monitor",
            client: "Minh (IT Student)",
            desc: "I need a complete PC and monitor set for coding and classes within a 14.500.000₫ budget.",
            reqs: [
              "Max budget: 14.500.000₫ (including Monitor)",
              "3DMark Benchmark score ≥ 60",
              "Install all 9 parts, finish 5 physical steps & install OS"
            ]
          },
          net_cafe: {
            shortTitle: "Job #2: Cyber Cafe",
            title: "Esports Gaming PC Full Setup",
            client: "Mr. Tuan (Cyber Cafe Owner)",
            desc: "Build a smooth Valorant, FC Online & CS2 rig with a Gaming monitor under 22.000.000₫.",
            reqs: [
              "Max budget: 22.000.000₫",
              "Dedicated Graphics Card (GPU) + Monitor required",
              "3DMark score ≥ 105 & Aesthetics ≥ 72%"
            ]
          },
          streamer_rgb: {
            shortTitle: "Job #3: Streamer",
            title: "Panoramic Fish-Tank AIO Streamer Rig",
            client: "Linh Nhi (Streamer)",
            desc: "Need a glowing fish-tank case with AIO liquid cooling, 32GB RAM and a crisp display for livestreaming.",
            reqs: [
              "Max budget: 38.000.000₫",
              "AIO Liquid Cooler + Dedicated GPU required",
              "3DMark score ≥ 165 & Cabling Aesthetics ≥ 88%"
            ]
          },
          ai_workstation: {
            shortTitle: "Job #4: AI Lab VIP",
            title: "4K Render & AI Deep Learning Workstation",
            client: "Saigon 3D Architecture Studio",
            desc: "Need an flagship RTX 4090, 64GB DDR5 and large monitor setup for 24/7 4K rendering.",
            reqs: [
              "Max budget: 96.000.000₫",
              "3DMark score ≥ 265 • Full-Load Temp ≤ 78°C",
              "Cabling & Aesthetics ≥ 92%"
            ]
          }
        },
        repairs: {
          rep_no_boot_ram: {
            shortTitle: "Case #1: No Display RAM",
            title: "Fix PC Fans Spinning with Black Screen",
            client: "Mr. Hung (Accountant)",
            symptom: "Fans spin up when I press power, but the monitor stays black and the DRAM debug LED is yellow.",
            faultReason: "Corroded contacts & faulty memory chips on old RAM stick.",
            dialogues: [
              {
                ask: "💬 Ask: Did the PC freeze or show a blue screen before shutting down?",
                reply: "Client: Yes! It froze while opening a heavy Excel workbook yesterday, and today it won't detect RAM!"
              },
              {
                ask: "💬 Advise: I'll install a fresh DDR4 RAM kit and run a full stability test, sound good?",
                reply: "Client: Sounds great! As long as it runs reliably, I'll pay full fee plus extra reputation!"
              }
            ]
          },
          rep_overheat_paste: {
            shortTitle: "Case #2: Overheat Shutdown",
            title: "Fix PC Shutting Down After 5 Mins of Gaming",
            client: "Nam (High School Student)",
            symptom: "After 5 minutes in a Valorant match, the PC gets super hot and suddenly shuts off.",
            faultReason: "CPU thermal paste completely dried out, causing thermal shutdown.",
            dialogues: [
              {
                ask: "💬 Ask: How old is this PC and have you ever replaced the thermal paste?",
                reply: "Client: Almost 3 years old and I've never opened the glass panel to clean it once!"
              },
              {
                ask: "💬 Quote: I'll clean the IHS and apply fresh thermal paste (Step 3), then stress-test it!",
                reply: "Client: Awesome, please fix it so I can play ranked with my team tonight!"
              }
            ]
          },
          rep_dead_psu: {
            shortTitle: "Case #3: Render Power Trip",
            title: "Fix Editing PC Shutting Off During 4K Export",
            client: "Ms. Mai (Freelance Editor)",
            symptom: "Every time I hit Export on a 4K video, the whole tower dies and I have to replug the power cord.",
            faultReason: "450W PSU is overloaded by peak power draw of i7 + RTX 4060 Ti.",
            dialogues: [
              {
                ask: "💬 Diagnose: Your i7 + RTX 4060 Ti pulls over 470W, tripping over-power protection on the 450W PSU!",
                reply: "Client: That explains it! Please upgrade to a 650W+ PSU and secure all power cables."
              },
              {
                ask: "💬 Confirm: I'll install a higher-wattage PSU and verify stability under 3DMark load.",
                reply: "Client: Thanks a lot! Please deliver it back once tested."
              }
            ]
          },
          rep_corrupt_os: {
            shortTitle: "Case #4: Windows BSOD Loop",
            title: "Recover & Clean-Reinstall Operating System",
            client: "Uncle Bay (Grocery Store Owner)",
            symptom: "The screen keeps showing a blue error screen and rebooting in a loop, blocking my POS software.",
            faultReason: "Corrupted Windows boot partition after a sudden power outage.",
            dialogues: [
              {
                ask: "💬 Ask: Did a power outage happen yesterday while Windows was updating?",
                reply: "Client: Exactly! The power cut out suddenly and it's been stuck on the blue screen ever since."
              },
              {
                ask: "💬 Solution: I'll plug in a Boot USB, reinstall a clean OS and install all GPU drivers for you!",
                reply: "Client: Wonderful, please make sure everything runs smoothly before returning it!"
              }
            ]
          }
        }
      };

      function getPartText(part) {
        if (!part) return { name: "", specs: "", sizeLabel: "" };
        const en = state.lang === "en" ? EN_DATA.parts[part.id] : null;
        return {
          name: (en && en.name) || part.name,
          specs: (en && en.specs) || part.specs,
          sizeLabel: (en && en.sizeLabel) || part.sizeLabel || ""
        };
      }

      function getUpgradeText(u) {
        const en = state.lang === "en" ? EN_DATA.upgrades[u.id] : null;
        return {
          title: (en && en.title) || u.title,
          desc: (en && en.desc) || u.desc
        };
      }

      function getOrderText(o) {
        const en = state.lang === "en" ? EN_DATA.orders[o.id] : null;
        return {
          shortTitle: (en && en.shortTitle) || o.shortTitle,
          title: (en && en.title) || o.title,
          client: (en && en.client) || o.client,
          desc: (en && en.desc) || o.desc,
          reqs: (en && en.reqs) || o.reqs
        };
      }

      function getRepairText(rc) {
        const en = state.lang === "en" ? EN_DATA.repairs[rc.id] : null;
        return {
          shortTitle: (en && en.shortTitle) || rc.shortTitle,
          title: (en && en.title) || rc.title,
          client: (en && en.client) || rc.client,
          symptom: (en && en.symptom) || rc.symptom,
          faultReason: (en && en.faultReason) || rc.faultReason,
          dialogues: (en && en.dialogues) || rc.dialogues
        };
      }

      function renderChangelogModal() {
        const isEn = state.lang === "en";
        changelogBody.innerHTML = CHANGELOG_DATA.map((entry) => {
          const items = isEn ? entry.itemsEn : entry.itemsVi;
          const tag = isEn ? entry.tagEn : entry.tagVi;
          return `
            <div class="changelog-entry ${entry.latest ? "latest" : ""}">
              <div class="changelog-ver-row">
                <span class="changelog-ver">${entry.ver}</span>
                <span class="changelog-tag">${tag}</span>
              </div>
              <ul class="changelog-list">
                ${items.map((line) => `<li>${line}</li>`).join("")}
              </ul>
            </div>
          `;
        }).join("");
      }

      function applyStaticLanguageUI() {
        document.documentElement.lang = state.lang;
        document.title = t("pageTitle");
        document.getElementById("brandTitleText").textContent = t("brandTitle");
        document.getElementById("brandSubText").textContent = t("brandSub");
        careerModeBtn.textContent = t("careerMode");
        repairModeBtn.textContent = t("repairMode");
        sandboxModeBtn.textContent = t("sandboxMode");
        nextDayBtn.textContent = t("nextDay");
        document.getElementById("walletLabelText").textContent = t("wallet");
        document.getElementById("repLabelText").textContent = t("rep");
        autoSaveBadge.textContent = t("autoSave");
        changelogBtn.textContent = t("changelogBtn");
        document.getElementById("langToggleBtn").textContent = state.lang === "vi" ? "🌐 Tiếng Việt (VI)" : "🌐 English (EN)";
        soundBtn.textContent = AudioFX.enabled ? t("soundOn") : t("soundOff");
        resetSaveBtn.textContent = t("resetSave");

        tabOrdersBtn.textContent = t("tabOrders");
        tabUpgradesBtn.textContent = t("tabUpgrades");
        document.getElementById("lblTotalCost").textContent = t("totalCost");
        document.getElementById("lblWattMetric").textContent = t("wattMetric");
        document.getElementById("lblTempMetric").textContent = t("tempMetric");
        document.getElementById("lblAesMetric").textContent = t("aesMetric");

        document.getElementById("workbenchHeaderTitle").textContent = t("workbenchTitle");
        document.getElementById("dropHintBadge").textContent = t("dropHint");
        document.getElementById("rgbBarLabel").textContent = t("rgbLabel");
        document.getElementById("assemblyHeaderTitle").textContent = t("assemblyTitle");
        document.getElementById("step1Label").textContent = t("step1");
        document.getElementById("step2Label").textContent = t("step2");
        document.getElementById("step3Label").innerHTML = `${t("step3")} (<span id="pastePctLabel">${state.physical.pastePercent}%</span>)`;
        document.getElementById("step4Label").textContent = t("step4");
        document.getElementById("step5Label").textContent = t("step5");

        clearBuildBtn.textContent = t("clearBuild");
        openOsBtn.textContent = t("openOs");
        powerOnBtn.textContent = t("powerOn");
        document.getElementById("partsHeaderTitle").textContent = t("partsTitle");
        document.getElementById("partsHeaderHint").textContent = t("partsHint");

        callPoliceBtn.textContent = t("callPoliceBtn");
        if (state.thiefActive) {
          document.getElementById("thiefTitleRow").innerHTML = `${t("thiefAlertTitle")} (<span id="thiefCaughtBadge">${t("caughtPrefix")}: ${state.thievesCaught}</span>)`;
          thiefDescText.innerHTML = t("thiefDescTpl", { target: state.thiefTargetDesc, sec: state.thiefCountdown });
        }

        document.getElementById("pasteModalTitle").textContent = t("pasteModalTitle");
        document.getElementById("closePasteModal").textContent = t("closeBtn");
        document.getElementById("pasteGuideText").innerHTML = t("pasteGuide");
        document.getElementById("pastePctPrefix").textContent = t("pastePctPrefix");
        document.getElementById("resetPasteBtn").textContent = t("resetPaste");
        document.getElementById("donePasteBtn").textContent = t("donePaste");

        document.getElementById("osModalTitle").textContent = t("osModalTitle");
        document.getElementById("closeOsModal").textContent = t("closeBtn");
        document.getElementById("osSub0").textContent = t("osSub0");
        document.getElementById("osSub1").textContent = t("osSub1");
        document.getElementById("osSub2").textContent = t("osSub2");
        document.getElementById("plugUsbBtn").textContent = t("plugUsb");
        document.getElementById("installOsRunBtn").textContent = t("installOsRun");
        document.getElementById("installDriverBtn").textContent = t("installDriver");

        document.getElementById("benchTitle").textContent = t("benchTitle");
        document.getElementById("closeBenchBtn").textContent = t("closeBtn");
        document.getElementById("lblBenchScore").textContent = t("lblBenchScore");
        document.getElementById("lblBenchTemp").textContent = t("lblBenchTemp");
        document.getElementById("lblBenchOs").textContent = t("lblBenchOs");
        document.getElementById("lblBenchBudget").textContent = t("lblBenchBudget");
        document.getElementById("closeBenchFooterBtn").textContent = t("closeBenchFooter");
        goDeliveryBtn.textContent = t("goDelivery");

        document.getElementById("deliveryTitle").textContent = t("deliveryTitle");
        document.getElementById("deliveryGuideText").innerHTML = t("deliveryGuide");
        document.getElementById("laneUpBtn").textContent = t("laneUp");
        document.getElementById("laneDownBtn").textContent = t("laneDown");

        document.getElementById("resetModalTitle").textContent = t("resetModalTitle");
        document.getElementById("closeResetModalBtn").textContent = t("closeBtn");
        document.getElementById("resetConfirmBody").textContent = t("resetConfirmBody");
        document.getElementById("cancelResetBtn").textContent = t("cancelBtn");
        document.getElementById("confirmResetBtn").textContent = t("confirmResetBtn");

        document.getElementById("changelogModalTitle").textContent = t("changelogModalTitle");
        document.getElementById("closeChangelogBtn").textContent = t("closeBtn");
        document.getElementById("closeChangelogFooterBtn").textContent = t("gotItBtn");
        if (changelogModal.classList.contains("active")) {
          renderChangelogModal();
        }
      }

      // LẤY THÔNG TIN CÔNG VIỆC HIỆN TẠI
      function getCurrentContract() {
        if (state.mode === "repair") {
          const repCase = REPAIR_CASES.find((r) => r.id === state.activeRepairId) || REPAIR_CASES[0];
          const rt = getRepairText(repCase);
          return {
            id: repCase.id,
            title: rt.title,
            client: rt.client,
            desc: state.lang === "en"
              ? `${rt.symptom} (Diagnosis: ${rt.faultReason})`
              : `${rt.symptom} (Chẩn đoán: ${rt.faultReason})`,
            budget: Infinity,
            minScore: 20,
            minAesthetics: 55,
            requireGpu: false,
            requireAio: false,
            rewardMoney: repCase.rewardMoney,
            rewardRep: repCase.rewardRep,
            reqs: state.lang === "en"
              ? [
                  `Fix root cause: ${rt.faultReason}`,
                  "Install all 9 parts, complete 5 physical steps, install OS/Driver & Power On test"
                ]
              : [
                  `Khắc phục triệt để: ${rt.faultReason}`,
                  "Đủ 9 linh kiện, hoàn tất 5 bước lắp ráp vật lý, cài OS/Driver & Bật nguồn test"
                ]
          };
        }
        if (state.mode === "sandbox") {
          return {
            id: "sandbox",
            title: state.lang === "en" ? "Free Build Mode (Sandbox)" : "Chế Độ Chơi Tự Do (Sandbox Build)",
            client: state.lang === "en" ? "Workshop Owner" : "Chủ Xưởng Kỹ Thuật",
            desc: state.lang === "en"
              ? "Freely combine high-end components with unlimited budget, install OS and test delivery!"
              : "Tự do phối ghép mọi linh kiện cao cấp không giới hạn ngân sách, cài OS và lái xe giao thử nghiệm!",
            budget: Infinity,
            minScore: 10,
            minAesthetics: 50,
            requireGpu: false,
            requireAio: false,
            rewardMoney: 1000000,
            rewardRep: 10,
            reqs: state.lang === "en"
              ? [
                  "Unlimited budget — build your dream PC",
                  "Still validates Socket, DDR4/DDR5, dimensions & PSU wattage"
                ]
              : [
                  "Ngân sách không giới hạn — thỏa sức sáng tạo",
                  "Vẫn kiểm tra thực tế Socket, DDR4/DDR5, kích thước & công suất PSU"
                ]
          };
        }
        const rawOrder = ORDERS.find((o) => o.id === state.activeOrderId) || ORDERS[0];
        const ot = getOrderText(rawOrder);
        return {
          ...rawOrder,
          shortTitle: ot.shortTitle,
          title: ot.title,
          client: ot.client,
          desc: ot.desc,
          reqs: ot.reqs
        };
      }

      // NẠP MÁY HỎNG CỦA KHÁCH LÊN BÀN KỸ THUẬT
      function loadRepairCaseToBench(caseId) {
        const repCase = REPAIR_CASES.find((r) => r.id === caseId) || REPAIR_CASES[0];
        const rt = getRepairText(repCase);
        state.activeRepairId = repCase.id;
        Object.keys(state.build).forEach((catId) => {
          const partId = repCase.presetBuild[catId];
          const list = PARTS_DB[catId] || [];
          state.build[catId] = partId ? list.find((p) => p.id === partId) || null : null;
        });

        state.physical = {
          glassOpen: true,
          cpuAligned: true,
          pastePercent: repCase.needPasteRepair ? 15 : 95,
          cablesConnected: true,
          displayCableConnected: true
        };
        pasteDots.length = 0;
        state.poweredOn = false;
        state.usbPlugged = false;
        state.osInstalled = !repCase.needOsReinstall;
        state.driverInstalled = !repCase.needOsReinstall;
        state.benchCompleted = false;
        state.repairChatLog = [
          { sender: "client", text: `${rt.client}: "${rt.symptom}"` }
        ];
        AudioFX.stopFanHum();
        saveGameState();
      }

      // ĐÁNH GIÁ TƯƠNG THÍCH & HIỆU NĂNG
      function evaluateBuild() {
        const b = state.build;
        const errors = [];
        const warnings = [];
        let installedCount = 0;
        let totalCost = 0;
        let totalWatt = 0;

        Object.keys(b).forEach((cat) => {
          if (b[cat]) {
            installedCount++;
            totalCost += b[cat].price;
            totalWatt += b[cat].tdp || 0;
          }
        });

        if (b.mb) totalWatt += 35;
        if (b.ram) totalWatt += 12;
        if (b.storage) totalWatt += 8;
        if (b.cooler) totalWatt += b.cooler.isAio ? 18 : 6;

        if (b.cpu && b.mb && b.cpu.socket !== b.mb.socket) {
          errors.push(t("errSocket", { cpu: b.cpu.socket, mb: b.mb.socket }));
        }
        if (b.ram && b.mb && b.ram.ddr !== b.mb.ddr) {
          errors.push(t("errRamDdr", { ram: b.ram.ddr, mb: b.mb.ddr }));
        }
        if (b.gpu && b.case && b.gpu.length > b.case.maxGpu) {
          errors.push(t("errGpuLen", { gpu: getPartText(b.gpu).name, len: b.gpu.length, max: b.case.maxGpu }));
        }
        if (b.cooler && b.case) {
          if (!b.cooler.isAio && b.cooler.height > b.case.maxCooler) {
            errors.push(t("errCoolerHeight", { h: b.cooler.height, max: b.case.maxCooler }));
          }
          if (b.cooler.id === "cool_aio360" && !b.case.support360) {
            errors.push(t("errAio360", { name: getPartText(b.case).name }));
          }
        }

        const psuCap = b.psu ? b.psu.capacity : 0;
        if (b.psu && totalWatt > psuCap) {
          errors.push(t("errPsuOver", { watt: totalWatt, cap: psuCap }));
        } else if (b.psu && totalWatt > psuCap * 0.85) {
          warnings.push(t("warnPsuNear", { cap: psuCap, watt: totalWatt }));
        }

        const contract = getCurrentContract();
        if (state.mode === "career" && totalCost > contract.budget) {
          errors.push(t("errBudget", { cost: formatVND(totalCost), budget: formatVND(contract.budget) }));
        }

        // Tính điểm 3DMark
        let score = 0;
        if (b.cpu) score += b.cpu.score;
        if (b.gpu) score += b.gpu.score;
        if (b.ram) score += b.ram.score;
        if (b.storage) score += b.storage.score;
        if (state.driverInstalled) score = Math.round(score * 1.12);
        if (state.ownedUpgrades.has("upg_bios")) score = Math.round(score * 1.1);

        // Tính nhiệt độ Full-Load
        let temp = 38;
        if (b.cpu) temp += Math.round(b.cpu.tdp * 0.34);
        if (b.gpu) temp += Math.round(b.gpu.tdp * 0.05);
        if (b.cooler) temp -= Math.round(b.cooler.cooling * 0.16);
        if (state.physical.pastePercent < 75) temp += 18;
        if (state.ownedUpgrades.has("upg_paste")) temp -= 6;
        temp = Math.max(34, Math.min(105, temp));

        if (temp > 88) {
          warnings.push(t("warnTemp", { temp }));
        }

        // Tính thẩm mỹ & đi dây
        let aes = 45;
        Object.values(b).forEach((part) => {
          if (part && part.aes) aes += Math.round(part.aes * 0.45);
        });
        if (state.physical.cablesConnected) aes += 10;
        if (state.physical.displayCableConnected) aes += 6;
        if (state.ownedUpgrades.has("upg_cable")) aes += 15;
        aes = Math.min(100, aes);

        const canBoot = installedCount === 9 && errors.length === 0;
        state.lastEvalResult = {
          installedCount,
          totalCost,
          totalWatt,
          psuCap,
          score,
          temp,
          aes,
          errors,
          warnings,
          canBoot
        };
        return state.lastEvalResult;
      }

      function formatVND(num) {
        if (!Number.isFinite(num)) return t("unlimitedTag");
        return num.toLocaleString("vi-VN") + "₫";
      }

      let saveBadgeTimer = null;
      function flashAutoSaveBadge(customMsg) {
        if (!autoSaveBadge) return;
        autoSaveBadge.textContent = customMsg || t("savedFlash");
        autoSaveBadge.classList.add("saved-flash");
        if (saveBadgeTimer) clearTimeout(saveBadgeTimer);
        saveBadgeTimer = setTimeout(() => {
          autoSaveBadge.textContent = t("autoSave");
          autoSaveBadge.classList.remove("saved-flash");
        }, 1800);
      }

      function saveGameState() {
        try {
          const buildIds = {};
          Object.keys(state.build).forEach((k) => {
            buildIds[k] = state.build[k] ? state.build[k].id : null;
          });
          const payload = {
            lang: state.lang,
            mode: state.mode,
            wallet: state.wallet,
            rep: state.rep,
            day: state.day,
            minuteOfDay: state.minuteOfDay,
            thievesCaught: state.thievesCaught,
            lastThiefGameDay: state.lastThiefGameDay,
            activeOrderId: state.activeOrderId,
            activeRepairId: state.activeRepairId,
            completedOrders: Array.from(state.completedOrders),
            completedRepairs: Array.from(state.completedRepairs),
            ownedUpgrades: Array.from(state.ownedUpgrades),
            activeCategory: state.activeCategory,
            rgbColor: state.rgbColor,
            selectedOs: state.selectedOs,
            usbPlugged: state.usbPlugged,
            osInstalled: state.osInstalled,
            driverInstalled: state.driverInstalled,
            benchCompleted: state.benchCompleted,
            buildIds,
            physical: state.physical
          };
          localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
          flashAutoSaveBadge();
        } catch (e) {}
      }

      function loadGameState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return;
          const data = JSON.parse(raw);
          if (data.lang === "vi" || data.lang === "en") state.lang = data.lang;
          if (data.mode) state.mode = data.mode;
          if (typeof data.wallet === "number") state.wallet = data.wallet;
          if (typeof data.rep === "number") state.rep = data.rep;
          if (typeof data.day === "number") state.day = Math.max(1, data.day);
          if (typeof data.minuteOfDay === "number") state.minuteOfDay = data.minuteOfDay % 1440;
          if (typeof data.thievesCaught === "number") state.thievesCaught = data.thievesCaught;
          if (typeof data.lastThiefGameDay === "number") state.lastThiefGameDay = data.lastThiefGameDay;
          if (data.activeOrderId) state.activeOrderId = data.activeOrderId;
          if (data.activeRepairId) state.activeRepairId = data.activeRepairId;
          if (Array.isArray(data.completedOrders)) state.completedOrders = new Set(data.completedOrders);
          if (Array.isArray(data.completedRepairs)) state.completedRepairs = new Set(data.completedRepairs);
          if (Array.isArray(data.ownedUpgrades)) state.ownedUpgrades = new Set(data.ownedUpgrades);
          if (data.activeCategory) state.activeCategory = data.activeCategory;
          if (data.rgbColor) state.rgbColor = data.rgbColor;
          if (data.selectedOs) state.selectedOs = data.selectedOs;
          if (typeof data.usbPlugged === "boolean") state.usbPlugged = data.usbPlugged;
          if (typeof data.osInstalled === "boolean") state.osInstalled = data.osInstalled;
          if (typeof data.driverInstalled === "boolean") state.driverInstalled = data.driverInstalled;
          if (typeof data.benchCompleted === "boolean") state.benchCompleted = data.benchCompleted;
          if (data.buildIds) {
            Object.keys(state.build).forEach((k) => {
              const id = data.buildIds[k];
              const list = PARTS_DB[k] || [];
              state.build[k] = id ? list.find((p) => p.id === id) || null : null;
            });
          }
          if (data.physical) {
            state.physical = { ...state.physical, ...data.physical };
          }
        } catch (e) {}
      }

      function resetAllProgress() {
        try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
        state.mode = "career";
        state.leftTab = "orders";
        state.wallet = 15000000;
        state.rep = 100;
        state.day = 1;
        state.minuteOfDay = 480;
        state.thievesCaught = 0;
        state.lastThiefGameDay = -20;
        state.lastThiefRealMs = 0;
        state.thiefActive = false;
        thiefBanner.classList.remove("active");
        state.activeOrderId = "student_basic";
        state.activeRepairId = "rep_no_boot_ram";
        state.repairChatLog = [];
        state.completedOrders.clear();
        state.completedRepairs.clear();
        state.ownedUpgrades.clear();
        state.activeCategory = "cpu";
        state.poweredOn = false;
        state.rgbColor = "#06b6d4";
        state.selectedOs = "Windows 11 Pro Lite";
        state.usbPlugged = false;
        state.osInstalled = false;
        state.driverInstalled = false;
        state.benchCompleted = false;
        Object.keys(state.build).forEach((k) => { state.build[k] = null; });
        state.physical = {
          glassOpen: false,
          cpuAligned: false,
          pastePercent: 0,
          cablesConnected: false,
          displayCableConnected: false
        };
        pasteDots.length = 0;
        AudioFX.stopFanHum();
        saveGameState();
        renderAll();
      }

      function isNightTime() {
        const hour = Math.floor(state.minuteOfDay / 60);
        return hour >= 19 || hour < 5;
      }

      function updateDayNightUI() {
        const hour = Math.floor(state.minuteOfDay / 60);
        const min = state.minuteOfDay % 60;
        const hh = String(hour).padStart(2, "0");
        const mm = String(min).padStart(2, "0");
        const night = isNightTime();
        document.body.classList.toggle("day-mode", !night);
        dayIcon.textContent = night ? "🌙" : "☀️";
        dayCounterText.textContent = `${t("dayLabel")} ${state.day} • ${hh}:${mm} (${night ? t("nightTag") : t("dayTag")})`;
      }

      function triggerNightThiefEvent() {
        if (state.thiefActive) return;
        const installedParts = Object.values(state.build).filter(Boolean);
        const targetPart = installedParts.length > 0
          ? getPartText(installedParts[Math.floor(Math.random() * installedParts.length)]).name
          : (state.lang === "en" ? "Workbench Hardware" : "Linh kiện trên bàn");

        state.thiefActive = true;
        state.thiefCountdown = 12;
        state.thiefTargetDesc = targetPart;
        state.lastThiefGameDay = state.day;
        state.lastThiefRealMs = Date.now();

        document.getElementById("thiefTitleRow").innerHTML =
          `${t("thiefAlertTitle")} (<span id="thiefCaughtBadge">${t("caughtPrefix")}: ${state.thievesCaught}</span>)`;
        thiefDescText.innerHTML = t("thiefDescTpl", { target: targetPart, sec: state.thiefCountdown });
        thiefBanner.classList.add("active");
        AudioFX.playError();
      }

      function callPoliceCatchThief() {
        if (!state.thiefActive) return;
        state.thiefActive = false;
        thiefBanner.classList.remove("active");
        state.thievesCaught += 1;
        const reward = 1500000;
        state.wallet += reward;
        state.rep += 15;
        AudioFX.playPoliceSiren();
        flashAutoSaveBadge(t("thiefCaughtMsg", { count: state.thievesCaught, reward: formatVND(reward) }));
        saveGameState();
        renderAll();
      }

      function advanceDayTime(deltaMinutes) {
        const prevHour = Math.floor(state.minuteOfDay / 60);
        state.minuteOfDay += deltaMinutes;
        if (state.minuteOfDay >= 1440) {
          state.day += Math.floor(state.minuteOfDay / 1440);
          state.minuteOfDay %= 1440;
        }
        const currHour = Math.floor(state.minuteOfDay / 60);
        updateDayNightUI();

        if (state.thiefActive) {
          state.thiefCountdown = Math.max(0, state.thiefCountdown - 2);
          const timerEl = document.getElementById("thiefTimerText");
          if (timerEl) timerEl.textContent = `${state.thiefCountdown}s`;
          if (state.thiefCountdown <= 0) {
            resolveThiefEscaped();
          }
          return;
        }

        // Sự kiện trộm chỉ xảy ra vào buổi tối (19:00 - 05:00), có giãn cách chống spam
        if (isNightTime() && currHour !== prevHour) {
          const dayGapOk = state.day - state.lastThiefGameDay >= 12;
          const realGapOk = Date.now() - state.lastThiefRealMs >= 150000;
          if (dayGapOk && realGapOk && Math.random() < 0.25) {
            triggerNightThiefEvent();
          }
        }
      }

      nextDayBtn.addEventListener("click", () => {
        state.day += 1;
        state.minuteOfDay = 480; // Chuyển sang 08:00 sáng ngày kế tiếp (không giới hạn số ngày)
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      });

      function installPart(catId, part) {
        state.build[catId] = part;
        if (catId === "cpu") {
          state.physical.cpuAligned = false;
          state.physical.pastePercent = 0;
        }
        if (catId === "monitor" || catId === "gpu") {
          state.physical.displayCableConnected = false;
        }
        state.poweredOn = false;
        AudioFX.stopFanHum();
        AudioFX.playSnap();
        saveGameState();
        renderAll();
      }

      function removePart(catId) {
        state.build[catId] = null;
        if (catId === "cpu") {
          state.physical.cpuAligned = false;
          state.physical.pastePercent = 0;
        }
        if (catId === "monitor" || catId === "gpu") {
          state.physical.displayCableConnected = false;
        }
        state.poweredOn = false;
        AudioFX.stopFanHum();
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      }

      function showDropZoneForCategory(catId) {
        caseStage.classList.add("drag-over");
        svgDropZone.setAttribute("opacity", "1");
        if (catId === "monitor") {
          svgDropZone.setAttribute("x", "346");
          svgDropZone.setAttribute("y", "44");
          svgDropZone.setAttribute("width", "256");
          svgDropZone.setAttribute("height", "258");
        } else {
          svgDropZone.setAttribute("x", "36");
          svgDropZone.setAttribute("y", "28");
          svgDropZone.setAttribute("width", "276");
          svgDropZone.setAttribute("height", "264");
        }
      }

      function hideDropZone() {
        caseStage.classList.remove("drag-over");
        svgDropZone.setAttribute("opacity", "0");
      }

      caseStage.addEventListener("dragover", (e) => {
        e.preventDefault();
        if (state.draggedPart) {
          showDropZoneForCategory(state.draggedPart.catId);
        }
      });

      caseStage.addEventListener("dragleave", () => {
        hideDropZone();
      });

      caseStage.addEventListener("drop", (e) => {
        e.preventDefault();
        hideDropZone();
        if (state.draggedPart) {
          installPart(state.draggedPart.catId, state.draggedPart.part);
          state.draggedPart = null;
        }
      });

      // CẬP NHẬT ĐỒ HỌA SVG THÙNG MÁY & MONITOR
      function renderCaseVisuals() {
        const b = state.build;
        const p = state.physical;
        const rgb = state.rgbColor;

        document.getElementById("svgMbGroup").setAttribute("opacity", b.mb ? "1" : "0.18");
        document.getElementById("svgCpuGroup").setAttribute("opacity", b.cpu ? "1" : "0.16");
        document.getElementById("svgRamGroup").setAttribute("opacity", b.ram ? "1" : "0.16");
        document.getElementById("svgStorageGroup").setAttribute("opacity", b.storage ? "1" : "0.16");
        document.getElementById("svgGpuGroup").setAttribute("opacity", b.gpu ? "1" : "0.16");
        document.getElementById("svgCoolerGroup").setAttribute("opacity", b.cooler ? "1" : "0.16");
        document.getElementById("svgPsuGroup").setAttribute("opacity", b.psu ? "1" : "0.16");
        document.getElementById("svgCablesGroup").setAttribute("opacity", p.cablesConnected ? "1" : "0");
        document.getElementById("svgDisplayCable").setAttribute("opacity", p.displayCableConnected ? "1" : "0");
        document.getElementById("svgPasteBlob").setAttribute("r", p.pastePercent > 0 ? String(Math.min(11, Math.round(p.pastePercent / 9))) : "0");

        // Nhãn khoang nguồn & cáp trên SVG
        const psuBayText = document.querySelector("#svgCaseGroup text");
        if (psuBayText) psuBayText.textContent = t("svgPsuBay");
        const cableLabelText = document.querySelector("#svgDisplayCable text");
        if (cableLabelText) cableLabelText.textContent = t("svgDisplayCable");
        const idleSubText = document.querySelectorAll("#monitorIdleText text")[1];
        if (idleSubText) idleSubText.textContent = t("svgNoSignalSub");

        // Kính cường lực
        const glassEl = document.getElementById("svgGlassPanel");
        glassEl.setAttribute("opacity", p.glassOpen ? "0.05" : "0.34");
        glassEl.querySelector("text").textContent = p.glassOpen ? t("svgGlassOpen") : t("svgGlassClosed");

        // Màu LED RGB
        ["ramRgb1", "ramRgb2", "gpuRgbStrip"].forEach((id) => {
          document.getElementById(id).setAttribute("fill", rgb);
        });
        ["fanRing1", "fanRing2", "fanRing3"].forEach((id) => {
          document.getElementById(id).setAttribute("stroke", rgb);
        });

        // Hiệu ứng quạt quay khi bật nguồn
        const fanIds = ["coolerFanBlades", "caseFan1", "caseFan2", "caseFan3"];
        fanIds.forEach((id) => {
          const el = document.getElementById(id);
          if (state.poweredOn) el.classList.add("fan-spinning");
          else el.classList.remove("fan-spinning");
        });

        // Màn hình Monitor
        const monGroup = document.getElementById("svgMonitorGroup");
        const monLabel = document.getElementById("monitorModelLabel");
        const monLed = document.getElementById("monitorLed");
        const monIdle = document.getElementById("monitorIdleText");
        const monOs = document.getElementById("monitorOsScreen");

        const monText = getPartText(b.monitor);
        monGroup.setAttribute("opacity", b.monitor ? "1" : "0.24");
        monLabel.textContent = b.monitor ? `${monText.sizeLabel} • ${b.monitor.hz}Hz` : t("svgNoMonitor");

        const hasSignal = b.monitor && p.displayCableConnected && (state.poweredOn || state.osInstalled);
        monLed.setAttribute("fill", hasSignal ? "#10b981" : b.monitor ? "#f59e0b" : "#475569");
        monIdle.setAttribute("opacity", hasSignal ? "0" : "1");
        monOs.setAttribute("opacity", hasSignal ? "1" : "0");

        if (hasSignal) {
          document.getElementById("monScreenTitle").textContent = state.osInstalled
            ? `DESKTOP: ${state.selectedOs.toUpperCase()}`
            : "UEFI BIOS POST OK";
          document.getElementById("monScreenSub").textContent = state.driverInstalled
            ? t("svgGpuDriverReady")
            : t("svgBiosSub");
          document.getElementById("monScreenStatus").textContent = state.benchCompleted
            ? t("svgStatusBenchDone")
            : state.osInstalled
              ? t("svgStatusOsOk")
              : t("svgStatusNeedOs");
          document.getElementById("monTaskbarText").textContent = `${b.monitor.res} • ${b.monitor.hz}Hz`;
        }
      }

      // RENDER TOÀN BỘ GIAO DIỆN
      function renderAll() {
        applyStaticLanguageUI();
        const contract = getCurrentContract();
        const evalRes = evaluateBuild();
        const p = state.physical;

        walletDisplay.textContent = formatVND(state.wallet);
        repDisplay.textContent = String(state.rep);
        installedCount.textContent = `${evalRes.installedCount}/9 ${t("installedSuffix")}`;

        careerModeBtn.classList.toggle("active", state.mode === "career");
        repairModeBtn.classList.toggle("active", state.mode === "repair");
        sandboxModeBtn.classList.toggle("active", state.mode === "sandbox");

        updateDayNightUI();

        tabOrdersBtn.classList.toggle("active", state.leftTab === "orders");
        tabUpgradesBtn.classList.toggle("active", state.leftTab === "upgrades");
        ordersPanel.style.display = state.leftTab === "orders" ? "block" : "none";
        upgradesPanel.style.display = state.leftTab === "upgrades" ? "block" : "none";

        orderTabs.style.display = state.mode === "career" || state.mode === "repair" ? "grid" : "none";
        repairInteractionPanel.style.display = state.mode === "repair" ? "block" : "none";

        if (state.mode === "career") {
          orderTabs.innerHTML = "";
          ORDERS.forEach((o) => {
            const ot = getOrderText(o);
            const locked = state.rep < o.reqRep;
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className =
              "order-tab" +
              (o.id === contract.id ? " active" : "") +
              (state.completedOrders.has(o.id) ? " done" : "") +
              (locked ? " locked" : "");
            btn.innerHTML = `
              <strong>${ot.shortTitle}</strong>
              <span>${locked ? t("needRep", { rep: o.reqRep }) : `${t("budgetTag")}: ${formatVND(o.budget)}`}</span>
            `;
            btn.addEventListener("click", () => {
              if (locked) return;
              state.activeOrderId = o.id;
              state.poweredOn = false;
              AudioFX.stopFanHum();
              AudioFX.playSelect();
              saveGameState();
              renderAll();
            });
            orderTabs.appendChild(btn);
          });
        } else if (state.mode === "repair") {
          orderTabs.innerHTML = "";
          const activeRep = REPAIR_CASES.find((r) => r.id === state.activeRepairId) || REPAIR_CASES[0];
          const activeRt = getRepairText(activeRep);
          REPAIR_CASES.forEach((rc) => {
            const rct = getRepairText(rc);
            const btn = document.createElement("button");
            btn.type = "button";
            btn.className =
              "order-tab" +
              (rc.id === activeRep.id ? " active" : "") +
              (state.completedRepairs.has(rc.id) ? " done" : "");
            btn.innerHTML = `
              <strong>${rct.shortTitle}</strong>
              <span>${t("repairPayTag")}: +${formatVND(rc.rewardMoney)}</span>
            `;
            btn.addEventListener("click", () => {
              loadRepairCaseToBench(rc.id);
              AudioFX.playSelect();
              renderAll();
            });
            orderTabs.appendChild(btn);
          });

          if (state.repairChatLog.length === 0) {
            state.repairChatLog = [{ sender: "client", text: `${activeRt.client}: "${activeRt.symptom}"` }];
          }
          repairChatBox.innerHTML = state.repairChatLog
            .map((msg) => `<div class="chat-bubble ${msg.sender}">${msg.text}</div>`)
            .join("");
          repairChatBox.scrollTop = repairChatBox.scrollHeight;

          dialogChoices.innerHTML = "";
          activeRt.dialogues.forEach((dlg) => {
            const dBtn = document.createElement("button");
            dBtn.type = "button";
            dBtn.className = "dialog-choice-btn";
            dBtn.textContent = dlg.ask;
            dBtn.addEventListener("click", () => {
              state.repairChatLog.push({ sender: "tech", text: dlg.ask.replace("💬 ", "") });
              state.repairChatLog.push({ sender: "client", text: dlg.reply });
              AudioFX.playSelect();
              renderAll();
            });
            dialogChoices.appendChild(dBtn);
          });
        }

        // Hiển thị thông tin đơn hàng / ca sửa
        orderBrief.innerHTML = `
          <h3>${contract.title}</h3>
          <div style="font-size:0.75rem; color:var(--accent-cyan); margin-bottom:4px;">${t("clientLabel")}: <strong>${contract.client}</strong></div>
          <p>${contract.desc}</p>
          <ul class="req-list">
            ${contract.reqs.map((r) => `<li>${r}</li>`).join("")}
          </ul>
        `;

        // Render danh sách nâng cấp
        upgradeList.innerHTML = "";
        UPGRADES.forEach((u) => {
          const ut = getUpgradeText(u);
          const owned = state.ownedUpgrades.has(u.id);
          const item = document.createElement("div");
          item.className = "upgrade-item" + (owned ? " owned" : "");
          item.innerHTML = `
            <div class="upgrade-top">
              <h4>${ut.title}</h4>
              <button type="button" class="buy-upg-btn" ${owned || state.wallet < u.cost ? "disabled" : ""}>
                ${owned ? t("ownedTag") : formatVND(u.cost)}
              </button>
            </div>
            <p class="upgrade-desc">${ut.desc}</p>
          `;
          const buyBtn = item.querySelector("button");
          if (!owned) {
            buyBtn.addEventListener("click", () => {
              if (state.wallet < u.cost) return;
              state.wallet -= u.cost;
              state.ownedUpgrades.add(u.id);
              AudioFX.playOsDoneChime();
              saveGameState();
              renderAll();
            });
          }
          upgradeList.appendChild(item);
        });

        // Cập nhật 4 ô thông số
        totalCostMetric.textContent = formatVND(evalRes.totalCost);
        totalCostMetric.className =
          "metric-value " + (state.mode === "career" && evalRes.totalCost > contract.budget ? "err" : "ok");

        wattMetric.textContent = `${evalRes.totalWatt}W / ${evalRes.psuCap}W`;
        wattMetric.className =
          "metric-value " + (evalRes.psuCap > 0 && evalRes.totalWatt > evalRes.psuCap ? "err" : "ok");

        tempMetric.textContent = evalRes.installedCount > 0 ? `${evalRes.temp} °C` : "-- °C";
        tempMetric.className = "metric-value " + (evalRes.temp > 85 ? "warn" : "ok");

        aesMetric.textContent = `${evalRes.aes}%`;
        aesMetric.className = "metric-value " + (evalRes.aes >= 70 ? "ok" : "warn");

        // Cập nhật 5 bước lắp ráp vật lý
        const doneSteps = [
          p.glassOpen,
          p.cpuAligned,
          p.pastePercent >= 75,
          p.cablesConnected,
          p.displayCableConnected
        ].filter(Boolean).length;
        physProgressText.textContent = `${doneSteps}/5 ${t("completedSuffix")}`;

        stepGlassBtn.classList.toggle("done", p.glassOpen);
        document.getElementById("stepGlassIcon").textContent = p.glassOpen ? "🔓" : "🔒";

        stepCpuLockBtn.classList.toggle("done", p.cpuAligned);
        stepCpuLockBtn.disabled = !state.build.cpu;
        document.getElementById("stepCpuLockIcon").textContent = p.cpuAligned ? "✓" : "⏳";

        stepPasteBtn.classList.toggle("done", p.pastePercent >= 75);
        stepPasteBtn.disabled = !state.build.cpu || !p.cpuAligned;
        const pastePctEl = document.getElementById("pastePctLabel");
        if (pastePctEl) pastePctEl.textContent = `${p.pastePercent}%`;
        document.getElementById("stepPasteIcon").textContent = p.pastePercent >= 75 ? "✓" : "💧";

        stepCableBtn.classList.toggle("done", p.cablesConnected);
        stepCableBtn.disabled = !state.build.psu || !state.build.mb;
        document.getElementById("stepCableIcon").textContent = p.cablesConnected ? "✓" : "🔌";

        stepDisplayCableBtn.classList.toggle("done", p.displayCableConnected);
        stepDisplayCableBtn.disabled = !state.build.monitor;
        document.getElementById("stepDisplayCableIcon").textContent = p.displayCableConnected ? "✓" : "🖥️";

        // Hộp kiểm tra tương thích
        if (evalRes.installedCount === 0) {
          compatBox.innerHTML = `<div class="compat-item warn">${t("emptyHint")}</div>`;
        } else if (evalRes.errors.length > 0) {
          compatBox.innerHTML = evalRes.errors
            .map((e) => `<div class="compat-item err">❌ ${e}</div>`)
            .join("");
        } else {
          const lines = [`<div class="compat-item ok">${t("compatOk", { count: evalRes.installedCount })}</div>`];
          evalRes.warnings.forEach((w) => lines.push(`<div class="compat-item warn">⚠️ ${w}</div>`));
          compatBox.innerHTML = lines.join("");
        }

        // Render Tabs & Danh sách Kho linh kiện
        catTabs.innerHTML = "";
        CATEGORIES.forEach((cat) => {
          const cBtn = document.createElement("button");
          cBtn.type = "button";
          cBtn.className = "cat-btn" + (cat.id === state.activeCategory ? " active" : "");
          const hasPart = Boolean(state.build[cat.id]);
          const catTitle = state.lang === "en" ? (CAT_LABELS_EN[cat.id] || cat.label) : cat.label;
          cBtn.textContent = (hasPart ? "✓ " : "") + catTitle;
          cBtn.addEventListener("click", () => {
            state.activeCategory = cat.id;
            AudioFX.playSelect();
            saveGameState();
            renderAll();
          });
          catTabs.appendChild(cBtn);
        });

        partsList.innerHTML = "";
        const items = PARTS_DB[state.activeCategory] || [];
        items.forEach((part) => {
          const pt = getPartText(part);
          const isInstalled = state.build[state.activeCategory]?.id === part.id;
          const card = document.createElement("div");
          card.className = "part-card" + (isInstalled ? " installed" : "");
          card.draggable = true;

          card.addEventListener("dragstart", () => {
            state.draggedPart = { catId: state.activeCategory, part };
            showDropZoneForCategory(state.activeCategory);
          });

          card.addEventListener("dragend", () => {
            state.draggedPart = null;
            hideDropZone();
          });

          card.innerHTML = `
            <div class="part-info">
              <h4>${pt.name} <span class="drag-tag">${t("dragTag")}</span></h4>
              <div class="part-specs"><span>${pt.specs}</span></div>
              <span class="part-price">${formatVND(part.price)}</span>
            </div>
            <button type="button" class="part-install-btn ${isInstalled ? "remove" : ""}">
              ${isInstalled ? t("removeBtn") : t("installBtn")}
            </button>
          `;

          card.querySelector("button").addEventListener("click", () => {
            if (isInstalled) removePart(state.activeCategory);
            else installPart(state.activeCategory, part);
          });

          partsList.appendChild(card);
        });

        renderCaseVisuals();
      }

      // SỰ KIỆN 5 BƯỚC LẮP RÁP VẬT LÝ
      stepGlassBtn.addEventListener("click", () => {
        state.physical.glassOpen = !state.physical.glassOpen;
        AudioFX.playSnap();
        saveGameState();
        renderAll();
      });

      stepCpuLockBtn.addEventListener("click", () => {
        if (!state.build.cpu) return;
        state.physical.cpuAligned = true;
        AudioFX.playSnap();
        saveGameState();
        renderAll();
      });

      // Mini-game vẽ keo tản nhiệt
      const pasteDots = [];
      let isPaintingPaste = false;

      function redrawPasteCanvas() {
        pasteCtx.clearRect(0, 0, 240, 240);
        pasteCtx.fillStyle = "#0f172a";
        pasteCtx.fillRect(15, 15, 210, 210);
        pasteCtx.fillStyle = "#cbd5e1";
        pasteCtx.fillRect(42, 42, 156, 156);
        pasteCtx.strokeStyle = "#64748b";
        pasteCtx.lineWidth = 3;
        pasteCtx.strokeRect(42, 42, 156, 156);

        pasteCtx.fillStyle = "#334155";
        pasteCtx.font = "bold 13px sans-serif";
        pasteCtx.textAlign = "center";
        pasteCtx.fillText("CPU IHS SURFACE", 120, 124);

        pasteCtx.fillStyle = "rgba(56, 189, 248, 0.85)";
        pasteDots.forEach((pt) => {
          pasteCtx.beginPath();
          pasteCtx.arc(pt.x, pt.y, 14, 0, Math.PI * 2);
          pasteCtx.fill();
        });
      }

      function paintPasteAt(clientX, clientY) {
        const rect = pasteCanvas.getBoundingClientRect();
        const x = ((clientX - rect.left) / rect.width) * 240;
        const y = ((clientY - rect.top) / rect.height) * 240;
        if (x >= 45 && x <= 195 && y >= 45 && y <= 195) {
          pasteDots.push({ x, y });
          const pct = Math.min(100, Math.round((pasteDots.length / 36) * 100));
          state.physical.pastePercent = pct;
          pasteModalPct.textContent = `${pct}%`;
          redrawPasteCanvas();
        }
      }

      pasteCanvas.addEventListener("pointerdown", (e) => {
        isPaintingPaste = true;
        paintPasteAt(e.clientX, e.clientY);
      });

      pasteCanvas.addEventListener("pointermove", (e) => {
        if (isPaintingPaste) paintPasteAt(e.clientX, e.clientY);
      });

      window.addEventListener("pointerup", () => {
        isPaintingPaste = false;
      });

      stepPasteBtn.addEventListener("click", () => {
        if (!state.build.cpu || !state.physical.cpuAligned) return;
        pasteModalPct.textContent = `${state.physical.pastePercent}%`;
        redrawPasteCanvas();
        pasteModal.classList.add("active");
      });

      document.getElementById("resetPasteBtn").addEventListener("click", () => {
        pasteDots.length = 0;
        state.physical.pastePercent = 0;
        pasteModalPct.textContent = "0%";
        redrawPasteCanvas();
      });

      document.getElementById("donePasteBtn").addEventListener("click", () => {
        pasteModal.classList.remove("active");
        AudioFX.playSnap();
        saveGameState();
        renderAll();
      });

      document.getElementById("closePasteModal").addEventListener("click", () => {
        pasteModal.classList.remove("active");
        saveGameState();
        renderAll();
      });

      stepCableBtn.addEventListener("click", () => {
        if (!state.build.psu || !state.build.mb) return;
        state.physical.cablesConnected = true;
        AudioFX.playCablePlug();
        saveGameState();
        renderAll();
      });

      stepDisplayCableBtn.addEventListener("click", () => {
        if (!state.build.monitor) return;
        state.physical.displayCableConnected = true;
        AudioFX.playCablePlug();
        saveGameState();
        renderAll();
      });

      clearBuildBtn.addEventListener("click", () => {
        Object.keys(state.build).forEach((k) => { state.build[k] = null; });
        state.physical = {
          glassOpen: false,
          cpuAligned: false,
          pastePercent: 0,
          cablesConnected: false,
          displayCableConnected: false
        };
        pasteDots.length = 0;
        state.poweredOn = false;
        state.osInstalled = false;
        state.driverInstalled = false;
        state.benchCompleted = false;
        AudioFX.stopFanHum();
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      });

      // MODAL CÀI ĐẶT HỆ ĐIỀU HÀNH & DRIVER
      function renderOsVisualStage(stage) {
        const isUbuntu = state.selectedOs.includes("Ubuntu");
        if (stage === "setup") {
          osVisualStage.innerHTML = `
            <div class="win-setup-window ${isUbuntu ? "ubuntu" : ""}">
              <div class="win-setup-title">
                <span>${isUbuntu ? "🐧 Ubuntu Studio Installer" : "🪟 Windows 11 Setup"}</span>
                <span>${t("osSetupCopying")}</span>
              </div>
              <ul class="win-setup-steps">
                <li>${t("osSetupStep1")}</li>
                <li>${t("osSetupStep2", { os: state.selectedOs })}</li>
                <li>${t("osSetupStep3")}</li>
              </ul>
            </div>
          `;
        } else if (stage === "desktop" || state.osInstalled) {
          osVisualStage.innerHTML = `
            <div class="desktop-preview-box">
              <div class="desktop-icons-row">
                <div class="desk-icon">💻 This PC</div>
                <div class="desk-icon">🚀 3DMark Pro</div>
                <div class="desk-icon">🎛️ GPU Control</div>
                <div class="desk-icon">🛡️ Defender OK</div>
              </div>
              <div class="desktop-taskbar">
                <span>${isUbuntu ? "🐧" : "🪟"} ${state.selectedOs}</span>
                <span>${state.driverInstalled ? t("osDeskDriverOk") : t("osDeskDriverBasic")} • ${state.build.monitor?.hz || 60}Hz</span>
              </div>
            </div>
          `;
        } else {
          osVisualStage.innerHTML = "";
        }
      }

      openOsBtn.addEventListener("click", () => {
        const evalRes = evaluateBuild();
        if (!evalRes.canBoot) {
          AudioFX.playError();
          compatBox.innerHTML = `<div class="compat-item err">${t("openOsErrParts")}</div>`;
          return;
        }
        if (!state.physical.displayCableConnected) {
          AudioFX.playError();
          compatBox.innerHTML = `<div class="compat-item err">${t("openOsErrCable")}</div>`;
          return;
        }
        usbStatusText.textContent = state.usbPlugged ? t("usbPlugged") : t("usbUnplugged");
        osConsoleLog.innerHTML = state.usbPlugged
          ? t("osConsoleUsbReady", { os: state.selectedOs })
          : t("osConsoleInit");
        osProgressFill.style.width = state.osInstalled ? "100%" : "0%";
        renderOsVisualStage(state.osInstalled ? "desktop" : "idle");
        osModal.classList.add("active");
      });

      document.getElementById("closeOsModal").addEventListener("click", () => {
        osModal.classList.remove("active");
        renderCaseVisuals();
      });

      document.querySelectorAll(".os-choice").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.selectedOs = btn.getAttribute("data-os") || "Windows 11 Pro Lite";
          document.querySelectorAll(".os-choice").forEach((b) => b.classList.remove("active"));
          btn.classList.add("active");
          AudioFX.playSelect();
          saveGameState();
        });
      });

      document.getElementById("plugUsbBtn").addEventListener("click", () => {
        state.usbPlugged = true;
        usbStatusText.textContent = t("usbPluggedOk");
        osConsoleLog.innerHTML = t("osConsoleUsbReady", { os: state.selectedOs });
        AudioFX.playCablePlug();
        saveGameState();
      });

      let osTimer = null;
      document.getElementById("installOsRunBtn").addEventListener("click", () => {
        if (!state.usbPlugged) {
          AudioFX.playError();
          osConsoleLog.innerHTML = t("osErrNoUsb");
          return;
        }
        if (osTimer) clearInterval(osTimer);
        let pct = 0;
        renderOsVisualStage("setup");
        osConsoleLog.innerHTML = t("osInstalling", { os: state.selectedOs });
        osTimer = setInterval(() => {
          pct += 20;
          osProgressFill.style.width = `${pct}%`;
          if (pct >= 100) {
            clearInterval(osTimer);
            osTimer = null;
            state.osInstalled = true;
            renderOsVisualStage("desktop");
            osConsoleLog.innerHTML = t("osInstallDone", { os: state.selectedOs });
            AudioFX.playOsDoneChime();
            saveGameState();
            renderCaseVisuals();
          }
        }, 240);
      });

      document.getElementById("installDriverBtn").addEventListener("click", () => {
        if (!state.osInstalled) {
          AudioFX.playError();
          osConsoleLog.innerHTML = t("osErrNoOs");
          return;
        }
        state.driverInstalled = true;
        renderOsVisualStage("desktop");
        osConsoleLog.innerHTML = t("osDriverDone");
        AudioFX.playOsDoneChime();
        saveGameState();
        renderCaseVisuals();
      });

      // BẬT NGUỒN & CHẠY BENCHMARK NGHIỆM THU
      powerOnBtn.addEventListener("click", () => {
        const evalRes = evaluateBuild();
        const p = state.physical;
        const missingPhys = [];
        if (!p.cpuAligned) missingPhys.push(t("missStep2"));
        if (p.pastePercent < 75) missingPhys.push(t("missStep3", { pct: p.pastePercent }));
        if (!p.cablesConnected) missingPhys.push(t("missStep4"));
        if (!p.displayCableConnected) missingPhys.push(t("missStep5"));

        if (!evalRes.canBoot || missingPhys.length > 0) {
          AudioFX.playError();
          const allIssues = [...evalRes.errors, ...missingPhys];
          compatBox.innerHTML = allIssues
            .map((msg) => `<div class="compat-item err">❌ ${msg}</div>`)
            .join("");
          return;
        }

        state.poweredOn = true;
        state.benchCompleted = true;
        AudioFX.startFanHum();
        AudioFX.playOsDoneChime();
        saveGameState();
        renderCaseVisuals();

        const contract = getCurrentContract();
        const cpuName = getPartText(state.build.cpu).name;
        const monSize = getPartText(state.build.monitor).sizeLabel;
        bootLog.innerHTML = `
          &gt; POST BIOS: CPU ${cpuName} | RAM ${state.build.ram.gb}GB ${state.build.ram.ddr} | Monitor ${monSize} [OK]<br/>
          &gt; ${t("benchStressLine")}
        `;
        resScore.textContent = `${evalRes.score} ${t("pointsUnit")}`;
        resTemp.textContent = `${evalRes.temp} °C`;
        resOsStatus.textContent = state.osInstalled
          ? `${state.selectedOs}${state.driverInstalled ? " + Driver ✔" : ""}`
          : t("notInstalledOs");
        resBudget.textContent =
          contract.budget === Infinity
            ? `${formatVND(evalRes.totalCost)} (${t("unlimitedTag")})`
            : `${formatVND(evalRes.totalCost)} / ${formatVND(contract.budget)}`;

        goDeliveryBtn.style.display = "none";

        if (state.mode === "sandbox") {
          verdictBanner.className = "verdict-banner pass";
          verdictBanner.innerHTML = t("verdictSandbox");
          goDeliveryBtn.style.display = "inline-flex";
        } else if (state.mode === "repair") {
          const repCase = REPAIR_CASES.find((r) => r.id === state.activeRepairId) || REPAIR_CASES[0];
          const rt = getRepairText(repCase);
          const repFails = [];
          if (!state.osInstalled) repFails.push(t("repFailNoOs"));
          if (repCase.id === "rep_dead_psu" && (state.build.psu?.capacity || 0) < 650) {
            repFails.push(t("repFailWeakPsu"));
          }
          if (repFails.length > 0) {
            verdictBanner.className = "verdict-banner fail";
            verdictBanner.innerHTML = `${t("verdictRepairFailHead")}<br/>• ${repFails.join("<br/>• ")}`;
          } else {
            verdictBanner.className = "verdict-banner pass";
            verdictBanner.innerHTML = t("verdictRepairPass", { client: rt.client, reward: formatVND(repCase.rewardMoney) });
            goDeliveryBtn.style.display = "inline-flex";
          }
        } else {
          // Chế độ Hợp Đồng Lắp Mới
          const failReasons = [];
          if (!state.osInstalled) failReasons.push(t("conFailNoOs"));
          if (evalRes.score < contract.minScore) failReasons.push(t("conFailScore", { score: evalRes.score, min: contract.minScore }));
          if (evalRes.aes < contract.minAesthetics) failReasons.push(t("conFailAes", { aes: evalRes.aes, min: contract.minAesthetics }));
          if (contract.requireGpu && !state.build.gpu) failReasons.push(t("conFailGpu"));
          if (contract.requireAio && (!state.build.cooler || !state.build.cooler.isAio)) failReasons.push(t("conFailAio"));
          if (evalRes.temp > 82) failReasons.push(t("conFailTemp", { temp: evalRes.temp }));

          if (failReasons.length > 0) {
            verdictBanner.className = "verdict-banner fail";
            verdictBanner.innerHTML = `${t("verdictContractFailHead")}<br/>• ${failReasons.join("<br/>• ")}`;
          } else {
            verdictBanner.className = "verdict-banner pass";
            verdictBanner.innerHTML = t("verdictContractPass", {
              client: contract.client,
              reward: formatVND(contract.rewardMoney),
              rep: contract.rewardRep
            });
            goDeliveryBtn.style.display = "inline-flex";
          }
        }

        benchModal.classList.add("active");
      });

      document.getElementById("closeBenchBtn").addEventListener("click", () => benchModal.classList.remove("active"));
      document.getElementById("closeBenchFooterBtn").addEventListener("click", () => benchModal.classList.remove("active"));

      // MINI-GAME LÁI XE GIAO MÁY TẬN TAY KHÁCH HÀNG
      const deliveryState = {
        running: false,
        lane: 1, // 0, 1, 2
        distance: 0,
        integrity: 100,
        obstacles: [],
        spawnTimer: 0,
        lastTs: 0
      };

      goDeliveryBtn.addEventListener("click", () => {
        benchModal.classList.remove("active");
        startDeliveryGame();
      });

      function startDeliveryGame() {
        deliveryState.running = true;
        deliveryState.lane = 1;
        deliveryState.distance = 0;
        deliveryState.integrity = 100;
        deliveryState.obstacles = [];
        deliveryState.spawnTimer = 0.5;
        deliveryState.lastTs = 0;
        deliveryHud.textContent = `${t("safetyLabel")}: 100%`;
        deliveryDistText.textContent = `${t("distLabel")}: 0%`;
        deliveryModal.classList.add("active");
        requestAnimationFrame(deliveryLoop);
      }

      document.getElementById("laneUpBtn").addEventListener("click", () => {
        if (deliveryState.lane > 0) {
          deliveryState.lane--;
          AudioFX.playSelect();
        }
      });

      document.getElementById("laneDownBtn").addEventListener("click", () => {
        if (deliveryState.lane < 2) {
          deliveryState.lane++;
          AudioFX.playSelect();
        }
      });

      window.addEventListener("keydown", (e) => {
        if (!deliveryState.running) return;
        if (e.key === "ArrowUp" || e.key === "w" || e.key === "W") {
          if (deliveryState.lane > 0) deliveryState.lane--;
        } else if (e.key === "ArrowDown" || e.key === "s" || e.key === "S") {
          if (deliveryState.lane < 2) deliveryState.lane++;
        }
      });

      function deliveryLoop(ts) {
        if (!deliveryState.running) return;
        if (!deliveryState.lastTs) deliveryState.lastTs = ts;
        const dt = Math.min(0.05, (ts - deliveryState.lastTs) / 1000);
        deliveryState.lastTs = ts;

        deliveryState.distance += dt * 15; // ~6.6 giây hoàn thành
        if (deliveryState.distance >= 100) {
          deliveryState.distance = 100;
          completeDelivery();
          return;
        }

        deliveryDistText.textContent = `${t("distLabel")}: ${Math.floor(deliveryState.distance)}%`;

        deliveryState.spawnTimer -= dt;
        if (deliveryState.spawnTimer <= 0) {
          deliveryState.obstacles.push({
            x: 540,
            lane: Math.floor(Math.random() * 3),
            hit: false
          });
          deliveryState.spawnTimer = 0.92;
        }

        for (let i = deliveryState.obstacles.length - 1; i >= 0; i--) {
          const ob = deliveryState.obstacles[i];
          ob.x -= 260 * dt;
          if (!ob.hit && ob.lane === deliveryState.lane && ob.x > 42 && ob.x < 118) {
            ob.hit = true;
            deliveryState.integrity = Math.max(50, deliveryState.integrity - 15);
            deliveryHud.textContent = `${t("safetyLabel")}: ${deliveryState.integrity}%`;
            AudioFX.playBump();
          }
          if (ob.x < -30) deliveryState.obstacles.splice(i, 1);
        }

        renderDeliveryCanvas();
        requestAnimationFrame(deliveryLoop);
      }

      function renderDeliveryCanvas() {
        const ctx = deliveryCtx;
        ctx.fillStyle = "#0f172a";
        ctx.fillRect(0, 0, 520, 230);

        // Mặt đường 3 làn
        ctx.fillStyle = "#1e293b";
        ctx.fillRect(0, 25, 520, 180);
        ctx.strokeStyle = "#64748b";
        ctx.setLineDash([14, 10]);
        ctx.lineWidth = 2;
        [85, 145].forEach((y) => {
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(520, y);
          ctx.stroke();
        });
        ctx.setLineDash([]);

        const laneY = [55, 115, 175];

        // Chướng ngại vật ổ gà / cọc tiêu
        deliveryState.obstacles.forEach((ob) => {
          const y = laneY[ob.lane];
          ctx.fillStyle = "#f97316";
          ctx.beginPath();
          ctx.moveTo(ob.x, y - 14);
          ctx.lineTo(ob.x + 14, y + 14);
          ctx.lineTo(ob.x - 14, y + 14);
          ctx.closePath();
          ctx.fill();
        });

        // Xe tải giao PC
        const truckY = laneY[deliveryState.lane];
        ctx.fillStyle = "#06b6d4";
        ctx.fillRect(46, truckY - 18, 56, 36);
        ctx.fillStyle = "#3b82f6";
        ctx.fillRect(102, truckY - 13, 22, 31);
        ctx.fillStyle = "#f8fafc";
        ctx.font = "bold 10px sans-serif";
        ctx.fillText("PC PRO", 54, truckY + 4);
      }

      function completeDelivery() {
        deliveryState.running = false;
        renderDeliveryCanvas();
        AudioFX.playOsDoneChime();

        const contract = getCurrentContract();
        let isFirst = false;
        if (state.mode === "career") {
          isFirst = !state.completedOrders.has(contract.id);
          state.completedOrders.add(contract.id);
        } else if (state.mode === "repair") {
          isFirst = !state.completedRepairs.has(contract.id);
          state.completedRepairs.add(contract.id);
        }

        const basePay = isFirst ? contract.rewardMoney : 1000000;
        const tip = deliveryState.integrity === 100 ? 800000 : deliveryState.integrity >= 85 ? 400000 : 0;
        const totalEarn = basePay + tip;
        const repEarn = isFirst ? contract.rewardRep : 10;

        state.wallet += totalEarn;
        state.rep += repEarn;
        saveGameState();

        setTimeout(() => {
          deliveryModal.classList.remove("active");
          verdictBanner.className = "verdict-banner pass";
          verdictBanner.innerHTML = state.lang === "en"
            ? `🏆 <strong>Delivery Successful!</strong> (PC Integrity: ${deliveryState.integrity}%)<br/>• Service Fee &amp; Smooth Delivery Tip: <strong>+${formatVND(totalEarn)}</strong><br/>• Shop Reputation: <strong>+${repEarn} ⭐</strong>`
            : `🏆 <strong>Giao máy thành công!</strong> (Độ an toàn PC: ${deliveryState.integrity}%)<br/>• Tiền công &amp; thưởng giao êm ái: <strong>+${formatVND(totalEarn)}</strong><br/>• Điểm Uy tín cửa hàng: <strong>+${repEarn} ⭐</strong>`;
          goDeliveryBtn.style.display = "none";
          benchModal.classList.add("active");
          renderAll();
        }, 350);
      }

      // SỔ TAY UPDATE, ÂM THANH, NGÔN NGỮ & ĐẶT LẠI DỮ LIỆU
      changelogBtn.addEventListener("click", () => {
        AudioFX.playSelect();
        renderChangelogModal();
        changelogModal.classList.add("active");
      });

      document.getElementById("closeChangelogBtn").addEventListener("click", () => changelogModal.classList.remove("active"));
      document.getElementById("closeChangelogFooterBtn").addEventListener("click", () => changelogModal.classList.remove("active"));

      function toggleLanguage() {
        state.lang = state.lang === "vi" ? "en" : "vi";
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      }

      langToggleBtn.addEventListener("click", toggleLanguage);

      soundBtn.addEventListener("click", () => {
        const isOn = AudioFX.toggle();
        soundBtn.textContent = isOn ? t("soundOn") : t("soundOff");
        soundBtn.setAttribute("aria-pressed", String(isOn));
      });

      resetSaveBtn.addEventListener("click", () => {
        resetConfirmModal.classList.add("active");
      });

      document.getElementById("closeResetModalBtn").addEventListener("click", () => resetConfirmModal.classList.remove("active"));
      document.getElementById("cancelResetBtn").addEventListener("click", () => resetConfirmModal.classList.remove("active"));
      document.getElementById("confirmResetBtn").addEventListener("click", () => {
        resetConfirmModal.classList.remove("active");
        resetAllProgress();
      });

      // CHUYỂN CHẾ ĐỘ CHƠI
      careerModeBtn.addEventListener("click", () => {
        state.mode = "career";
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      });

      repairModeBtn.addEventListener("click", () => {
        state.mode = "repair";
        if (!state.build.mb && !state.build.cpu) {
          loadRepairCaseToBench(state.activeRepairId);
        }
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      });

      sandboxModeBtn.addEventListener("click", () => {
        state.mode = "sandbox";
        AudioFX.playSelect();
        saveGameState();
        renderAll();
      });

      tabOrdersBtn.addEventListener("click", () => {
        state.leftTab = "orders";
        AudioFX.playSelect();
        renderAll();
      });

      tabUpgradesBtn.addEventListener("click", () => {
        state.leftTab = "upgrades";
        AudioFX.playSelect();
        renderAll();
      });

      document.querySelectorAll(".rgb-dot").forEach((dot) => {
        dot.addEventListener("click", () => {
          state.rgbColor = dot.getAttribute("data-rgb") || "#06b6d4";
          document.querySelectorAll(".rgb-dot").forEach((d) => d.classList.remove("active"));
          dot.classList.add("active");
          AudioFX.playSelect();
          saveGameState();
          renderCaseVisuals();
        });
      });

      function resolveThiefEscaped() {
        state.thiefActive = false;
        thiefBanner.classList.remove("active");
        const loss = Math.min(state.wallet, 1200000);
        state.wallet = Math.max(0, state.wallet - loss);
        AudioFX.playError();
        flashAutoSaveBadge(t("thiefEscapedMsg", { loss: formatVND(loss) }));
        saveGameState();
        renderAll();
      }

      callPoliceBtn.addEventListener("click", callPoliceCatchThief);

      window.addEventListener("keydown", (e) => {
        if ((e.key === "p" || e.key === "P") && document.activeElement?.tagName !== "INPUT") {
          if (state.thiefActive) {
            e.preventDefault();
            callPoliceCatchThief();
          }
        }
      });

      // Đồng hồ thời gian thực chạy chu kỳ Ngày / Đêm liên tục (mỗi 2 giây = +20 phút trong game)
      setInterval(() => {
        advanceDayTime(20);
        if (state.minuteOfDay % 120 === 0) {
          saveGameState();
        }
      }, 2000);

      // Khởi chạy ứng dụng
      loadGameState();
      renderAll();
    })();
  </script>
</body>
</html>
Game có mã nguồn mở nhé :)
