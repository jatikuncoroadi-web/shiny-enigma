# shiny-enigma<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Salterra Cellar — Beverage Database</title>

<!-- PWA Meta Tags -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Salterra Cellar">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#1a1208">
<meta name="description" content="Salterra Resort beverage supplier procurement database">

<!-- PWA Manifest (inline blob — no server needed) -->
<link rel="manifest" id="pwa-manifest">

<!-- Apple touch icon (inline SVG as data URI) -->
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%231a1208'/%3E%3Ccircle cx='96' cy='96' r='80' fill='%23c9a84c'/%3E%3Ctext x='96' y='120' font-size='80' text-anchor='middle' fill='%231a1208'%3E🍷%3C/text%3E%3C/svg%3E">

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
/* PWA safe area for iPhone notch */
body { padding-top: env(safe-area-inset-top,0px); padding-bottom: env(safe-area-inset-bottom,0px); }
/* PWA Install Banner */
#pwa-banner {
  position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
  background: #1e1710; border: 1px solid #c9a84c; border-radius: 12px;
  padding: 14px 20px; z-index: 10000; box-shadow: 0 8px 32px rgba(0,0,0,0.6);
  display: flex; align-items: center; gap: 14px;
  max-width: 340px; width: calc(100% - 40px);
  animation: pwaSlideUp 0.3s ease;
}
@keyframes pwaSlideUp { from { transform:translateX(-50%) translateY(80px); opacity:0; } to { transform:translateX(-50%) translateY(0); opacity:1; } }
#pwa-banner .pwa-icon { font-size: 32px; flex-shrink: 0; }
#pwa-banner .pwa-text { flex: 1; }
#pwa-banner .pwa-text strong { display: block; color: #c9a84c; font-family: 'Cormorant Garamond', serif; font-size: 15px; }
#pwa-banner .pwa-text span { color: #8a7e6e; font-size: 12px; font-family: 'Inter', sans-serif; }
#pwa-banner .pwa-install { background: #c9a84c; color: #1a1208; border: none; border-radius: 6px; padding: 8px 14px; font-family: 'Inter', sans-serif; font-size: 12px; font-weight: 600; cursor: pointer; white-space: nowrap; }
#pwa-banner .pwa-dismiss { background: none; border: none; color: #8a7e6e; font-size: 18px; cursor: pointer; padding: 0 4px; flex-shrink: 0; }
#pwa-banner.hidden { display: none !important; }
</style>
<style>
:root {
  --navy: #f7f3ee;
  --navy-mid: #ede7de;
  --navy-light: #e8e0d4;
  --burgundy: #7a1f3d;
  --burgundy-light: #9a2a52;
  --gold: #8a5e1a;
  --gold-light: #b07d28;
  --gold-dim: #9a6c22;
  --cream: #f7f3ee;
  --cream-dark: #ede7de;
  --text-primary: #1a1208;
  --text-secondary: #5a4a35;
  --text-muted: #9a8870;
  --card-bg: #ffffff;
  --card-border: #ddd5c8;
  --input-bg: #f7f3ee;
  --overlay: rgba(30,18,8,0.75);
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--navy);
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── HEADER ── */
.header {
  background: linear-gradient(180deg, #ede5d8 0%, var(--navy) 100%);
  border-bottom: 1px solid var(--gold-dim);
  padding: 28px 40px 24px;
  position: sticky;
  top: 0;
  z-index: 100;
}
.header-inner {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 40px;
}
.logo {
  flex-shrink: 0;
}
.logo-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 26px;
  font-weight: 300;
  letter-spacing: 0.15em;
  color: var(--gold);
  text-transform: uppercase;
}
.logo-sub {
  font-size: 10px;
  letter-spacing: 0.3em;
  color: var(--text-secondary);
  text-transform: uppercase;
  margin-top: 3px;
}
.search-wrap {
  flex: 1;
  max-width: 600px;
  position: relative;
}
.search-input {
  width: 100%;
  background: var(--navy-light);
  border: 1px solid var(--card-border);
  border-radius: 4px;
  padding: 12px 40px 12px 44px;
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}
.search-input::placeholder { color: var(--text-muted); }
.search-input:focus { border-color: var(--gold-dim); }
.search-clear {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  color: var(--text-muted);
  font-size: 16px;
  line-height: 1;
  padding: 2px 4px;
  display: none;
  border-radius: 50%;
  transition: color 0.15s;
}
.search-clear:hover { color: var(--text-primary); }
.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  pointer-events: none;
}
.header-stats {
  flex-shrink: 0;
  text-align: right;
}
.stat-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px;
  color: var(--gold);
  font-weight: 300;
}
.stat-lbl { font-size: 10px; color: var(--text-muted); letter-spacing: 0.15em; text-transform: uppercase; }

/* ── MAIN LAYOUT ── */
.main {
  max-width: 1400px;
  margin: 0 auto;
  padding: 24px 40px;
  display: grid;
  grid-template-columns: 260px 1fr;
  gap: 24px;
  align-items: start;
}

/* ── SIDEBAR FILTERS ── */
.sidebar {
  position: sticky;
  top: 97px;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 6px;
  padding: 20px;
}
.sidebar-title {
  font-size: 10px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--gold-dim);
  margin-bottom: 18px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--card-border);
}
.filter-section { margin-bottom: 20px; }
.filter-label {
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--text-secondary);
  margin-bottom: 8px;
  display: block;
}
.filter-select, .filter-input {
  width: 100%;
  background: var(--navy);
  border: 1px solid var(--card-border);
  border-radius: 3px;
  padding: 8px 10px;
  color: var(--text-primary);
  font-size: 13px;
  font-family: 'Inter', sans-serif;
  outline: none;
  cursor: pointer;
}
.filter-select:focus, .filter-input:focus { border-color: var(--gold-dim); }
.filter-select option { background: var(--navy); }

.price-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
.filter-input[type=number]::-webkit-inner-spin-button,
.filter-input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
.filter-input[type=number] { -moz-appearance: textfield; }

.cat-list { list-style: none; max-height: 280px; overflow-y: auto; }
.cat-list::-webkit-scrollbar { width: 4px; }
.cat-list::-webkit-scrollbar-track { background: transparent; }
.cat-list::-webkit-scrollbar-thumb { background: var(--card-border); border-radius: 2px; }
.cat-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 0;
  cursor: pointer;
  font-size: 12px;
  color: var(--text-secondary);
  transition: color 0.15s;
  user-select: none;
}
.cat-item:hover { color: var(--text-primary); }
.cat-item.active { color: var(--gold); }
.cat-check {
  width: 14px; height: 14px;
  border: 1px solid var(--card-border);
  border-radius: 2px;
  flex-shrink: 0;
  display: flex; align-items: center; justify-content: center;
  font-size: 9px;
  transition: background 0.15s, border-color 0.15s;
}
.cat-item.active .cat-check { background: var(--gold); border-color: var(--gold); color: var(--navy); }
.cat-count {
  margin-left: auto;
  font-size: 10px;
  color: var(--text-muted);
}

.btn-reset {
  width: 100%;
  background: transparent;
  border: 1px solid var(--card-border);
  border-radius: 3px;
  padding: 8px;
  color: var(--text-secondary);
  font-size: 11px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s;
  margin-top: 4px;
}
.btn-reset:hover { border-color: var(--burgundy-light); color: var(--text-primary); }

/* ── RESULTS ── */
.results-area {}
.results-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}
.results-count {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  font-weight: 300;
  color: var(--text-primary);
}
.results-count span { color: var(--gold); }
.sort-wrap { display: flex; align-items: center; gap: 8px; }
.sort-label { font-size: 11px; color: var(--text-muted); letter-spacing: 0.1em; text-transform: uppercase; }
.sort-select {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 3px;
  padding: 6px 10px;
  color: var(--text-primary);
  font-size: 12px;
  font-family: 'Inter', sans-serif;
  outline: none;
  cursor: pointer;
}

/* ── PRODUCT GRID ── */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 16px;
}

.card {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 6px;
  padding: 18px;
  cursor: pointer;
  transition: border-color 0.2s, transform 0.15s;
  position: relative;
  overflow: hidden;
}
.card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold-dim), transparent);
  opacity: 0;
  transition: opacity 0.2s;
}
.card:hover { border-color: #c4b8a8; transform: translateY(-1px); box-shadow: 0 4px 16px rgba(0,0,0,0.08); }
.card:hover::before { opacity: 1; }

.card-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 10px;
}
.card-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 17px;
  font-weight: 400;
  color: var(--text-primary);
  line-height: 1.3;
  flex: 1;
}
.card-price {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  font-weight: 300;
  color: var(--gold);
  white-space: nowrap;
  flex-shrink: 0;
}
.card-price-na { color: var(--text-muted); font-size: 12px; margin-top: 4px; }

.card-badges { display: flex; flex-wrap: wrap; gap: 5px; margin-bottom: 10px; }
.badge {
  font-size: 9px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 3px 7px;
  border-radius: 2px;
  font-weight: 500;
}
.badge-cat { background: rgba(122,31,61,0.1); color: #7a1f3d; border: 1px solid rgba(122,31,61,0.3); }
.badge-cheap { background: rgba(138,94,26,0.1); color: var(--gold); border: 1px solid rgba(138,94,26,0.35); }

.card-meta { display: flex; flex-direction: column; gap: 4px; }
.card-row { display: flex; align-items: center; gap: 6px; font-size: 12px; color: var(--text-secondary); }
.card-row-icon { font-size: 11px; width: 14px; text-align: center; color: var(--text-muted); }
.card-supplier { color: var(--text-secondary); }

/* ── PAGINATION ── */
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 32px;
  padding-top: 24px;
  border-top: 1px solid var(--card-border);
}
.page-btn {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 3px;
  padding: 7px 13px;
  color: var(--text-secondary);
  font-size: 13px;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s;
}
.page-btn:hover, .page-btn.active {
  border-color: var(--gold-dim);
  color: var(--gold);
}
.page-btn:disabled { opacity: 0.3; cursor: default; }
.page-info { color: var(--text-muted); font-size: 12px; }

/* ── MODAL ── */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: var(--overlay);
  z-index: 200;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  backdrop-filter: blur(4px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.25s;
}
.modal-overlay.open { opacity: 1; pointer-events: all; }
.modal {
  background: #ffffff;
  border: 1px solid var(--gold-dim);
  border-radius: 8px;
  max-width: 680px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  padding: 36px;
  position: relative;
  transform: translateY(20px);
  transition: transform 0.25s;
}
.modal-overlay.open .modal { transform: translateY(0); }
.modal::-webkit-scrollbar { width: 4px; }
.modal::-webkit-scrollbar-thumb { background: var(--card-border); }

.modal-close {
  position: absolute;
  top: 16px; right: 16px;
  background: transparent;
  border: 1px solid var(--card-border);
  border-radius: 3px;
  width: 30px; height: 30px;
  color: var(--text-secondary);
  font-size: 16px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: border-color 0.2s, color 0.2s;
}
.modal-close:hover { border-color: var(--burgundy-light); color: var(--text-primary); }

.modal-eyebrow {
  font-size: 10px;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold-dim);
  margin-bottom: 10px;
}
.modal-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 32px;
  font-weight: 300;
  color: var(--text-primary);
  line-height: 1.2;
  margin-bottom: 16px;
}
.modal-badges { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 22px; }
.modal-divider {
  height: 1px;
  background: linear-gradient(90deg, var(--card-border), transparent);
  margin: 20px 0;
}
.modal-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 20px;
}
.modal-field {}
.modal-field-label {
  font-size: 9px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: 4px;
}
.modal-field-value {
  font-size: 14px;
  color: var(--text-primary);
}
.modal-price-main {
  font-family: 'Cormorant Garamond', serif;
  font-size: 38px;
  font-weight: 300;
  color: var(--gold);
}
.modal-price-note { font-size: 11px; color: var(--text-muted); margin-top: 2px; }

.alts-section { margin-top: 8px; }
.alts-title {
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: 10px;
}
.alt-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background: rgba(0,0,0,0.04);
  border-radius: 3px;
  margin-bottom: 4px;
}
.alt-sup { font-size: 12px; color: var(--text-secondary); }
.alt-price { font-family: 'Cormorant Garamond', serif; font-size: 16px; color: var(--text-primary); }

.modal-notes {
  background: rgba(138,94,26,0.06);
  border-left: 2px solid var(--gold-dim);
  padding: 12px 14px;
  border-radius: 0 3px 3px 0;
  font-size: 12px;
  color: var(--text-secondary);
  line-height: 1.6;
  margin-top: 16px;
}
.modal-source {
  font-size: 10px;
  color: var(--text-muted);
  margin-top: 12px;
  font-style: italic;
}

/* ── UPLOAD SECTION ── */
.upload-section {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 6px;
  padding: 18px 20px;
  margin-bottom: 20px;
}
.upload-title { font-size: 10px; letter-spacing: 0.2em; text-transform: uppercase; color: var(--gold-dim); margin-bottom: 12px; }
.upload-drop {
  border: 1px dashed var(--card-border);
  border-radius: 4px;
  padding: 16px;
  text-align: center;
  cursor: pointer;
  transition: border-color 0.2s;
}
.upload-drop:hover, .upload-drop.drag { border-color: var(--gold-dim); }
.upload-drop-text { font-size: 12px; color: var(--text-muted); }
.upload-drop input { display: none; }
.upload-status { font-size: 11px; color: var(--gold); margin-top: 8px; min-height: 16px; }

/* ── EMPTY STATE ── */
.empty {
  text-align: center;
  padding: 80px 20px;
  color: var(--text-muted);
}
.empty-icon { font-size: 48px; margin-bottom: 16px; opacity: 0.3; }
.empty-msg { font-family: 'Cormorant Garamond', serif; font-size: 24px; color: var(--text-secondary); margin-bottom: 8px; }
.empty-sub { font-size: 13px; }

/* ── LOADING ── */
.loading-shimmer {
  background: linear-gradient(90deg, #f0ebe3 25%, #e8e1d8 50%, #f0ebe3 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
  height: 120px;
}
@keyframes shimmer { 0%{background-position:200% 0} 100%{background-position:-200% 0} }

/* ── RESPONSIVE ── */
@media(max-width:900px){
  .main { grid-template-columns: 1fr; padding: 16px; }
  .sidebar { position: static; }
  .header { padding: 16px; }
  .header-inner { flex-wrap: wrap; gap: 12px; }
  .search-wrap { order: 3; max-width: 100%; }
}
@media(max-width:600px){
  .grid { grid-template-columns: 1fr; }
  .modal { padding: 24px 20px; }
  .modal-grid { grid-template-columns: 1fr; }
}

/* ── WINE ORNAMENT ── */
.ornament {
  display: inline-block;
  color: var(--gold-dim);
  margin: 0 8px;
  font-size: 10px;
  vertical-align: middle;
}

/* ── CART BUTTON IN HEADER ── */
.cart-btn {
  flex-shrink: 0;
  position: relative;
  background: var(--burgundy);
  border: none;
  border-radius: 5px;
  padding: 10px 18px;
  color: #fff;
  font-family: 'Inter', sans-serif;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: background 0.2s;
}
.cart-btn:hover { background: var(--burgundy-light); }
.cart-badge {
  background: var(--gold);
  color: #fff;
  border-radius: 10px;
  padding: 1px 6px;
  font-size: 10px;
  font-weight: 600;
  min-width: 18px;
  text-align: center;
  display: none;
}
.cart-badge.show { display: inline-block; }

/* ── ADD TO CART BTN ON CARD ── */
.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid var(--card-border);
  gap: 8px;
}
.btn-add-cart {
  flex: 1;
  background: var(--burgundy);
  border: none;
  border-radius: 3px;
  padding: 7px 10px;
  color: #fff;
  font-size: 11px;
  font-family: 'Inter', sans-serif;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  transition: background 0.2s;
  white-space: nowrap;
}
.btn-add-cart:hover { background: var(--burgundy-light); }
.btn-add-cart.in-cart { background: #2d7a3a; }
.btn-add-cart.in-cart:hover { background: #256130; }
.qty-ctrl {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}
.qty-btn {
  width: 22px; height: 22px;
  background: var(--navy-light);
  border: 1px solid var(--card-border);
  border-radius: 2px;
  color: var(--text-secondary);
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: background 0.15s;
}
.qty-btn:hover { background: var(--cream-dark); }
.qty-val {
  font-size: 13px;
  min-width: 20px;
  text-align: center;
  color: var(--text-primary);
  font-weight: 500;
}
.qty-input {
  width: 36px;
  height: 22px;
  text-align: center;
  font-size: 13px;
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  color: var(--text-primary);
  background: var(--navy);
  border: 1px solid var(--card-border);
  border-radius: 2px;
  padding: 0 2px;
  outline: none;
  -moz-appearance: textfield;
}
.qty-input::-webkit-inner-spin-button,
.qty-input::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
.qty-input:focus { border-color: var(--gold-dim); }

/* ── CART DRAWER ── */
.cart-overlay {
  position: fixed;
  inset: 0;
  background: rgba(30,18,8,0.5);
  z-index: 300;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.25s;
  backdrop-filter: blur(2px);
}
.cart-overlay.open { opacity: 1; pointer-events: all; }

.cart-drawer {
  position: fixed;
  top: 0; right: 0;
  width: 420px;
  max-width: 100vw;
  height: 100vh;
  background: #fff;
  border-left: 1px solid var(--card-border);
  z-index: 301;
  display: flex;
  flex-direction: column;
  transform: translateX(100%);
  transition: transform 0.3s cubic-bezier(0.4,0,0.2,1);
  box-shadow: -8px 0 40px rgba(0,0,0,0.12);
}
.cart-overlay.open .cart-drawer { transform: translateX(0); }

.cart-head {
  padding: 20px 24px;
  border-bottom: 1px solid var(--card-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0;
}
.cart-head-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px;
  font-weight: 300;
  color: var(--text-primary);
}
.cart-head-sub { font-size: 11px; color: var(--text-muted); margin-top: 2px; }
.cart-close {
  background: transparent;
  border: 1px solid var(--card-border);
  border-radius: 3px;
  width: 30px; height: 30px;
  cursor: pointer;
  color: var(--text-muted);
  font-size: 16px;
  display: flex; align-items: center; justify-content: center;
}
.cart-close:hover { border-color: var(--burgundy); color: var(--burgundy); }

.cart-meta-bar {
  padding: 12px 24px;
  background: var(--navy);
  border-bottom: 1px solid var(--card-border);
  display: flex;
  gap: 16px;
  flex-shrink: 0;
}
.cart-meta-field { flex: 1; }
.cart-meta-label {
  font-size: 9px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: 4px;
}
.cart-meta-input {
  width: 100%;
  background: #fff;
  border: 1px solid var(--card-border);
  border-radius: 3px;
  padding: 6px 8px;
  font-size: 12px;
  font-family: 'Inter', sans-serif;
  color: var(--text-primary);
  outline: none;
}
.cart-meta-input:focus { border-color: var(--gold-dim); }

.cart-items {
  flex: 1;
  overflow-y: auto;
  padding: 0;
}
.cart-items::-webkit-scrollbar { width: 4px; }
.cart-items::-webkit-scrollbar-thumb { background: var(--card-border); }

.cart-empty {
  padding: 60px 24px;
  text-align: center;
  color: var(--text-muted);
}
.cart-empty-icon { font-size: 40px; margin-bottom: 12px; opacity: 0.3; }
.cart-empty-msg { font-family: 'Cormorant Garamond', serif; font-size: 20px; color: var(--text-secondary); }

.cart-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 14px 24px;
  border-bottom: 1px solid #f0ebe3;
  transition: background 0.15s;
}
.cart-item:hover { background: #faf7f3; }
.cart-item-info { flex: 1; min-width: 0; }
.cart-item-name {
  font-family: 'Cormorant Garamond', serif;
  font-size: 15px;
  color: var(--text-primary);
  line-height: 1.3;
  margin-bottom: 3px;
}
.cart-item-meta { font-size: 11px; color: var(--text-muted); }
.cart-item-price { font-size: 13px; color: var(--gold); font-weight: 500; margin-top: 2px; }

.cart-item-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 6px;
  flex-shrink: 0;
}
.cart-item-total {
  font-family: 'Cormorant Garamond', serif;
  font-size: 16px;
  color: var(--text-primary);
  font-weight: 400;
}
.cart-item-remove {
  background: none;
  border: none;
  color: var(--text-muted);
  font-size: 11px;
  cursor: pointer;
  padding: 0;
  text-decoration: underline;
  letter-spacing: 0.05em;
}
.cart-item-remove:hover { color: var(--burgundy); }

.cart-footer {
  padding: 20px 24px;
  border-top: 1px solid var(--card-border);
  background: var(--navy);
  flex-shrink: 0;
}
.cart-summary {
  margin-bottom: 16px;
}
.cart-summary-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-secondary);
  margin-bottom: 6px;
}
.cart-summary-row.total {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  color: var(--text-primary);
  font-weight: 400;
  padding-top: 10px;
  border-top: 1px solid var(--card-border);
  margin-top: 6px;
}
.cart-summary-row.total span:last-child { color: var(--gold); }

.btn-generate {
  width: 100%;
  background: linear-gradient(135deg, var(--burgundy) 0%, #a0284e 100%);
  border: none;
  border-radius: 4px;
  padding: 14px;
  color: #fff;
  font-family: 'Cormorant Garamond', serif;
  font-size: 18px;
  font-weight: 400;
  letter-spacing: 0.08em;
  cursor: pointer;
  transition: opacity 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}
.btn-generate:hover { opacity: 0.9; }
.btn-generate:disabled { opacity: 0.4; cursor: default; }
.btn-clear-cart {
  width: 100%;
  background: transparent;
  border: 1px solid var(--card-border);
  border-radius: 4px;
  padding: 8px;
  color: var(--text-muted);
  font-size: 11px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  cursor: pointer;
  margin-top: 8px;
  transition: border-color 0.2s, color 0.2s;
}
.btn-clear-cart:hover { border-color: var(--burgundy); color: var(--burgundy); }

/* ── CART QTY IN DRAWER ── */
.drawer-qty {
  display: flex; align-items: center; gap: 5px;
}
.dqty-btn {
  width: 20px; height: 20px;
  background: var(--navy-light);
  border: 1px solid var(--card-border);
  border-radius: 2px;
  font-size: 13px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  color: var(--text-secondary);
  flex-shrink: 0;
}
.dqty-btn:hover { background: var(--cream-dark); }
.dqty-val { font-size: 12px; min-width: 22px; text-align: center; font-weight: 500; }
</style>
</head>
<body>

<header class="header">
  <div class="header-inner">
    <div class="logo">
      <div class="logo-title">Salterra <span class="ornament">✦</span> Cellar</div>
      <div class="logo-sub">Beverage Procurement Database</div>
    </div>
    <div class="search-wrap">
      <span class="search-icon">⌕</span>
      <input type="text" class="search-input" id="searchInput" placeholder="Search products, brands, categories, suppliers…" autocomplete="off">
      <button class="search-clear" id="searchClear" onclick="clearSearch()" title="Clear search">✕</button>
    </div>
    <div class="header-stats">
      <div class="stat-num" id="totalCount">0</div>
      <div class="stat-lbl">Products</div>
    </div>
    <button class="cart-btn" onclick="openCart()">
      🛒 Order Cart
      <span class="cart-badge" id="cartBadge">0</span>
    </button>
  </div>
</header>

<div class="main">
  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="sidebar-title">Filters</div>
    
    <!-- Upload -->
    <div class="upload-section" style="margin-bottom:20px;padding:14px">
      <div class="upload-title">Update Database</div>
      <div class="upload-drop" id="uploadDrop">
        <input type="file" id="fileInput" accept=".xlsx,.xls,.csv,.pdf">
        <div class="upload-drop-text">📂 Drop Excel, CSV, or PDF here<br>or click to upload</div>
      </div>
      <div class="upload-status" id="uploadStatus"></div>
      <div id="dbStatus" style="font-size:10px;color:var(--gold-dim);margin-top:4px;min-height:14px;"></div>
      <button class="btn-reset" id="clearDbBtn" onclick="clearDB()" style="margin-top:8px;border-color:var(--burgundy);color:var(--burgundy);">🗑 Clear Saved Database</button>
    </div>

    <!-- Category -->
    <div class="filter-section">
      <span class="filter-label">Category</span>
      <ul class="cat-list" id="catList"></ul>
    </div>

    <!-- Supplier -->
    <div class="filter-section">
      <span class="filter-label">Supplier</span>
      <select class="filter-select" id="supplierFilter">
        <option value="">All Suppliers</option>
      </select>
    </div>

    <!-- Size -->
    <div class="filter-section">
      <span class="filter-label">Bottle Size</span>
      <select class="filter-select" id="sizeFilter">
        <option value="">All Sizes</option>
      </select>
    </div>

    <!-- Price Range -->
    <div class="filter-section">
      <span class="filter-label">Unit Price Range ($)</span>
      <div class="price-row">
        <input type="number" class="filter-input" id="priceMin" placeholder="Min" min="0">
        <input type="number" class="filter-input" id="priceMax" placeholder="Max" min="0">
      </div>
    </div>

    <!-- Vintage/Age -->
    <div class="filter-section">
      <span class="filter-label">Vintage / Age</span>
      <input type="text" class="filter-input" id="vintageFilter" placeholder="e.g. 2019, 12yr">
    </div>

    <button class="btn-reset" id="resetBtn">↺ Reset All Filters</button>
  </aside>

  <!-- RESULTS -->
  <section class="results-area">
    <div class="results-header">
      <div class="results-count" id="resultsCount">Loading…</div>
      <div class="sort-wrap">
        <span class="sort-label">Sort</span>
        <select class="sort-select" id="sortSelect">
          <option value="name_asc">Name A–Z</option>
          <option value="name_desc">Name Z–A</option>
          <option value="price_asc">Price ↑</option>
          <option value="price_desc">Price ↓</option>
          <option value="cat">Category</option>
        </select>
      </div>
    </div>
    <div class="grid" id="grid"></div>
    <div class="pagination" id="pagination"></div>
  </section>
</div>

<!-- MODAL -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modal">
    <button class="modal-close" id="modalClose">✕</button>
    <div id="modalContent"></div>
  </div>
</div>

<script>
// ── DATA ──
// ── PERSISTENT STORAGE ──
const DB_KEY = 'salterra_db_v1';

function saveDB() {
  try {
    localStorage.setItem(DB_KEY, JSON.stringify(RAW));
    document.getElementById('dbStatus').textContent =
      `💾 Saved ${RAW.length.toLocaleString()} products`;
    setTimeout(() => {
      const el = document.getElementById('dbStatus');
      if (el) el.textContent = '';
    }, 3000);
  } catch(e) {
    // localStorage quota exceeded — notify user
    document.getElementById('dbStatus').textContent =
      '⚠ Storage full — try clearing old data';
  }
}

function clearDB() {
  if (!confirm(`Clear all ${RAW.length.toLocaleString()} saved products? This cannot be undone.`)) return;
  localStorage.removeItem(DB_KEY);
  RAW.length = 0;
  Object.keys(catCounts).forEach(k => delete catCounts[k]);
  document.getElementById('catList').innerHTML = '';
  rebuildSupplierFilter();
  rebuildSizeFilter();
  document.getElementById('dbStatus').textContent = '🗑 Database cleared';
  setTimeout(() => { document.getElementById('dbStatus').textContent = ''; }, 3000);
  page = 1;
  applyFilters();
}

// Load saved data
function loadDB() {
  try {
    const saved = localStorage.getItem(DB_KEY);
    if (saved) {
      const parsed = JSON.parse(saved);
      if (Array.isArray(parsed) && parsed.length > 0) {
        RAW.push(...parsed);
        parsed.forEach(p => { catCounts[p.cat] = (catCounts[p.cat]||0)+1; });
        return true;
      }
    }
  } catch(e) { console.warn('Could not load saved DB:', e); }
  return false;
}

const RAW = [];
const RAW_LOADED = loadDB();

// ── CATEGORIES ──
const CATS = [
  'Wine','Champagne & Sparkling','Sake','Gin','Vodka',
  'Tequila & Mezcal','Rum','Bourbon & American Whiskey',
  'Scotch Whisky','Irish Whiskey','Japanese Whisky','Canadian Whisky',
  'Cognac & Brandy','Armagnac','Grappa','Pisco','Calvados',
  'Liqueurs','Bitters','Beer','Coffee & Tea','Mixers & Soft Drinks',
  'Water','Cigars','Miscellaneous','Other'
];

const CAT_ICONS = {
  'Wine':'🍷','Champagne & Sparkling':'🥂','Sake':'🍶','Gin':'🫙',
  'Vodka':'🫗','Tequila & Mezcal':'🌵','Rum':'🏝','Bourbon & American Whiskey':'🥃',
  'Scotch Whisky':'🏴󠁧󠁢󠁳󠁣󠁴󠁿','Irish Whiskey':'☘️','Japanese Whisky':'🗾',
  'Canadian Whisky':'🍁','Cognac & Brandy':'🍸','Armagnac':'✨',
  'Grappa':'🇮🇹','Pisco':'🫙','Calvados':'🍎','Liqueurs':'🍹',
  'Bitters':'💊','Beer':'🍺','Coffee & Tea':'☕','Mixers & Soft Drinks':'🥤',
  'Water':'💧','Cigars':'🚬','Miscellaneous':'📦','Other':'📦'
};

// ── STATE ──
let filtered = [...RAW];
let page = 1;
const PER_PAGE = 48;
let activeCats = new Set();

// ── CATEGORY COUNT MAP ──
const catCounts = {};

// ── INIT ──
function init() {
  if (RAW_LOADED) {
    buildCatList();
    rebuildSupplierFilter();
    rebuildSizeFilter();
  }
  bindEvents();
  applyFilters();
}

function buildCatList() {
  const ul = document.getElementById('catList');
  // Known categories first (in order)
  const shown = new Set();
  CATS.forEach(c => {
    if (!catCounts[c]) return;
    shown.add(c);
    const li = document.createElement('li');
    li.className = 'cat-item';
    li.dataset.cat = c;
    li.innerHTML = `<span class="cat-check"></span><span>${CAT_ICONS[c]||'📦'} ${c}</span><span class="cat-count">${(catCounts[c]||0).toLocaleString()}</span>`;
    li.addEventListener('click', () => toggleCat(c));
    ul.appendChild(li);
  });
  // Any extra categories found in uploaded data not in CATS list
  Object.keys(catCounts).sort().forEach(c => {
    if (shown.has(c) || !catCounts[c]) return;
    // Add to CATS and CAT_ICONS dynamically
    if (!CATS.includes(c)) CATS.push(c);
    if (!CAT_ICONS[c]) CAT_ICONS[c] = '📦';
    const li = document.createElement('li');
    li.className = 'cat-item';
    li.dataset.cat = c;
    li.innerHTML = `<span class="cat-check"></span><span>📦 ${c}</span><span class="cat-count">${catCounts[c].toLocaleString()}</span>`;
    li.addEventListener('click', () => toggleCat(c));
    ul.appendChild(li);
  });
}

function rebuildSupplierFilter() {
  const sel = document.getElementById('supplierFilter');
  const current = sel.value;
  const suppliers = [...new Set(RAW.map(p => p.sup).filter(Boolean))].sort();
  sel.innerHTML = '<option value="">All Suppliers</option>';
  suppliers.forEach(s => {
    const opt = document.createElement('option');
    opt.value = s; opt.textContent = s;
    sel.appendChild(opt);
  });
  if (suppliers.includes(current)) sel.value = current;
}

function rebuildSizeFilter() {
  const sel = document.getElementById('sizeFilter');
  const current = sel.value;
  // Collect unique non-empty sizes, normalise to uppercase for dedup, keep original
  const sizeMap = {};
  RAW.forEach(p => {
    if (p.sz && p.sz !== 'nan') sizeMap[p.sz.trim()] = true;
  });
  const sizes = Object.keys(sizeMap).sort();
  sel.innerHTML = '<option value="">All Sizes</option>';
  sizes.forEach(s => {
    const opt = document.createElement('option');
    opt.value = s; opt.textContent = s;
    sel.appendChild(opt);
  });
  if (sizes.includes(current)) sel.value = current;
}

function toggleCat(c) {
  if (activeCats.has(c)) activeCats.delete(c); else activeCats.add(c);
  document.querySelectorAll('.cat-item').forEach(el => {
    el.classList.toggle('active', activeCats.has(el.dataset.cat));
  });
  page = 1;
  applyFilters();
}

function bindEvents() {
  document.getElementById('searchInput').addEventListener('input', () => {
    page=1;
    document.getElementById('searchClear').style.display =
      document.getElementById('searchInput').value ? 'block' : 'none';
    applyFilters();
  });
  document.getElementById('supplierFilter').addEventListener('change', () => { page=1; applyFilters(); });
  document.getElementById('sizeFilter').addEventListener('change', () => { page=1; applyFilters(); });
  document.getElementById('priceMin').addEventListener('input', () => { page=1; applyFilters(); });
  document.getElementById('priceMax').addEventListener('input', () => { page=1; applyFilters(); });
  document.getElementById('vintageFilter').addEventListener('input', () => { page=1; applyFilters(); });
  document.getElementById('sortSelect').addEventListener('change', () => renderGrid());
  document.getElementById('resetBtn').addEventListener('click', resetFilters);
  document.getElementById('modalClose').addEventListener('click', closeModal);
  document.getElementById('modalOverlay').addEventListener('click', e => { if(e.target===e.currentTarget) closeModal(); });
  document.addEventListener('keydown', e => { if(e.key==='Escape') closeModal(); });
  
  // Upload
  const drop = document.getElementById('uploadDrop');
  const fileInput = document.getElementById('fileInput');
  drop.addEventListener('click', () => fileInput.click());
  drop.addEventListener('dragover', e => { e.preventDefault(); drop.classList.add('drag'); });
  drop.addEventListener('dragleave', () => drop.classList.remove('drag'));
  drop.addEventListener('drop', e => { e.preventDefault(); drop.classList.remove('drag'); handleUpload(e.dataTransfer.files[0]); });
  fileInput.addEventListener('change', e => handleUpload(e.target.files[0]));
}

function applyFilters() {
  const q = document.getElementById('searchInput').value.toLowerCase().trim();
  const sup = document.getElementById('supplierFilter').value;
  const sz = document.getElementById('sizeFilter').value.toUpperCase();
  const pMin = parseFloat(document.getElementById('priceMin').value) || 0;
  const pMax = parseFloat(document.getElementById('priceMax').value) || Infinity;
  const va = document.getElementById('vintageFilter').value.toLowerCase().trim();

  filtered = RAW.filter(p => {
    if (activeCats.size && !activeCats.has(p.cat)) return false;
    if (sup && p.sup !== sup) return false;
    if (sz && (p.sz||'').toUpperCase() !== sz) return false;
    if (p.px !== null && p.px !== undefined) {
      if (p.px < pMin || p.px > pMax) return false;
    }
    if (va && !(p.va||'').toLowerCase().includes(va)) return false;
    if (q) {
      const haystack = [p.name, p.cat, p.sup, p.rcat, p.va, p.sz, p.notes, p.src].join(' ').toLowerCase();
      const words = q.split(/\s+/);
      if (!words.every(w => haystack.includes(w))) return false;
    }
    return true;
  });

  renderGrid();
}

function sortData(arr) {
  const s = document.getElementById('sortSelect').value;
  const a = [...arr];
  if (s==='name_asc') a.sort((x,y)=>x.name.localeCompare(y.name));
  if (s==='name_desc') a.sort((x,y)=>y.name.localeCompare(x.name));
  if (s==='price_asc') a.sort((x,y)=>(x.px??99999)-(y.px??99999));
  if (s==='price_desc') a.sort((x,y)=>(y.px??-1)-(x.px??-1));
  if (s==='cat') a.sort((x,y)=>x.cat.localeCompare(y.cat)||x.name.localeCompare(y.name));
  return a;
}

function renderGrid() {
  const sorted = sortData(filtered);
  const total = sorted.length;
  const pages = Math.ceil(total/PER_PAGE);
  page = Math.min(page, pages||1);
  
  const slice = sorted.slice((page-1)*PER_PAGE, page*PER_PAGE);
  
  document.getElementById('resultsCount').innerHTML = 
    `<span>${total.toLocaleString()}</span> product${total!==1?'s':''} found`;
  document.getElementById('totalCount').textContent = RAW.length.toLocaleString();
  
  const grid = document.getElementById('grid');
  if (slice.length===0) {
    grid.innerHTML = `<div class="empty" style="grid-column:1/-1">
      <div class="empty-icon">🍾</div>
      <div class="empty-msg">No products found</div>
      <div class="empty-sub">Try broadening your search or resetting filters</div>
    </div>`;
  } else {
    // Store current page products for cart/modal access by id
    slice.forEach(p => { cartGridProducts[p.id] = p; });
    grid.innerHTML = slice.map(p => cardHTML(p)).join('');
    grid.querySelectorAll('.card').forEach((el,i) => {
      el.addEventListener('click', () => openModal(slice[i]));
    });
  }
  
  renderPagination(pages);
}

function cardHTML(p) {
  const price = p.px != null ? `$${p.px.toFixed(2)}` : (p.pc ? `$${p.pc.toFixed(2)} /cs` : '—');
  const priceColor = p.px != null ? '' : 'class="card-price-na"';
  const cheapBadge = p.cheap ? `<span class="badge badge-cheap">✦ Best Price</span>` : '';
  const icon = CAT_ICONS[p.cat] || '📦';
  const va = p.va && p.va!=='nan' ? `<div class="card-row"><span class="card-row-icon">📅</span>${p.va}</div>` : '';
  const sz = p.sz && p.sz!=='nan' ? `<div class="card-row"><span class="card-row-icon">📐</span>${p.sz}</div>` : '';
  const inCart = false; // button always shows Add to Cart; cart state shown in drawer only
  const qty = 1;
  const cartBtn = p.px != null || p.pc != null ? `
    <div class="card-footer">
      <div class="qty-ctrl">
        <button class="qty-btn" onclick="event.stopPropagation();changeCardQty(${p.id},-1)">−</button>
        <input class="qty-input" id="cqty-${p.id}" type="number" min="1" value="${inCart ? cart.get(p.id).qty : 1}"
          onclick="event.stopPropagation();this.select()"
          onfocus="this.select()"
          onkeydown="event.stopPropagation();if(event.key==='Enter'){this.blur();}"
          onblur="setQtyDirect(${p.id},this.value,'card')">
        <button class="qty-btn" onclick="event.stopPropagation();changeCardQty(${p.id},1)">+</button>
      </div>
      <button class="btn-add-cart ${inCart?'in-cart':''}" id="cadd-${p.id}"
        onclick="event.stopPropagation();toggleCart(${p.id})">
        ${inCart ? '✓ In Cart' : '+ Add to Cart'}
      </button>
    </div>` : '';
  return `<div class="card" onclick="openModal(cartGridProducts[${p.id}]||p)">
    <div class="card-top">
      <div class="card-name">${escHtml(p.name)}</div>
      <div class="card-price" ${priceColor}>${price}</div>
    </div>
    <div class="card-badges">
      <span class="badge badge-cat">${icon} ${p.cat}</span>
      ${cheapBadge}
    </div>
    <div class="card-meta">
      <div class="card-row"><span class="card-row-icon">🏛</span><span class="card-supplier">${escHtml(p.sup)}</span></div>
      ${va}${sz}
    </div>
    ${cartBtn}
  </div>`;
}

function renderPagination(pages) {
  const pag = document.getElementById('pagination');
  if (pages<=1) { pag.innerHTML=''; return; }
  
  let html = `<button class="page-btn" onclick="goPage(${page-1})" ${page<=1?'disabled':''}>‹ Prev</button>`;
  
  const range = [];
  for (let i=1;i<=pages;i++) {
    if (i===1||i===pages||Math.abs(i-page)<=2) range.push(i);
    else if (range[range.length-1]!=='…') range.push('…');
  }
  
  range.forEach(r => {
    if (r==='…') html += `<span class="page-info">…</span>`;
    else html += `<button class="page-btn ${r===page?'active':''}" onclick="goPage(${r})">${r}</button>`;
  });
  
  html += `<button class="page-btn" onclick="goPage(${page+1})" ${page>=pages?'disabled':''}>Next ›</button>`;
  pag.innerHTML = html;
}

function goPage(p) {
  page = p;
  renderGrid();
  window.scrollTo({top:0,behavior:'smooth'});
}

function openModal(p) {
  const price = p.px != null ? `<span class="modal-price-main">$${p.px.toFixed(2)}</span>` : 
    (p.pc ? `<span class="modal-price-main">$${p.pc.toFixed(2)}</span><div class="modal-price-note">Per case</div>` : 
    `<span class="modal-price-main" style="color:var(--text-muted)">—</span>`);
  
  const altsHtml = p.alts && p.alts.length ? `
    <div class="modal-divider"></div>
    <div class="alts-section">
      <div class="alts-title">Other Available Suppliers</div>
      ${p.alts.map(a => `
        <div class="alt-row">
          <span class="alt-sup">${escHtml(a.supplier)}</span>
          <span class="alt-price">${a.price_each!=null?'$'+a.price_each.toFixed(2):'—'}</span>
        </div>`).join('')}
    </div>` : '';
  
  const notesHtml = p.notes && p.notes!=='nan' ? `
    <div class="modal-notes">${escHtml(p.notes)}</div>` : '';
  
  const srcHtml = p.src && p.src!=='nan' ? `
    <div class="modal-source">Source: ${escHtml(p.src)}</div>` : '';
  
  const icon = CAT_ICONS[p.cat] || '📦';
  const hasPrice = p.px != null || p.pc != null;
  const inCart = cart.has(p.id);
  const modalCartBtn = hasPrice ? `
    <div class="modal-divider"></div>
    <div style="display:flex;align-items:center;gap:10px;">
      <div class="qty-ctrl">
        <button class="qty-btn" style="width:28px;height:28px;" onclick="changeCardQty(${p.id},-1);document.getElementById('mQty').value=pendingQty(${p.id})">−</button>
        <input class="qty-input" id="mQty" type="number" min="1" value="${inCart?cart.get(p.id).qty:1}"
          style="width:48px;height:28px;font-size:15px;padding:0 6px;"
          onfocus="this.select()"
          onclick="this.select()"
          onkeydown="if(event.key==='Enter') this.blur()"
          onblur="setQtyDirect(${p.id},this.value,'modal')">
        <button class="qty-btn" style="width:28px;height:28px;" onclick="changeCardQty(${p.id},1);document.getElementById('mQty').value=pendingQty(${p.id})">+</button>
      </div>
      <button class="btn-add-cart ${inCart?'in-cart':''}" id="mCartBtn" style="flex:1;padding:10px;"
        onclick="toggleCart(${p.id});updateModalCartBtn(${p.id})">
        ${inCart?'✓ In Cart':'+ Add to Cart'}
      </button>
    </div>` : '';

  document.getElementById('modalContent').innerHTML = `
    <div class="modal-eyebrow">${icon} ${p.cat}</div>
    <div class="modal-name">${escHtml(p.name)}</div>
    <div class="modal-badges">
      <span class="badge badge-cat">${escHtml(p.rcat||p.cat)}</span>
      ${p.cheap?'<span class="badge badge-cheap">✦ Lowest Market Price</span>':''}
    </div>
    <div class="modal-divider"></div>
    <div class="modal-grid">
      <div class="modal-field">
        <div class="modal-field-label">Unit Price</div>
        ${price}
      </div>
      <div class="modal-field">
        <div class="modal-field-label">Supplier</div>
        <div class="modal-field-value">${escHtml(p.sup)}</div>
      </div>
      <div class="modal-field">
        <div class="modal-field-label">Bottle Size</div>
        <div class="modal-field-value">${p.sz&&p.sz!=='nan'?escHtml(p.sz):'—'}</div>
      </div>
      <div class="modal-field">
        <div class="modal-field-label">Vintage / Age</div>
        <div class="modal-field-value">${p.va&&p.va!=='nan'?escHtml(p.va):'—'}</div>
      </div>
      ${p.p6?`<div class="modal-field"><div class="modal-field-label">6-Pack / Wholesale</div><div class="modal-field-value">$${p.p6.toFixed(2)}</div></div>`:''}
      ${p.pc?`<div class="modal-field"><div class="modal-field-label">Case Price (12+)</div><div class="modal-field-value">$${p.pc.toFixed(2)}</div></div>`:''}
      ${p.ino&&p.ino!=='nan'?`<div class="modal-field"><div class="modal-field-label">Item No.</div><div class="modal-field-value" style="font-family:monospace;font-size:12px">${escHtml(p.ino)}</div></div>`:''}
    </div>
    ${notesHtml}
    ${srcHtml}
    ${altsHtml}
    ${modalCartBtn}
  `;
  
  document.getElementById('modalOverlay').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModal() {
  document.getElementById('modalOverlay').classList.remove('open');
  // Only restore scroll if cart drawer is also closed
  if (!document.getElementById('cartOverlay').classList.contains('open')) {
    document.body.style.overflow = '';
  }
}

function clearSearch() {
  const inp = document.getElementById('searchInput');
  inp.value = '';
  document.getElementById('searchClear').style.display = 'none';
  inp.focus();
  page = 1;
  applyFilters();
}

function resetFilters() {
  document.getElementById('searchInput').value = '';
  document.getElementById('supplierFilter').value = '';
  document.getElementById('sizeFilter').value = '';
  document.getElementById('priceMin').value = '';
  document.getElementById('priceMax').value = '';
  document.getElementById('vintageFilter').value = '';
  activeCats.clear();
  document.querySelectorAll('.cat-item').forEach(el => el.classList.remove('active'));
  page = 1;
  applyFilters();
}

// ── SHEETJS LOADER ──
let xlsxReady = false;
(function() {
  const s = document.createElement('script');
  s.src = 'https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js';
  s.onload = () => { xlsxReady = true; };
  document.head.appendChild(s);
})();

// ── PDF.JS LOADER ──
let pdfReady = false;
(function() {
  const s = document.createElement('script');
  s.src = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js';
  s.onload = () => {
    window.pdfjsLib.GlobalWorkerOptions.workerSrc =
      'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js';
    pdfReady = true;
  };
  document.head.appendChild(s);
})();

function safePrice(v) {
  if (v === '' || v === null || v === undefined) return null;
  const n = parseFloat(String(v).replace(/[^0-9.-]/g, ''));
  return isFinite(n) ? n : null;
}

// ── UPLOAD HANDLER ──
async function handleUpload(file) {
  if (!file) return;
  const status = document.getElementById('uploadStatus');

  const isExcel = file.name.match(/\.xlsx?$/i);
  const isCsv   = file.name.match(/\.csv$/i);
  const isPdf   = file.name.match(/\.pdf$/i);

  if (!isExcel && !isCsv && !isPdf) {
    status.textContent = '✗ Please upload an Excel (.xlsx), CSV, or PDF file';
    return;
  }

  if (isPdf) {
    await handlePdfUpload(file, status);
    return;
  }

  // CSV
  if (isCsv) {
    await handleCsvUpload(file, status);
    return;
  }

  // Excel
  if (!xlsxReady) {
    status.textContent = '⏳ Still loading parser, please try again in a moment…';
    return;
  }

  status.textContent = '⏳ Reading file…';

  try {
    const data = await file.arrayBuffer();
    const wb = window.XLSX.read(data, { type: 'array', cellDates: true });

    const supplierSheets = wb.SheetNames.filter(n => n !== 'Supplier Directory');
    if (supplierSheets.length === 0) {
      status.textContent = '✗ No supplier sheets found in this file';
      return;
    }

    status.textContent = `⏳ Processing ${supplierSheets.length} sheet(s)…`;

    // Flexible column finder — returns the column INDEX (not name)
    function findCol(keys, candidates) {
      const norm = s => String(s||'').toLowerCase().replace(/[\s\/\-_]+/g,'');
      const normCands = candidates.map(c => norm(c));
      for (const k of keys) {
        const idx = normCands.indexOf(norm(k));
        if (idx >= 0) return idx;
      }
      return -1;
    }

    function parseSheet(ws, sheetName) {
      const aoa = window.XLSX.utils.sheet_to_json(ws, { header: 1, defval: '' });
      if (!aoa || aoa.length === 0) return [];

      // Find the row that looks like a header
      let headerRowIdx = 0;
      for (let i = 0; i < Math.min(aoa.length, 10); i++) {
        const rowStr = aoa[i].map(c => String(c||'').toLowerCase());
        if (rowStr.some(c => c.includes('description') || c.includes('supplier'))) {
          headerRowIdx = i;
          break;
        }
      }

      const headers = aoa[headerRowIdx].map(c => String(c||'').trim());

      // Map column names to their indices directly
      const COL = {
        supplier:   findCol(['Supplier','supplier','SUPPLIER'], headers),
        category:   findCol(['Product Category','Category','product category','category'], headers),
        itemno:     findCol(['Item No','Item No.','ItemNo','item no','item_no'], headers),
        description:findCol(['Description','description','DESCRIPTION','Product Name','product name'], headers),
        vintage:    findCol(['Vintage/Age','Vintage','Age','vintage/age','vintage','age'], headers),
        size:       findCol(['Size / Pack','Size/Pack','Size','Pack','size / pack','size'], headers),
        priceeach:  findCol(['Price Each','price each','Unit Price','unit price','Price'], headers),
        price6pk:   findCol(['Price 6pk / Wholesale','Price 6pk','Wholesale','price 6pk / wholesale'], headers),
        pricecase:  findCol(['Price Case / Qty 12+','Price Case','Case Price','price case / qty 12+','price case'], headers),
        notes:      findCol(['Notes','notes','NOTES'], headers),
        source:     findCol(['Source','source','SOURCE'], headers),
      };

      // get() now uses the index directly — no second indexOf() needed
      const get = (colIdx) => colIdx >= 0 ? String(row[colIdx] ?? '').trim() : '';

      const results = [];
      for (let i = headerRowIdx + 1; i < aoa.length; i++) {
        const row = aoa[i];

        const name = get(COL.description);
        if (!name || name.toLowerCase() === 'nan' || name === '') continue;

        results.push({
          id: 0,
          name,
          cat: mapCat(get(COL.category)),
          rcat: get(COL.category),
          sup: get(COL.supplier) || sheetName,
          va: get(COL.vintage),
          sz: get(COL.size),
          px: safePrice(get(COL.priceeach)),
          p6: safePrice(get(COL.price6pk)),
          pc: safePrice(get(COL.pricecase)),
          notes: get(COL.notes),
          src: get(COL.source),
          ino: get(COL.itemno),
          alts: [],
          cheap: false,
        });
      }
      return results;
    }

    let newRows = [];
    supplierSheets.forEach(sheet => {
      const ws = wb.Sheets[sheet];
      const rows = parseSheet(ws, sheet);
      rows.forEach(r => { r.id = RAW.length + newRows.length; newRows.push(r); });
    });

    if (!mergeNewRows(newRows, status)) {
      const ws = wb.Sheets[supplierSheets[0]];
      const aoa = window.XLSX.utils.sheet_to_json(ws, { header: 1, defval: '' });
      const found = (aoa[0]||[]).join(', ') || '(empty)';
      status.textContent = `✗ No rows parsed. First row headers found: ${found.substring(0,120)}`;
      return;
    }

    page = 1;
    applyFilters();
  } catch(e) {
    console.error(e);
    status.textContent = '✗ Error: ' + e.message;
  }
}

function normKey(name, sz, sup) {
  const n = (name||'').toLowerCase().replace(/[\s\-_]+/g,' ').trim();
  const s = (sz||'').toUpperCase().trim();
  const sp = (sup||'').toLowerCase().replace(/[\s\-_]+/g,' ').trim();
  return `${n}|${s}|${sp}`;
}

// ── SHARED MERGE HELPER ──
// Dedup key = name + size + supplier.
// Same product, same supplier → update fields and price in place.
// Same product, different supplier → always add as a new separate entry (accumulate).
function mergeNewRows(newRows, status) {
  if (newRows.length === 0) return false;

  const existing = new Map();
  RAW.forEach(p => existing.set(normKey(p.name, p.sz, p.sup), p));

  let added = 0, replaced = 0;
  newRows.forEach(np => {
    const key = normKey(np.name, np.sz, np.sup);
    if (existing.has(key)) {
      // Same product, same supplier — update all fields with latest data
      const ep = existing.get(key);
      ep.name  = np.name  || ep.name;
      ep.cat   = np.cat   || ep.cat;
      ep.rcat  = np.rcat  || ep.rcat;
      ep.va    = np.va    !== '' ? np.va    : ep.va;
      ep.sz    = np.sz    !== '' ? np.sz    : ep.sz;
      ep.notes = np.notes || ep.notes;
      ep.src   = np.src   || ep.src;
      ep.ino   = np.ino   || ep.ino;
      ep.px    = np.px    ?? ep.px;
      ep.p6    = np.p6    ?? ep.p6;
      ep.pc    = np.pc    ?? ep.pc;
      replaced++;
    } else {
      // New product or same product from a different supplier — add it
      np.id = RAW.length;
      RAW.push(np);
      existing.set(key, np);
      added++;
    }
  });

  // After accumulating all entries, rebuild best-price badges:
  // group by name+size, mark cheapest across suppliers
  const priceGroups = {};
  RAW.forEach(p => {
    const k = normKey(p.name, p.sz, ''); // group without supplier
    if (!priceGroups[k]) priceGroups[k] = [];
    priceGroups[k].push(p);
  });
  Object.values(priceGroups).forEach(group => {
    if (group.length < 2) { group.forEach(p => { p.cheap = false; p.alts = []; }); return; }
    const priced = group.filter(p => p.px != null).sort((a,b) => a.px - b.px);
    group.forEach(p => {
      p.cheap = priced.length > 1 && p.px != null && p.px === priced[0].px;
      p.alts = group
        .filter(o => o !== p && o.px != null)
        .map(o => ({ supplier: o.sup, price_each: o.px }));
    });
  });

  CATS.forEach(c => { catCounts[c] = 0; });
  RAW.forEach(p => { catCounts[p.cat] = (catCounts[p.cat]||0)+1; });
  document.getElementById('catList').innerHTML = '';
  buildCatList();
  rebuildSupplierFilter();
  rebuildSizeFilter();

  const parts = [];
  if (added) parts.push(`+${added} new products`);
  if (replaced) parts.push(`${replaced} updated`);
  status.textContent = parts.length ? `✓ ${parts.join(', ')}` : '✓ No changes — already up to date';
  saveDB();
  page = 1; applyFilters();
  return true;
}

// ── CSV HANDLER ──
async function handleCsvUpload(file, status) {
  status.textContent = '⏳ Parsing CSV…';
  try {
    const text = await file.text();
    const lines = text.split(/\r?\n/).filter(l => l.trim());
    if (lines.length < 2) { status.textContent = '✗ CSV appears empty'; return; }

    const headers = lines[0].split(',').map(h => h.replace(/^"|"$/g,'').trim());
    const norm = s => String(s||'').toLowerCase().replace(/[\s\/\-_]+/g,'');
    const findH = (...opts) => {
      for (const o of opts) { const i = headers.findIndex(h => norm(h)===norm(o)); if (i>=0) return i; }
      return -1;
    };
    const iName = findH('Description','Product Name','Name');
    const iCat  = findH('Product Category','Category');
    const iSup  = findH('Supplier');
    const iSz   = findH('Size / Pack','Size');
    const iVa   = findH('Vintage/Age','Vintage','Age');
    const iPx   = findH('Price Each','Unit Price','Price');
    const iP6   = findH('Price 6pk / Wholesale','Price 6pk');
    const iPc   = findH('Price Case / Qty 12+','Price Case');
    const iNotes= findH('Notes');
    const iSrc  = findH('Source');
    const iIno  = findH('Item No','Item No.');

    if (iName < 0) { status.textContent = '✗ CSV missing "Description" column'; return; }

    const get = (row, i) => i >= 0 ? (row[i]||'').replace(/^"|"$/g,'').trim() : '';

    const newRows = [];
    for (let i = 1; i < lines.length; i++) {
      const row = lines[i].split(',');
      const name = get(row, iName);
      if (!name) continue;
      newRows.push({
        id: RAW.length + newRows.length, name,
        cat: mapCat(get(row, iCat)), rcat: get(row, iCat),
        sup: get(row, iSup) || 'Uploaded CSV',
        va: get(row, iVa), sz: get(row, iSz),
        px: safePrice(get(row, iPx)), p6: safePrice(get(row, iP6)), pc: safePrice(get(row, iPc)),
        notes: get(row, iNotes), src: get(row, iSrc), ino: get(row, iIno),
        alts: [], cheap: false,
      });
    }

    if (!mergeNewRows(newRows, status)) status.textContent = '✗ No valid rows found in CSV';
  } catch(e) { status.textContent = '✗ CSV error: ' + e.message; }
}

// ── PDF HANDLER ──
async function handlePdfUpload(file, status) {
  if (!pdfReady) {
    status.textContent = '⏳ PDF parser still loading, please try again in a moment…';
    return;
  }
  status.textContent = '⏳ Reading PDF…';
  try {
    const arrayBuffer = await file.arrayBuffer();
    const pdf = await window.pdfjsLib.getDocument({ data: arrayBuffer }).promise;
    status.textContent = `⏳ Extracting text from ${pdf.numPages} page(s)…`;

    // Extract all text with position info to reconstruct table rows
    const pageBlocks = [];
    for (let p = 1; p <= pdf.numPages; p++) {
      const page = await pdf.getPage(p);
      const content = await page.getTextContent();
      // Group items by Y position (same line = same row)
      const lines = {};
      content.items.forEach(item => {
        const y = Math.round(item.transform[5]);
        if (!lines[y]) lines[y] = [];
        lines[y].push({ x: item.transform[4], text: item.str.trim() });
      });
      // Sort lines top-to-bottom, items left-to-right
      Object.keys(lines).sort((a,b) => b-a).forEach(y => {
        const sorted = lines[y].sort((a,b) => a.x - b.x).map(i => i.text).filter(Boolean);
        if (sorted.length) pageBlocks.push(sorted);
      });
    }

    if (pageBlocks.length === 0) {
      status.textContent = '✗ No text found in PDF — it may be a scanned image. Try Excel or CSV instead.';
      return;
    }

    // Detect header row (contains keywords like "description", "price", "size")
    const headerKeywords = ['description','price','size','category','supplier','item'];
    let headerIdx = -1;
    let colMap = {};

    for (let i = 0; i < Math.min(pageBlocks.length, 30); i++) {
      const rowNorm = pageBlocks[i].map(c => c.toLowerCase());
      const matches = rowNorm.filter(c => headerKeywords.some(k => c.includes(k)));
      if (matches.length >= 2) {
        headerIdx = i;
        // Map column positions
        rowNorm.forEach((col, idx) => {
          if (col.includes('description') || col.includes('product') || col.includes('item name')) colMap.name = idx;
          else if (col.includes('category')) colMap.cat = idx;
          else if (col.includes('supplier')) colMap.sup = idx;
          else if (col.includes('size') || col.includes('pack')) colMap.sz = idx;
          else if (col.includes('vintage') || col.includes('age')) colMap.va = idx;
          else if (col.includes('price each') || col === 'price' || col.includes('unit price')) colMap.px = idx;
          else if (col.includes('wholesale') || col.includes('6pk')) colMap.p6 = idx;
          else if (col.includes('case') || col.includes('12+')) colMap.pc = idx;
          else if (col.includes('notes') || col.includes('remarks')) colMap.notes = idx;
        });
        break;
      }
    }

    const newRows = [];
    const supplierFromFile = file.name.replace(/\.pdf$/i, '').replace(/[-_]+/g, ' ').trim();

    // Infer category from product name when no explicit category column
    function inferCat(name) {
      const n = name.toLowerCase();
      if (/champagne|prosecco|cava|crémant|cremant|sparkling/.test(n)) return 'Champagne & Sparkling';
      if (/whisky|whiskey|bourbon|scotch|rye\b/.test(n)) {
        if (/scotch|highland|lowland|speyside|islay/.test(n)) return 'Scotch Whisky';
        if (/irish/.test(n)) return 'Irish Whiskey';
        if (/japanese|nikka|suntory|hibiki|yamazaki/.test(n)) return 'Japanese Whisky';
        if (/canadian/.test(n)) return 'Canadian Whisky';
        return 'Bourbon & American Whiskey';
      }
      if (/tequila|mezcal/.test(n)) return 'Tequila & Mezcal';
      if (/\brum\b|rhum|ron\b/.test(n)) return 'Rum';
      if (/\bgin\b/.test(n)) return 'Gin';
      if (/vodka/.test(n)) return 'Vodka';
      if (/cognac|armagnac/.test(n)) return n.includes('armagnac') ? 'Armagnac' : 'Cognac & Brandy';
      if (/calvados/.test(n)) return 'Calvados';
      if (/grappa/.test(n)) return 'Grappa';
      if (/pisco/.test(n)) return 'Pisco';
      if (/brandy/.test(n)) return 'Cognac & Brandy';
      if (/sake|sak[eé]/.test(n)) return 'Sake';
      if (/\bbeer\b|lager|ale\b|ipa\b|stout|porter\b|pilsner/.test(n)) return 'Beer';
      if (/\bwine\b|chardonnay|sauvignon|pinot|merlot|cabernet|riesling|malbec|shiraz|syrah|zinfandel|chianti|rioja|bordeaux|burgundy|chablis|sancerre|barolo|brunello|amarone|tempranillo/.test(n)) return 'Wine';
      if (/liqueur|triple sec|cointreau|amaretto|baileys|kahlua|limoncello|sambuca|schnapps/.test(n)) return 'Liqueurs';
      if (/bitters|angostura|peychaud/.test(n)) return 'Bitters';
      if (/vermouth/.test(n)) return 'Wine';
      if (/port\b|sherry|madeira/.test(n)) return 'Wine';
      if (/water|acqua|evian|perrier|san pellegrino|volvic/.test(n)) return 'Water';
      if (/coffee|espresso|tea\b|chai/.test(n)) return 'Coffee & Tea';
      if (/soda|tonic|mixer|juice|cola|ginger beer|ginger ale/.test(n)) return 'Mixers & Soft Drinks';
      if (/cigar|cigarillo|cohiba|montecristo|romeo.{0,10}julieta|davidoff|padron|arturo.{0,10}fuente/.test(n)) return 'Cigars';
      return 'Other';
    }

    if (headerIdx >= 0 && colMap.name !== undefined) {
      // Structured table — use column mapping
      for (let i = headerIdx + 1; i < pageBlocks.length; i++) {
        const row = pageBlocks[i];
        const name = (row[colMap.name] || '').trim();
        if (!name || name.length < 2) continue;
        if (/page \d|^\d+$|^supplier|^product category/i.test(name)) continue;
        const rawCat = colMap.cat !== undefined ? row[colMap.cat] || '' : '';
        const cat = rawCat ? mapCat(rawCat) : inferCat(name);
        newRows.push({
          id: RAW.length + newRows.length,
          name,
          cat,
          rcat: rawCat,
          sup: colMap.sup !== undefined ? row[colMap.sup] || supplierFromFile : supplierFromFile,
          va: colMap.va !== undefined ? row[colMap.va] || '' : '',
          sz: colMap.sz !== undefined ? row[colMap.sz] || '' : '',
          px: safePrice(colMap.px !== undefined ? row[colMap.px] : null),
          p6: safePrice(colMap.p6 !== undefined ? row[colMap.p6] : null),
          pc: safePrice(colMap.pc !== undefined ? row[colMap.pc] : null),
          notes: colMap.notes !== undefined ? row[colMap.notes] || '' : '',
          src: file.name,
          ino: '',
          alts: [], cheap: false,
        });
      }
    } else {
      // Unstructured — heuristic parsing: look for lines with a price-like token
      pageBlocks.forEach(row => {
        if (row.length < 2) return;
        const lastToken = row[row.length - 1];
        const secondLast = row[row.length - 2] || '';
        const price = safePrice(lastToken) || safePrice(secondLast);
        if (price === null || price < 1 || price > 10000) return;

        const nameParts = [];
        for (const tok of row) {
          if (safePrice(tok) !== null) break;
          nameParts.push(tok);
        }
        const name = nameParts.join(' ').trim();
        if (!name || name.length < 3) return;

        const sizeMatch = row.join(' ').match(/\b(\d{2,4}\s*[mM][lL]|\d+\s*[lL])\b/);
        const sz = sizeMatch ? sizeMatch[1] : '';

        newRows.push({
          id: RAW.length + newRows.length,
          name,
          cat: inferCat(name),
          rcat: '',
          sup: supplierFromFile,
          va: '', sz, px: price,
          p6: null, pc: null,
          notes: '', src: file.name, ino: '',
          alts: [], cheap: false,
        });
      });
    }

    if (newRows.length === 0) {
      status.textContent = '✗ Could not parse any products from this PDF. The format may be unsupported — try saving as Excel or CSV.';
      return;
    }

    if (!mergeNewRows(newRows, status)) {
      status.textContent = '✗ No usable products found in PDF';
    }
  } catch(e) {
    console.error(e);
    status.textContent = '✗ PDF error: ' + e.message;
  }
}

const CAT_MAP_JS = {
  // Wine variants
  'wine - french':'Wine','wine - american':'Wine','wine - italian':'Wine',
  'wine - chilean':'Wine','wine - spanish':'Wine','wine - spanish / portuguese':'Wine',
  'wine - new zealand':'Wine','wine - australia':'Wine','wine - australian':'Wine',
  'wine - argentina':'Wine','wine - argentinian':'Wine','wine - german':'Wine',
  'wine - south african':'Wine','wine - new world':'Wine','wine - central europe':'Wine',
  'wine - japanese':'Wine','wine - misc':'Wine','wine - mixed':'Wine',
  'wine - portuguese':'Wine','wine - uruguayan':'Wine','wine - mexican':'Wine',
  'wine - hungarian':'Wine','wine':'Wine','red wine':'Wine','white wine':'Wine',
  'rose':'Wine','rosé':'Wine','rosé wine':'Wine','rose wine':'Wine',
  'sherry':'Wine','port':'Wine','vermouth':'Wine',
  // Champagne
  'champagne & sparkling':'Champagne & Sparkling','champagne and sparkling':'Champagne & Sparkling',
  'sparkling wine':'Champagne & Sparkling','champagne':'Champagne & Sparkling','prosecco':'Champagne & Sparkling','cava':'Champagne & Sparkling',
  // Spirits
  'sake':'Sake',
  'gin':'Gin',
  'vodka':'Vodka',
  'tequila / mezcal':'Tequila & Mezcal','tequila & mezcal':'Tequila & Mezcal',
  'tequila':'Tequila & Mezcal','mezcal':'Tequila & Mezcal',
  'rum':'Rum',
  'whiskey':'Bourbon & American Whiskey','bourbon':'Bourbon & American Whiskey',
  'american whiskey':'Bourbon & American Whiskey','bourbon & american whiskey':'Bourbon & American Whiskey',
  'scotch whisky':'Scotch Whisky','scotch':'Scotch Whisky',
  'irish whiskey':'Irish Whiskey','irish whisky':'Irish Whiskey',
  'japanese whisky':'Japanese Whisky','japanese whiskey':'Japanese Whisky',
  'canadian whisky':'Canadian Whisky','canadian whiskey':'Canadian Whisky',
  'cognac':'Cognac & Brandy','brandy':'Cognac & Brandy','cognac & brandy':'Cognac & Brandy',
  'armagnac':'Armagnac',
  'grappa':'Grappa',
  'pisco':'Pisco',
  'calvados':'Calvados',
  'liqueur':'Liqueurs','liqueurs':'Liqueurs','cordial':'Liqueurs',
  'spirits - mixed':'Liqueurs','spirits mixed':'Liqueurs','spirits':'Liqueurs',
  'alcoholic beverages':'Liqueurs',
  'bitters':'Bitters',
  // Beer
  'beer':'Beer','seltzer':'Beer','hard seltzer':'Beer','cider':'Beer',
  // Non-alc
  'coffee & tea':'Coffee & Tea','coffee and tea':'Coffee & Tea','coffee':'Coffee & Tea','tea':'Coffee & Tea',
  'soda & mixers':'Mixers & Soft Drinks','soda and mixers':'Mixers & Soft Drinks',
  'mixers & soft drinks':'Mixers & Soft Drinks','mixers':'Mixers & Soft Drinks','soft drinks':'Mixers & Soft Drinks','soda':'Mixers & Soft Drinks',
  'water':'Water',
  'miscellaneous':'Miscellaneous','misc':'Miscellaneous',
  'cigarettes & tobacco':'Cigars','cigarettes':'Cigars','tobacco':'Cigars',
  'cigar':'Cigars','cigars':'Cigars','cigarillo':'Cigars','cigarillos':'Cigars',
};

function mapCat(raw) {
  if (!raw) return 'Other';
  const key = String(raw).trim().toLowerCase();
  if (CAT_MAP_JS[key]) return CAT_MAP_JS[key];
  // Fuzzy fallback: check if any known key is contained in the raw string
  for (const [k, v] of Object.entries(CAT_MAP_JS)) {
    if (key.includes(k) || k.includes(key)) return v;
  }
  return 'Other';
}

function escHtml(s) {
  return String(s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

// ── CART ENGINE ──
const cart = new Map(); // id → { product, qty }
const cartGridProducts = {}; // id → product (current page lookup)

function pendingQty(id) {
  return cart.has(id) ? cart.get(id).qty : (cartGridProducts[id]?._pendingQty || 1);
}

function setQtyDirect(id, rawVal, source) {
  const val = Math.max(1, parseInt(rawVal) || 1);
  const p = cartGridProducts[id];
  if (cart.has(id)) {
    cart.get(id).qty = val;
    updateCartBadge();
    if (source !== 'drawer') renderCartDrawer();
  } else if (p) {
    p._pendingQty = val;
  }
  // Sync all qty inputs for this product
  const cardInput = document.getElementById('cqty-' + id);
  if (cardInput && source !== 'card') cardInput.value = val;
  const mQty = document.getElementById('mQty');
  if (mQty && source !== 'modal') mQty.value = val;
}

function changeCardQty(id, delta) {
  const p = cartGridProducts[id];
  if (!p) return;
  if (cart.has(id)) {
    const item = cart.get(id);
    item.qty = Math.max(1, item.qty + delta);
    updateCartBadge();
    renderCartDrawer();
    const cardInput = document.getElementById('cqty-' + id);
    if (cardInput) cardInput.value = item.qty;
  } else {
    p._pendingQty = Math.max(1, (p._pendingQty || 1) + delta);
    const cardInput = document.getElementById('cqty-' + id);
    if (cardInput) cardInput.value = p._pendingQty;
  }
}

function toggleCart(id) {
  const p = cartGridProducts[id];
  if (!p) return;

  const qty = p._pendingQty || 1;
  if (cart.has(id)) {
    // Already in cart — just update qty and flash
    cart.get(id).qty += qty;
  } else {
    cart.set(id, { product: p, qty });
  }

  // Reset qty input back to 1
  p._pendingQty = 1;
  const cardInput = document.getElementById('cqty-' + id);
  if (cardInput) cardInput.value = 1;

  updateCartBadge();
  renderCartDrawer();

  // Flash "✓ Added!" then revert to "+ Add to Cart"
  const btn = document.getElementById('cadd-' + id);
  if (btn) {
    btn.className = 'btn-add-cart in-cart';
    btn.textContent = '✓ Added!';
    clearTimeout(btn._flashTimer);
    btn._flashTimer = setTimeout(() => {
      btn.className = 'btn-add-cart';
      btn.textContent = '+ Add to Cart';
    }, 1200);
  }
}

function updateModalCartBtn(id) {
  const btn = document.getElementById('mCartBtn');
  if (btn) {
    btn.className = 'btn-add-cart in-cart';
    btn.textContent = '✓ Added!';
    clearTimeout(btn._flashTimer);
    btn._flashTimer = setTimeout(() => {
      btn.className = 'btn-add-cart';
      btn.textContent = '+ Add to Cart';
      const mQty = document.getElementById('mQty');
      if (mQty) mQty.value = 1;
    }, 1200);
  }
  updateCartBadge();
}

function updateCartBadge() {
  const total = [...cart.values()].reduce((s, i) => s + i.qty, 0);
  const badge = document.getElementById('cartBadge');
  badge.textContent = total;
  badge.classList.toggle('show', total > 0);
}

function openCart() {
  document.getElementById('cartOverlay').classList.add('open');
  document.body.style.overflow = 'hidden';
  // Auto-set PO number if empty: YYYYMMDD-NNN, incrementing daily
  const poInput = document.getElementById('metaOrder');
  if (!poInput.value) poInput.value = nextPONumber();
  renderCartDrawer();
}

function nextPONumber() {
  const d = new Date();
  const dateKey = `${d.getFullYear()}${String(d.getMonth()+1).padStart(2,'0')}${String(d.getDate()).padStart(2,'0')}`;
  const storageKey = 'salterra_po_' + dateKey;
  let seq = parseInt(sessionStorage.getItem(storageKey) || '0') + 1;
  sessionStorage.setItem(storageKey, seq);
  return `PO-${dateKey}-${String(seq).padStart(3,'0')}`;
}
function closeCart() {
  document.getElementById('cartOverlay').classList.remove('open');
  document.body.style.overflow = '';
}
function handleCartOverlayClick(e) {
  if (e.target === document.getElementById('cartOverlay')) closeCart();
}
function clearCart() {
  if (!cart.size) return;
  if (!confirm('Clear all items from the cart?')) return;
  cart.clear();
  updateCartBadge();
  renderCartDrawer();
  // Reset all card buttons on current page
  document.querySelectorAll('.btn-add-cart').forEach(btn => {
    btn.className = 'btn-add-cart';
    btn.textContent = '+ Add to Cart';
  });
}

function renderCartDrawer() {
  const items = [...cart.values()];
  const container = document.getElementById('cartItems');
  const summary = document.getElementById('cartSummary');
  const genBtn = document.getElementById('generateBtn');
  const headSub = document.getElementById('cartHeadSub');

  const totalQty = items.reduce((s, i) => s + i.qty, 0);
  headSub.textContent = `${totalQty} item${totalQty !== 1 ? 's' : ''}`;

  if (items.length === 0) {
    container.innerHTML = `<div class="cart-empty">
      <div class="cart-empty-icon">🛒</div>
      <div class="cart-empty-msg">Your cart is empty</div>
      <div style="font-size:12px;margin-top:6px;color:var(--text-muted)">Add products using the cart button on each item</div>
    </div>`;
    summary.innerHTML = '';
    genBtn.disabled = true;
    return;
  }

  // Group by supplier
  const bySupplier = {};
  items.forEach(({ product: p, qty }) => {
    const sup = p.sup || 'Unknown';
    if (!bySupplier[sup]) bySupplier[sup] = [];
    bySupplier[sup].push({ p, qty });
  });

  let html = '';
  Object.entries(bySupplier).forEach(([sup, group]) => {
    html += `<div style="padding:10px 24px 4px;background:var(--navy);font-size:9px;letter-spacing:0.2em;text-transform:uppercase;color:var(--text-muted);">${escHtml(sup)}</div>`;
    group.forEach(({ p, qty }) => {
      const unitPrice = p.px ?? p.pc ?? 0;
      const lineTotal = unitPrice * qty;
      html += `<div class="cart-item">
        <div class="cart-item-info">
          <div class="cart-item-name">${escHtml(p.name)}</div>
          <div class="cart-item-meta">${p.sz && p.sz!=='nan' ? p.sz + ' · ' : ''}${escHtml(p.cat)}</div>
          <div class="cart-item-price">$${unitPrice.toFixed(2)} each</div>
        </div>
        <div class="cart-item-right">
          <div class="cart-item-total">$${lineTotal.toFixed(2)}</div>
          <div class="drawer-qty">
            <button class="dqty-btn" onclick="drawerQtyChange(${p.id},-1)">−</button>
            <input class="qty-input" type="number" min="1" value="${qty}"
              onfocus="this.select()"
              onclick="this.select()"
              onkeydown="if(event.key==='Enter') this.blur()"
              onblur="setQtyDirect(${p.id},this.value,'drawer')"
              style="width:40px;height:24px;font-size:12px;padding:0 4px;">
            <button class="dqty-btn" onclick="drawerQtyChange(${p.id},1)">+</button>
          </div>
          <button class="cart-item-remove" onclick="removeFromCart(${p.id})">Remove</button>
        </div>
      </div>`;
    });
  });
  container.innerHTML = html;

  // Summary
  const subtotal = items.reduce((s, { product: p, qty }) => s + (p.px ?? p.pc ?? 0) * qty, 0);
  const itemCount = items.length;
  summary.innerHTML = `
    <div class="cart-summary-row"><span>${itemCount} line item${itemCount!==1?'s':''}</span><span>${totalQty} bottles / units</span></div>
    <div class="cart-summary-row total"><span>Order Total</span><span>$${subtotal.toFixed(2)}</span></div>`;
  const supCount = Object.keys(bySupplier).length;
  genBtn.textContent = supCount > 1
    ? `📄 Generate Invoice PDF (${supCount} suppliers)`
    : '📄 Generate Invoice PDF';
  genBtn.disabled = false;
}

function drawerQtyChange(id, delta) {
  if (!cart.has(id)) return;
  const item = cart.get(id);
  item.qty = Math.max(1, item.qty + delta);
  updateCartBadge();
  renderCartDrawer();
  const cardInput = document.getElementById('cqty-' + id);
  if (cardInput) cardInput.value = item.qty;
}

function removeFromCart(id) {
  cart.delete(id);
  updateCartBadge();
  renderCartDrawer();
  const btn = document.getElementById('cadd-' + id);
  if (btn) { btn.className = 'btn-add-cart'; btn.textContent = '+ Add to Cart'; }
}

// ── PDF INVOICE GENERATOR — one file, one page per supplier + summary ──
function generateInvoicePDF() {
  const items = [...cart.values()];
  if (!items.length) return;

  closeCart();

  const venue       = document.getElementById('metaVenue').value  || 'Salterra Resort & Spa';
  const baseOrder   = document.getElementById('metaOrder').value  || ('PO-' + Date.now());
  const requestedBy = document.getElementById('metaBy').value     || '—';
  const today       = new Date().toLocaleDateString('en-US', { year:'numeric', month:'long', day:'numeric' });

  // Group by supplier
  const bySupplier = {};
  items.forEach(({ product: p, qty }) => {
    const sup = p.sup || 'Unknown';
    if (!bySupplier[sup]) bySupplier[sup] = [];
    bySupplier[sup].push({ p, qty });
  });

  const suppliers  = Object.keys(bySupplier);
  const grandTotal = items.reduce((s, { product: p, qty }) => s + (p.px ?? p.pc ?? 0) * qty, 0);
  const grandQty   = items.reduce((s, i) => s + i.qty, 0);

  // Reset cart
  cart.clear();
  updateCartBadge();
  document.querySelectorAll('.btn-add-cart').forEach(btn => {
    btn.className = 'btn-add-cart';
    btn.textContent = '+ Add to Cart';
  });
  // Clear PO field so next order gets a fresh auto-number
  document.getElementById('metaOrder').value = '';

  // Build one section per supplier (page-break between each)
  const supplierPages = suppliers.map((sup, idx) => {
    const group    = bySupplier[sup];
    const supTotal = group.reduce((s, { p, qty }) => s + (p.px ?? p.pc ?? 0) * qty, 0);
    const supQty   = group.reduce((s, { p, qty }) => s + qty, 0);
    const orderNo  = suppliers.length > 1 ? `${baseOrder}-${String(idx+1).padStart(2,'0')}` : baseOrder;

    const rows = group.map(({ p, qty }, rowIdx) => {
      const up = p.px ?? p.pc ?? 0;
      const supIdx = idx;
      return `<tr data-sup="${supIdx}" data-unit="${up}">
        <td>${escHtml(p.name)}</td>
        <td>${p.sz && p.sz!=='nan' ? escHtml(p.sz) : '—'}</td>
        <td>${escHtml(p.cat)}</td>
        <td>${p.va && p.va!=='nan' ? escHtml(p.va) : '—'}</td>
        <td>${p.ino && p.ino!=='nan' ? escHtml(p.ino) : '—'}</td>
        <td class="num price-col">$${up.toFixed(2)}</td>
        <td class="num center">
          <input class="qty-edit" type="number" min="0" value="${qty}"
            data-sup="${supIdx}" data-unit="${up}"
            onfocus="this.select()"
            oninput="recalc()"
            onkeydown="if(event.key==='Enter')this.blur()">
        </td>
        <td class="num line-total price-col"><strong>$${(up*qty).toFixed(2)}</strong></td>
      </tr>`;
    }).join('');

    return `<div class="page${idx > 0 ? ' page-break' : ''}">
      <div class="inv-header">
        <div>
          <div class="inv-logo">Salterra ✦ Cellar</div>
          <div class="inv-logo-sub">Beverage Procurement</div>
        </div>
        <div class="inv-title">
          <h1>Purchase Order</h1>
          <div class="inv-num">${escHtml(orderNo)}</div>
          ${suppliers.length > 1 ? `<div class="inv-page-of">Page ${idx+1} of ${suppliers.length + 1}</div>` : ''}
        </div>
      </div>
      <div class="inv-to">
        <div class="inv-to-label">Supplier</div>
        <div class="inv-to-name">${escHtml(sup)}</div>
      </div>
      <div class="inv-meta">
        <div><div class="meta-label">Property / Venue</div><div class="meta-value">${escHtml(venue)}</div></div>
        <div><div class="meta-label">Date</div><div class="meta-value">${today}</div></div>
        <div><div class="meta-label">Requested By</div><div class="meta-value">${escHtml(requestedBy)}</div></div>
      </div>
      <table>
        <thead><tr>
          <th>Product</th><th>Size</th><th>Category</th><th>Vintage / Age</th><th>Item No.</th>
          <th class="num price-col">Unit Price</th><th class="num center">Qty</th><th class="num price-col">Total</th>
        </tr></thead>
        <tbody>${rows}</tbody>
      </table>
      <div class="inv-totals">
        <div class="totals-box">
          <div class="totals-row"><span>Line Items</span><span>${group.length}</span></div>
          <div class="totals-row"><span>Total Units</span><span class="sup-units" data-sup="${idx}">—</span></div>
          <div class="totals-row grand"><span>Supplier Total</span><span class="sup-total" data-sup="${idx}">—</span></div>
        </div>
      </div>
      <div class="inv-footer">
        <span>Generated by Salterra Cellar Beverage Database</span>
        <span>${today} · ${escHtml(orderNo)}</span>
      </div>
    </div>`;
  }).join('');

  // Summary page (only when multiple suppliers)
  const summaryPage = suppliers.length > 1 ? `
    <div class="page page-break">
      <div class="inv-header">
        <div>
          <div class="inv-logo">Salterra ✦ Cellar</div>
          <div class="inv-logo-sub">Beverage Procurement</div>
        </div>
        <div class="inv-title">
          <h1>Order Summary</h1>
          <div class="inv-num">${escHtml(baseOrder)}</div>
          <div class="inv-page-of">Page ${suppliers.length + 1} of ${suppliers.length + 1}</div>
        </div>
      </div>
      <div class="inv-meta" style="margin-bottom:24px;">
        <div><div class="meta-label">Property / Venue</div><div class="meta-value">${escHtml(venue)}</div></div>
        <div><div class="meta-label">Date</div><div class="meta-value">${today}</div></div>
        <div><div class="meta-label">Requested By</div><div class="meta-value">${escHtml(requestedBy)}</div></div>
      </div>
      <table>
        <thead><tr>
          <th>Supplier</th><th>PO Reference</th><th class="num">Items</th><th class="num">Units</th><th class="num">Subtotal</th>
        </tr></thead>
        <tbody>
          ${suppliers.map((sup, idx) => {
            const g  = bySupplier[sup];
            const st = g.reduce((s,{p,qty}) => s+(p.px??p.pc??0)*qty, 0);
            const sq = g.reduce((s,{p,qty}) => s+qty, 0);
            const on = `${baseOrder}-${String(idx+1).padStart(2,'0')}`;
            return `<tr>
              <td>${escHtml(sup)}</td>
              <td style="font-family:monospace;font-size:11px;">${escHtml(on)}</td>
              <td class="num">${g.length}</td>
              <td class="num">${sq}</td>
              <td class="num"><strong>$${st.toFixed(2)}</strong></td>
            </tr>`;
          }).join('')}
        </tbody>
      </table>
      <div class="inv-totals" style="margin-top:4px;">
        <div class="totals-box">
          <div class="totals-row"><span>Total Suppliers</span><span>${suppliers.length}</span></div>
          <div class="totals-row"><span>Total Units</span><span id="grandUnits">—</span></div>
          <div class="totals-row grand"><span>Grand Total</span><span id="grandTotal">—</span></div>
        </div>
      </div>
      <div class="inv-footer">
        <span>Generated by Salterra Cellar Beverage Database</span>
        <span>${today} · ${escHtml(baseOrder)}</span>
      </div>
    </div>` : '';

  const invoiceHTML = `<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Purchase Order — ${escHtml(baseOrder)}</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600&family=Inter:wght@300;400;500;600&display=swap');
  *{box-sizing:border-box;margin:0;padding:0;}
  body{font-family:'Inter',sans-serif;font-size:12px;color:#1a1208;background:#fff;}
  .page{max-width:900px;margin:0 auto;padding:48px;}
  .page-break{page-break-before:always;}
  .inv-header{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:26px;padding-bottom:18px;border-bottom:2px solid #7a1f3d;}
  .inv-logo{font-family:'Cormorant Garamond',serif;font-size:26px;font-weight:300;color:#7a1f3d;letter-spacing:0.12em;text-transform:uppercase;}
  .inv-logo-sub{font-size:10px;letter-spacing:0.25em;color:#9a8870;text-transform:uppercase;margin-top:3px;}
  .inv-title{text-align:right;}
  .inv-title h1{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:300;color:#1a1208;}
  .inv-num{font-size:13px;color:#7a1f3d;font-weight:600;margin-top:3px;}
  .inv-page-of{font-size:10px;color:#9a8870;margin-top:2px;}
  .inv-to{background:#f7f3ee;border-left:3px solid #7a1f3d;border-radius:4px;padding:12px 16px;margin-bottom:18px;}
  .inv-to-label{font-size:9px;letter-spacing:0.2em;text-transform:uppercase;color:#9a8870;margin-bottom:4px;}
  .inv-to-name{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:400;color:#1a1208;}
  .inv-meta{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;margin-bottom:20px;padding:12px 16px;border:1px solid #ddd5c8;border-radius:4px;}
  .meta-label{font-size:9px;letter-spacing:0.2em;text-transform:uppercase;color:#9a8870;margin-bottom:3px;}
  .meta-value{font-size:12px;color:#1a1208;font-weight:500;}
  table{width:100%;border-collapse:collapse;margin-bottom:16px;}
  thead tr{background:#f0ebe3;}
  th{padding:7px 9px;text-align:left;font-size:9px;letter-spacing:0.15em;text-transform:uppercase;color:#5a4a35;border-bottom:1px solid #ddd5c8;}
  td{padding:8px 9px;border-bottom:1px solid #f0ebe3;font-size:11px;vertical-align:middle;}
  tr:last-child td{border-bottom:1px solid #ddd5c8;}
  .num{text-align:right;}
  .center{text-align:center;}
  .inv-totals{display:flex;justify-content:flex-end;}
  .totals-box{width:260px;}
  .totals-row{display:flex;justify-content:space-between;padding:5px 0;font-size:12px;color:#5a4a35;border-bottom:1px solid #f0ebe3;}
  .totals-row.grand{font-family:'Cormorant Garamond',serif;font-size:19px;color:#1a1208;border-bottom:none;padding-top:10px;}
  .totals-row.grand span:last-child{color:#7a1f3d;font-weight:600;}
  .inv-footer{margin-top:28px;padding-top:12px;border-top:1px solid #ddd5c8;display:flex;justify-content:space-between;font-size:10px;color:#9a8870;}
  @media print{
    .page{padding:20px;max-width:100%;}
    .page-break{page-break-before:always;}
    tr{page-break-inside:avoid;}
  }
</style>
</head>
<body>
${supplierPages}
${summaryPage}
<script>
  function recalc() {
    // Update each row's line total
    document.querySelectorAll('.qty-edit').forEach(input => {
      const qty = Math.max(0, parseFloat(input.value) || 0);
      const unit = parseFloat(input.dataset.unit) || 0;
      const row = input.closest('tr');
      const lineEl = row.querySelector('.line-total strong');
      if (lineEl) lineEl.textContent = '$' + (unit * qty).toFixed(2);
    });

    // Update per-supplier subtotals
    const supTotals = {}, supUnits = {};
    document.querySelectorAll('.qty-edit').forEach(input => {
      const s = input.dataset.sup;
      const qty = Math.max(0, parseFloat(input.value) || 0);
      const unit = parseFloat(input.dataset.unit) || 0;
      supTotals[s] = (supTotals[s] || 0) + unit * qty;
      supUnits[s]  = (supUnits[s]  || 0) + qty;
    });
    document.querySelectorAll('.sup-total').forEach(el => {
      el.textContent = '$' + (supTotals[el.dataset.sup] || 0).toFixed(2);
    });
    document.querySelectorAll('.sup-units').forEach(el => {
      el.textContent = (supUnits[el.dataset.sup] || 0);
    });

    // Update grand total
    const grand = Object.values(supTotals).reduce((s, v) => s + v, 0);
    const grandU = Object.values(supUnits).reduce((s, v) => s + v, 0);
    const gtEl = document.getElementById('grandTotal');
    const guEl = document.getElementById('grandUnits');
    if (gtEl) gtEl.textContent = '$' + grand.toFixed(2);
    if (guEl) guEl.textContent = grandU;
  }

  window.onload = function() {
    recalc(); // populate on load

    document.getElementById('printBtn').onclick = function() {
      document.body.classList.remove('hide-prices');
      document.querySelectorAll('.btn-bar').forEach(b => b.style.display = 'none');
      window.print();
      document.querySelectorAll('.btn-bar').forEach(b => b.style.display = '');
    };

    document.getElementById('printNoPriceBtn').onclick = function() {
      document.body.classList.add('hide-prices');
      document.querySelectorAll('.btn-bar').forEach(b => b.style.display = 'none');
      window.print();
      document.querySelectorAll('.btn-bar').forEach(b => b.style.display = '');
      document.body.classList.remove('hide-prices');
    };
  };
<\/script>
<style>
  .qty-edit {
    width: 52px;
    text-align: center;
    font-size: 12px;
    font-family: 'Inter', sans-serif;
    font-weight: 600;
    color: #1a1208;
    background: #fff8f0;
    border: 1px solid #c9a84c;
    border-radius: 3px;
    padding: 3px 4px;
    outline: none;
    -moz-appearance: textfield;
  }
  .qty-edit::-webkit-inner-spin-button,
  .qty-edit::-webkit-outer-spin-button { -webkit-appearance: none; }
  .qty-edit:focus { border-color: #7a1f3d; background: #fff3e8; }

  .btn-bar {
    position: fixed;
    bottom: 32px;
    right: 32px;
    display: flex;
    gap: 10px;
    z-index: 999;
  }
  .btn-bar button {
    border: none;
    border-radius: 6px;
    padding: 13px 22px;
    font-family: 'Inter', sans-serif;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.06em;
    cursor: pointer;
    box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  }
  #printBtn { background: #7a1f3d; color: #fff; }
  #printBtn:hover { background: #9a2a52; }
  #printNoPriceBtn { background: #fff; color: #7a1f3d; border: 2px solid #7a1f3d !important; }
  #printNoPriceBtn:hover { background: #f7f0f3; }

  /* Hide price columns when printing no-price version */
  body.hide-prices .price-col { display: none !important; }
  body.hide-prices .inv-totals { display: none !important; }
  body.hide-prices .totals-box { display: none !important; }

  @media print {
    .btn-bar { display: none !important; }
    .qty-edit {
      border: none;
      background: transparent;
      font-size: 11px;
      width: auto;
      padding: 0;
    }
  }
</style>
<div class="btn-bar">
  <button id="printNoPriceBtn">📋 Print Without Price</button>
  <button id="printBtn">🖨 Print / Save as PDF</button>
</div>
</body>
</html>`;

  const win = window.open('', '_blank');
  if (win) { win.document.write(invoiceHTML); win.document.close(); }
}

// ── DEDUP RULE: on upload, same item = replace with updated one ──
// (handled in mergeNewRows — if same key found, always overwrite all fields with new data,
//  only keeping price comparison for best-price logic)

init();
</script>
<!-- CART DRAWER -->
<div class="cart-overlay" id="cartOverlay" onclick="handleCartOverlayClick(event)">
  <div class="cart-drawer" id="cartDrawer">
    <div class="cart-head">
      <div>
        <div class="cart-head-title">Order Cart</div>
        <div class="cart-head-sub" id="cartHeadSub">0 items</div>
      </div>
      <button class="cart-close" onclick="closeCart()">✕</button>
    </div>

    <div class="cart-meta-bar">
      <div class="cart-meta-field">
        <div class="cart-meta-label">Property / Venue</div>
        <input type="text" class="cart-meta-input" id="metaVenue" placeholder="Salterra Resort & Spa">
      </div>
      <div class="cart-meta-field">
        <div class="cart-meta-label">Order / PO Number</div>
        <input type="text" class="cart-meta-input" id="metaOrder" placeholder="PO-2026-001">
      </div>
      <div class="cart-meta-field">
        <div class="cart-meta-label">Requested By</div>
        <input type="text" class="cart-meta-input" id="metaBy" placeholder="Your name">
      </div>
    </div>

    <div class="cart-items" id="cartItems">
      <div class="cart-empty">
        <div class="cart-empty-icon">🛒</div>
        <div class="cart-empty-msg">Your cart is empty</div>
        <div style="font-size:12px;margin-top:6px;color:var(--text-muted)">Add products using the cart button on each item</div>
      </div>
    </div>

    <div class="cart-footer">
      <div class="cart-summary" id="cartSummary"></div>
      <button class="btn-generate" id="generateBtn" onclick="generateInvoicePDF()" disabled>
        📄 Generate Invoice PDF
      </button>
      <button class="btn-clear-cart" onclick="clearCart()">↺ Clear Cart</button>
    </div>
  </div>
</div>


<!-- PWA Install Banner -->
<div id="pwa-banner" class="hidden">
  <span class="pwa-icon">🍷</span>
  <div class="pwa-text">
    <strong>Install Salterra Cellar</strong>
    <span>Add to home screen for app experience</span>
  </div>
  <button class="pwa-install" id="pwa-install-btn">Install</button>
  <button class="pwa-dismiss" onclick="dismissPWA()" title="Dismiss">✕</button>
</div>

<script>
// ── PWA: Inline manifest as blob URL ──
(function() {
  const manifest = {
    name: "Salterra Cellar — Beverage Database",
    short_name: "Salterra Cellar",
    description: "Salterra Resort beverage supplier procurement database",
    start_url: "./",
    display: "standalone",
    orientation: "portrait",
    background_color: "#1a1208",
    theme_color: "#1a1208",
    icons: [
      {
        src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%231a1208'/%3E%3Ccircle cx='96' cy='96' r='80' fill='%23c9a84c'/%3E%3Ctext x='96' y='118' font-size='80' text-anchor='middle' fill='%231a1208'%3E\uD83C\uDF77%3C/text%3E%3C/svg%3E",
        sizes: "192x192",
        type: "image/svg+xml",
        purpose: "any maskable"
      },
      {
        src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='80' fill='%231a1208'/%3E%3Ccircle cx='256' cy='256' r='220' fill='%23c9a84c'/%3E%3Ctext x='256' y='320' font-size='220' text-anchor='middle' fill='%231a1208'%3E\uD83C\uDF77%3C/text%3E%3C/svg%3E",
        sizes: "512x512",
        type: "image/svg+xml",
        purpose: "any maskable"
      }
    ]
  };
  const blob = new Blob([JSON.stringify(manifest)], {type: 'application/json'});
  document.getElementById('pwa-manifest').href = URL.createObjectURL(blob);
})();

// ── PWA: Service Worker (caches fonts/CDN for offline) ──
if ('serviceWorker' in navigator) {
  const swCode = `
const CACHE = 'salterra-v1';
self.addEventListener('install', e => { self.skipWaiting(); });
self.addEventListener('activate', e => { e.waitUntil(clients.claim()); });
self.addEventListener('fetch', e => {
  if (e.request.url.includes('fonts.googleapis') || e.request.url.includes('fonts.gstatic') || e.request.url.includes('cdnjs')) {
    e.respondWith(
      caches.open(CACHE).then(cache =>
        cache.match(e.request).then(cached =>
          cached || fetch(e.request).then(resp => { cache.put(e.request, resp.clone()); return resp; })
        )
      )
    );
  }
});
`;
  const swBlob = new Blob([swCode], {type: 'application/javascript'});
  navigator.serviceWorker.register(URL.createObjectURL(swBlob), {scope: './'}).catch(() => {});
}

// ── PWA: Android install prompt ──
let deferredPrompt = null;
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredPrompt = e;
  if (!window.matchMedia('(display-mode: standalone)').matches) {
    setTimeout(() => { document.getElementById('pwa-banner').classList.remove('hidden'); }, 3000);
  }
});

document.getElementById('pwa-install-btn').addEventListener('click', async () => {
  if (deferredPrompt) {
    deferredPrompt.prompt();
    await deferredPrompt.userChoice;
    deferredPrompt = null;
  }
  document.getElementById('pwa-banner').classList.add('hidden');
});

function dismissPWA() {
  document.getElementById('pwa-banner').classList.add('hidden');
  deferredPrompt = null;
}

// Already installed as standalone — hide banner
if (window.matchMedia('(display-mode: standalone)').matches || window.navigator.standalone) {
  document.getElementById('pwa-banner').classList.add('hidden');
}

// ── iOS Safari: show manual "Add to Home Screen" instructions ──
const isIOS = /iphone|ipad|ipod/i.test(navigator.userAgent) && !window.MSStream;
if (isIOS && !window.navigator.standalone) {
  setTimeout(() => {
    const banner = document.getElementById('pwa-banner');
    banner.querySelector('.pwa-text strong').textContent = 'Install on iPhone / iPad';
    banner.querySelector('.pwa-text span').textContent = 'Tap Share → "Add to Home Screen"';
    const btn = banner.querySelector('.pwa-install');
    btn.textContent = '📤 How?';
    btn.onclick = () => alert('To install on iOS:\n\n1. Tap the Share button (□↑) at the bottom of Safari\n2. Scroll and tap "Add to Home Screen"\n3. Tap "Add" — the app icon appears on your home screen!');
    banner.classList.remove('hidden');
  }, 3000);
}
<\/script>

</body>
</html>
