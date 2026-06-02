<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Twisted Minds Esports — Saudi Arabia's Finest</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@400;500;600;700&family=Orbitron:wght@400;700;900&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --black: #080808;
    --dark1: #0e0e0e;
    --dark2: #141414;
    --dark3: #1a1a1a;
    --dark4: #222222;
    --neon-purple: #b44fff;
    --neon-purple-dim: #7b2fbe;
    --toxic-green: #a8ff00;
    --toxic-green-dim: #6ca800;
    --white: #f0f0f0;
    --gray: #888;
    --gray-light: #aaa;
    --border: rgba(180,79,255,0.2);
    --border-green: rgba(168,255,0,0.2);
    --font-display: 'Bebas Neue', sans-serif;
    --font-heading: 'Orbitron', monospace;
    --font-ui: 'Rajdhani', sans-serif;
    --font-body: 'Inter', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--white);
    font-family: var(--font-body);
    overflow-x: hidden;
  }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--dark1); }
  ::-webkit-scrollbar-thumb { background: var(--neon-purple); border-radius: 2px; }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 999;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 60px;
    height: 72px;
    background: rgba(8,8,8,0.92);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: var(--font-heading);
    font-size: 18px;
    font-weight: 900;
    color: var(--white);
    letter-spacing: 3px;
    text-transform: uppercase;
    text-decoration: none;
  }
  .nav-logo span { color: var(--neon-purple); }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    font-family: var(--font-ui);
    font-size: 14px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gray-light);
    text-decoration: none;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--neon-purple); }
  .nav-cta {
    font-family: var(--font-ui);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 10px 24px;
    background: transparent;
    border: 1px solid var(--neon-purple);
    color: var(--neon-purple);
    cursor: pointer;
    transition: all 0.2s;
    text-decoration: none;
  }
  .nav-cta:hover {
    background: var(--neon-purple);
    color: var(--black);
  }

  /* ── HERO ── */
  #hero {
    position: relative;
    min-height: 100vh;
    display: flex; align-items: center;
    overflow: hidden;
    background: var(--dark1);
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 70% 50%, rgba(180,79,255,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 40% 40% at 20% 80%, rgba(168,255,0,0.06) 0%, transparent 50%),
      linear-gradient(160deg, #0e0e0e 0%, #080808 100%);
  }
  .hero-grid-overlay {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(180,79,255,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(180,79,255,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
  }
  .hero-scan-line {
    position: absolute; top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--neon-purple), transparent);
    animation: scanDown 4s linear infinite;
    opacity: 0.6;
  }
  @keyframes scanDown {
    0% { top: 0; }
    100% { top: 100%; }
  }
  .hero-content {
    position: relative; z-index: 2;
    padding: 0 60px;
    max-width: 900px;
  }
  .hero-eyebrow {
    font-family: var(--font-ui);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--toxic-green);
    margin-bottom: 20px;
    display: flex; align-items: center; gap: 12px;
  }
  .hero-eyebrow::before {
    content: '';
    display: inline-block;
    width: 32px; height: 1px;
    background: var(--toxic-green);
  }
  .hero-title {
    font-family: var(--font-display);
    font-size: clamp(72px, 10vw, 140px);
    line-height: 0.9;
    letter-spacing: 2px;
    color: var(--white);
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  .hero-title .accent-purple { color: var(--neon-purple); }
  .hero-title .accent-green { color: var(--toxic-green); }
  .hero-subtitle {
    font-family: var(--font-ui);
    font-size: clamp(18px, 2vw, 26px);
    font-weight: 500;
    letter-spacing: 6px;
    text-transform: uppercase;
    color: var(--gray-light);
    margin-bottom: 40px;
  }
  .hero-desc {
    font-family: var(--font-body);
    font-size: 16px;
    line-height: 1.7;
    color: var(--gray);
    max-width: 520px;
    margin-bottom: 48px;
  }
  .hero-actions { display: flex; gap: 16px; flex-wrap: wrap; }
  .btn-primary {
    font-family: var(--font-ui);
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 16px 40px;
    background: var(--neon-purple);
    color: var(--black);
    border: none; cursor: pointer;
    text-decoration: none;
    display: inline-block;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
    transition: all 0.2s;
  }
  .btn-primary:hover {
    background: #c96fff;
    transform: translateY(-2px);
  }
  .btn-secondary {
    font-family: var(--font-ui);
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 16px 40px;
    background: transparent;
    color: var(--toxic-green);
    border: 1px solid var(--toxic-green);
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: all 0.2s;
  }
  .btn-secondary:hover {
    background: rgba(168,255,0,0.08);
    transform: translateY(-2px);
  }
  .hero-bg-image-hint {
    position: absolute; right: 0; top: 0; bottom: 0; width: 55%;
    display: flex; align-items: center; justify-content: center;
    opacity: 0.15;
    font-family: var(--font-display);
    font-size: 300px;
    color: var(--neon-purple);
    letter-spacing: -20px;
    pointer-events: none;
    user-select: none;
    overflow: hidden;
  }
  .hero-stats {
    position: absolute; bottom: 48px; left: 60px;
    display: flex; gap: 60px;
  }
  .hero-stat-item {}
  .hero-stat-num {
    font-family: var(--font-display);
    font-size: 48px;
    color: var(--neon-purple);
    line-height: 1;
  }
  .hero-stat-label {
    font-family: var(--font-ui);
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gray);
    margin-top: 4px;
  }
  .hero-video-hint {
    position: absolute; bottom: 48px; right: 60px;
    font-family: var(--font-ui);
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gray);
    display: flex; align-items: center; gap: 10px;
  }
  .play-icon {
    width: 40px; height: 40px;
    border: 1px solid var(--gray);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    transition: border-color 0.2s;
  }
  .play-icon:hover { border-color: var(--neon-purple); }
  .play-icon svg { fill: var(--white); }

  /* ── SECTION COMMONS ── */
  section { padding: 120px 60px; }
  .section-eyebrow {
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--neon-purple);
    margin-bottom: 16px;
    display: flex; align-items: center; gap: 12px;
  }
  .section-eyebrow::before {
    content: '';
    display: block;
    width: 24px; height: 1px;
    background: var(--neon-purple);
  }
  .section-title {
    font-family: var(--font-display);
    font-size: clamp(52px, 7vw, 96px);
    line-height: 0.9;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 8px;
  }
  .section-title .accent { color: var(--neon-purple); }
  .section-title .accent-g { color: var(--toxic-green); }
  .section-subtitle {
    font-family: var(--font-ui);
    font-size: 14px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gray);
    margin-bottom: 48px;
  }
  .divider {
    width: 100%;
    height: 1px;
    background: linear-gradient(90deg, var(--neon-purple), transparent);
    margin-bottom: 80px;
  }

  /* ── ABOUT ── */
  #about {
    background: var(--dark2);
    position: relative;
    overflow: hidden;
  }
  #about::before {
    content: 'TM';
    position: absolute;
    right: -40px; top: 50%;
    transform: translateY(-50%);
    font-family: var(--font-display);
    font-size: 400px;
    color: rgba(180,79,255,0.03);
    pointer-events: none;
    user-select: none;
  }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }
  .about-text p {
    font-size: 16px;
    line-height: 1.85;
    color: var(--gray-light);
    margin-bottom: 24px;
  }
  .about-text p strong {
    color: var(--white);
    font-weight: 500;
  }
  .about-text p .green { color: var(--toxic-green); }
  .about-text p .purple { color: var(--neon-purple); }
  .about-achievements {
    display: flex; flex-direction: column; gap: 16px;
  }
  .achievement-item {
    display: flex; align-items: flex-start; gap: 20px;
    padding: 20px 24px;
    background: var(--dark3);
    border: 1px solid var(--border);
    border-left: 3px solid var(--neon-purple);
  }
  .achievement-icon {
    font-family: var(--font-display);
    font-size: 36px;
    color: var(--neon-purple);
    line-height: 1;
    flex-shrink: 0;
  }
  .achievement-title {
    font-family: var(--font-ui);
    font-size: 16px;
    font-weight: 700;
    letter-spacing: 1px;
    color: var(--white);
    margin-bottom: 4px;
  }
  .achievement-desc {
    font-family: var(--font-body);
    font-size: 13px;
    color: var(--gray);
    line-height: 1.5;
  }

  /* ── ROSTER SECTION ── */
  .roster-section {
    background: var(--dark1);
    position: relative;
    overflow: hidden;
  }
  .roster-section.valorant-bg { background: var(--dark2); }
  .roster-header {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 60px;
  }
  .roster-tag {
    display: inline-flex; align-items: center; gap: 8px;
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 8px 16px;
    border: 1px solid var(--border-green);
    color: var(--toxic-green);
  }
  .roster-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 2px;
  }
  .player-card {
    position: relative;
    background: var(--dark3);
    overflow: hidden;
    cursor: pointer;
    group: true;
  }
  .player-card::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(180deg, transparent 50%, rgba(180,79,255,0.6) 100%);
    opacity: 0;
    transition: opacity 0.3s;
    z-index: 1;
  }
  .player-card:hover::before { opacity: 1; }
  .player-card.green-theme::before {
    background: linear-gradient(180deg, transparent 50%, rgba(168,255,0,0.5) 100%);
  }
  .player-photo-placeholder {
    width: 100%;
    aspect-ratio: 3/4;
    background: var(--dark4);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 12px;
    border: 1px solid rgba(255,255,255,0.04);
    position: relative;
    overflow: hidden;
  }
  .player-photo-placeholder::before {
    content: '';
    position: absolute;
    width: 120px; height: 120px;
    border-radius: 50%;
    background: rgba(180,79,255,0.08);
    top: 30%; left: 50%; transform: translate(-50%, -50%);
  }
  .player-photo-placeholder .ph-icon {
    width: 72px; height: 72px;
    border-radius: 50%;
    background: var(--dark2);
    border: 2px dashed rgba(180,79,255,0.3);
    display: flex; align-items: center; justify-content: center;
    position: relative; z-index: 1;
  }
  .player-photo-placeholder .ph-icon svg {
    width: 32px; height: 32px;
    fill: rgba(180,79,255,0.4);
  }
  .player-photo-placeholder .ph-label {
    font-family: var(--font-body);
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: rgba(180,79,255,0.4);
    text-align: center;
    padding: 0 16px;
    position: relative; z-index: 1;
  }
  .player-card.green-theme .player-photo-placeholder::before {
    background: rgba(168,255,0,0.06);
  }
  .player-card.green-theme .ph-icon {
    border-color: rgba(168,255,0,0.3);
  }
  .player-card.green-theme .ph-icon svg { fill: rgba(168,255,0,0.4); }
  .player-card.green-theme .ph-label { color: rgba(168,255,0,0.4); }
  .player-info {
    position: relative; z-index: 2;
    padding: 20px;
    background: var(--dark3);
    border-top: 1px solid rgba(255,255,255,0.04);
    transition: background 0.3s;
  }
  .player-card:hover .player-info {
    background: rgba(180,79,255,0.08);
  }
  .player-card.green-theme:hover .player-info {
    background: rgba(168,255,0,0.06);
  }
  .player-role-tag {
    font-family: var(--font-ui);
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--neon-purple);
    margin-bottom: 6px;
  }
  .player-card.green-theme .player-role-tag { color: var(--toxic-green); }
  .player-gamertag {
    font-family: var(--font-heading);
    font-size: 20px;
    font-weight: 700;
    color: var(--white);
    letter-spacing: 1px;
    margin-bottom: 4px;
  }
  .player-realname {
    font-family: var(--font-body);
    font-size: 13px;
    color: var(--gray);
  }
  .player-flag {
    position: absolute;
    top: 12px; right: 16px;
    font-family: var(--font-ui);
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gray);
    background: rgba(0,0,0,0.5);
    padding: 4px 8px;
    z-index: 3;
  }

  /* ── SCHEDULE ── */
  #schedule {
    background: var(--black);
    position: relative;
  }
  .schedule-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
  }
  .schedule-panel {
    background: var(--dark2);
    border: 1px solid var(--border);
    padding: 32px;
  }
  .panel-title {
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--neon-purple);
    margin-bottom: 24px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .live-dot {
    display: flex; align-items: center; gap: 8px;
    font-size: 11px;
    color: var(--toxic-green);
  }
  .live-dot::before {
    content: '';
    display: block;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--toxic-green);
    animation: pulse 1.5s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.8); }
  }
  .match-item {
    padding: 20px 0;
    border-bottom: 1px solid rgba(255,255,255,0.05);
    display: flex; align-items: center; gap: 16px;
  }
  .match-item:last-child { border-bottom: none; }
  .match-date-block {
    text-align: center;
    min-width: 48px;
  }
  .match-day {
    font-family: var(--font-display);
    font-size: 32px;
    color: var(--neon-purple);
    line-height: 1;
  }
  .match-month {
    font-family: var(--font-ui);
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gray);
  }
  .match-details { flex: 1; }
  .match-title {
    font-family: var(--font-ui);
    font-size: 15px;
    font-weight: 600;
    color: var(--white);
    margin-bottom: 4px;
    letter-spacing: 1px;
  }
  .match-meta {
    font-family: var(--font-body);
    font-size: 12px;
    color: var(--gray);
  }
  .match-tag {
    font-family: var(--font-ui);
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 4px 10px;
  }
  .match-tag.ow { background: rgba(180,79,255,0.15); color: var(--neon-purple); border: 1px solid var(--border); }
  .match-tag.val { background: rgba(168,255,0,0.1); color: var(--toxic-green); border: 1px solid var(--border-green); }
  .stream-placeholder {
    background: var(--dark3);
    border: 2px dashed rgba(180,79,255,0.25);
    aspect-ratio: 16/9;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 16px;
    margin-bottom: 20px;
  }
  .stream-icon {
    width: 64px; height: 64px;
    border-radius: 50%;
    background: rgba(180,79,255,0.1);
    border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
  }
  .stream-icon svg { fill: var(--neon-purple); width: 28px; height: 28px; }
  .stream-label {
    font-family: var(--font-ui);
    font-size: 12px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gray);
    text-align: center;
  }
  .stream-label strong { display: block; color: var(--neon-purple); font-size: 14px; margin-bottom: 4px; }
  .stream-channels {
    display: flex; gap: 8px; flex-wrap: wrap;
  }
  .channel-pill {
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 2px;
    padding: 6px 14px;
    background: rgba(180,79,255,0.1);
    border: 1px solid var(--border);
    color: var(--neon-purple);
    text-decoration: none;
    transition: all 0.2s;
  }
  .channel-pill:hover {
    background: var(--neon-purple);
    color: var(--black);
  }

  /* ── SPONSORS ── */
  #sponsors {
    padding: 60px;
    background: var(--dark2);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }
  .sponsors-label {
    font-family: var(--font-ui);
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gray);
    text-align: center;
    margin-bottom: 32px;
  }
  .sponsors-row {
    display: flex; align-items: center; justify-content: center;
    gap: 40px; flex-wrap: wrap;
  }
  .sponsor-slot {
    font-family: var(--font-heading);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: rgba(255,255,255,0.2);
    padding: 16px 32px;
    border: 1px dashed rgba(255,255,255,0.08);
    cursor: pointer;
    transition: all 0.2s;
  }
  .sponsor-slot:hover {
    color: var(--neon-purple);
    border-color: var(--border);
  }

  /* ── FOOTER ── */
  footer {
    background: var(--dark1);
    padding: 80px 60px 40px;
    border-top: 1px solid var(--border);
  }
  .footer-top {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 60px;
    margin-bottom: 60px;
  }
  .footer-brand {}
  .footer-logo {
    font-family: var(--font-heading);
    font-size: 20px;
    font-weight: 900;
    letter-spacing: 3px;
    color: var(--white);
    margin-bottom: 16px;
  }
  .footer-logo span { color: var(--neon-purple); }
  .footer-tagline {
    font-family: var(--font-body);
    font-size: 14px;
    color: var(--gray);
    line-height: 1.7;
    margin-bottom: 24px;
    max-width: 280px;
  }
  .social-links { display: flex; gap: 12px; }
  .social-btn {
    width: 40px; height: 40px;
    border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    color: var(--gray);
    text-decoration: none;
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1px;
    transition: all 0.2s;
  }
  .social-btn:hover {
    border-color: var(--neon-purple);
    color: var(--neon-purple);
  }
  .footer-col-title {
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 20px;
  }
  .footer-links { list-style: none; display: flex; flex-direction: column; gap: 12px; }
  .footer-links a {
    font-family: var(--font-body);
    font-size: 14px;
    color: var(--gray);
    text-decoration: none;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--neon-purple); }
  .footer-bottom {
    display: flex; align-items: center; justify-content: space-between;
    padding-top: 32px;
    border-top: 1px solid rgba(255,255,255,0.05);
  }
  .footer-copy {
    font-family: var(--font-body);
    font-size: 12px;
    color: var(--gray);
    letter-spacing: 1px;
  }
  .footer-copy .made {
    color: var(--neon-purple);
    font-style: italic;
  }
  .footer-made {
    font-family: var(--font-ui);
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: rgba(180,79,255,0.5);
  }
  .footer-made span { color: var(--neon-purple); }

  /* ── SECTION DECORATOR ── */
  .section-number {
    font-family: var(--font-display);
    font-size: 180px;
    color: rgba(255,255,255,0.02);
    position: absolute;
    right: 60px; top: 40px;
    pointer-events: none; user-select: none;
    line-height: 1;
  }

  /* ── TEAM BANNER ── */
  .team-banner {
    display: flex; align-items: center; gap: 24px;
    padding: 28px 40px;
    background: var(--dark3);
    border: 1px solid var(--border);
    margin-bottom: 48px;
    position: relative;
    overflow: hidden;
  }
  .team-banner::after {
    content: '';
    position: absolute; right: 0; top: 0; bottom: 0; width: 40%;
    background: linear-gradient(90deg, transparent, rgba(180,79,255,0.05));
  }
  .team-banner.green-banner { border-color: var(--border-green); }
  .team-banner.green-banner::after {
    background: linear-gradient(90deg, transparent, rgba(168,255,0,0.04));
  }
  .team-game-icon {
    font-family: var(--font-display);
    font-size: 48px;
    color: var(--neon-purple);
    line-height: 1;
    flex-shrink: 0;
  }
  .team-banner.green-banner .team-game-icon { color: var(--toxic-green); }
  .team-info {}
  .team-info-title {
    font-family: var(--font-heading);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--white);
    margin-bottom: 6px;
  }
  .team-info-sub {
    font-family: var(--font-body);
    font-size: 14px;
    color: var(--gray);
    line-height: 1.5;
  }
  .team-badge {
    margin-left: auto;
    font-family: var(--font-ui);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 10px 20px;
    background: rgba(180,79,255,0.1);
    border: 1px solid var(--border);
    color: var(--neon-purple);
    flex-shrink: 0;
    position: relative; z-index: 1;
  }
  .team-badge.green-badge {
    background: rgba(168,255,0,0.08);
    border-color: var(--border-green);
    color: var(--toxic-green);
  }

  /* ANIMATIONS */
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .hero-eyebrow { animation: fadeInUp 0.6s ease 0.2s both; }
  .hero-title { animation: fadeInUp 0.6s ease 0.4s both; }
  .hero-subtitle { animation: fadeInUp 0.6s ease 0.6s both; }
  .hero-desc { animation: fadeInUp 0.6s ease 0.7s both; }
  .hero-actions { animation: fadeInUp 0.6s ease 0.8s both; }
</style>
</head>
<body>

<!-- ══════════════════════════════════════ NAV ══════════════════════════════════════ -->
<nav>
  <a href="#hero" class="nav-logo">Twisted<span>Minds</span></a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#overwatch">Overwatch</a></li>
    <li><a href="#valorant">Valorant</a></li>
    <li><a href="#schedule">Schedule</a></li>
  </ul>
  <a href="#schedule" class="nav-cta">Watch Live</a>
</nav>

<!-- ══════════════════════════════════════ HERO ══════════════════════════════════════ -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid-overlay"></div>
  <div class="hero-scan-line"></div>
  <div class="hero-bg-image-hint">TM</div>

  <div class="hero-content">
    <div class="hero-eyebrow">Saudi Arabia's Finest — Est. 2018</div>
    <h1 class="hero-title">
      WE DON'T<br>
      <span class="accent-purple">PLAY</span><br>
      <span class="accent-green">GAMES.</span>
    </h1>
    <p class="hero-subtitle">We Conquer Them.</p>
    <p class="hero-desc">
      Twisted Minds is the MENA region's most decorated esports organization, 
      fielding world-class rosters across Overwatch and VALORANT. 
      Representing the Kingdom of Saudi Arabia on every global stage — 
      undefeated in spirit, unstoppable in execution.
    </p>
    <div class="hero-actions">
      <a href="#overwatch" class="btn-primary">Explore Rosters</a>
      <a href="#schedule" class="btn-secondary">▶ Watch Live</a>
    </div>
  </div>

  <div class="hero-stats">
    <div class="hero-stat-item">
      <div class="hero-stat-num">6+</div>
      <div class="hero-stat-label">Years Dominant</div>
    </div>
    <div class="hero-stat-item">
      <div class="hero-stat-num">2</div>
      <div class="hero-stat-label">Premier Divisions</div>
    </div>
    <div class="hero-stat-item">
      <div class="hero-stat-num">13</div>
      <div class="hero-stat-label">World-Class Athletes</div>
    </div>
    <div class="hero-stat-item">
      <div class="hero-stat-num">∞</div>
      <div class="hero-stat-label">The Hunger</div>
    </div>
  </div>

  <div class="hero-video-hint">
    <div class="play-icon">
      <svg width="12" height="14" viewBox="0 0 12 14"><path d="M1 1l10 6-10 6V1z"/></svg>
    </div>
    Cinematic Highlights Reel
  </div>
</section>

<!-- ══════════════════════════════════════ ABOUT ══════════════════════════════════════ -->
<section id="about">
  <div class="section-number">01</div>
  <div class="about-grid">
    <div class="about-text">
      <div class="section-eyebrow">The Organization</div>
      <h2 class="section-title">BUILT FOR<br><span class="accent">GREATNESS</span></h2>
      <p class="section-subtitle">MENA's Most Feared. The World's Most Respected.</p>
      <p>
        <strong>Twisted Minds</strong> did not enter esports to participate — we entered to dominate. 
        Founded in the Kingdom of Saudi Arabia, we have grown from a regional contender into a globally 
        recognized powerhouse that sends tremors through the esports world every time we step into 
        a server.
      </p>
      <p>
        We are Saudi Arabia's answer to the global esports elite. Every championship, every 
        flawless run, every map win is a declaration: the <span class="green">MENA region is not on 
        the rise</span> — it has already <span class="purple">arrived</span>. Our players are not 
        just athletes; they are ambassadors of a new era of competitive gaming from the Arab world.
      </p>
      <p>
        <strong>In 2026, we are operating at the highest level we have ever achieved.</strong> 
        With world-class rosters across two premier titles, elite coaching infrastructure, 
        and the full backing of Saudi Arabia's booming esports ecosystem, Twisted Minds is 
        positioned not just to compete — but to define what winning looks like.
      </p>
    </div>
    <div class="about-achievements">
      <div class="achievement-item">
        <div class="achievement-icon">🏆</div>
        <div>
          <div class="achievement-title">OWCS 2026 Stage 1 — Golden Stage Champions</div>
          <div class="achievement-desc">A flawless run through the Overwatch Champions Series, dropping zero maps in the Golden Stage. The most dominant performance in OWCS EMEA history.</div>
        </div>
      </div>
      <div class="achievement-item">
        <div class="achievement-icon">⚡</div>
        <div>
          <div class="achievement-title">VALORANT Game Changers EMEA — Tier-1 Contenders</div>
          <div class="achievement-desc">Twisted Minds Orchid has established itself as a perennial force in VCT Game Changers EMEA, consistently threatening the top of the standings with elite tactical play.</div>
        </div>
      </div>
      <div class="achievement-item">
        <div class="achievement-icon">🌍</div>
        <div>
          <div class="achievement-title">Saudi Esports Federation — National Pride Carrier</div>
          <div class="achievement-desc">Recognized as one of the flagship esports organizations representing Saudi Arabia on international stages, supported within Vision 2030's transformative sports expansion.</div>
        </div>
      </div>
      <div class="achievement-item">
        <div class="achievement-icon">🎯</div>
        <div>
          <div class="achievement-title">Global Talent Pipeline — International Roster Building</div>
          <div class="achievement-desc">From Riyadh to Seoul, our rosters unite the best talents across the Middle East, Europe, and South Korea — a true testament to esports without borders.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════ OVERWATCH ══════════════════════════════════════ -->
<section id="overwatch" class="roster-section">
  <div class="section-number">02</div>
  <div class="section-eyebrow">Overwatch Division</div>
  <h2 class="section-title">OVER<span class="accent">WATCH</span><br>TEAM</h2>
  <p class="section-subtitle">OWCS EMEA 2026 — Undefeated. Unmatched. Unreal.</p>
  <div class="divider"></div>

  <div class="team-banner">
    <div class="team-game-icon">OW</div>
    <div class="team-info">
      <div class="team-info-title">Twisted Minds — OWCS EMEA Division</div>
      <div class="team-info-sub">
        2026 Stage 1 Golden Stage Champions · Zero maps dropped in bracket stage · 
        Representing Saudi Arabia at the Overwatch Champions Series World Stage.
        A roster built to intimidate before the first hero is selected.
      </div>
    </div>
    <div class="team-badge">OWCS EMEA CHAMPIONS</div>
  </div>

  <div class="roster-grid">
    <!-- QUARTZ -->
    <div class="player-card">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="quartz.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Hitscan DPS</div>
        <div class="player-gamertag">Quartz</div>
        <div class="player-realname">Ibrahem Alali</div>
      </div>
    </div>

    <!-- JAEWOO -->
    <div class="player-card">
      <div class="player-flag">KR · South Korea</div>
      <div class="player-photo-placeholder"><img src="jaewoo.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Flex DPS</div>
        <div class="player-gamertag">JaeWoo</div>
        <div class="player-realname">Kim Jae-woo</div>
      </div>
    </div>

    <!-- TVNT -->
    <div class="player-card">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="tvnt.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Tank</div>
        <div class="player-gamertag">TVNT</div>
        <div class="player-realname">Abdualziz Altmimi</div>
      </div>
    </div>

    <!-- KSAA -->
    <div class="player-card">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="ksaa.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Tank</div>
        <div class="player-gamertag">KSAA</div>
        <div class="player-realname">Alhumaidi Alruwaili</div>
      </div>
    </div>

    <!-- SIMPLE -->
    <div class="player-card">
      <div class="player-flag">KR · South Korea</div>
      <div class="player-photo-placeholder"><img src="simple.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Support</div>
        <div class="player-gamertag">Simple</div>
        <div class="player-realname">Kim Ji-sung</div>
      </div>
    </div>

    <!-- FUNNYASTRO -->
    <div class="player-card">
      <div class="player-flag">UK · England</div>
      <div class="player-photo-placeholder"><img src="funnyastro.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Support</div>
        <div class="player-gamertag">FunnyAstro</div>
        <div class="player-realname">Daniel Hathaway</div>
      </div>
    </div>

    <!-- YOUBI -->
    <div class="player-card">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="youbi.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Support</div>
        <div class="player-gamertag">Youbi</div>
        <div class="player-realname">Ahmad Alyoubi</div>
      </div>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════ VALORANT ══════════════════════════════════════ -->
<section id="valorant" class="roster-section valorant-bg">
  <div class="section-number">03</div>
  <div class="section-eyebrow">Valorant Division</div>
  <h2 class="section-title">VALORANT<br><span class="accent-g">ORCHID</span></h2>
  <p class="section-subtitle">Game Changers EMEA — Precision. Power. Presence.</p>
  <div class="divider" style="background: linear-gradient(90deg, var(--toxic-green), transparent);"></div>

  <div class="team-banner green-banner">
    <div class="team-game-icon">VCT</div>
    <div class="team-info">
      <div class="team-info-title">Twisted Minds Orchid — VCT Game Changers EMEA</div>
      <div class="team-info-sub">
        A squad of elite competitors redefining women's esports in the EMEA region. 
        Twisted Minds Orchid combines surgical tactical play with explosive individual skill — 
        making them one of the most feared rosters on the Game Changers circuit.
      </div>
    </div>
    <div class="team-badge green-badge">GC EMEA CONTENDERS</div>
  </div>

  <div class="roster-grid">
    <!-- NESS -->
    <div class="player-card green-theme">
      <div class="player-flag">TR · Turkey</div>
      <div class="player-photo-placeholder"><img src="ness.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Duelist · IGL</div>
        <div class="player-gamertag">ness</div>
        <div class="player-realname">Neslişah Demir</div>
      </div>
    </div>

    <!-- LATEU -->
    <div class="player-card green-theme">
      <div class="player-flag">TR · Turkey</div>
      <div class="player-photo-placeholder"><img src="lateu.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Initiator</div>
        <div class="player-gamertag">Lateu</div>
        <div class="player-realname">Hilal Yaşar</div>
      </div>
    </div>

    <!-- SARAH -->
    <div class="player-card green-theme">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="sarah.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Controller</div>
        <div class="player-gamertag">sarah</div>
        <div class="player-realname">Sarah Ahmed</div>
      </div>
    </div>

    <!-- MISU -->
    <div class="player-card green-theme">
      <div class="player-flag">EMEA Region</div>
      <div class="player-photo-placeholder"><img src="misu.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Sentinel</div>
        <div class="player-gamertag">misu</div>
        <div class="player-realname">misu</div>
      </div>
    </div>

    <!-- LEEN -->
    <div class="player-card green-theme">
      <div class="player-flag">SA · KSA</div>
      <div class="player-photo-placeholder"><img src="leen.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Flex</div>
        <div class="player-gamertag">Leen</div>
        <div class="player-realname">Leen Alanazi</div>
      </div>
    </div>

    <!-- GRAHAMS -->
    <div class="player-card green-theme">
      <div class="player-flag">EMEA Region</div>
      <div class="player-photo-placeholder"><img src="grahams.jpg" style="width:100%;height:100%;object-fit:cover;object-position:top;"></div>
      <div class="player-info">
        <div class="player-role-tag">Initiator · Flex</div>
        <div class="player-gamertag">grahams</div>
        <div class="player-realname">Leanne Ti-in</div>
      </div>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════ SCHEDULE ══════════════════════════════════════ -->
<section id="schedule">
  <div class="section-number">04</div>
  <div class="section-eyebrow">Match Center</div>
  <h2 class="section-title">UPCOMING<br><span class="accent">BATTLES</span></h2>
  <p class="section-subtitle">Live Matches · Stream · Schedule</p>
  <div class="divider"></div>

  <div class="schedule-grid">
    <!-- UPCOMING MATCHES -->
    <div class="schedule-panel">
      <div class="panel-title">
        Upcoming Matches
        <span class="live-dot">Live Updates</span>
      </div>

      <div class="match-item">
        <div class="match-date-block">
          <div class="match-day">07</div>
          <div class="match-month">JUN</div>
        </div>
        <div class="match-details">
          <div class="match-title">Twisted Minds vs. Team Liquid</div>
          <div class="match-meta">OWCS EMEA Stage 2 · Group Stage · 18:00 CET</div>
        </div>
        <div class="match-tag ow">OW</div>
      </div>

      <div class="match-item">
        <div class="match-date-block">
          <div class="match-day">10</div>
          <div class="match-month">JUN</div>
        </div>
        <div class="match-details">
          <div class="match-title">TM Orchid vs. Guild X</div>
          <div class="match-meta">VCT Game Changers EMEA · Split 2 · 17:00 CET</div>
        </div>
        <div class="match-tag val">VAL</div>
      </div>

      <div class="match-item">
        <div class="match-date-block">
          <div class="match-day">14</div>
          <div class="match-month">JUN</div>
        </div>
        <div class="match-details">
          <div class="match-title">Twisted Minds vs. BIG</div>
          <div class="match-meta">OWCS EMEA Stage 2 · Group Stage · 19:00 CET</div>
        </div>
        <div class="match-tag ow">OW</div>
      </div>

      <div class="match-item">
        <div class="match-date-block">
          <div class="match-day">18</div>
          <div class="match-month">JUN</div>
        </div>
        <div class="match-details">
          <div class="match-title">TM Orchid vs. NAVI Javelins</div>
          <div class="match-meta">VCT Game Changers EMEA · Split 2 · 16:00 CET</div>
        </div>
        <div class="match-tag val">VAL</div>
      </div>

      <div class="match-item">
        <div class="match-date-block">
          <div class="match-day">22</div>
          <div class="match-month">JUN</div>
        </div>
        <div class="match-details">
          <div class="match-title">OWCS EMEA Stage 2 — Playoffs</div>
          <div class="match-meta">Twisted Minds · Swiss Stage Finals · TBD</div>
        </div>
        <div class="match-tag ow">OW</div>
      </div>
    </div>

    <!-- LIVE STREAM PANEL -->
    <div class="schedule-panel">
      <div class="panel-title">
        Live Stream Wall
        <span class="live-dot">On Air</span>
      </div>

      <div class="stream-placeholder">
        <div class="stream-icon">
          <svg viewBox="0 0 24 24"><path d="M21 3H3v16h7v2H8v2h8v-2h-2v-2h7V3zm-2 14H5V5h14v12z"/></svg>
        </div>
        <div class="stream-label">
          <strong>Twitch Live Embed</strong>
          Embed your live broadcast here using the<br>
          Twitch embed API. Replace this placeholder<br>
          with your channel iframe when live.
        </div>
      </div>

      <div style="margin-bottom: 16px;">
        <div style="font-family: var(--font-ui); font-size: 11px; letter-spacing: 3px; text-transform: uppercase; color: var(--gray); margin-bottom: 12px;">Watch On</div>
        <div class="stream-channels">
          <a href="#" class="channel-pill">Twitch</a>
          <a href="#" class="channel-pill">YouTube</a>
          <a href="#" class="channel-pill">OWCS TV</a>
          <a href="#" class="channel-pill">VCT Hub</a>
          <a href="#" class="channel-pill">Battlefy</a>
        </div>
      </div>

      <div style="font-family: var(--font-body); font-size: 13px; color: var(--gray); line-height: 1.6; border-top: 1px solid rgba(255,255,255,0.05); padding-top: 16px;">
        All matches are broadcast live with Arabic and English commentary. 
        Follow <span style="color: var(--neon-purple);">@TwistedMindsGG</span> on social media for real-time match alerts and behind-the-scenes content.
      </div>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════ SPONSORS ══════════════════════════════════════ -->
<div id="sponsors">
  <div class="sponsors-label">Official Partners &amp; Sponsors</div>
  <div class="sponsors-row">
    <div class="sponsor-slot">SteelSeries</div>
    <div class="sponsor-slot">[ Partner Slot ]</div>
    <div class="sponsor-slot">[ Partner Slot ]</div>
    <div class="sponsor-slot">[ Partner Slot ]</div>
    <div class="sponsor-slot">[ Partner Slot ]</div>
    <div class="sponsor-slot">Saudi Esports Federation</div>
  </div>
</div>

<!-- ══════════════════════════════════════ FOOTER ══════════════════════════════════════ -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <div class="footer-logo">Twisted<span>Minds</span></div>
      <div class="footer-tagline">
        Saudi Arabia's flagship esports organization. 
        Built to dominate. Destined to inspire. 
        Representing the MENA region on every global stage.
      </div>
      <div class="social-links">
        <a href="#" class="social-btn">TW</a>
        <a href="#" class="social-btn">IG</a>
        <a href="#" class="social-btn">YT</a>
        <a href="#" class="social-btn">TK</a>
        <a href="#" class="social-btn">DC</a>
      </div>
    </div>

    <div>
      <div class="footer-col-title">Divisions</div>
      <ul class="footer-links">
        <li><a href="#overwatch">Overwatch Team</a></li>
        <li><a href="#valorant">Valorant Orchid</a></li>
        <li><a href="#schedule">Match Schedule</a></li>
        <li><a href="#schedule">Live Streams</a></li>
      </ul>
    </div>

    <div>
      <div class="footer-col-title">Organization</div>
      <ul class="footer-links">
        <li><a href="#about">About Us</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Sponsorship</a></li>
        <li><a href="#">Press Kit</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </div>

    <div>
      <div class="footer-col-title">Community</div>
      <ul class="footer-links">
        <li><a href="#">Discord Server</a></li>
        <li><a href="#">Fan Zone</a></li>
        <li><a href="#">Merchandise</a></li>
        <li><a href="#">Newsletter</a></li>
        <li><a href="#">Media Gallery</a></li>
      </ul>
    </div>
  </div>

  <div class="footer-bottom">
    <div class="footer-copy">
      &copy; 2026 Twisted Minds Esports. All rights reserved. 
      Kingdom of Saudi Arabia. 
      <span class="made">الفوز أو لا شيء.</span>
    </div>
    <div class="footer-made">
      صُنع هذا الموقع بواسطة <span>سلطان الصبحي</span>
    </div>
  </div>
</footer>

</body>
</html>
