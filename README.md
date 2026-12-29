<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, interactive-widget=resizes-content">
    <title>NAWA - مساعد ذكي</title>
    <style>
        :root {
            --bg-dark: #060b18;
            --bg-glow-1: rgba(37, 99, 235, 0.24);
            --bg-glow-2: rgba(14, 165, 233, 0.18);
            --surface: rgba(12, 24, 52, 0.84);
            --surface-2: rgba(18, 36, 74, 0.92);
            --ink: #f8fafc;
            --muted: #9fb3d1;
            --border: rgba(96, 165, 250, 0.24);
            --blue: #2563eb;
            --sky: #38bdf8;
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background:
                radial-gradient(circle at 80% 10%, var(--bg-glow-1), transparent 48%),
                radial-gradient(circle at 15% 75%, var(--bg-glow-2), transparent 48%),
                linear-gradient(180deg, #071126 0%, var(--bg-dark) 100%);
            color: var(--ink);
            min-height: 100vh;
            padding-bottom: 185px;
        }

        body.keyboard-open {
            padding-bottom: 24px;
        }

        body.keyboard-open .bottom-dock,
        body:has(.composer-input:focus) .bottom-dock {
            display: none !important;
        }

        .app-shell {
            max-width: 680px;
            margin: 0 auto;
            padding: 14px 16px 32px;
        }

        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            margin-bottom: 18px;
            position: relative;
        }

        .icon-circle {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            background: var(--surface);
            border: 1px solid var(--border);
            color: var(--ink);
            font-size: 20px;
            display: grid;
            place-items: center;
            cursor: pointer;
        }

        .icon-circle:hover {
            border-color: var(--sky);
        }

        .model-pill {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 22px;
            padding: 7px 14px;
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            color: var(--ink);
            font-family: inherit;
            transition: border-color 0.16s ease, box-shadow 0.16s ease;
        }

        .model-pill:hover {
            border-color: var(--sky);
            box-shadow: 0 0 18px rgba(56, 189, 248, 0.22);
        }

        .model-meta {
            text-align: right;
            line-height: 1.25;
        }

        .model-name {
            font-size: 14px;
            font-weight: 700;
            color: var(--ink);
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .status-dot {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: #22c55e;
            display: inline-block;
        }

        .model-sub {
            font-size: 11px;
            color: var(--muted);
        }

        .spark-badge {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--blue), var(--sky));
            display: grid;
            place-items: center;
            font-size: 13px;
            color: #fff;
            flex-shrink: 0;
        }

        .capabilities-menu {
            position: absolute;
            top: 56px;
            right: 0;
            width: 275px;
            background: rgba(11, 22, 48, 0.97);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(96, 165, 250, 0.35);
            border-radius: 20px;
            padding: 10px;
            box-shadow: 0 16px 36px rgba(0, 0, 0, 0.55);
            display: none;
            flex-direction: column;
            gap: 6px;
            z-index: 45;
            animation: fadeUp 0.16s ease;
        }

        .capabilities-menu.open {
            display: flex;
        }

        .cap-menu-header {
            font-size: 11.5px;
            color: var(--muted);
            padding: 4px 8px 6px;
            border-bottom: 1px solid var(--border);
            font-weight: 700;
        }

        .cap-option {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid transparent;
            border-radius: 14px;
            padding: 10px 10px;
            text-align: right;
            color: var(--ink);
            font-family: inherit;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: background 0.15s ease, border-color 0.15s ease;
        }

        .cap-option:hover {
            background: rgba(37, 99, 235, 0.22);
            border-color: rgba(96, 165, 250, 0.45);
        }

        .cap-opt-icon {
            width: 32px;
            height: 32px;
            border-radius: 10px;
            background: rgba(56, 189, 248, 0.14);
            display: grid;
            place-items: center;
            font-size: 15px;
            flex-shrink: 0;
        }

        .cap-opt-text {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        .cap-opt-title {
            font-size: 13px;
            font-weight: 700;
        }

        .cap-opt-sub {
            font-size: 11px;
            color: var(--muted);
        }

        .view {
            display: none;
        }

        .view.active {
            display: block;
            animation: fadeUp 0.2s ease;
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero {
            text-align: center;
            margin: 6px 0 18px;
        }

        .orb-wrap {
            width: 138px;
            height: 138px;
            margin: 0 auto 10px;
            position: relative;
            display: grid;
            place-items: center;
        }

        .orb-ring {
            position: absolute;
            inset: 2px;
            border-radius: 50%;
            border: 2.5px solid transparent;
            border-top-color: var(--sky);
            border-left-color: var(--blue);
            border-bottom-color: #60a5fa;
            animation: spin 8s linear infinite;
            pointer-events: none;
        }

        .orb-core {
            width: 118px;
            height: 118px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 25%, rgba(56, 189, 248, 0.26), rgba(9, 20, 48, 0.96) 75%);
            box-shadow: 0 0 34px rgba(37, 99, 235, 0.45), inset 0 0 16px rgba(56, 189, 248, 0.24);
            display: grid;
            place-items: center;
            overflow: hidden;
            position: relative;
        }

        .orb-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center 22%;
            display: none;
            cursor: zoom-in;
        }

        .orb-img.active {
            display: block;
        }

        .orb-placeholder {
            font-size: 12px;
            color: var(--muted);
            padding: 8px;
            line-height: 1.4;
            cursor: pointer;
        }

        .orb-placeholder.hidden {
            display: none;
        }

        .orb-actions {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            margin-bottom: 10px;
        }

        .pick-avatar-btn {
            background: rgba(37, 99, 235, 0.2);
            color: #dbeafe;
            border: 1px solid rgba(96, 165, 250, 0.38);
            border-radius: 999px;
            padding: 5px 12px;
            font-family: inherit;
            font-size: 11.5px;
            font-weight: 700;
            cursor: pointer;
        }

        .pick-avatar-btn:hover {
            background: rgba(37, 99, 235, 0.34);
        }

        .remove-orb-btn {
            background: rgba(225, 29, 72, 0.16);
            color: #fecdd3;
            border: 1px solid rgba(251, 113, 133, 0.35);
            border-radius: 999px;
            padding: 5px 10px;
            font-family: inherit;
            font-size: 11.5px;
            font-weight: 700;
            cursor: pointer;
        }

        .remove-orb-btn:hover {
            background: #e11d48;
            color: #fff;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .caps-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(56, 189, 248, 0.06);
            border: 1px solid var(--border);
            border-radius: 999px;
            padding: 6px 14px;
            font-size: 12px;
            color: var(--muted);
            margin-bottom: 12px;
        }

        .hero-title {
            margin: 0 0 6px;
            font-size: 28px;
            font-weight: 800;
            letter-spacing: -0.3px;
        }

        .hero-title span {
            background: linear-gradient(90deg, #60a5fa, #38bdf8, #93c5fd);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-sub {
            margin: 0 auto;
            color: var(--muted);
            font-size: 14.5px;
            max-width: 440px;
        }

        .intro-guide-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 15px 16px;
            margin-bottom: 16px;
            box-shadow: 0 10px 26px rgba(0, 0, 0, 0.28);
        }

        .intro-guide-card.hidden {
            display: none;
        }

        .intro-guide-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            margin-bottom: 8px;
        }

        .intro-guide-title {
            font-size: 15px;
            font-weight: 800;
            color: #e0f2fe;
        }

        .intro-creator-badge {
            font-size: 11px;
            font-weight: 800;
            padding: 3px 9px;
            border-radius: 999px;
            background: rgba(250, 204, 21, 0.14);
            border: 1px solid rgba(250, 204, 21, 0.4);
            color: #fde047;
        }

        .intro-guide-text {
            margin: 0 0 10px;
            font-size: 13.5px;
            line-height: 1.75;
            color: var(--muted);
        }

        .intro-guide-steps {
            margin: 0;
            padding-right: 18px;
            font-size: 13px;
            line-height: 1.75;
            color: var(--ink);
        }

        .intro-guide-steps li {
            margin-bottom: 4px;
        }

        .chat-box {
            background: transparent;
            border: none;
            padding: 4px 0 10px;
            margin-bottom: 14px;
            display: none;
            flex-direction: column;
            gap: 16px;
        }

        .chat-box.has-msgs {
            display: flex;
        }

        .msg {
            width: 100%;
            max-width: 100%;
            padding: 12px 14px;
            border-radius: 16px;
            font-size: 15px;
            line-height: 1.85;
            word-break: break-word;
        }

        .msg.user {
            background: rgba(37, 99, 235, 0.18);
            border: 1px solid rgba(96, 165, 250, 0.35);
            color: #e0f2fe;
            font-weight: 600;
            white-space: pre-line;
        }

        .msg.assistant {
            background: transparent;
            border: none;
            border-bottom: 1px solid rgba(96, 165, 250, 0.14);
            border-radius: 0;
            padding: 6px 2px 16px;
            color: var(--ink);
        }

        .msg-text {
            white-space: pre-line;
        }

        .att-chip {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(15, 29, 61, 0.9);
            border: 1px solid rgba(96, 165, 250, 0.32);
            border-radius: 12px;
            padding: 6px 10px;
            font-size: 12px;
            color: #e2e8f0;
        }

        .att-chip img {
            width: 34px;
            height: 34px;
            object-fit: cover;
            border-radius: 8px;
        }

        .att-remove {
            background: rgba(225, 29, 72, 0.25);
            color: #fecdd3;
            border: none;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 12px;
            line-height: 1;
            cursor: pointer;
            display: grid;
            place-items: center;
        }

        .att-remove:hover {
            background: #e11d48;
            color: #fff;
        }

        .msg-attachments {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 10px;
            margin-top: 10px;
        }

        .msg-att-card {
            background: rgba(15, 29, 61, 0.72);
            border: 1px solid rgba(96, 165, 250, 0.24);
            border-radius: 12px;
            padding: 8px;
            font-size: 12px;
        }

        .msg-att-card img {
            width: 100%;
            height: 110px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 6px;
            cursor: zoom-in;
            display: block;
        }

        .msg-att-name {
            font-weight: 700;
            color: #e2e8f0;
            word-break: break-all;
        }

        .msg-att-meta {
            color: var(--muted);
            font-size: 11px;
            margin-top: 2px;
        }

        .code-block {
            margin-top: 10px;
            background: rgba(4, 9, 22, 0.92);
            border: 1px solid rgba(96, 165, 250, 0.28);
            border-radius: 14px;
            padding: 12px;
            font-family: Consolas, Monaco, 'Courier New', monospace;
            font-size: 12px;
            line-height: 1.55;
            color: #bae6fd;
            overflow-x: auto;
            white-space: pre;
            direction: ltr;
            text-align: left;
            max-height: 300px;
        }

        .preview-frame {
            margin-top: 12px;
            width: 100%;
            height: 430px;
            border: 1px solid rgba(96, 165, 250, 0.35);
            border-radius: 16px;
            background: #0f172a;
            display: block;
        }

        .msg-meta-btns {
            display: flex;
            gap: 6px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .tiny-btn {
            background: rgba(255, 255, 255, 0.06);
            color: var(--ink);
            border: 1px solid var(--border);
            padding: 4px 10px;
            border-radius: 8px;
            font-size: 11.5px;
            cursor: pointer;
        }

        .tiny-btn:hover {
            border-color: var(--sky);
        }

        .reply-chips {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-top: 10px;
            padding-top: 8px;
            border-top: 1px dashed var(--border);
        }

        .reply-chip {
            background: rgba(37, 99, 235, 0.18);
            color: #dbeafe;
            border: 1px solid rgba(96, 165, 250, 0.38);
            padding: 5px 11px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
        }

        .reply-chip:hover {
            background: var(--blue);
            color: #fff;
        }

        .composer-wrap {
            position: relative;
            z-index: 40;
        }

        body.keyboard-open .composer-wrap {
            position: fixed;
            left: 12px;
            right: 12px;
            bottom: 8px;
            max-width: 656px;
            margin: 0 auto;
            z-index: 50;
        }

        .draft-attachments {
            display: none;
            flex-wrap: wrap;
            gap: 8px;
            background: rgba(11, 22, 48, 0.96);
            border: 1px solid rgba(96, 165, 250, 0.3);
            border-radius: 18px;
            padding: 8px 12px;
            margin-bottom: 8px;
        }

        .draft-attachments.has-files {
            display: flex;
        }

        .composer-bar {
            background: #0d172e;
            border: 1px solid rgba(148, 163, 184, 0.26);
            border-radius: 34px;
            padding: 10px 14px;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 10px 28px rgba(0, 0, 0, 0.55);
            cursor: text;
            touch-action: manipulation;
        }

        .composer-attach {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            border: none;
            background: transparent;
            color: #e2e8f0;
            font-size: 18px;
            display: grid;
            place-items: center;
            cursor: pointer;
            flex-shrink: 0;
        }

        .composer-attach:hover {
            background: rgba(255, 255, 255, 0.08);
        }

        .send-fab {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            border: none;
            background: rgba(148, 163, 184, 0.24);
            color: #f8fafc;
            font-weight: 800;
            font-size: 19px;
            cursor: pointer;
            flex-shrink: 0;
            transition: background 0.16s ease, color 0.16s ease;
        }

        .send-fab.ready {
            background: linear-gradient(135deg, #60a5fa, #38bdf8);
            color: #061024;
        }

        .composer-input {
            flex: 1;
            min-width: 0;
            width: 100%;
            background: transparent;
            border: none;
            color: var(--ink);
            font-size: 16px;
            font-family: inherit;
            outline: none;
            padding: 8px 6px;
            cursor: text;
            touch-action: manipulation;
        }

        .composer-input::placeholder {
            color: #cbd5e1;
        }

        .clear-mini {
            background: rgba(255, 255, 255, 0.06);
            color: var(--muted);
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 7px 11px;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            flex-shrink: 0;
        }

        .clear-mini:hover {
            color: #fda4af;
            border-color: rgba(244, 63, 94, 0.4);
        }

        .panel-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 20px;
            padding: 18px;
        }

        .panel-card h2 {
            margin: 0 0 6px;
            font-size: 18px;
        }

        .panel-card p {
            margin: 0 0 14px;
            color: var(--muted);
            font-size: 13.5px;
        }

        .history-item {
            padding: 10px 12px;
            border-radius: 12px;
            background: var(--surface-2);
            border: 1px solid var(--border);
            margin-bottom: 8px;
            font-size: 13px;
            color: var(--ink);
        }

        .settings-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            padding: 13px 14px;
            