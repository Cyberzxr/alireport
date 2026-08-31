<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>🛡️ Shamshir Ali – Report Violating Channel</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Inter:wght@300;400;600;700;800&display=swap');

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Inter', 'Segoe UI', sans-serif;
            background: #0a0a0f;
            color: #e0e0e0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px;
            background-image: radial-gradient(ellipse at 10% 20%, rgba(0, 255, 65, 0.02) 0%, transparent 50%),
                              radial-gradient(ellipse at 90% 80%, rgba(0, 150, 255, 0.02) 0%, transparent 50%);
        }

        .container {
            max-width: 820px;
            width: 100%;
            background: rgba(16, 16, 24, 0.88);
            backdrop-filter: blur(14px);
            border-radius: 36px;
            padding: 44px 38px;
            border: 1px solid rgba(0, 255, 100, 0.12);
            box-shadow: 0 30px 70px rgba(0, 0, 0, 0.85), 0 0 0 1px rgba(0, 255, 100, 0.05) inset;
        }

        .header { text-align: center; margin-bottom: 28px; }
        .badge {
            display: inline-block;
            background: rgba(0, 255, 100, 0.08);
            border: 1px solid rgba(0, 255, 100, 0.2);
            border-radius: 100px;
            padding: 6px 22px;
            font-size: 11px;
            letter-spacing: 2.5px;
            color: #00ff64;
            text-transform: uppercase;
            font-weight: 700;
            margin-bottom: 12px;
        }
        .title {
            font-family: 'Orbitron', monospace;
            font-size: 38px;
            font-weight: 700;
            background: linear-gradient(135deg, #00ff64, #00b4d8, #00ff64);
            background-size: 200% 200%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 4s ease-in-out infinite;
            letter-spacing: 1px;
        }
        @keyframes shimmer {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .sub { color: #8892b0; font-size: 15px; margin-top: 8px; font-weight: 300; letter-spacing: 0.3px; }
        .glow-line {
            width: 70px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #00ff64, transparent);
            margin: 18px auto;
            border-radius: 2px;
            opacity: 0.35;
        }

        .info-box {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 16px;
            padding: 16px 20px;
            margin-bottom: 14px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            font-size: 14px;
            text-align: left;
        }
        .info-box strong { color: #00ff64; }
        .info-box .label { color: #8892b0; }

        .to-box {
            background: rgba(255, 255, 255, 0.03);
            border-radius: 16px;
            padding: 14px 20px;
            margin-bottom: 14px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            font-size: 13.5px;
            color: #8892b0;
            text-align: center;
        }
        .to-box .addr {
            color: #58a6ff;
            font-weight: 600;
            direction: ltr;
            display: inline-block;
            margin: 0 4px;
        }

        .id-box {
            background: rgba(0, 255, 100, 0.04);
            border-radius: 12px;
            padding: 10px 18px;
            border: 1px solid rgba(0, 255, 100, 0.15);
            font-size: 14px;
            text-align: center;
            margin-bottom: 14px;
            color: #00ff64;
        }
        .id-box strong { color: #fff; }

        .email-card {
            background: rgba(255, 255, 255, 0.02);
            border-radius: 18px;
            padding: 24px 26px;
            border: 1px solid rgba(255, 255, 255, 0.04);
            transition: all 0.3s ease;
            margin-top: 10px;
        }
        .email-card:hover {
            border-color: rgba(0, 255, 100, 0.15);
            background: rgba(255, 255, 255, 0.04);
            box-shadow: 0 8px 35px rgba(0, 0, 0, 0.4);
        }
        .email-card .subject {
            color: #e6f1ff;
            font-weight: 700;
            font-size: 16px;
            margin-bottom: 10px;
            text-align: center;
        }

        .email-card .body-preview {
            color: #c9d1d9;
            font-size: 13px;
            direction: ltr;
            text-align: left;
            font-family: 'Courier New', monospace;
            white-space: pre-wrap;
            word-break: break-word;
            line-height: 1.9;
            max-height: 350px;
            overflow-y: auto;
            padding: 16px 18px;
            background: rgba(0, 0, 0, 0.35);
            border-radius: 12px;
            margin-bottom: 12px;
            border: 1px solid rgba(255, 255, 255, 0.04);
        }
        .email-card .body-preview::-webkit-scrollbar { width: 4px; }
        .email-card .body-preview::-webkit-scrollbar-track { background: rgba(255,255,255,0.02); border-radius: 10px; }
        .email-card .body-preview::-webkit-scrollbar-thumb { background: #00ff64; border-radius: 10px; }

        .email-card .links {
            font-size: 12px;
            color: #58a6ff;
            margin: 12px 0 8px;
            direction: ltr;
            text-align: left;
        }
        .email-card .links a { color: #58a6ff; text-decoration: none; transition: color 0.2s; }
        .email-card .links a:hover { color: #79c0ff; text-decoration: underline; }

        .btn-group {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 18px;
        }
        .btn-gmail {
            background: #da3b2a;
            color: #fff;
            padding: 12px 32px;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 700;
            border: none;
            cursor: pointer;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: all 0.25s ease;
            font-family: 'Inter', sans-serif;
        }
        .btn-gmail:hover { background: #c6281a; transform: scale(0.97); box-shadow: 0 0 30px rgba(218, 59, 42, 0.2); }

        .btn-copy {
            background: #1f6feb;
            color: #fff;
            padding: 12px 32px;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 700;
            border: none;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: all 0.25s ease;
            font-family: 'Inter', sans-serif;
        }
        .btn-copy:hover { background: #388bfd; transform: scale(0.97); }

        .status-msg { text-align: center; font-size: 13px; color: #8892b0; margin-top: 10px; min-height: 22px; font-weight: 400; }

        .footer {
            text-align: center;
            font-size: 12px;
            color: #495670;
            margin-top: 28px;
            border-top: 1px solid rgba(255, 255, 255, 0.04);
            padding-top: 22px;
        }
        .footer a { color: #8892b0; text-decoration: none; transition: color 0.3s; }
        .footer a:hover { color: #00ff64; }
        .footer-links { display: flex; justify-content: center; gap: 24px; flex-wrap: wrap; margin-top: 10px; }

        @media (max-width: 640px) {
            .container { padding: 24px 16px; }
            .title { font-size: 26px; }
            .email-card { padding: 16px; }
            .email-card .body-preview { font-size: 12px; padding: 12px; max-height: 220px; }
            .btn-group { flex-direction: column; align-items: center; }
            .btn-gmail, .btn-copy { width: 100%; justify-content: center; }
            .to-box { font-size: 12px; }
            .info-box { font-size: 13px; }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- HEADER -->
    <div class="header">
        <div class="badge">⚡ Security Reporting System</div>
        <h1 class="title">🛡️ Shamshir Ali</h1>
        <p class="sub">Report a Violating Telegram Channel – Direct Gmail</p>
        <div class="glow-line"></div>
    </div>

    <!-- CHANNEL INFO -->
    <div class="info-box">
        <strong>📌 Violating Channel Info:</strong><br />
        <span class="label">Channel ID:</span> <strong>-1001601955559</strong><br />
        <span class="label">Username:</span> <strong>@hadafmohakeme2</strong>
    </div>

    <div class="id-box">
        🆔 <strong>Channel ID:</strong> -1001601955559 &nbsp;|&nbsp; <strong>Username:</strong> @hadafmohakeme2
    </div>

    <div class="to-box">
        <strong>📨 Send to these addresses:</strong><br />
        <span class="addr">abuse@telegram.org</span> &nbsp;|&nbsp;
        <span class="addr">dmca@telegram.org</span> &nbsp;|&nbsp;
        <span class="addr">security@telegram.org</span> &nbsp;|&nbsp;
        <span class="addr">grievance-in@telegram.org</span>
    </div>

    <!-- EMAIL CARD -->
    <div class="email-card">
        <div class="subject" id="emailSubject">🚨 URGENT: Report Violating Channel @hadafmohakeme2</div>

        <div class="body-preview" id="emailBody">
Dear Telegram Trust & Safety Team,

I am writing to urgently report a channel that is actively endangering lives and violating Telegram's Terms of Service.

The channel is called @hadafmohakeme2 (ID: -1001601955559) and has been active for a long time.

They are posting names, addresses, phone numbers, and photos of individuals who have expressed political opinions. This information is being used by authorities to arrest and harm these individuals. The channel encourages violence and hatred against specific groups and shares content that incites real-world violence and persecution.

I have documented multiple examples of this harmful activity. Here are the links to the posts:

https://t.me/hadafmohakeme2/7389
https://t.me/hadafmohakeme2/7376
https://t.me/hadafmohakeme2/7363
https://t.me/hadafmohakeme2/7352
https://t.me/hadafmohakeme2/7341
https://t.me/hadafmohakeme2/7333
https://t.me/hadafmohakeme2/7322
https://t.me/hadafmohakeme2/7314
https://t.me/hadafmohakeme2/7303
https://t.me/hadafmohakeme2/7292
https://t.me/hadafmohakeme2/7283
https://t.me/hadafmohakeme2/7274
https://t.me/hadafmohakeme2/7264
https://t.me/hadafmohakeme2/7250
https://t.me/hadafmohakeme2/7233
https://t.me/hadafmohakeme2/7216
https://t.me/hadafmohakeme2/7202
https://t.me/hadafmohakeme2/7183

This channel must be stopped. It is putting lives at risk and causing real harm. I urge you to investigate and block @hadafmohakeme2 immediately.

Thank you for your attention to this serious matter.

Sincerely,
A concerned citizen

Channel ID: -1001601955559
Username: @hadafmohakeme2
Links: https://t.me/hadafmohakeme2/7389, https://t.me/hadafmohakeme2/7376, https://t.me/hadafmohakeme2/7363, https://t.me/hadafmohakeme2/7352, https://t.me/hadafmohakeme2/7341, https://t.me/hadafmohakeme2/7333, https://t.me/hadafmohakeme2/7322, https://t.me/hadafmohakeme2/7314, https://t.me/hadafmohakeme2/7303, https://t.me/hadafmohakeme2/7292, https://t.me/hadafmohakeme2/7283, https://t.me/hadafmohakeme2/7274, https://t.me/hadafmohakeme2/7264, https://t.me/hadafmohakeme2/7250, https://t.me/hadafmohakeme2/7233, https://t.me/hadafmohakeme2/7216, https://t.me/hadafmohakeme2/7202, https://t.me/hadafmohakeme2/7183
        </div>

        <div class="links">
            🔗 <strong>Violating Links (18 total):</strong><br />
            <a href="https://t.me/hadafmohakeme2/7389" target="_blank">7389</a> ·
            <a href="https://t.me/hadafmohakeme2/7376" target="_blank">7376</a> ·
            <a href="https://t.me/hadafmohakeme2/7363" target="_blank">7363</a> ·
            <a href="https://t.me/hadafmohakeme2/7352" target="_blank">7352</a> ·
            <a href="https://t.me/hadafmohakeme2/7341" target="_blank">7341</a> ·
            <a href="https://t.me/hadafmohakeme2/7333" target="_blank">7333</a> ·
            <a href="https://t.me/hadafmohakeme2/7322" target="_blank">7322</a> ·
            <a href="https://t.me/hadafmohakeme2/7314" target="_blank">7314</a> ·
            <a href="https://t.me/hadafmohakeme2/7303" target="_blank">7303</a> ·
            <a href="https://t.me/hadafmohakeme2/7292" target="_blank">7292</a> ·
            <a href="https://t.me/hadafmohakeme2/7283" target="_blank">7283</a> ·
            <a href="https://t.me/hadafmohakeme2/7274" target="_blank">7274</a> ·
            <a href="https://t.me/hadafmohakeme2/7264" target="_blank">7264</a> ·
            <a href="https://t.me/hadafmohakeme2/7250" target="_blank">7250</a> ·
            <a href="https://t.me/hadafmohakeme2/7233" target="_blank">7233</a> ·
            <a href="https://t.me/hadafmohakeme2/7216" target="_blank">7216</a> ·
            <a href="https://t.me/hadafmohakeme2/7202" target="_blank">7202</a> ·
            <a href="https://t.me/hadafmohakeme2/7183" target="_blank">7183</a>
        </div>

        <div class="btn-group">
            <a href="#" class="btn-gmail" onclick="sendGmail()">📧 Send via Gmail</a>
            <button class="btn-copy" onclick="copyEmail()">📋 Copy Text</button>
        </div>
        <div class="status-msg" id="statusMsg"></div>
    </div>

    <!-- FOOTER -->
    <div class="footer">
        📨 Send to: abuse@telegram.org | dmca@telegram.org | security@telegram.org | grievance-in@telegram.org
        <div class="footer-links">
            <span>© 2026 Shamshir Ali</span>
            <a href="https://github.com/cyberzxr" target="_blank">🐙 GitHub</a>
            <a href="https://t.me/ShamshirAliBot" target="_blank">🤖 Telegram Bot</a>
        </div>
    </div>
</div>

<script>
// ============================================================
// CONFIGURATION
// ============================================================
const TO_EMAILS = ["abuse@telegram.org", "dmca@telegram.org", "security@telegram.org", "grievance-in@telegram.org"];
const CHANNEL_USERNAME = "@hadafmohakeme2";
const CHANNEL_ID = "-1001601955559";

const ALL_LINKS = [
    "https://t.me/hadafmohakeme2/7389",
    "https://t.me/hadafmohakeme2/7376",
    "https://t.me/hadafmohakeme2/7363",
    "https://t.me/hadafmohakeme2/7352",
    "https://t.me/hadafmohakeme2/7341",
    "https://t.me/hadafmohakeme2/7333",
    "https://t.me/hadafmohakeme2/7322",
    "https://t.me/hadafmohakeme2/7314",
    "https://t.me/hadafmohakeme2/7303",
    "https://t.me/hadafmohakeme2/7292",
    "https://t.me/hadafmohakeme2/7283",
    "https://t.me/hadafmohakeme2/7274",
    "https://t.me/hadafmohakeme2/7264",
    "https://t.me/hadafmohakeme2/7250",
    "https://t.me/hadafmohakeme2/7233",
    "https://t.me/hadafmohakeme2/7216",
    "https://t.me/hadafmohakeme2/7202",
    "https://t.me/hadafmohakeme2/7183"
];

// ============================================================
// EMAIL BODY
// ============================================================
function getEmailBody() {
    return `Dear Telegram Trust & Safety Team,

I am writing to urgently report a channel that is actively endangering lives and violating Telegram's Terms of Service.

The channel is called ${CHANNEL_USERNAME} (ID: ${CHANNEL_ID}) and has been active for a long time.

They are posting names, addresses, phone numbers, and photos of individuals who have expressed political opinions. This information is being used by authorities to arrest and harm these individuals. The channel encourages violence and hatred against specific groups and shares content that incites real-world violence and persecution.

I have documented multiple examples of this harmful activity. Here are the links to the posts:

${ALL_LINKS.join('\n')}

This channel must be stopped. It is putting lives at risk and causing real harm. I urge you to investigate and block ${CHANNEL_USERNAME} immediately.

Thank you for your attention to this serious matter.

Sincerely,
A concerned citizen

Channel ID: ${CHANNEL_ID}
Username: ${CHANNEL_USERNAME}
Links: ${ALL_LINKS.join(', ')}`;
}

function getSubject() {
    return `🚨 URGENT: Report Violating Channel ${CHANNEL_USERNAME} (ID: ${CHANNEL_ID})`;
}

// ============================================================
// ACTIONS
// ============================================================
function sendGmail() {
    event.preventDefault();
    const to = TO_EMAILS.join(',');
    const subject = encodeURIComponent(getSubject());
    const body = encodeURIComponent(getEmailBody());
    window.open(
        `https://mail.google.com/mail/?view=cm&fs=1&to=${to}&su=${subject}&body=${body}`,
        '_blank'
    );
    showStatus('📨 Opening Gmail...');
}

function copyEmail() {
    const text = `Subject: ${getSubject()}\n\n${getEmailBody()}`;
    navigator.clipboard.writeText(text)
        .then(() => showStatus('✅ Copied to clipboard!', '#00ff64'))
        .catch(() => showStatus('❌ Failed to copy', '#f85149'));
}

function showStatus(msg, color = '#8892b0') {
    const el = document.getElementById('statusMsg');
    el.textContent = msg;
    el.style.color = color;
    setTimeout(() => { el.textContent = ''; }, 3500);
}
</script>

</body>
</html>
