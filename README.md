# ajaysycon-website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ajay Syscon Pvt. Ltd. — Redesign Concept</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700;800&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
 
  :root {
    --navy:   #0B1F3A;
    --blue:   #1155A8;
    --blue-mid: #1A6FCF;
    --blue-lt: #E6F0FA;
    --yellow: #F5C200;
    --yellow-dk: #C49B00;
    --white:  #FFFFFF;
    --off:    #F7F8FA;
    --gray:   #6B7685;
    --gray-lt:#D8DDE5;
    --text:   #1A2535;
  }
 
  html { scroll-behavior: smooth; }
  body { font-family: 'Barlow', sans-serif; background: var(--white); color: var(--text); overflow-x: hidden; }
 
  /* ─── TOP BAR ─── */
  .topbar {
    background: var(--navy);
    padding: 7px 0;
    font-size: 12px;
    color: #8BA8CC;
  }
  .topbar-inner {
    max-width: 1160px; margin: 0 auto; padding: 0 32px;
    display: flex; justify-content: space-between; align-items: center;
  }
  .topbar a { color: #8BA8CC; text-decoration: none; }
  .topbar .helpline { color: var(--yellow); font-weight: 600; letter-spacing: 0.04em; }
  .topbar .helpline span { color: #8BA8CC; font-weight: 400; margin-right: 6px; }
 
  /* ─── NAV ─── */
  nav {
    background: var(--white);
    border-bottom: 3px solid var(--yellow);
    position: sticky; top: 0; z-index: 100;
    box-shadow: 0 2px 16px rgba(11,31,58,0.08);
  }
  .nav-inner {
    max-width: 1160px; margin: 0 auto; padding: 0 32px;
    display: flex; align-items: center; height: 68px; gap: 0;
  }
  .logo {
    display: flex; align-items: center; gap: 12px;
    text-decoration: none; margin-right: 40px; flex-shrink: 0;
  }
  .logo-mark {
    width: 44px; height: 44px;
    background: var(--navy);
    border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
  }
  .logo-mark::after {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0;
    height: 6px; background: var(--yellow);
  }
  .logo-mark span {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 800; font-size: 18px; color: white; letter-spacing: -0.02em;
  }
  .logo-text { line-height: 1.2; }
  .logo-text .name {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700; font-size: 18px; color: var(--navy); letter-spacing: 0.01em;
  }
  .logo-text .tag { font-size: 10px; color: var(--gray); letter-spacing: 0.06em; text-transform: uppercase; }
 
  .nav-links { display: flex; align-items: center; gap: 2px; flex: 1; }
  .nav-links a {
    font-size: 13px; font-weight: 500; color: var(--navy);
    padding: 8px 14px; border-radius: 4px;
    text-decoration: none; transition: all .18s; white-space: nowrap;
    position: relative;
  }
  .nav-links a:hover { color: var(--blue); background: var(--blue-lt); }
  .nav-links a.active { color: var(--blue); }
  .nav-links a.active::after {
    content: ''; position: absolute; bottom: -3px; left: 14px; right: 14px;
    height: 2px; background: var(--yellow); border-radius: 2px;
  }
  .nav-cta {
    margin-left: auto;
    background: var(--yellow); color: var(--navy) !important;
    font-weight: 700 !important; padding: 10px 20px !important;
    border-radius: 6px !important; font-size: 13px !important;
    transition: background .18s, transform .12s !important;
  }
  .nav-cta:hover { background: var(--yellow-dk) !important; transform: translateY(-1px); }
 
  /* ─── HERO ─── */
  .hero {
    background: var(--navy);
    min-height: 580px;
    position: relative; overflow: hidden;
    display: flex; align-items: center;
  }
  .hero-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(17,85,168,0.15) 1px, transparent 1px),
      linear-gradient(90deg, rgba(17,85,168,0.15) 1px, transparent 1px);
    background-size: 48px 48px;
  }
  .hero-glow {
    position: absolute; top: -120px; right: -80px;
    width: 560px; height: 560px; border-radius: 50%;
    background: radial-gradient(circle, rgba(26,111,207,0.3) 0%, transparent 70%);
    pointer-events: none;
  }
  .hero-accent {
    position: absolute; bottom: 0; left: 0; right: 0;
    height: 4px; background: var(--yellow);
  }
  .hero-inner {
    max-width: 1160px; margin: 0 auto; padding: 80px 32px;
    display: grid; grid-template-columns: 1fr 420px; gap: 60px; align-items: center;
    position: relative; z-index: 2; width: 100%;
  }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(245,194,0,0.15); border: 1px solid rgba(245,194,0,0.35);
    color: var(--yellow); font-size: 11px; font-weight: 600;
    letter-spacing: 0.1em; text-transform: uppercase;
    padding: 5px 14px; border-radius: 20px; margin-bottom: 22px;
  }
  .hero-eyebrow::before { content: '●'; font-size: 7px; }
  h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 62px; font-weight: 800; line-height: 1.0;
    color: var(--white); letter-spacing: -0.01em; margin-bottom: 20px;
  }
  h1 .accent { color: var(--yellow); }
  .hero-sub {
    font-size: 17px; font-weight: 300; color: #A8BCCF; line-height: 1.65;
    margin-bottom: 36px; max-width: 480px;
  }
  .hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
  .btn-primary {
    background: var(--yellow); color: var(--navy);
    font-weight: 700; font-size: 14px; padding: 14px 28px;
    border-radius: 6px; text-decoration: none; letter-spacing: 0.02em;
    transition: all .18s; display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-primary:hover { background: var(--yellow-dk); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(245,194,0,0.3); }
  .btn-secondary {
    background: transparent; color: white;
    font-weight: 500; font-size: 14px; padding: 13px 26px;
    border-radius: 6px; border: 1.5px solid rgba(255,255,255,0.3);
    text-decoration: none; transition: all .18s;
    display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-secondary:hover { border-color: white; background: rgba(255,255,255,0.07); }
 
  .hero-stats {
    display: flex; gap: 28px; margin-top: 48px;
    padding-top: 28px; border-top: 1px solid rgba(255,255,255,0.1);
  }
  .stat-item { }
  .stat-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 32px; font-weight: 800; color: var(--yellow); line-height: 1;
  }
  .stat-lbl { font-size: 12px; color: #7A95B0; margin-top: 3px; font-weight: 400; }
 
  /* Hero card */
  .hero-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 16px; padding: 28px;
    backdrop-filter: blur(10px);
  }
  .hero-card-title {
    font-size: 11px; font-weight: 600; color: var(--yellow);
    letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 18px;
  }
  .product-card {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px; padding: 14px 16px;
    margin-bottom: 10px; cursor: pointer; transition: all .18s;
    display: flex; align-items: center; gap: 14px;
  }
  .product-card:hover { background: rgba(26,111,207,0.25); border-color: rgba(26,111,207,0.5); }
  .product-card.active { background: var(--blue); border-color: var(--blue); }
  .pcard-icon {
    width: 36px; height: 36px; border-radius: 8px;
    background: rgba(245,194,0,0.2); flex-shrink: 0;
    display: flex; align-items: center; justify-content: center; font-size: 16px;
  }
  .product-card.active .pcard-icon { background: rgba(255,255,255,0.2); }
  .pcard-name { font-size: 13px; font-weight: 600; color: white; }
  .pcard-desc { font-size: 11px; color: #7A95B0; margin-top: 2px; }
  .product-card.active .pcard-desc { color: rgba(255,255,255,0.7); }
  .pcard-arrow { margin-left: auto; color: rgba(255,255,255,0.4); font-size: 16px; }
  .product-card.active .pcard-arrow { color: white; }
 
  /* ─── TRUST BAR ─── */
  .trust-bar {
    background: var(--blue);
    padding: 18px 0;
  }
  .trust-inner {
    max-width: 1160px; margin: 0 auto; padding: 0 32px;
    display: flex; align-items: center; justify-content: space-between; gap: 24px;
    flex-wrap: wrap;
  }
  .trust-item {
    display: flex; align-items: center; gap: 10px;
    font-size: 13px; font-weight: 500; color: rgba(255,255,255,0.9);
  }
  .trust-icon { font-size: 20px; }
  .trust-div { width: 1px; height: 28px; background: rgba(255,255,255,0.2); }
 
  /* ─── SECTION COMMON ─── */
  section { padding: 80px 0; }
  .container { max-width: 1160px; margin: 0 auto; padding: 0 32px; }
  .section-label {
    font-size: 11px; font-weight: 700; color: var(--blue);
    letter-spacing: 0.12em; text-transform: uppercase; margin-bottom: 10px;
    display: flex; align-items: center; gap: 8px;
  }
  .section-label::before { content: ''; width: 24px; height: 2px; background: var(--yellow); border-radius: 2px; }
  h2 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 42px; font-weight: 800; line-height: 1.05;
    color: var(--navy); letter-spacing: -0.01em; margin-bottom: 14px;
  }
  .section-sub { font-size: 16px; color: var(--gray); line-height: 1.65; max-width: 560px; }
 
  /* ─── PRODUCTS ─── */
  .products-section { background: var(--off); }
  .products-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 48px; flex-wrap: wrap; gap: 20px; }
  .products-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .product-tile {
    background: var(--white); border-radius: 12px;
    border: 1.5px solid var(--gray-lt);
    padding: 28px; transition: all .22s; cursor: pointer; position: relative; overflow: hidden;
  }
  .product-tile::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0;
    height: 3px; background: var(--yellow); transform: scaleX(0); transform-origin: left;
    transition: transform .22s;
  }
  .product-tile:hover { border-color: var(--blue); box-shadow: 0 8px 32px rgba(17,85,168,0.1); transform: translateY(-3px); }
  .product-tile:hover::before { transform: scaleX(1); }
  .tile-cat {
    font-size: 10px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase;
    color: var(--blue); margin-bottom: 14px;
    display: flex; align-items: center; gap: 6px;
  }
  .tile-cat::before { content: ''; width: 16px; height: 1.5px; background: var(--yellow); }
  .tile-img {
    width: 100%; height: 120px; background: var(--blue-lt);
    border-radius: 8px; margin-bottom: 18px;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px; color: var(--blue); font-weight: 500;
    border: 1px dashed rgba(17,85,168,0.2);
  }
  .tile-name {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px; font-weight: 700; color: var(--navy); margin-bottom: 8px;
  }
  .tile-desc { font-size: 13px; color: var(--gray); line-height: 1.6; margin-bottom: 18px; }
  .tile-features { display: flex; flex-direction: column; gap: 5px; margin-bottom: 20px; }
  .tile-feat {
    font-size: 12px; color: var(--text); display: flex; align-items: center; gap: 7px;
  }
  .tile-feat::before { content: '✓'; color: var(--blue); font-weight: 700; flex-shrink: 0; }
  .tile-link {
    font-size: 13px; font-weight: 600; color: var(--blue);
    text-decoration: none; display: flex; align-items: center; gap: 6px;
    transition: gap .18s;
  }
  .tile-link:hover { gap: 10px; }
  .tile-badge {
    position: absolute; top: 16px; right: 16px;
    background: var(--yellow); color: var(--navy);
    font-size: 10px; font-weight: 700; padding: 3px 10px; border-radius: 20px;
    letter-spacing: 0.04em;
  }
 
  /* consumables row */
  .consumables-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 24px; }
  .cons-tile {
    background: var(--white); border-radius: 10px; padding: 20px;
    border: 1px solid var(--gray-lt); transition: all .2s; cursor: pointer;
  }
  .cons-tile:hover { border-color: var(--yellow); box-shadow: 0 4px 16px rgba(245,194,0,0.15); }
  .cons-tile .tile-img { height: 70px; margin-bottom: 12px; }
  .cons-name { font-family: 'Barlow Condensed', sans-serif; font-size: 17px; font-weight: 700; color: var(--navy); margin-bottom: 4px; }
  .cons-desc { font-size: 12px; color: var(--gray); }
 
  /* ─── WHY US ─── */
  .why-section { background: var(--navy); }
  .why-section h2 { color: var(--white); }
  .why-section .section-label { color: var(--yellow); }
  .why-section .section-label::before { background: var(--yellow); }
  .why-section .section-sub { color: #7A95B0; }
  .why-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; margin-top: 52px; }
  .why-card {
    background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1);
    border-radius: 12px; padding: 28px 22px; transition: all .22s;
  }
  .why-card:hover { background: rgba(17,85,168,0.3); border-color: rgba(17,85,168,0.5); transform: translateY(-2px); }
  .why-icon {
    width: 48px; height: 48px; border-radius: 10px;
    background: rgba(245,194,0,0.15); border: 1px solid rgba(245,194,0,0.3);
    display: flex; align-items: center; justify-content: center;
    font-size: 22px; margin-bottom: 18px;
  }
  .why-title { font-size: 16px; font-weight: 600; color: white; margin-bottom: 8px; }
  .why-text { font-size: 13px; color: #7A95B0; line-height: 1.6; }
 
  /* ─── INDUSTRIES ─── */
  .industries-inner { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
  .industries-list { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 32px; }
  .ind-chip {
    background: var(--blue-lt); border: 1px solid rgba(17,85,168,0.15);
    border-radius: 8px; padding: 12px 16px;
    font-size: 13px; font-weight: 500; color: var(--blue);
    display: flex; align-items: center; gap: 8px; transition: all .18s;
  }
  .ind-chip:hover { background: var(--blue); color: white; }
  .ind-chip .icon { font-size: 18px; }
  .presence-card {
    background: var(--navy); border-radius: 16px; padding: 36px;
    color: white; position: relative; overflow: hidden;
  }
  .presence-card::before {
    content: ''; position: absolute; top: -30px; right: -30px;
    width: 160px; height: 160px; border-radius: 50%;
    background: rgba(26,111,207,0.2);
  }
  .presence-map {
    width: 100%; height: 180px; background: rgba(255,255,255,0.05);
    border-radius: 10px; margin: 20px 0; border: 1px solid rgba(255,255,255,0.1);
    display: flex; align-items: center; justify-content: center;
    font-size: 13px; color: #7A95B0;
  }
  .presence-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .pstat { background: rgba(255,255,255,0.07); border-radius: 8px; padding: 14px 16px; }
  .pstat-num { font-family: 'Barlow Condensed', sans-serif; font-size: 26px; font-weight: 800; color: var(--yellow); }
  .pstat-lbl { font-size: 11px; color: #7A95B0; margin-top: 2px; }
 
  /* ─── CTA STRIP ─── */
  .cta-strip {
    background: var(--yellow); padding: 56px 0;
  }
  .cta-inner {
    max-width: 1160px; margin: 0 auto; padding: 0 32px;
    display: flex; justify-content: space-between; align-items: center; gap: 32px; flex-wrap: wrap;
  }
  .cta-inner h2 { color: var(--navy); margin-bottom: 6px; }
  .cta-inner p { font-size: 16px; color: rgba(11,31,58,0.65); }
  .cta-btns { display: flex; gap: 14px; flex-shrink: 0; flex-wrap: wrap; }
  .btn-dark {
    background: var(--navy); color: white;
    font-weight: 700; font-size: 14px; padding: 14px 28px;
    border-radius: 6px; text-decoration: none; transition: all .18s;
    display: inline-flex; align-items: center; gap: 8px;
  }
  .btn-dark:hover { background: var(--blue); transform: translateY(-2px); }
  .btn-outline-dk {
    background: transparent; color: var(--navy);
    font-weight: 600; font-size: 14px; padding: 13px 26px;
    border-radius: 6px; border: 2px solid var(--navy);
    text-decoration: none; transition: all .18s;
  }
  .btn-outline-dk:hover { background: var(--navy); color: white; }
 
  /* ─── CONTACT SNIPPET ─── */
  .contact-section { background: var(--off); }
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; margin-top: 48px; }
  .contact-form-card {
    background: white; border-radius: 14px; padding: 32px;
    border: 1px solid var(--gray-lt);
    box-shadow: 0 4px 24px rgba(11,31,58,0.06);
  }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
  .form-group { display: flex; flex-direction: column; gap: 5px; margin-bottom: 14px; }
  .form-group label { font-size: 12px; font-weight: 600; color: var(--navy); letter-spacing: 0.04em; }
  .form-group input, .form-group select, .form-group textarea {
    border: 1.5px solid var(--gray-lt); border-radius: 7px;
    padding: 10px 14px; font-size: 14px; color: var(--text);
    font-family: 'Barlow', sans-serif; transition: border .18s; outline: none;
    background: var(--white);
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
    border-color: var(--blue); box-shadow: 0 0 0 3px rgba(17,85,168,0.08);
  }
  .form-group textarea { height: 100px; resize: none; }
  .form-submit {
    width: 100%; background: var(--navy); color: white; border: none;
    font-family: 'Barlow', sans-serif; font-size: 15px; font-weight: 700;
    padding: 14px; border-radius: 7px; cursor: pointer; transition: all .18s;
    display: flex; align-items: center; justify-content: center; gap: 8px;
  }
  .form-submit:hover { background: var(--blue); transform: translateY(-1px); }
 
  .contact-info { display: flex; flex-direction: column; gap: 20px; }
  .contact-card {
    background: white; border-radius: 12px; padding: 22px;
    border: 1px solid var(--gray-lt); display: flex; gap: 16px; align-items: flex-start;
  }
  .contact-icon-wrap {
    width: 42px; height: 42px; border-radius: 10px; flex-shrink: 0;
    background: var(--blue-lt); display: flex; align-items: center; justify-content: center; font-size: 20px;
  }
  .contact-card-label { font-size: 11px; font-weight: 700; color: var(--blue); letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 4px; }
  .contact-card-val { font-size: 15px; font-weight: 600; color: var(--navy); }
  .contact-card-sub { font-size: 12px; color: var(--gray); margin-top: 2px; }
  .whatsapp-btn {
    background: #25D366; color: white; border: none;
    width: 100%; padding: 13px; border-radius: 8px; cursor: pointer;
    font-family: 'Barlow', sans-serif; font-weight: 700; font-size: 14px;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    transition: all .18s; text-decoration: none;
  }
  .whatsapp-btn:hover { background: #1aad52; transform: translateY(-1px); }
 
  /* ─── FOOTER ─── */
  footer {
    background: var(--navy); color: #7A95B0; padding: 52px 0 24px;
  }
  .footer-grid {
    max-width: 1160px; margin: 0 auto; padding: 0 32px;
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 40px;
    margin-bottom: 40px;
  }
  .footer-about .name {
    font-family: 'Barlow Condensed', sans-serif; font-size: 20px; font-weight: 800;
    color: white; margin-bottom: 4px;
  }
  .footer-about .tag { font-size: 11px; letter-spacing: 0.06em; color: var(--yellow); text-transform: uppercase; margin-bottom: 14px; }
  .footer-about p { font-size: 13px; line-height: 1.7; color: #7A95B0; }
  .cert-badge {
    display: inline-flex; align-items: center; gap: 6px;
    background: rgba(245,194,0,0.1); border: 1px solid rgba(245,194,0,0.25);
    color: var(--yellow); font-size: 11px; font-weight: 600;
    padding: 4px 10px; border-radius: 4px; margin-top: 14px;
  }
  .footer-col h4 { font-size: 12px; font-weight: 700; color: white; letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 16px; }
  .footer-col a { display: block; font-size: 13px; color: #7A95B0; text-decoration: none; margin-bottom: 9px; transition: color .15s; }
  .footer-col a:hover { color: var(--yellow); }
  .footer-bottom {
    max-width: 1160px; margin: 0 auto; padding: 20px 32px 0;
    border-top: 1px solid rgba(255,255,255,0.08);
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;
  }
  .footer-bottom p { font-size: 12px; }
  .footer-bottom a { color: var(--yellow); text-decoration: none; }
 
  /* animations */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .hero-content > * { animation: fadeUp .5s ease both; }
  .hero-content > *:nth-child(1) { animation-delay: 0.05s; }
  .hero-content > *:nth-child(2) { animation-delay: 0.15s; }
  .hero-content > *:nth-child(3) { animation-delay: 0.25s; }
  .hero-content > *:nth-child(4) { animation-delay: 0.35s; }
  .hero-content > *:nth-child(5) { animation-delay: 0.45s; }
 
</style>
</head>
<body>
 
<!-- TOP BAR -->
<div class="topbar">
  <div class="topbar-inner">
    <span>Pune, India &nbsp;·&nbsp; Since 1986 &nbsp;·&nbsp; JV with Syscon International Inc., USA</span>
    <span class="helpline"><span>24-Hour Helpline:</span>+91 98 909 19191</span>
  </div>
</div>
 
<!-- NAV -->
<nav>
  <div class="nav-inner">
    <a href="#" class="logo">
      <div class="logo-mark"><span>AS</span></div>
      <div class="logo-text">
        <div class="name">Ajay Syscon</div>
        <div class="tag">Measuring Beyond Expectations</div>
      </div>
    </a>
    <div class="nav-links">
      <a href="#" class="active">Home</a>
      <a href="#">About Us</a>
      <a href="#">Products ▾</a>
      <a href="#">Industries ▾</a>
      <a href="#">Our Presence</a>
      <a href="#">Awards</a>
      <a href="#contact" class="nav-cta">Request a Quote →</a>
    </div>
  </div>
</nav>
 
<!-- HERO -->
<section class="hero">
  <div class="hero-grid"></div>
  <div class="hero-glow"></div>
  <div class="hero-accent"></div>
  <div class="hero-inner">
    <div class="hero-content">
      <div class="hero-eyebrow">CE Certified &nbsp;·&nbsp; ISO Quality &nbsp;·&nbsp; Made in India</div>
      <h1>Precision<br>Measurement for<br><span class="accent">Molten Metal</span></h1>
      <p class="hero-sub">India's trusted manufacturer of pyrometers, carbon-silicon analysers, and thermocouple consumables for foundries and steel plants — since 1986.</p>
      <div class="hero-btns">
        <a href="#products" class="btn-primary">Explore Products →</a>
        <a href="#contact" class="btn-secondary">📄 Download Catalogue</a>
      </div>
      <div class="hero-stats">
        <div class="stat-item">
          <div class="stat-num">39+</div>
          <div class="stat-lbl">Years of expertise</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">4,500+</div>
          <div class="stat-lbl">Active customers</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">15+</div>
          <div class="stat-lbl">Countries served</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">±1°C</div>
          <div class="stat-lbl">Measurement accuracy</div>
        </div>
      </div>
    </div>
    <div class="hero-card">
      <div class="hero-card-title">Our product range</div>
      <div class="product-card active">
        <div class="pcard-icon">🌡️</div>
        <div>
          <div class="pcard-name">Tempstick Series</div>
          <div class="pcard-desc">Portable pyrometers for ferrous & non-ferrous</div>
        </div>
        <div class="pcard-arrow">→</div>
      </div>
      <div class="product-card">
        <div class="pcard-icon">⚡</div>
        <div>
          <div class="pcard-name">Temp Master Series</div>
          <div class="pcard-desc">Mains-operated panel pyrometers</div>
        </div>
        <div class="pcard-arrow">→</div>
      </div>
      <div class="product-card">
        <div class="pcard-icon">🔬</div>
        <div>
          <div class="pcard-name">Ferrolab Analysers</div>
          <div class="pcard-desc">Carbon-silicon & CE meter for cast iron</div>
        </div>
        <div class="pcard-arrow">→</div>
      </div>
      <div class="product-card">
        <div class="pcard-icon">🔩</div>
        <div>
          <div class="pcard-name">Consumables</div>
          <div class="pcard-desc">Thermocouple tips, cups & samplers</div>
        </div>
        <div class="pcard-arrow">→</div>
      </div>
    </div>
  </div>
</section>
 
<!-- TRUST BAR -->
<div class="trust-bar">
  <div class="trust-inner">
    <div class="trust-item"><span class="trust-icon">🏭</span> Ferrous Foundries</div>
    <div class="trust-div"></div>
    <div class="trust-item"><span class="trust-icon">⚙️</span> Non-Ferrous Foundries</div>
    <div class="trust-div"></div>
    <div class="trust-item"><span class="trust-icon">🔩</span> Steel Plants & EAF/BOF</div>
    <div class="trust-div"></div>
    <div class="trust-item"><span class="trust-icon">🏗️</span> HPDC Aluminium</div>
    <div class="trust-div"></div>
    <div class="trust-item"><span class="trust-icon">🌐</span> Exported to 15+ Countries</div>
    <div class="trust-div"></div>
    <div class="trust-item"><span class="trust-icon">✅</span> CE Certified</div>
  </div>
</div>
 
<!-- PRODUCTS -->
<section class="products-section" id="products">
  <div class="container">
    <div class="products-header">
      <div>
        <div class="section-label">Our Products</div>
        <h2>Instruments for Every<br>Molten Metal Application</h2>
      </div>
      <p class="section-sub">From portable pyrometers to mains-operated systems, every instrument is built for the harsh realities of foundry and steel plant environments.</p>
    </div>
 
    <div class="products-grid">
      <div class="product-tile">
        <div class="tile-badge">Best Seller</div>
        <div class="tile-cat">Portable Pyrometer</div>
        <div class="tile-img">[ Product Photo — Tempstick 529 ]</div>
        <div class="tile-name">Tempstick 529</div>
        <div class="tile-desc">CE-certified portable pyrometer with plateau detection and 1,000-reading memory. Accuracy ±1°C.</div>
        <div class="tile-features">
          <div class="tile-feat">Plateau detection software</div>
          <div class="tile-feat">K, S, R & B thermocouple types</div>
          <div class="tile-feat">PC connectivity with printout</div>
          <div class="tile-feat">Rechargeable battery</div>
        </div>
        <a href="#" class="tile-link">View specs & download datasheet →</a>
      </div>
      <div class="product-tile">
        <div class="tile-cat">Mains Pyrometer</div>
        <div class="tile-img">[ Product Photo — Temp Master 530 ]</div>
        <div class="tile-name">Temp Master 530</div>
        <div class="tile-desc">Panel-mounted mains pyrometer with 4-channel facility, data logging, and process control output.</div>
        <div class="tile-features">
          <div class="tile-feat">4-channel simultaneous measurement</div>
          <div class="tile-feat">4–20 mA process control output</div>
          <div class="tile-feat">USB data export</div>
          <div class="tile-feat">Suitable for furnace control</div>
        </div>
        <a href="#" class="tile-link">View specs & download datasheet →</a>
      </div>
      <div class="product-tile">
        <div class="tile-cat">C.E. Meter / Analyser</div>
        <div class="tile-img">[ Product Photo — Ferrolab Excel Plus ]</div>
        <div class="tile-name">Ferrolab Excel Plus</div>
        <div class="tile-desc">Advanced carbon-silicon analyser for cast iron. Measures %C, %Si, and CE in under 60 seconds.</div>
        <div class="tile-features">
          <div class="tile-feat">Results in &lt;60 seconds</div>
          <div class="tile-feat">Large backlit display</div>
          <div class="tile-feat">USB + printer output</div>
          <div class="tile-feat">Compatible with Metacups</div>
        </div>
        <a href="#" class="tile-link">View specs & download datasheet →</a>
      </div>
    </div>
 
    <div style="margin-top:32px;">
      <div class="section-label" style="margin-bottom:14px;">Consumables</div>
      <div class="consumables-row">
        <div class="cons-tile">
          <div class="tile-img">[ Thermocouple Tip ]</div>
          <div class="cons-name">Thermocouple Tips</div>
          <div class="cons-desc">BMD, Minitips, Thermotips — S/R/B/K types for all applications</div>
        </div>
        <div class="cons-tile">
          <div class="tile-img">[ Metacup ]</div>
          <div class="cons-name">Metacups / Cups</div>
          <div class="cons-desc">Sampler cups for carbon-silicon analysis. OEM-compatible.</div>
        </div>
        <div class="cons-tile">
          <div class="tile-img">[ Sampler ]</div>
          <div class="cons-name">Samplers</div>
          <div class="cons-desc">Lollipop and pin samplers for steel and iron analysis</div>
        </div>
      </div>
    </div>
  </div>
</section>
 
<!-- WHY US -->
<section class="why-section">
  <div class="container">
    <div class="section-label">Why Ajay Syscon</div>
    <h2>40 Years of Metallurgical<br>Instrumentation Excellence</h2>
    <p class="section-sub">Established in 1986 in a joint venture with Syscon International Inc., USA — we understand what foundries and steel plants demand from their instruments.</p>
    <div class="why-grid">
      <div class="why-card">
        <div class="why-icon">🎯</div>
        <div class="why-title">±1°C Accuracy</div>
        <div class="why-text">Microprocessor-based plateau detection rejects slag and transient spikes for a true molten metal reading.</div>
      </div>
      <div class="why-card">
        <div class="why-icon">🏭</div>
        <div class="why-title">Built for Foundries</div>
        <div class="why-text">Every design decision is driven by the harsh realities of foundry and steel plant environments.</div>
      </div>
      <div class="why-card">
        <div class="why-icon">🌐</div>
        <div class="why-title">Pan-India Service</div>
        <div class="why-text">16 area service engineers across India — from Ludhiana to Chennai, Rajkot to Kolkata.</div>
      </div>
      <div class="why-card">
        <div class="why-icon">✅</div>
        <div class="why-title">CE Certified</div>
        <div class="why-text">All instruments carry CE certification and meet international quality standards for export markets.</div>
      </div>
    </div>
  </div>
</section>
 
<!-- INDUSTRIES + PRESENCE -->
<section>
  <div class="container">
    <div class="industries-inner">
      <div>
        <div class="section-label">Industries We Serve</div>
        <h2>From Small Foundries<br>to Integrated Steel Plants</h2>
        <p class="section-sub">Our instruments are trusted across the entire metals industry — ferrous, non-ferrous, and specialty applications.</p>
        <div class="industries-list">
          <div class="ind-chip"><span class="icon">🏗️</span> Grey Iron Foundries</div>
          <div class="ind-chip"><span class="icon">⚙️</span> SG Iron / Ductile Iron</div>
          <div class="ind-chip"><span class="icon">🔩</span> Steel Plants (EAF/BOF)</div>
          <div class="ind-chip"><span class="icon">🚗</span> HPDC Aluminium</div>
          <div class="ind-chip"><span class="icon">🏭</span> Copper & Brass Foundries</div>
          <div class="ind-chip"><span class="icon">⚡</span> Zinc & Lead Smelters</div>
          <div class="ind-chip"><span class="icon">🧪</span> Spectrometer Labs</div>
          <div class="ind-chip"><span class="icon">🌡️</span> Heat Treatment Shops</div>
        </div>
      </div>
      <div class="presence-card">
        <div class="section-label" style="color:var(--yellow);">Our Reach</div>
        <h2 style="color:white;font-size:30px;">Pan-India + International</h2>
        <div class="presence-map">[ Interactive India map — clickable by region ]</div>
        <div class="presence-stats">
          <div class="pstat">
            <div class="pstat-num">16</div>
            <div class="pstat-lbl">Service cities in India</div>
          </div>
          <div class="pstat">
            <div class="pstat-num">15+</div>
            <div class="pstat-lbl">Export countries</div>
          </div>
          <div class="pstat">
            <div class="pstat-num">3</div>
            <div class="pstat-lbl">Manufacturing plants</div>
          </div>
          <div class="pstat">
            <div class="pstat-num">4,500+</div>
            <div class="pstat-lbl">Active customers</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
 
<!-- CTA STRIP -->
<div class="cta-strip">
  <div class="cta-inner">
    <div>
      <h2 style="font-size:36px;">Ready to measure smarter?</h2>
      <p>Talk to our technical team. Free consultation — no obligation.</p>
    </div>
    <div class="cta-btns">
      <a href="#contact" class="btn-dark">Request a Quote →</a>
      <a href="#" class="btn-outline-dk">📄 Download Catalogue</a>
    </div>
  </div>
</div>
 
<!-- CONTACT -->
<section class="contact-section" id="contact">
  <div class="container">
    <div class="section-label">Get in Touch</div>
    <h2>Talk to Our Technical Team</h2>
    <p class="section-sub">Whether you need a quote, a product comparison, or a site demo — our engineers are ready to help.</p>
    <div class="contact-grid">
      <div class="contact-form-card">
        <div style="font-size:15px;font-weight:600;color:var(--navy);margin-bottom:20px;">Send us an enquiry</div>
        <div class="form-row">
          <div class="form-group">
            <label>Your Name *</label>
            <input type="text" placeholder="Full name">
          </div>
          <div class="form-group">
            <label>Company *</label>
            <input type="text" placeholder="Company / plant name">
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label>Phone</label>
            <input type="tel" placeholder="+91 XXXXX XXXXX">
          </div>
          <div class="form-group">
            <label>Email</label>
            <input type="email" placeholder="you@company.com">
          </div>
        </div>
        <div class="form-group">
          <label>Product Interested In</label>
          <select>
            <option>Select a product…</option>
            <option>Tempstick 429 / 529 / 629</option>
            <option>Temp Master 430 / 530 / 570</option>
            <option>Ferrolab Excel Plus</option>
            <option>Ferrolab Classic</option>
            <option>Consumables (Tips / Cups / Samplers)</option>
            <option>SpectraView</option>
            <option>Other / Not Sure</option>
          </select>
        </div>
        <div class="form-group">
          <label>Message</label>
          <textarea placeholder="Describe your application, furnace type, or requirement…"></textarea>
        </div>
        <button class="form-submit">Send Enquiry &nbsp;→</button>
      </div>
 
      <div class="contact-info">
        <div class="contact-card">
          <div class="contact-icon-wrap">📍</div>
          <div>
            <div class="contact-card-label">Corporate Office</div>
            <div class="contact-card-val">128/2 Club Solaris, Mayur Colony</div>
            <div class="contact-card-sub">Off Karve Road, Pune — 411038, India</div>
          </div>
        </div>
        <div class="contact-card">
          <div class="contact-icon-wrap">📞</div>
          <div>
            <div class="contact-card-label">24-Hour Helpline</div>
            <div class="contact-card-val">+91 98 909 19191</div>
            <div class="contact-card-sub">Sales: +91 99 704 99918</div>
          </div>
        </div>
        <div class="contact-card">
          <div class="contact-icon-wrap">✉️</div>
          <div>
            <div class="contact-card-label">Email</div>
            <div class="contact-card-val">sales@ajaysyscon.com</div>
            <div class="contact-card-sub">export@ajaysyscon.com (international)</div>
          </div>
        </div>
        <a href="https://wa.me/919890919191" class="whatsapp-btn">
          💬 &nbsp; Chat on WhatsApp
        </a>
        <div style="background:var(--blue-lt);border-radius:10px;height:140px;display:flex;align-items:center;justify-content:center;border:1px solid rgba(17,85,168,0.15);font-size:13px;color:var(--blue);">
          [ Embedded Google Map — Pune HQ ]
        </div>
      </div>
    </div>
  </div>
</section>
 
<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div class="footer-about">
      <div class="name">Ajay Syscon Pvt. Ltd.</div>
      <div class="tag">Measuring Beyond Expectations</div>
      <p>India's leading manufacturer of molten metal temperature measurement instruments and consumables. Established 1986, JV with Syscon International Inc., USA.</p>
      <div class="cert-badge">✅ CE Certified &nbsp;&nbsp; 🇮🇳 Made in India</div>
    </div>
    <div class="footer-col">
      <h4>Products</h4>
      <a href="#">Tempstick 429</a>
      <a href="#">Tempstick 529</a>
      <a href="#">Tempstick 629</a>
      <a href="#">Temp Master Series</a>
      <a href="#">Ferrolab Analysers</a>
      <a href="#">Consumables</a>
      <a href="#">SpectraView</a>
    </div>
    <div class="footer-col">
      <h4>Company</h4>
      <a href="#">About Us</a>
      <a href="#">Metachem Group</a>
      <a href="#">Awards & Certifications</a>
      <a href="#">Careers</a>
      <a href="#">Our Presence</a>
      <a href="#">Download Catalogue</a>
    </div>
    <div class="footer-col">
      <h4>Support</h4>
      <a href="#">Contact Us</a>
      <a href="#">Find a Service Engineer</a>
      <a href="#">Product Manuals</a>
      <a href="#">FAQs</a>
      <a href="#">Request a Demo</a>
      <a href="#">Export Enquiries</a>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2025 Ajay Syscon Pvt. Ltd. All rights reserved.</p>
    <p><a href="#">Privacy Policy</a> &nbsp;·&nbsp; <a href="#">Sitemap</a></p>
  </div>
</footer>
 
</body>
</html>
 
