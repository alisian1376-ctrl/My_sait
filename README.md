<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>طاها جانبی | فروشگاه لوازم جانبی</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box}
html,body{margin:0;padding:0}
:root{
  --purple:#7c3aed; --purple-2:#a855f7; --purple-dark:#5b21b6;
  --blue:#2563eb; --blue-2:#38bdf8;
  --yellow:#facc15; --yellow-2:#f59e0b;
  --ink:#1b1630; --muted:#6b7280; --line:#eceafd;
  --bg:#f6f5ff; --card:#ffffff;
  --r:18px; --r-sm:12px;
  --sh:0 10px 30px rgba(91,33,182,.08);
  --sh-lg:0 20px 50px rgba(91,33,182,.16);
}
body{
  font-family:'Vazirmatn',Tahoma,system-ui,-apple-system,sans-serif;
  background:var(--bg); color:var(--ink); line-height:1.75;
  -webkit-font-smoothing:antialiased;
}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font-family:inherit;font-size:inherit;color:inherit}
img{max-width:100%;display:block}
.container{width:min(1220px,92%);margin-inline:auto}
.hidden{display:none !important}

/* Toast */
.toast{
  position:fixed; bottom:24px; left:50%; transform:translate(-50%,120px);
  background:var(--ink); color:#fff; padding:13px 26px; border-radius:999px;
  font-weight:600; font-size:.92rem; z-index:9999; opacity:0; pointer-events:none;
  transition:.35s cubic-bezier(.2,.9,.3,1.3); box-shadow:0 12px 34px rgba(0,0,0,.25);
  max-width:92vw; text-align:center;
}
.toast.show{transform:translate(-50%,0);opacity:1}
.toast.ok{background:linear-gradient(135deg,#7c3aed,#2563eb)}
.toast.bad{background:linear-gradient(135deg,#dc2626,#f97316)}
.toast.warn{background:linear-gradient(135deg,#f59e0b,#facc15);color:#3b2f00}

/* Header */
.site-header{position:sticky;top:0;z-index:100;background:#fff;box-shadow:0 4px 22px rgba(91,33,182,.07)}
.topbar{background:linear-gradient(90deg,var(--purple-dark),var(--purple),var(--blue));color:#fff;font-size:.78rem;padding:7px 0}
.topbar .container{display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap}
.topbar span{display:inline-flex;align-items:center;gap:6px}
.header-main{display:flex;align-items:center;gap:18px;padding:14px 0}
.logo{display:flex;align-items:center;gap:11px;font-weight:800;font-size:1.3rem;flex-shrink:0;cursor:pointer}
.logo-mark{
  width:46px;height:46px;border-radius:15px;display:grid;place-items:center;
  background:linear-gradient(135deg,var(--purple),var(--blue));
  color:#fff;font-size:1.25rem;box-shadow:0 8px 20px rgba(124,58,237,.4);
  position:relative;overflow:hidden;flex-shrink:0;
}
.logo-mark::after{content:"";position:absolute;width:18px;height:18px;border-radius:50%;
  background:var(--yellow);bottom:-6px;left:-6px;opacity:.95}
.logo-text b{background:linear-gradient(90deg,var(--purple),var(--blue));
  -webkit-background-clip:text;background-clip:text;color:transparent}
.logo-text small{display:block;font-size:.66rem;color:var(--muted);font-weight:500;line-height:1}
.search{flex:1;position:relative;min-width:180px}
.search input{
  width:100%;padding:12px 44px 12px 16px;border-radius:999px;border:2px solid var(--line);
  background:#faf9ff;outline:none;transition:.22s;font-size:.92rem;
}
.search input:focus{border-color:var(--purple);background:#fff;box-shadow:0 0 0 4px rgba(124,58,237,.11)}
.search .ico{position:absolute;right:16px;top:50%;transform:translateY(-50%);opacity:.45;font-size:1rem}
.head-actions{display:flex;align-items:center;gap:10px;flex-shrink:0}
.icon-btn{
  position:relative;width:44px;height:44px;border-radius:13px;border:2px solid var(--line);
  background:#fff;display:grid;place-items:center;cursor:pointer;font-size:1.15rem;transition:.2s;
}
.icon-btn:hover{border-color:var(--purple);background:#f6f2ff;transform:translateY(-2px)}
.icon-btn .count{
  position:absolute;top:-7px;left:-7px;min-width:21px;height:21px;border-radius:999px;
  background:linear-gradient(135deg,var(--yellow),var(--yellow-2));color:#3b2f00;
  font-size:.7rem;font-weight:800;display:grid;place-items:center;padding:0 5px;
  box-shadow:0 3px 10px rgba(245,158,11,.5);
}
.cat-nav{background:#faf9ff;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.cat-nav .container{display:flex;gap:6px;overflow-x:auto;padding:9px 0;scrollbar-width:none}
.cat-nav .container::-webkit-scrollbar{display:none}
.cat-chip{
  padding:8px 16px;border-radius:999px;font-size:.85rem;font-weight:600;white-space:nowrap;
  background:#fff;border:1.5px solid var(--line);cursor:pointer;transition:.2s;
}
.cat-chip:hover{background:linear-gradient(135deg,var(--purple),var(--blue));color:#fff;border-color:transparent}

/* Buttons */
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:8px;
  padding:11px 22px;border-radius:999px;border:none;cursor:pointer;
  font-weight:700;font-size:.9rem;transition:.22s;white-space:nowrap;
}
.btn:disabled{opacity:.45;cursor:not-allowed;transform:none !important;box-shadow:none !important}
.btn-primary{background:linear-gradient(135deg,var(--purple),var(--blue));color:#fff;box-shadow:0 9px 24px rgba(124,58,237,.32)}
.btn-primary:hover:not(:disabled){transform:translateY(-2px);box-shadow:0 14px 32px rgba(124,58,237,.42)}
.btn-yellow{background:linear-gradient(135deg,var(--yellow),var(--yellow-2));color:#3b2f00;box-shadow:0 9px 24px rgba(245,158,11,.35)}
.btn-yellow:hover:not(:disabled){transform:translateY(-2px)}
.btn-outline{background:#fff;border:2px solid var(--line);color:var(--ink)}
.btn-outline:hover{border-color:var(--purple);color:var(--purple);background:#faf8ff}
.btn-ghost{background:rgba(124,58,237,.09);color:var(--purple)}
.btn-ghost:hover{background:rgba(124,58,237,.16)}
.btn-danger{background:linear-gradient(135deg,#ef4444,#f97316);color:#fff}
.btn-sm{padding:8px 15px;font-size:.8rem}
.btn-block{width:100%}

/* Sections */
main{min-height:60vh;padding-bottom:60px}
.section{padding:40px 0}
.section-head{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:24px;flex-wrap:wrap}
.section-head h2{font-size:1.35rem;font-weight:800;margin:0;display:flex;align-items:center;gap:10px}
.section-head h2::before{content:"";width:6px;height:26px;border-radius:99px;
  background:linear-gradient(180deg,var(--purple),var(--yellow))}

/* Hero */
.hero{
  margin-top:22px;border-radius:26px;overflow:hidden;position:relative;
  background:linear-gradient(120deg,#4c1d95,#7c3aed 45%,#2563eb);
  color:#fff;padding:52px 42px;box-shadow:var(--sh-lg);
}
.hero::before,.hero::after{content:"";position:absolute;border-radius:50%;filter:blur(2px)}
.hero::before{width:280px;height:280px;background:rgba(250,204,21,.28);top:-110px;left:-70px}
.hero::after{width:220px;height:220px;background:rgba(56,189,248,.3);bottom:-100px;right:-50px}
.hero-inner{position:relative;z-index:2;max-width:640px}
.hero-badge{
  display:inline-flex;align-items:center;gap:7px;background:rgba(250,204,21,.95);
  color:#3b2f00;padding:6px 16px;border-radius:999px;font-size:.78rem;font-weight:800;margin-bottom:16px;
}
.hero h1{font-size:clamp(1.5rem,4vw,2.4rem);font-weight:800;margin:0 0 14px;line-height:1.45}
.hero p{margin:0 0 26px;opacity:.93;font-size:.98rem;max-width:520px}
.hero-actions{display:flex;gap:12px;flex-wrap:wrap}
.hero-stats{display:flex;gap:28px;margin-top:32px;flex-wrap:wrap}
.hero-stats div b{display:block;font-size:1.4rem;color:var(--yellow)}
.hero-stats div span{font-size:.78rem;opacity:.85}

/* Features */
.features{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px;margin-top:22px}
.feature{
  background:#fff;border-radius:var(--r);padding:18px;display:flex;gap:13px;align-items:center;
  box-shadow:var(--sh);border:1px solid #f2f0ff;transition:.22s;
}
.feature:hover{transform:translateY(-4px);box-shadow:var(--sh-lg)}
.feature .fi{
  width:46px;height:46px;border-radius:14px;display:grid;place-items:center;font-size:1.3rem;flex-shrink:0;
  background:linear-gradient(135deg,rgba(124,58,237,.14),rgba(37,99,235,.14));
}
.feature b{display:block;font-size:.9rem}
.feature span{font-size:.76rem;color:var(--muted)}

/* Categories */
.cat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px}
.cat-card{
  background:#fff;border-radius:var(--r);padding:22px 14px;text-align:center;cursor:pointer;
  box-shadow:var(--sh);border:1.5px solid #f2f0ff;transition:.25s;
}
.cat-card:hover{transform:translateY(-6px);border-color:var(--purple);box-shadow:var(--sh-lg)}
.cat-card .emoji{
  width:60px;height:60px;margin:0 auto 12px;border-radius:20px;display:grid;place-items:center;
  font-size:1.7rem;background:linear-gradient(135deg,rgba(124,58,237,.13),rgba(250,204,21,.18));
}
.cat-card b{font-size:.88rem;display:block}
.cat-card span{font-size:.72rem;color:var(--muted)}

/* Products */
.pgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(215px,1fr));gap:18px}
.pcard{
  background:#fff;border-radius:var(--r);overflow:hidden;box-shadow:var(--sh);
  cursor:pointer;transition:.26s;display:flex;flex-direction:column;border:1px solid #f2f0ff;
}
.pcard:hover{transform:translateY(-7px);box-shadow:var(--sh-lg);border-color:#e3dcff}
.pcard-img{position:relative;aspect-ratio:1/1;background:#f4f2ff;overflow:hidden}
.pcard-img img{width:100%;height:100%;object-fit:cover;transition:.45s}
.pcard:hover .pcard-img img{transform:scale(1.09)}
.badge{
  position:absolute;top:10px;padding:4px 11px;border-radius:999px;font-size:.68rem;
  font-weight:800;box-shadow:0 4px 12px rgba(0,0,0,.15);z-index:2;
}
.badge-off{right:10px;background:linear-gradient(135deg,#ef4444,#f97316);color:#fff}
.badge-out{left:10px;background:#4b5563;color:#fff}
.badge-feat{left:10px;background:linear-gradient(135deg,var(--yellow),var(--yellow-2));color:#3b2f00}
.wish-btn{
  position:absolute;bottom:10px;left:10px;width:36px;height:36px;border-radius:50%;border:none;
  background:rgba(255,255,255,.94);cursor:pointer;font-size:1rem;display:grid;place-items:center;
  box-shadow:0 4px 12px rgba(0,0,0,.14);transition:.2s;z-index:2;
}
.wish-btn:hover{transform:scale(1.14)}
.pcard-body{padding:14px;display:flex;flex-direction:column;gap:8px;flex:1}
.pcard-cat{font-size:.7rem;color:var(--purple);font-weight:700;background:rgba(124,58,237,.09);
  padding:2px 9px;border-radius:99px;align-self:flex-start}
.pcard-title{
  font-size:.88rem;font-weight:700;margin:0;line-height:1.6;
  display:-webkit-box;-webkit-line-clamp:2;line-clamp:2;
  -webkit-box-orient:vertical;overflow:hidden;min-height:2.8em;
}
.pcard-stock{font-size:.72rem;font-weight:600;color:#059669}
.pcard-stock.out{color:#dc2626}
.pcard-stock.low{color:#d97706}
.pcard-price{display:flex;flex-direction:column;gap:2px;margin-top:auto}
.pcard-price .old{font-size:.72rem;color:#9ca3af;text-decoration:line-through}
.pcard-price .now{font-size:1rem;font-weight:800;color:var(--purple-dark)}

/* Shop Layout */
.shop-layout{display:grid;grid-template-columns:262px 1fr;gap:22px;align-items:start}
.filters{
  background:#fff;border-radius:var(--r);padding:20px;box-shadow:var(--sh);
  border:1px solid #f2f0ff;position:sticky;top:150px;
}
.filters h3{font-size:.95rem;margin:0 0 16px;display:flex;align-items:center;gap:8px}
.f-group{margin-bottom:16px}
.f-group label{display:block;font-size:.78rem;font-weight:700;color:var(--muted);margin-bottom:7px}
.f-group input[type=text],.f-group input[type=number],.f-group select{
  width:100%;padding:10px 13px;border-radius:11px;border:1.5px solid var(--line);
  background:#faf9ff;outline:none;transition:.2s;font-size:.85rem;
}
.f-group input:focus,.f-group select:focus{border-color:var(--purple);background:#fff}
.f-check{display:flex;align-items:center;gap:9px;font-size:.83rem;cursor:pointer;font-weight:600}
.f-check input{width:17px;height:17px;accent-color:var(--purple);cursor:pointer}
.shop-topbar{
  display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap;
  background:#fff;padding:14px 20px;border-radius:var(--r);box-shadow:var(--sh);margin-bottom:18px;
  border:1px solid #f2f0ff;
}
.shop-topbar .cnt{font-size:.85rem;color:var(--muted)}
.shop-topbar .cnt b{color:var(--purple)}

/* Product Detail */
.breadcrumb{font-size:.8rem;color:var(--muted);padding:16px 0;display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.breadcrumb a:hover{color:var(--purple)}
.pd{display:grid;grid-template-columns:1fr 1fr;gap:30px;background:#fff;border-radius:24px;
  padding:26px;box-shadow:var(--sh);border:1px solid #f2f0ff}
.pd-gallery{display:flex;flex-direction:column;gap:12px}
.pd-main{
  border-radius:20px;overflow:hidden;background:#f4f2ff;aspect-ratio:1/1;
  display:grid;place-items:center;border:1px solid #ebe6ff;
}
.pd-main img{width:100%;height:100%;object-fit:cover}
.pd-thumbs{display:flex;gap:10px;flex-wrap:wrap}
.pd-thumb{
  width:74px;height:74px;border-radius:14px;overflow:hidden;cursor:pointer;
  border:2.5px solid transparent;transition:.2s;background:#f4f2ff;flex-shrink:0;
}
.pd-thumb img{width:100%;height:100%;object-fit:cover}
.pd-thumb.active{border-color:var(--purple);box-shadow:0 0 0 4px rgba(124,58,237,.15)}
.pd-info h1{font-size:1.4rem;margin:0 0 10px;line-height:1.6}
.pd-brand{font-size:.8rem;color:var(--muted);margin-bottom:14px}
.pd-rating{display:flex;align-items:center;gap:8px;font-size:.85rem;margin-bottom:16px;color:#f59e0b;font-weight:700}
.pd-price-box{
  background:linear-gradient(135deg,rgba(124,58,237,.07),rgba(250,204,21,.1));
  border-radius:18px;padding:18px;margin-bottom:18px;border:1.5px dashed #ddd3ff;
}
.pd-price-box .now{font-size:1.6rem;font-weight:800;color:var(--purple-dark)}
.pd-price-box .old{font-size:.9rem;color:#9ca3af;text-decoration:line-through;margin-inline-start:12px}
.pd-price-box .save{display:inline-block;margin-top:8px;background:linear-gradient(135deg,#ef4444,#f97316);
  color:#fff;font-size:.72rem;padding:4px 12px;border-radius:99px;font-weight:800}
.stock-pill{
  display:inline-flex;align-items:center;gap:8px;padding:9px 17px;border-radius:999px;
  font-size:.85rem;font-weight:700;margin-bottom:18px;
}
.stock-pill.in{background:rgba(16,185,129,.13);color:#047857}
.stock-pill.out{background:rgba(239,68,68,.12);color:#b91c1c}
.stock-pill.low{background:rgba(245,158,11,.15);color:#b45309}
.qty-row{display:flex;align-items:center;gap:14px;margin-bottom:18px;flex-wrap:wrap}
.qty-box{display:flex;align-items:center;background:#faf9ff;border:2px solid var(--line);border-radius:999px;overflow:hidden}
.qty-box button{
  width:40px;height:42px;border:none;background:transparent;cursor:pointer;font-size:1.15rem;
  font-weight:800;color:var(--purple);transition:.15s;
}
.qty-box button:hover{background:rgba(124,58,237,.1)}
.qty-box input{
  width:52px;text-align:center;border:none;background:transparent;outline:none;
  font-weight:800;font-size:.98rem;
}
.pd-actions{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:22px}
.pd-meta{display:flex;gap:18px;flex-wrap:wrap;font-size:.8rem;color:var(--muted);
  border-top:1px solid var(--line);padding-top:16px}
.specs-table{width:100%;border-collapse:collapse;font-size:.86rem;margin-top:14px}
.specs-table tr:nth-child(odd){background:#faf9ff}
.specs-table td{padding:12px 16px;border-bottom:1px solid var(--line)}
.specs-table td:first-child{font-weight:700;color:var(--muted);width:38%}
.desc-box{background:#fff;border-radius:var(--r);padding:24px;box-shadow:var(--sh);
  border:1px solid #f2f0ff;margin-top:22px;line-height:2;font-size:.9rem}

/* Cart */
.cart-layout{display:grid;grid-template-columns:1fr 340px;gap:22px;align-items:start;margin-top:22px}
.cart-list{background:#fff;border-radius:var(--r);box-shadow:var(--sh);overflow:hidden;border:1px solid #f2f0ff}
.cart-item{display:flex;gap:16px;padding:18px;border-bottom:1px solid var(--line);align-items:center}
.cart-item:last-child{border-bottom:none}
.cart-item img{width:82px;height:82px;border-radius:14px;object-fit:cover;background:#f4f2ff;flex-shrink:0}
.cart-item .ci-info{flex:1;min-width:0}
.cart-item .ci-info h4{margin:0 0 6px;font-size:.92rem}
.cart-item .ci-info .ci-price{font-size:.85rem;color:var(--purple-dark);font-weight:800}
.summary{background:#fff;border-radius:var(--r);padding:22px;box-shadow:var(--sh);
  border:1px solid #f2f0ff;position:sticky;top:150px}
.summary h3{margin:0 0 18px;font-size:1rem}
.sum-row{display:flex;justify-content:space-between;font-size:.88rem;padding:9px 0;color:var(--muted)}
.sum-row.total{
  border-top:2px dashed var(--line);margin-top:10px;padding-top:16px;
  font-size:1.05rem;font-weight:800;color:var(--ink);
}
.sum-row.total span:last-child{color:var(--purple-dark)}
.coupon-row{display:flex;gap:8px;margin:14px 0}
.coupon-row input{flex:1;padding:11px 14px;border-radius:12px;border:1.5px solid var(--line);
  background:#faf9ff;outline:none;font-size:.85rem}
.coupon-row input:focus{border-color:var(--purple);background:#fff}

/* Forms */
.form-card{background:#fff;border-radius:var(--r);padding:26px;box-shadow:var(--sh);
  border:1px solid #f2f0ff}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{display:flex;flex-direction:column;gap:7px}
.field.full{grid-column:1/-1}
.field label{font-size:.82rem;font-weight:700;color:var(--muted)}
.field input,.field select,.field textarea{
  padding:12px 15px;border-radius:12px;border:1.5px solid var(--line);
  background:#faf9ff;outline:none;transition:.2s;font-size:.88rem;width:100%;
}
.field input:focus,.field select:focus,.field textarea:focus{
  border-color:var(--purple);background:#fff;box-shadow:0 0 0 4px rgba(124,58,237,.09)
}
.field textarea{resize:vertical;min-height:100px;line-height:1.9}

/* Empty */
.empty{
  text-align:center;padding:70px 20px;background:#fff;border-radius:var(--r);
  box-shadow:var(--sh);border:1px solid #f2f0ff;
}
.empty .emo{font-size:3.4rem;margin-bottom:14px}
.empty h3{margin:0 0 8px;font-size:1.05rem}
.empty p{color:var(--muted);font-size:.86rem;margin:0 0 20px}

/* Footer */
.site-footer{background:linear-gradient(135deg,#2e1065,#4c1d95 55%,#1e3a8a);color:#fff;
  padding:48px 0 0;margin-top:40px}
.footer-grid{display:grid;grid-template-columns:1.6fr 1fr 1fr 1.2fr;gap:32px;padding-bottom:34px}
.site-footer h4{font-size:.95rem;margin:0 0 16px;color:var(--yellow)}
.site-footer p,.site-footer a{font-size:.83rem;opacity:.85;line-height:2.1}
.site-footer a:hover{opacity:1;color:var(--yellow)}
.footer-links{display:flex;flex-direction:column}
.footer-bottom{border-top:1px solid rgba(255,255,255,.14);padding:18px 0;
  font-size:.78rem;opacity:.75;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}

/* Admin Login */
.admin-login{min-height:100vh;display:grid;place-items:center;padding:30px;
  background:linear-gradient(135deg,#4c1d95,#7c3aed 50%,#2563eb)}
.admin-login-card{background:#fff;border-radius:26px;padding:38px;width:min(420px,100%);
  box-shadow:0 30px 70px rgba(0,0,0,.3);text-align:center}
.admin-login-card .lock{width:72px;height:72px;border-radius:22px;margin:0 auto 18px;
  display:grid;place-items:center;font-size:2rem;
  background:linear-gradient(135deg,var(--purple),var(--blue));color:#fff}
.admin-login-card h2{margin:0 0 8px;font-size:1.2rem}
.admin-login-card p{color:var(--muted);font-size:.83rem;margin:0 0 24px}
.admin-login-card input{width:100%;padding:14px 18px;border-radius:14px;border:2px solid var(--line);
  background:#faf9ff;outline:none;text-align:center;font-size:1rem;letter-spacing:2px}
.admin-login-card input:focus{border-color:var(--purple);background:#fff}
.admin-hint{margin-top:16px;font-size:.75rem;color:var(--muted)}

/* Admin Shell */
.admin-shell{display:grid;grid-template-columns:246px 1fr;min-height:100vh;background:var(--bg)}
.admin-side{
  background:linear-gradient(180deg,#4c1d95,#5b21b6 60%,#1e3a8a);color:#fff;padding:22px 16px;
  display:flex;flex-direction:column;gap:6px;position:sticky;top:0;height:100vh;overflow-y:auto;
}
.admin-side .brand{display:flex;align-items:center;gap:10px;padding:8px 10px 22px;font-weight:800;font-size:1.05rem}
.admin-side .brand .m{width:38px;height:38px;border-radius:12px;display:grid;place-items:center;
  background:linear-gradient(135deg,var(--yellow),var(--yellow-2));color:#3b2f00;font-size:1.1rem}
.admin-nav{
  display:flex;align-items:center;gap:11px;padding:12px 15px;border-radius:13px;
  cursor:pointer;font-size:.86rem;font-weight:600;transition:.2s;background:transparent;border:none;
  color:#fff;text-align:right;width:100%;
}
.admin-nav:hover{background:rgba(255,255,255,.12)}
.admin-nav.active{background:linear-gradient(135deg,var(--yellow),var(--yellow-2));color:#3b2f00;
  box-shadow:0 8px 20px rgba(245,158,11,.35)}
.admin-side .spacer{flex:1}
.admin-main{padding:26px 30px;overflow-x:auto}
.admin-head{display:flex;justify-content:space-between;align-items:center;gap:16px;
  margin-bottom:24px;flex-wrap:wrap}
.admin-head h1{margin:0;font-size:1.35rem;font-weight:800}
.admin-head p{margin:2px 0 0;font-size:.82rem;color:var(--muted)}

.stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;margin-bottom:26px}
.stat{background:#fff;border-radius:var(--r);padding:20px;box-shadow:var(--sh);
  border:1px solid #f2f0ff;display:flex;gap:14px;align-items:center;transition:.22s}
.stat:hover{transform:translateY(-4px);box-shadow:var(--sh-lg)}
.stat .si{width:52px;height:52px;border-radius:16px;display:grid;place-items:center;font-size:1.5rem;flex-shrink:0}
.stat .si.p{background:linear-gradient(135deg,rgba(124,58,237,.16),rgba(168,85,247,.16))}
.stat .si.b{background:linear-gradient(135deg,rgba(37,99,235,.16),rgba(56,189,248,.16))}
.stat .si.y{background:linear-gradient(135deg,rgba(250,204,21,.22),rgba(245,158,11,.22))}
.stat .si.g{background:linear-gradient(135deg,rgba(16,185,129,.16),rgba(52,211,153,.16))}
.stat b{display:block;font-size:1.4rem;line-height:1.3}
.stat span{font-size:.78rem;color:var(--muted)}

.panel{background:#fff;border-radius:var(--r);box-shadow:var(--sh);border:1px solid #f2f0ff;overflow:hidden}
.panel-head{padding:18px 22px;border-bottom:1px solid var(--line);display:flex;
  justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap}
.panel-head h3{margin:0;font-size:1rem}
.panel-body{padding:22px}
.table-wrap{overflow-x:auto}
table.data{width:100%;border-collapse:collapse;font-size:.85rem;min-width:620px}
table.data th{
  text-align:right;padding:13px 16px;background:#faf9ff;font-weight:700;
  color:var(--muted);font-size:.78rem;border-bottom:1px solid var(--line);white-space:nowrap;
}
table.data td{padding:13px 16px;border-bottom:1px solid var(--line);vertical-align:middle}
table.data tr:last-child td{border-bottom:none}
table.data tr:hover td{background:#fbfaff}
table.data img{width:52px;height:52px;border-radius:11px;object-fit:cover;background:#f4f2ff}
.row-actions{display:flex;gap:7px;flex-wrap:wrap}
.mini-btn{
  width:34px;height:34px;border-radius:10px;border:1.5px solid var(--line);background:#fff;
  cursor:pointer;display:grid;place-items:center;font-size:.9rem;transition:.18s;
}
.mini-btn:hover{border-color:var(--purple);background:#f6f2ff;transform:translateY(-2px)}
.mini-btn.danger:hover{border-color:#ef4444;background:#fef2f2}
.tag{padding:4px 11px;border-radius:99px;font-size:.7rem;font-weight:800;display:inline-block}
.tag.warn{background:rgba(245,158,11,.16);color:#b45309}
.tag.info{background:rgba(37,99,235,.14);color:#1d4ed8}
.tag.blue{background:rgba(56,189,248,.18);color:#0369a1}
.tag.ok{background:rgba(16,185,129,.14);color:#047857}
.tag.bad{background:rgba(239,68,68,.13);color:#b91c1c}

/* Image Upload & Preview */
.img-preview{display:flex;gap:12px;flex-wrap:wrap;margin-top:14px}
.img-thumb{position:relative;width:96px;height:96px;border-radius:14px;overflow:hidden;
  border:2px solid var(--line);background:#f4f2ff}
.img-thumb img{width:100%;height:100%;object-fit:cover}
.img-thumb .rm{
  position:absolute;top:4px;left:4px;width:24px;height:24px;border-radius:50%;border:none;
  background:rgba(239,68,68,.94);color:#fff;cursor:pointer;font-size:.8rem;display:grid;
  place-items:center;line-height:1;z-index:3;
}
.img-thumb .main-tag{
  position:absolute;bottom:0;right:0;left:0;background:rgba(124,58,237,.9);color:#fff;
  font-size:.6rem;text-align:center;padding:2px;z-index:2;
}
.upload-box{
  position:relative; overflow:hidden;
  border:2.5px dashed #d8cffb; border-radius:16px; padding:26px; text-align:center;
  background:#faf9ff; cursor:pointer; transition:.2s;
}
.upload-box:hover,.upload-box.dragover{border-color:var(--purple);background:#f6f2ff}
.upload-box .file-overlay{
  position:absolute; inset:0; width:100%; height:100%;
  opacity:0; cursor:pointer; z-index:10; display:block;
}
.upload-box .ub-ico{font-size:2rem;margin-bottom:8px}
.upload-box b{display:block;font-size:.88rem;margin-bottom:4px}
.upload-box span{font-size:.76rem;color:var(--muted)}

.preset-grid{
  display:grid;grid-template-columns:repeat(auto-fill,minmax(72px,1fr));gap:10px;margin-top:10px;
}
.preset-item{
  border-radius:12px;overflow:hidden;border:2px solid var(--line);cursor:pointer;
  aspect-ratio:1/1;background:#f4f2ff;transition:.18s;
}
.preset-item:hover{border-color:var(--purple);transform:scale(1.05)}
.preset-item img{width:100%;height:100%;object-fit:cover}

.spec-row{display:grid;grid-template-columns:1fr 1fr auto;gap:10px;margin-bottom:10px}
.spec-row input{padding:11px 14px;border-radius:11px;border:1.5px solid var(--line);
  background:#faf9ff;outline:none;font-size:.85rem;width:100%}
.spec-row input:focus{border-color:var(--purple);background:#fff}

/* Success */
.success-card{
  background:#fff;border-radius:26px;padding:44px 30px;text-align:center;
  box-shadow:var(--sh);max-width:600px;margin:40px auto;border:1px solid #f2f0ff;
}
.success-card .check{
  width:88px;height:88px;border-radius:50%;margin:0 auto 22px;display:grid;place-items:center;
  font-size:2.6rem;background:linear-gradient(135deg,#10b981,#34d399);color:#fff;
  box-shadow:0 16px 40px rgba(16,185,129,.35);
}
.success-card h2{margin:0 0 10px}
.success-card .code{
  display:inline-block;background:linear-gradient(135deg,var(--purple),var(--blue));color:#fff;
  padding:9px 22px;border-radius:99px;font-weight:800;letter-spacing:1px;margin:10px 0 18px;
}
.success-card p{color:var(--muted);font-size:.88rem}

/* Responsive */
@media (max-width:960px){
  .shop-layout{grid-template-columns:1fr}
  .filters{position:static}
  .cart-layout{grid-template-columns:1fr}
  .summary{position:static}
  .pd{grid-template-columns:1fr}
  .footer-grid{grid-template-columns:1fr 1fr;gap:24px}
  .admin-shell{grid-template-columns:1fr}
  .admin-side{position:static;height:auto;flex-direction:row;overflow-x:auto;padding:12px}
  .admin-side .brand,.admin-side .spacer{display:none}
  .admin-nav{white-space:nowrap;width:auto}
  .admin-main{padding:18px}
}
@media (max-width:720px){
  .header-main{flex-wrap:wrap;gap:12px}
  .search{order:3;width:100%;flex-basis:100%}
  .hero{padding:34px 22px}
  .form-grid{grid-template-columns:1fr}
  .pd{padding:16px}
  .pgrid{grid-template-columns:repeat(auto-fill,minmax(158px,1fr));gap:12px}
  .pcard-body{padding:11px}
  .footer-grid{grid-template-columns:1fr}
  .spec-row{grid-template-columns:1fr}
  .cart-item{flex-wrap:wrap}
}
</style>
</head>
<body>
<div id="app"></div>
<div id="toast" class="toast"></div>

<script>
// @ts-nocheck
(function () {
  'use strict';

  /* ==================== Utilities ==================== */
  const $ = (s, r = document) => r.querySelector(s);
  const fa = n => Number(n || 0).toLocaleString('fa-IR');
  const money = n => fa(n) + ' تومان';
  const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g, c => (
    { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]
  ));

  function toast(msg, type = 'ok') {
    const el = $('#toast');
    if (!el) return;
    el.textContent = msg;
    el.className = 'toast show ' + type;
    clearTimeout(toast._t);
    toast._t = setTimeout(() => { el.className = 'toast'; }, 2800);
  }

  function utf8ToBase64(str) {
    try {
      if (typeof TextEncoder !== 'undefined') {
        const bytes = new TextEncoder().encode(str);
        let binary = '';
        for (let i = 0; i < bytes.length; i++) binary += String.fromCharCode(bytes[i]);
        return btoa(binary);
      }
    } catch (e) {}
    try {
      return btoa(unescape(encodeURIComponent(str)));
    } catch (e) {
      return '';
    }
  }

  /**
   * تولید تصویر SVG به صورت Base64 سازگار با تمام مرورگرها و وب‌ویوها
   */
  function ph(label, c1, c2) {
    const safe = String(label || 'محصول').replace(/[<>&"']/g, '');
    const svg =
      '<svg xmlns="http://www.w3.org/2000/svg" width="600" height="600" viewBox="0 0 600 600">' +
      '<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1">' +
      '<stop offset="0" stop-color="' + c1 + '"/><stop offset="1" stop-color="' + c2 + '"/>' +
      '</linearGradient></defs>' +
      '<rect width="600" height="600" fill="url(#g)"/>' +
      '<circle cx="500" cy="110" r="90" fill="rgba(255,255,255,.13)"/>' +
      '<circle cx="90" cy="500" r="70" fill="rgba(255,255,255,.1)"/>' +
      '<text x="300" y="325" font-family="Tahoma,Arial,sans-serif" font-size="36" font-weight="bold" fill="#ffffff" text-anchor="middle">' + safe + '</text>' +
      '</svg>';
    const b64 = utf8ToBase64(svg);
    return b64
      ? 'data:image/svg+xml;base64,' + b64
      : 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
  }

  const FALLBACK_IMG = ph('طاها جانبی', '#7c3aed', '#2563eb');

  function resolveImg(src) {
    if (!src || typeof src !== 'string') return FALLBACK_IMG;
    const s = src.trim();
    if (!s || s === 'data:,' ) return FALLBACK_IMG;
    return s;
  }

  function imgHtml(src, alt, extra) {
    const finalSrc = resolveImg(src);
    return '<img src="' + esc(finalSrc) + '" alt="' + esc(alt || '') + '" ' +
      (extra || '') +
      ' onerror="this.onerror=null;this.src=\'' + FALLBACK_IMG + '\';">';
  }

  /* ==================== Constants ==================== */
  const LS_DB = 'tj_db_v3';
  const LS_CART = 'tj_cart_v3';
  const LS_WISH = 'tj_wish_v3';
  const LS_AUTH = 'tj_auth_v1';

  const PALETTES = [
    ['#7c3aed', '#2563eb'],
    ['#2563eb', '#38bdf8'],
    ['#f59e0b', '#facc15'],
    ['#a855f7', '#ec4899'],
    ['#5b21b6', '#7c3aed'],
    ['#0ea5e9', '#6366f1'],
    ['#8b5cf6', '#22d3ee']
  ];

  const STATUS = {
    pending:    { t: 'در انتظار پرداخت', c: 'warn' },
    processing: { t: 'در حال پردازش',    c: 'info' },
    shipped:    { t: 'ارسال شده',        c: 'blue' },
    delivered:  { t: 'تحویل شده',        c: 'ok'   },
    canceled:   { t: 'لغو شده',          c: 'bad'  }
  };

  /* ==================== Seed Data ==================== */
  function seedDB() {
    const cats = [
      { id: 'c1', name: 'موبایل و تبلت', icon: '📱' },
      { id: 'c2', name: 'هدفون و هندزفری', icon: '🎧' },
      { id: 'c3', name: 'شارژر و پاوربانک', icon: '🔌' },
      { id: 'c4', name: 'قاب و محافظ صفحه', icon: '🛡️' },
      { id: 'c5', name: 'کیبورد و ماوس', icon: '⌨️' },
      { id: 'c6', name: 'ساعت هوشمند', icon: '⌚' },
      { id: 'c7', name: 'اسپیکر و صوت', icon: '🔊' }
    ];

    let n = 0;
    const imgs = (label) => {
      const pal = PALETTES[n % PALETTES.length];
      const short = label.length > 15 ? label.slice(0, 14) : label;
      n++;
      return [
        ph(short, pal[0], pal[1]),
        ph(short + ' ۲', pal[1], '#facc15'),
        ph(short + ' ۳', '#a855f7', pal[0])
      ];
    };

    const P = (id, name, brand, cat, price, oldPrice, stock, desc, specs, featured, sold, rating) => ({
      id, name, brand, category: cat, price, oldPrice, stock,
      images: imgs(name),
      desc, specs, featured, sold, rating,
      createdAt: Date.now() - (n * 86400000 * 2)
    });

    const products = [
      P('p1', 'هدفون بلوتوثی Aura Pro', 'SoundX', 'c2', 1250000, 1590000, 12,
        'هدفون بی‌سیم با حذف نویز فعال ANC، باتری ۴۰ ساعته و درایور ۴۰ میلی‌متری. مناسب برای موسیقی و تماس‌های حرفه‌ای.',
        [{ k: 'نوع اتصال', v: 'بلوتوث ۵.۳' }, { k: 'عمر باتری', v: 'تا ۴۰ ساعت' }, { k: 'حذف نویز', v: 'دارد (ANC)' }, { k: 'وزن', v: '۲۴۰ گرم' }],
        true, 128, 4.7),
      P('p2', 'پاوربانک ۲۰۰۰۰ میلی‌آمپر', 'PowerMax', 'c3', 890000, 1150000, 25,
        'پاوربانک پرظرفیت با شارژ سریع ۲۲.۵ وات، دو پورت USB-A و یک پورت USB-C با نمایشگر دیجیتال.',
        [{ k: 'ظرفیت', v: '۲۰۰۰۰ میلی‌آمپر' }, { k: 'توان خروجی', v: '۲۲.۵ وات' }, { k: 'تعداد پورت', v: '۳ پورت' }],
        true, 264, 4.5),
      P('p3', 'قاب سیلیکونی مگ‌سیف', 'CaseLux', 'c4', 320000, 420000, 60,
        'قاب محافظ با پشتیبانی از شارژ بی‌سیم مگ‌سیف، جنس سیلیکون درجه یک با روکش مخملی در داخل.',
        [{ k: 'جنس', v: 'سیلیکون + پلی‌کربنات' }, { k: 'مگ‌سیف', v: 'دارد' }, { k: 'ضد ضربه', v: 'دارد' }],
        false, 412, 4.3),
      P('p4', 'کیبورد مکانیکی RGB Titan', 'KeyPro', 'c5', 2450000, 2900000, 8,
        'کیبورد مکانیکی گیمینگ با سوییچ‌های آبی، نورپردازی RGB قابل تنظیم و بدنه آلومینیومی.',
        [{ k: 'نوع سوییچ', v: 'مکانیکی آبی' }, { k: 'نورپردازی', v: 'RGB' }, { k: 'اتصال', v: 'USB-C' }],
        true, 87, 4.8),
      P('p5', 'ماوس گیمینگ بی‌سیم Swift', 'KeyPro', 'c5', 1180000, 0, 15,
        'ماوس بی‌سیم با سنسور ۱۶۰۰۰ DPI، نرخ پاسخ ۱۰۰۰ هرتز و باتری ۷۰ ساعته.',
        [{ k: 'سنسور', v: '۱۶۰۰۰ DPI' }, { k: 'باتری', v: '۷۰ ساعت' }, { k: 'وزن', v: '۸۵ گرم' }],
        false, 156, 4.6),
      P('p6', 'ساعت هوشمند T900 Ultra', 'SmartLife', 'c6', 1690000, 2100000, 0,
        'ساعت هوشمند با نمایشگر AMOLED، پایش ضربان قلب و اکسیژن خون، بیش از ۱۰۰ حالت ورزشی و مقاومت IP68.',
        [{ k: 'نمایشگر', v: 'AMOLED ۱.۹ اینچ' }, { k: 'مقاومت آب', v: 'IP68' }, { k: 'باتری', v: 'تا ۷ روز' }],
        false, 301, 4.4),
      P('p7', 'اسپیکر بلوتوثی پرتابل Boom', 'SoundX', 'c7', 760000, 0, 20,
        'اسپیکر پرتابل با توان ۲۰ وات، ضدآب IPX7 و باتری ۱۲ ساعته با قابلیت جفت شدن استریو.',
        [{ k: 'توان', v: '۲۰ وات' }, { k: 'ضدآب', v: 'IPX7' }, { k: 'باتری', v: '۱۲ ساعت' }],
        false, 198, 4.5),
      P('p8', 'هندزفری سیمی تایپ‌سی', 'SoundX', 'c2', 180000, 0, 100,
        'هندزفری سیمی با کانکتور تایپ‌سی، میکروفن داخلی برای مکالمه و کنترل‌های درون‌خطی.',
        [{ k: 'کانکتور', v: 'USB Type-C' }, { k: 'میکروفن', v: 'دارد' }],
        false, 520, 4.1),
      P('p9', 'شارژر سریع ۶۵ وات GaN', 'PowerMax', 'c3', 980000, 1200000, 18,
        'شارژر ۶۵ واتی با فناوری GaN، دو پورت USB-C و یک پورت USB-A با ابعاد جمع‌وجور.',
        [{ k: 'توان', v: '۶۵ وات' }, { k: 'فناوری', v: 'GaN' }, { k: 'پورت‌ها', v: '۲×USB-C + ۱×USB-A' }],
        true, 143, 4.7),
      P('p10', 'محافظ صفحه شیشه‌ای ۹H', 'CaseLux', 'c4', 95000, 0, 200,
        'گلس محافظ صفحه با سختی ۹H، پوشش Oleophobic ضد لک و اثر انگشت.',
        [{ k: 'سختی', v: '۹H' }, { k: 'ضخامت', v: '۰.۳ میلی‌متر' }],
        false, 890, 4.2),
      P('p11', 'پایه نگهدارنده موبایل مغناطیسی', 'GripTech', 'c1', 240000, 0, 35,
        'پایه مگ‌نتیک داشبورد خودرو با چسب قوی و قابلیت چرخش ۳۶۰ درجه.',
        [{ k: 'نصب', v: 'داشبورد / پنل' }, { k: 'چرخش', v: '۳۶۰ درجه' }],
        false, 210, 4.4),
      P('p12', 'هاب USB-C سه پورت', 'GripTech', 'c3', 520000, 650000, 14,
        'هاب USB-C با سه پورت USB 3.0 و سرعت انتقال تا ۵ گیگابیت بر ثانیه.',
        [{ k: 'پورت‌ها', v: '۳ × USB 3.0' }, { k: 'سرعت', v: '5 Gbps' }, { k: 'جنس', v: 'آلومینیوم' }],
        false, 96, 4.5)
    ];

    return {
      settings: {
        siteName: 'طاها جانبی',
        tagline: 'فروشگاه لوازم جانبی موبایل و کامپیوتر',
        phone: '۰۲۱-۱۲۳۴۵۶۷۸',
        email: 'info@tahajanebi.ir',
        address: 'تهران، خیابان ولیعصر، پلاک ۱۲۳، طبقه ۲',
        adminPass: 'admin123',
        shippingCost: 50000,
        freeShippingFrom: 1000000,
        heroTitle: 'دنیای لوازم جانبی، یک قدم نزدیک‌تر!',
        heroText: 'از هدفون‌های حرفه‌ای تا پاوربانک و قاب‌های محافظ — همه‌چیز با ضمانت اصالت کالا و ارسال سریع به سراسر ایران.',
        instagram: 'https://instagram.com',
        telegram: 'https://t.me'
      },
      categories: cats,
      products,
      orders: [],
      coupons: [
        { code: 'TAHA10', percent: 10, active: true },
        { code: 'WELCOME5', percent: 5, active: true }
      ]
    };
  }

  /* ==================== State ==================== */
  let DB = loadDB();
  let CART = loadJSON(LS_CART, []);
  let WISH = loadJSON(LS_WISH, []);
  let COUPON = null;
  let CURRENT_IMAGES = [];
  let TEMP_IMAGES = [];
  let TEMP_SPECS = [];
  let LAST_HASH = '';

  function loadJSON(key, fallback) {
    try {
      const r = localStorage.getItem(key);
      return r ? JSON.parse(r) : fallback;
    } catch (e) {
      return fallback;
    }
  }

  function loadDB() {
    try {
      const r = localStorage.getItem(LS_DB);
      if (r) {
        const d = JSON.parse(r);
        if (d && d.products && d.categories) {
          d.products.forEach(p => {
            if (!Array.isArray(p.images) || !p.images.length) {
              p.images = [ph(p.name || 'محصول', '#7c3aed', '#2563eb')];
            } else {
              p.images = p.images.map(img => resolveImg(img));
            }
          });
          return d;
        }
      }
    } catch (e) {}
    const fresh = seedDB();
    try { localStorage.setItem(LS_DB, JSON.stringify(fresh)); } catch (e) {}
    return fresh;
  }

  function saveDB() {
    try {
      localStorage.setItem(LS_DB, JSON.stringify(DB));
      return true;
    } catch (e) {
      toast('حجم تصاویر زیاد است؛ تعداد یا حجم تصاویر را کاهش دهید.', 'bad');
      return false;
    }
  }

  function saveCart() {
    localStorage.setItem(LS_CART, JSON.stringify(CART));
    updateBadges();
  }

  function saveWish() {
    localStorage.setItem(LS_WISH, JSON.stringify(WISH));
    updateBadges();
  }

  function isAuthed() {
    return localStorage.getItem(LS_AUTH) === '1';
  }

  /* ==================== Helpers ==================== */
  const catName = id => (DB.categories.find(c => c.id === id) || {}).name || 'متفرقه';
  const catIcon = id => (DB.categories.find(c => c.id === id) || {}).icon || '📦';
  const findProduct = id => DB.products.find(p => p.id === id);
  const isWished = id => WISH.indexOf(id) !== -1;
  const discountPct = p => (p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0);
  const cartCount = () => CART.reduce((s, i) => s + i.qty, 0);

  function updateBadges() {
    const el = $('#cartCount');
    if (el) {
      el.textContent = fa(cartCount());
      el.style.display = cartCount() ? 'grid' : 'none';
    }
    const w = $('#wishCount');
    if (w) {
      w.textContent = fa(WISH.length);
      w.style.display = WISH.length ? 'grid' : 'none';
    }
  }

  /* ==================== Cart Logic ==================== */
  function addToCart(id, qty = 1) {
    const p = findProduct(id);
    if (!p) return;
    if (p.stock <= 0) {
      toast('این محصول ناموجود است', 'bad');
      return;
    }
    const found = CART.find(i => i.id === id);
    const newQty = (found ? found.qty : 0) + qty;
    if (newQty > p.stock) {
      toast('فقط ' + fa(p.stock) + ' عدد از این محصول موجود است', 'warn');
      return;
    }
    if (found) found.qty = newQty;
    else CART.push({ id, qty });
    saveCart();
    toast('✅ به سبد خرید اضافه شد');
  }

  function setQty(id, qty) {
    const p = findProduct(id);
    const it = CART.find(i => i.id === id);
    if (!it || !p) return;
    if (qty <= 0) {
      CART = CART.filter(i => i.id !== id);
    } else if (qty > p.stock) {
      toast('حداکثر ' + fa(p.stock) + ' عدد موجود است', 'warn');
      it.qty = p.stock;
    } else {
      it.qty = qty;
    }
    saveCart();
  }

  function toggleWish(id) {
    if (isWished(id)) {
      WISH = WISH.filter(x => x !== id);
      toast('از علاقه‌مندی‌ها حذف شد');
    } else {
      WISH.push(id);
      toast('❤️ به علاقه‌مندی‌ها اضافه شد');
    }
    saveWish();
    render();
  }

  function cartDetails() {
    const items = CART.map(i => {
      const p = findProduct(i.id);
      return p ? { id: i.id, qty: i.qty, product: p, lineTotal: p.price * i.qty } : null;
    }).filter(Boolean);

    const subtotal = items.reduce((s, i) => s + i.lineTotal, 0);
    const discount = COUPON ? Math.round(subtotal * COUPON.percent / 100) : 0;
    const afterDiscount = subtotal - discount;
    const freeFrom = Number(DB.settings.freeShippingFrom || 0);
    const shipping = (subtotal === 0 || afterDiscount >= freeFrom) ? 0 : Number(DB.settings.shippingCost || 0);
    return { items, subtotal, discount, shipping, total: afterDiscount + shipping };
  }

  /* ==================== Router ==================== */
  function parseHash() {
    const raw = (location.hash || '#/').replace(/^#/, '') || '/';
    const parts = raw.split('?');
    return {
      seg: parts[0].split('/').filter(Boolean),
      query: new URLSearchParams(parts[1] || '')
    };
  }

  function render() {
    const { seg, query } = parseHash();
    const app = $('#app');
    if (!app) return;

    if (seg[0] === 'admin') {
      app.innerHTML = renderAdmin(seg);
    } else {
      app.innerHTML = renderHeader(query) + '<main>' + renderPage(seg, query) + '</main>' + renderFooter();
    }

    if (location.hash !== LAST_HASH) {
      window.scrollTo(0, 0);
      LAST_HASH = location.hash;
    }
    afterRender(seg);
    updateBadges();
  }

  function renderPage(seg, query) {
    const page = seg[0] || 'home';
    if (page === 'home') return renderHome();
    if (page === 'shop') return renderShop(query);
    if (page === 'category') return renderShop(query, seg[1]);
    if (page === 'product') return renderProduct(seg[1]);
    if (page === 'cart') return renderCart();
    if (page === 'checkout') return renderCheckout();
    if (page === 'wishlist') return renderWishlist();
    if (page === 'track') return renderTrack();
    if (page === 'success') return renderSuccess(seg[1]);
    return renderNotFound();
  }

  /* ==================== Header / Footer ==================== */
  function renderHeader(query) {
    const s = DB.settings;
    const qVal = query && query.get('q') ? query.get('q') : '';
    return (
      '<header class="site-header">' +
        '<div class="topbar"><div class="container">' +
          '<span>🚚 ارسال رایگان برای خرید بالای ' + fa(s.freeShippingFrom) + ' تومان</span>' +
          '<span>📞 ' + esc(s.phone) + '</span>' +
        '</div></div>' +
        '<div class="container header-main">' +
          '<a class="logo" href="#/" data-nav="#/">' +
            '<div class="logo-mark">🛍️</div>' +
            '<div class="logo-text"><b>' + esc(s.siteName) + '</b><small>' + esc(s.tagline) + '</small></div>' +
          '</a>' +
          '<div class="search">' +
            '<span class="ico">🔍</span>' +
            '<input type="text" id="searchInput" placeholder="جستجوی محصول، برند یا دسته‌بندی..." value="' + esc(qVal) + '" autocomplete="off">' +
          '</div>' +
          '<div class="head-actions">' +
            '<button class="icon-btn" title="علاقه‌مندی‌ها" data-nav="#/wishlist">❤️<span class="count" id="wishCount" style="display:none">۰</span></button>' +
            '<button class="icon-btn" title="سبد خرید" data-nav="#/cart">🛒<span class="count" id="cartCount" style="display:none">۰</span></button>' +
            '<button class="icon-btn" title="پیگیری سفارش" data-nav="#/track">📦</button>' +
            '<button class="icon-btn" title="پنل مدیریت" data-nav="#/admin">⚙️</button>' +
          '</div>' +
        '</div>' +
        '<nav class="cat-nav"><div class="container">' +
          '<button class="cat-chip" data-nav="#/shop">همه محصولات</button>' +
          DB.categories.map(c =>
            '<button class="cat-chip" data-nav="#/category/' + c.id + '">' + c.icon + ' ' + esc(c.name) + '</button>'
          ).join('') +
        '</div></nav>' +
      '</header>'
    );
  }

  function renderFooter() {
    const s = DB.settings;
    return (
      '<footer class="site-footer"><div class="container">' +
        '<div class="footer-grid">' +
          '<div>' +
            '<h4>' + esc(s.siteName) + '</h4>' +
            '<p>' + esc(s.tagline) + ' — ارائه‌دهنده انواع لوازم جانبی موبایل، تبلت و کامپیوتر با ضمانت اصالت کالا.</p>' +
            '<p>📍 ' + esc(s.address) + '</p>' +
          '</div>' +
          '<div><h4>دسترسی سریع</h4><div class="footer-links">' +
            '<a href="#/" data-nav="#/">صفحه اصلی</a>' +
            '<a href="#/shop" data-nav="#/shop">فروشگاه</a>' +
            '<a href="#/cart" data-nav="#/cart">سبد خرید</a>' +
            '<a href="#/track" data-nav="#/track">پیگیری سفارش</a>' +
          '</div></div>' +
          '<div><h4>دسته‌بندی‌ها</h4><div class="footer-links">' +
            DB.categories.slice(0, 5).map(c =>
              '<a href="#/category/' + c.id + '" data-nav="#/category/' + c.id + '">' + esc(c.name) + '</a>'
            ).join('') +
          '</div></div>' +
          '<div><h4>تماس با ما</h4>' +
            '<p>📞 ' + esc(s.phone) + '</p>' +
            '<p>✉️ ' + esc(s.email) + '</p>' +
            '<p>🕘 پشتیبانی ۲۴ ساعته، ۷ روز هفته</p>' +
          '</div>' +
        '</div>' +
        '<div class="footer-bottom">' +
          '<span>© ' + new Date().getFullYear() + ' ' + esc(s.siteName) + ' — تمامی حقوق محفوظ است.</span>' +
          '<span>طراحی و توسعه حرفه‌ای 💜</span>' +
        '</div>' +
      '</div></footer>'
    );
  }

  /* ==================== Product Card ==================== */
  function productCard(p) {
    const off = discountPct(p);
    const out = p.stock <= 0;
    const low = p.stock > 0 && p.stock <= 5;
    const firstImg = (p.images && p.images[0]) || ph(p.name, '#7c3aed', '#2563eb');

    return (
      '<article class="pcard" data-nav="#/product/' + p.id + '">' +
        '<div class="pcard-img">' +
          imgHtml(firstImg, p.name, 'loading="lazy"') +
          (off ? '<span class="badge badge-off">' + fa(off) + '٪ تخفیف</span>' : '') +
          (out ? '<span class="badge badge-out">ناموجود</span>'
               : (p.featured ? '<span class="badge badge-feat">ویژه</span>' : '')) +
          '<button class="wish-btn" data-wish="' + p.id + '" title="علاقه‌مندی">' +
            (isWished(p.id) ? '❤️' : '🤍') +
          '</button>' +
        '</div>' +
        '<div class="pcard-body">' +
          '<span class="pcard-cat">' + catIcon(p.category) + ' ' + esc(catName(p.category)) + '</span>' +
          '<h3 class="pcard-title">' + esc(p.name) + '</h3>' +
          '<div class="pcard-stock ' + (out ? 'out' : (low ? 'low' : '')) + '">' +
            (out ? '❌ ناموجود' : (low ? '⚠️ تنها ' + fa(p.stock) + ' عدد باقی مانده' : '✅ موجود: ' + fa(p.stock) + ' عدد')) +
          '</div>' +
          '<div class="pcard-price">' +
            (off ? '<span class="old">' + money(p.oldPrice) + '</span>' : '') +
            '<span class="now">' + money(p.price) + '</span>' +
          '</div>' +
          '<button class="btn btn-primary btn-sm btn-block" data-add="' + p.id + '" ' + (out ? 'disabled' : '') + '>' +
            (out ? 'ناموجود' : 'افزودن به سبد') +
          '</button>' +
        '</div>' +
      '</article>'
    );
  }

  function emptyState(emoji, title, text, btnText, btnNav) {
    return (
      '<div class="empty">' +
        '<div class="emo">' + emoji + '</div>' +
        '<h3>' + title + '</h3>' +
        '<p>' + text + '</p>' +
        (btnText ? '<button class="btn btn-primary" data-nav="' + btnNav + '">' + btnText + '</button>' : '') +
      '</div>'
    );
  }

  /* ==================== Home Page ==================== */
  function renderHome() {
    const s = DB.settings;
    const featured = DB.products.filter(p => p.featured && p.stock > 0).slice(0, 8);
    const discounted = DB.products
      .filter(p => discountPct(p) > 0 && p.stock > 0)
      .sort((a, b) => discountPct(b) - discountPct(a)).slice(0, 8);
    const best = DB.products.slice().sort((a, b) => b.sold - a.sold).slice(0, 8);
    const newest = DB.products.slice().sort((a, b) => b.createdAt - a.createdAt).slice(0, 8);

    return (
      '<div class="container">' +
        '<section class="hero">' +
          '<div class="hero-inner">' +
            '<span class="hero-badge">⚡ پیشنهاد ویژه این هفته</span>' +
            '<h1>' + esc(s.heroTitle) + '</h1>' +
            '<p>' + esc(s.heroText) + '</p>' +
            '<div class="hero-actions">' +
              '<button class="btn btn-yellow" data-nav="#/shop">مشاهده محصولات 🛒</button>' +
              '<button class="btn btn-outline" data-nav="#/category/c2">🎧 هدفون و هندزفری</button>' +
            '</div>' +
            '<div class="hero-stats">' +
              '<div><b>' + fa(DB.products.length) + '+</b><span>تنوع محصول</span></div>' +
              '<div><b>' + fa(DB.orders.length) + '+</b><span>سفارش موفق</span></div>' +
              '<div><b>۲۴/۷</b><span>پشتیبانی</span></div>' +
            '</div>' +
          '</div>' +
        '</section>' +

        '<section class="section" style="padding-bottom:0">' +
          '<div class="features">' +
            '<div class="feature"><div class="fi">🚚</div><div><b>ارسال سریع</b><span>به سراسر ایران</span></div></div>' +
            '<div class="feature"><div class="fi">✅</div><div><b>ضمانت اصالت</b><span>کالای اورجینال</span></div></div>' +
            '<div class="feature"><div class="fi">🔒</div><div><b>پرداخت امن</b><span>درگاه معتبر</span></div></div>' +
            '<div class="feature"><div class="fi">🔄</div><div><b>۷ روز بازگشت</b><span>بدون قید و شرط</span></div></div>' +
          '</div>' +
        '</section>' +

        '<section class="section">' +
          '<div class="section-head"><h2>دسته‌بندی‌ها</h2></div>' +
          '<div class="cat-grid">' +
            DB.categories.map(c => {
              const count = DB.products.filter(p => p.category === c.id).length;
              return (
                '<div class="cat-card" data-nav="#/category/' + c.id + '">' +
                  '<div class="emoji">' + c.icon + '</div>' +
                  '<b>' + esc(c.name) + '</b>' +
                  '<span>' + fa(count) + ' محصول</span>' +
                '</div>'
              );
            }).join('') +
          '</div>' +
        '</section>' +

        (featured.length ?
          '<section class="section"><div class="section-head"><h2>⭐ محصولات ویژه</h2>' +
          '<button class="btn btn-ghost btn-sm" data-nav="#/shop">مشاهده همه</button></div>' +
          '<div class="pgrid">' + featured.map(productCard).join('') + '</div></section>' : '') +

        (discounted.length ?
          '<section class="section"><div class="section-head"><h2>🔥 تخفیف‌های داغ</h2>' +
          '<button class="btn btn-ghost btn-sm" data-nav="#/shop">مشاهده همه</button></div>' +
          '<div class="pgrid">' + discounted.map(productCard).join('') + '</div></section>' : '') +

        (best.length ?
          '<section class="section"><div class="section-head"><h2>🏆 پرفروش‌ترین‌ها</h2></div>' +
          '<div class="pgrid">' + best.map(productCard).join('') + '</div></section>' : '') +

        (newest.length ?
          '<section class="section"><div class="section-head"><h2>🆕 جدیدترین‌ها</h2></div>' +
          '<div class="pgrid">' + newest.map(productCard).join('') + '</div></section>' : '') +
      '</div>'
    );
  }

  /* ==================== Shop / Category ==================== */
  function renderShop(query, forcedCat) {
    const q = (query && query.get('q')) || '';
    const cat = forcedCat || (query && query.get('cat')) || '';
    const title = forcedCat
      ? catIcon(forcedCat) + ' ' + catName(forcedCat)
      : (q ? 'نتایج جستجو برای «' + esc(q) + '»' : 'همه محصولات');

    return (
      '<div class="container">' +
        '<div class="breadcrumb"><a href="#/" data-nav="#/">خانه</a><span>›</span><span>' + title + '</span></div>' +
        '<div class="shop-layout">' +
          '<aside class="filters">' +
            '<h3>⚙️ فیلترها</h3>' +
            '<div class="f-group"><label>جستجو</label>' +
              '<input type="text" id="fq" placeholder="نام محصول..." value="' + esc(q) + '"></div>' +
            '<div class="f-group"><label>دسته‌بندی</label>' +
              '<select id="fcat"><option value="">همه دسته‌ها</option>' +
              DB.categories.map(c =>
                '<option value="' + c.id + '" ' + (cat === c.id ? 'selected' : '') + '>' + c.icon + ' ' + esc(c.name) + '</option>'
              ).join('') +
              '</select></div>' +
            '<div class="f-group"><label>حداکثر قیمت (تومان)</label>' +
              '<input type="number" id="fprice" placeholder="مثلاً 1000000" min="0" step="10000"></div>' +
            '<div class="f-group"><label>مرتب‌سازی</label>' +
              '<select id="fsort">' +
                '<option value="new">جدیدترین</option>' +
                '<option value="cheap">ارزان‌ترین</option>' +
                '<option value="exp">گران‌ترین</option>' +
                '<option value="sold">پرفروش‌ترین</option>' +
                '<option value="off">بیشترین تخفیف</option>' +
              '</select></div>' +
            '<div class="f-group"><label class="f-check">' +
              '<input type="checkbox" id="fstock"> فقط کالاهای موجود</label></div>' +
            '<button class="btn btn-outline btn-block btn-sm" id="freset">حذف فیلترها</button>' +
          '</aside>' +
          '<div>' +
            '<div class="shop-topbar">' +
              '<span class="cnt"><b id="shopCount">۰</b> محصول یافت شد</span>' +
              '<span class="cnt">' + title + '</span>' +
            '</div>' +
            '<div class="pgrid" id="shopGrid"></div>' +
          '</div>' +
        '</div>' +
      '</div>'
    );
  }

  function applyShopFilters() {
    const grid = $('#shopGrid');
    if (!grid) return;

    const qEl = $('#fq');
    const catEl = $('#fcat');
    const sortEl = $('#fsort');
    const stockEl = $('#fstock');
    const priceEl = $('#fprice');

    const q = (qEl ? qEl.value : '').trim().toLowerCase();
    const cat = catEl ? catEl.value : '';
    const sort = sortEl ? sortEl.value : 'new';
    const inStock = stockEl ? stockEl.checked : false;
    const maxPrice = priceEl ? Number(priceEl.value || 0) : 0;

    let list = DB.products.filter(p => {
      if (cat && p.category !== cat) return false;
      if (q && !(p.name + ' ' + (p.brand || '') + ' ' + (p.desc || '')).toLowerCase().includes(q)) return false;
      if (inStock && p.stock <= 0) return false;
      if (maxPrice > 0 && p.price > maxPrice) return false;
      return true;
    });

    if (sort === 'cheap') list.sort((a, b) => a.price - b.price);
    else if (sort === 'exp') list.sort((a, b) => b.price - a.price);
    else if (sort === 'sold') list.sort((a, b) => b.sold - a.sold);
    else if (sort === 'off') list.sort((a, b) => discountPct(b) - discountPct(a));
    else list.sort((a, b) => b.createdAt - a.createdAt);

    const cnt = $('#shopCount');
    if (cnt) cnt.textContent = fa(list.length);

    grid.innerHTML = list.length
      ? list.map(productCard).join('')
      : emptyState('🔍', 'محصولی یافت نشد', 'فیلترها را تغییر دهید یا عبارت دیگری جستجو کنید.', 'حذف فیلترها', '#/shop');
  }

  /* ==================== Product Detail ==================== */
  function renderProduct(id) {
    const p = findProduct(id);
    if (!p) {
      return '<div class="container">' +
        emptyState('😕', 'محصول یافت نشد', 'محصول مورد نظر حذف شده یا وجود ندارد.', 'بازگشت به فروشگاه', '#/shop') +
      '</div>';
    }

    CURRENT_IMAGES = (p.images && p.images.length)
      ? p.images.map(resolveImg)
      : [ph(p.name, '#7c3aed', '#2563eb')];

    const off = discountPct(p);
    const out = p.stock <= 0;
    const low = p.stock > 0 && p.stock <= 5;
    const related = DB.products.filter(x => x.category === p.category && x.id !== p.id).slice(0, 4);

    return (
      '<div class="container">' +
        '<div class="breadcrumb">' +
          '<a href="#/" data-nav="#/">خانه</a><span>›</span>' +
          '<a href="#/category/' + p.category + '" data-nav="#/category/' + p.category + '">' + esc(catName(p.category)) + '</a>' +
          '<span>›</span><span>' + esc(p.name) + '</span>' +
        '</div>' +

        '<div class="pd">' +
          '<div class="pd-gallery">' +
            '<div class="pd-main">' + imgHtml(CURRENT_IMAGES[0], p.name, 'id="mainImage"') + '</div>' +
            (CURRENT_IMAGES.length > 1 ?
              '<div class="pd-thumbs">' +
                CURRENT_IMAGES.map((img, i) =>
                  '<div class="pd-thumb ' + (i === 0 ? 'active' : '') + '" data-thumb="' + i + '">' +
                    imgHtml(img, 'تصویر ' + fa(i + 1)) +
                  '</div>'
                ).join('') +
              '</div>' : '') +
          '</div>' +

          '<div class="pd-info">' +
            '<h1>' + esc(p.name) + '</h1>' +
            '<div class="pd-brand">برند: <b>' + esc(p.brand || '—') + '</b> &nbsp;|&nbsp; دسته: ' + esc(catName(p.category)) + '</div>' +
            '<div class="pd-rating">⭐ ' + fa(p.rating || 4.5) + ' <span style="color:var(--muted);font-weight:500">(' + fa(p.sold || 0) + ' فروش موفق)</span></div>' +

            '<div class="pd-price-box">' +
              '<span class="now">' + money(p.price) + '</span>' +
              (off ? '<span class="old">' + money(p.oldPrice) + '</span>' : '') +
              (off ? '<div><span class="save">🎉 ' + fa(off) + '٪ تخفیف — ' + money(p.oldPrice - p.price) + ' صرفه‌جویی</span></div>' : '') +
            '</div>' +

            '<div class="stock-pill ' + (out ? 'out' : (low ? 'low' : 'in')) + '">' +
              (out ? '❌ این محصول فعلاً ناموجود است'
                   : (low ? '⚠️ موجودی محدود — تنها ' + fa(p.stock) + ' عدد در انبار'
                          : '✅ موجود در انبار — ' + fa(p.stock) + ' عدد')) +
            '</div>' +

            (!out ?
              '<div class="qty-row">' +
                '<div class="qty-box">' +
                  '<button type="button" id="qtyDec">−</button>' +
                  '<input type="number" id="qtyInput" value="1" min="1" max="' + p.stock + '">' +
                  '<button type="button" id="qtyInc">+</button>' +
                '</div>' +
                '<span style="font-size:.8rem;color:var(--muted)">حداکثر ' + fa(p.stock) + ' عدد</span>' +
              '</div>' : '') +

            '<div class="pd-actions">' +
              '<button class="btn btn-primary" id="pdAdd" ' + (out ? 'disabled' : '') + '>🛒 افزودن به سبد خرید</button>' +
              '<button class="btn btn-outline" data-wish="' + p.id + '">' +
                (isWished(p.id) ? '❤️ در علاقه‌مندی‌ها' : '🤍 افزودن به علاقه‌مندی') +
              '</button>' +
            '</div>' +

            '<div class="pd-meta">' +
              '<span>🚚 ارسال از ۱ روز کاری</span>' +
              '<span>✅ ضمانت اصالت کالا</span>' +
              '<span>🔄 ۷ روز بازگشت</span>' +
              '<span>🔒 پرداخت امن</span>' +
            '</div>' +
          '</div>' +
        '</div>' +

        '<div class="desc-box">' +
          '<h3 style="margin:0 0 14px;font-size:1rem">📄 توضیحات محصول</h3>' +
          '<p style="margin:0">' + esc(p.desc || 'توضیحاتی برای این محصول ثبت نشده است.') + '</p>' +
          (p.specs && p.specs.length ?
            '<h3 style="margin:22px 0 10px;font-size:1rem">📋 مشخصات فنی</h3>' +
            '<table class="specs-table">' +
              p.specs.map(sp => '<tr><td>' + esc(sp.k) + '</td><td>' + esc(sp.v) + '</td></tr>').join('') +
            '</table>' : '') +
        '</div>' +

        (related.length ?
          '<section class="section"><div class="section-head"><h2>محصولات مرتبط</h2></div>' +
          '<div class="pgrid">' + related.map(productCard).join('') + '</div></section>' : '') +
      '</div>'
    );
  }

  /* ==================== Cart Page ==================== */
  function renderCart() {
    const { items, subtotal, discount, shipping, total } = cartDetails();
    if (!items.length) {
      return '<div class="container">' +
        emptyState('🛒', 'سبد خرید شما خالی است', 'هنوز محصولی به سبد خرید اضافه نکرده‌اید.', 'شروع خرید', '#/shop') +
      '</div>';
    }

    return (
      '<div class="container">' +
        '<div class="breadcrumb"><a href="#/" data-nav="#/">خانه</a><span>›</span><span>سبد خرید</span></div>' +
        '<div class="cart-layout">' +
          '<div class="cart-list">' +
            items.map(it =>
              '<div class="cart-item">' +
                imgHtml((it.product.images && it.product.images[0]) || ph(it.product.name, '#7c3aed', '#2563eb'), it.product.name) +
                '<div class="ci-info">' +
                  '<h4 data-nav="#/product/' + it.product.id + '" style="cursor:pointer">' + esc(it.product.name) + '</h4>' +
                  '<div class="ci-price">' + money(it.product.price) + ' × ' + fa(it.qty) + ' = <b>' + money(it.lineTotal) + '</b></div>' +
                  '<div style="font-size:.74rem;color:var(--muted);margin-top:4px">موجودی انبار: ' + fa(it.product.stock) + ' عدد</div>' +
                '</div>' +
                '<div class="qty-box">' +
                  '<button type="button" data-inc="' + it.product.id + '">+</button>' +
                  '<input type="number" value="' + it.qty + '" min="1" max="' + it.product.stock + '" data-qty-input="' + it.product.id + '" style="width:48px">' +
                  '<button type="button" data-dec="' + it.product.id + '">−</button>' +
                '</div>' +
                '<button class="mini-btn danger" data-remove="' + it.product.id + '" title="حذف">🗑️</button>' +
              '</div>'
            ).join('') +
          '</div>' +

          '<aside class="summary">' +
            '<h3>🧾 خلاصه سفارش</h3>' +
            '<div class="sum-row"><span>جمع کالاها</span><span>' + money(subtotal) + '</span></div>' +
            (discount ? '<div class="sum-row" style="color:#059669"><span>تخفیف کد ' + esc(COUPON.code) + '</span><span>− ' + money(discount) + '</span></div>' : '') +
            '<div class="sum-row"><span>هزینه ارسال</span><span>' + (shipping === 0 ? '<b style="color:#059669">رایگان</b>' : money(shipping)) + '</span></div>' +
            '<div class="coupon-row">' +
              '<input type="text" id="couponInput" placeholder="کد تخفیف" value="' + (COUPON ? esc(COUPON.code) : '') + '">' +
              '<button class="btn btn-ghost btn-sm" id="applyCoupon">اعمال</button>' +
            '</div>' +
            '<div class="sum-row total"><span>مبلغ قابل پرداخت</span><span>' + money(total) + '</span></div>' +
            '<button class="btn btn-primary btn-block" style="margin-top:16px" data-nav="#/checkout">ادامه فرآیند خرید ←</button>' +
            '<button class="btn btn-outline btn-block btn-sm" style="margin-top:10px" data-nav="#/shop">افزودن کالای بیشتر</button>' +
          '</aside>' +
        '</div>' +
      '</div>'
    );
  }

  /* ==================== Checkout ==================== */
  function renderCheckout() {
    const { items, subtotal, discount, shipping, total } = cartDetails();
    if (!items.length) {
      return '<div class="container">' +
        emptyState('🛒', 'سبد خرید خالی است', 'برای ثبت سفارش ابتدا محصولی اضافه کنید.', 'رفتن به فروشگاه', '#/shop') +
      '</div>';
    }

    return (
      '<div class="container">' +
        '<div class="breadcrumb"><a href="#/cart" data-nav="#/cart">سبد خرید</a><span>›</span><span>تکمیل اطلاعات</span></div>' +
        '<div class="cart-layout">' +
          '<div class="form-card">' +
            '<h3 style="margin:0 0 20px">🚚 اطلاعات ارسال</h3>' +
            '<form id="checkoutForm">' +
              '<div class="form-grid">' +
                '<div class="field"><label>نام و نام خانوادگی *</label><input type="text" name="name" required placeholder="مثلاً طاها محمدی"></div>' +
                '<div class="field"><label>شماره تماس *</label><input type="tel" name="phone" required placeholder="09123456789"></div>' +
                '<div class="field full"><label>آدرس کامل *</label><textarea name="address" required placeholder="استان، شهر، خیابان، پلاک، واحد"></textarea></div>' +
                '<div class="field"><label>کد پستی</label><input type="text" name="postal" placeholder="۱۰ رقم"></div>' +
                '<div class="field"><label>ایمیل (اختیاری)</label><input type="email" name="email" placeholder="example@mail.com"></div>' +
                '<div class="field full"><label>توضیحات سفارش (اختیاری)</label><textarea name="note" placeholder="توضیح خاص برای ارسال..."></textarea></div>' +
              '</div>' +
              '<button type="submit" class="btn btn-primary btn-block" style="margin-top:20px">✅ ثبت نهایی سفارش — ' + money(total) + '</button>' +
            '</form>' +
          '</div>' +
          '<aside class="summary">' +
            '<h3>🧾 سفارش شما</h3>' +
            items.map(it =>
              '<div class="sum-row">' +
                '<span style="max-width:190px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">' + esc(it.product.name) + ' × ' + fa(it.qty) + '</span>' +
                '<span>' + money(it.lineTotal) + '</span>' +
              '</div>'
            ).join('') +
            '<div class="sum-row" style="border-top:1px dashed var(--line);margin-top:8px;padding-top:12px"><span>جمع کالاها</span><span>' + money(subtotal) + '</span></div>' +
            (discount ? '<div class="sum-row" style="color:#059669"><span>تخفیف</span><span>− ' + money(discount) + '</span></div>' : '') +
            '<div class="sum-row"><span>ارسال</span><span>' + (shipping === 0 ? 'رایگان' : money(shipping)) + '</span></div>' +
            '<div class="sum-row total"><span>قابل پرداخت</span><span>' + money(total) + '</span></div>' +
          '</aside>' +
        '</div>' +
      '</div>'
    );
  }

  /* ==================== Success / Track / Wishlist ==================== */
  function renderSuccess(orderId) {
    const order = DB.orders.find(o => o.id === orderId);
    if (!order) {
      return '<div class="container">' + emptyState('😕', 'سفارش یافت نشد', 'کد سفارش نامعتبر است.', 'بازگشت', '#/') + '</div>';
    }
    return (
      '<div class="container"><div class="success-card">' +
        '<div class="check">✓</div>' +
        '<h2>سفارش شما با موفقیت ثبت شد!</h2>' +
        '<p>از خرید شما سپاسگزاریم. همکاران ما به‌زودی برای تأیید سفارش با شما تماس خواهند گرفت.</p>' +
        '<div class="code">کد پیگیری: ' + esc(order.id) + '</div>' +
        '<p>مبلغ پرداختی: <b style="color:var(--purple-dark)">' + money(order.total) + '</b></p>' +
        '<div style="display:flex;gap:10px;justify-content:center;margin-top:24px;flex-wrap:wrap">' +
          '<button class="btn btn-primary" data-nav="#/track">📦 پیگیری سفارش</button>' +
          '<button class="btn btn-outline" data-nav="#/shop">ادامه خرید</button>' +
        '</div>' +
      '</div></div>'
    );
  }

  function renderTrack() {
    return (
      '<div class="container">' +
        '<div class="breadcrumb"><a href="#/" data-nav="#/">خانه</a><span>›</span><span>پیگیری سفارش</span></div>' +
        '<div class="form-card" style="max-width:520px;margin:20px auto">' +
          '<h3 style="margin:0 0 16px">📦 پیگیری وضعیت سفارش</h3>' +
          '<div class="field"><label>کد پیگیری سفارش</label><input type="text" id="trackCode" placeholder="مثلاً TJ-12345678"></div>' +
          '<button class="btn btn-primary btn-block" id="trackBtn" style="margin-top:16px">جستجو</button>' +
          '<div id="trackResult" style="margin-top:22px"></div>' +
        '</div>' +
      '</div>'
    );
  }

  function renderWishlist() {
    const items = WISH.map(id => findProduct(id)).filter(Boolean);
    if (!items.length) {
      return '<div class="container">' +
        emptyState('❤️', 'لیست علاقه‌مندی‌ها خالی است', 'محصولات مورد علاقه خود را با کلیک روی قلب ذخیره کنید.', 'مشاهده محصولات', '#/shop') +
      '</div>';
    }
    return (
      '<div class="container">' +
        '<div class="breadcrumb"><a href="#/" data-nav="#/">خانه</a><span>›</span><span>علاقه‌مندی‌ها</span></div>' +
        '<div class="section-head"><h2>❤️ علاقه‌مندی‌های من (' + fa(items.length) + ')</h2></div>' +
        '<div class="pgrid">' + items.map(productCard).join('') + '</div>' +
      '</div>'
    );
  }

  function renderNotFound() {
    return '<div class="container">' +
      emptyState('🧭', 'صفحه پیدا نشد', 'آدرسی که وارد کرده‌اید وجود ندارد.', 'بازگشت به خانه', '#/') +
    '</div>';
  }

  /* ==================== Admin Panel ==================== */
  function renderAdmin(seg) {
    if (!isAuthed()) return adminLoginView();
    const tab = seg[1] || 'dashboard';
    let content = '';

    if (tab === 'product') content = adminProductForm(seg[2] && seg[2] !== 'new' ? seg[2] : null);
    else if (tab === 'products') content = adminProductsList();
    else if (tab === 'categories') content = adminCategories();
    else if (tab === 'orders') content = adminOrders();
    else if (tab === 'coupons') content = adminCoupons();
    else if (tab === 'settings') content = adminSettings();
    else content = adminDashboard();

    const navItems = [
      { k: 'dashboard', t: '📊 داشبورد' },
      { k: 'products', t: '📦 محصولات' },
      { k: 'categories', t: '🗂️ دسته‌بندی‌ها' },
      { k: 'orders', t: '🧾 سفارش‌ها' },
      { k: 'coupons', t: '🎟️ کدهای تخفیف' },
      { k: 'settings', t: '⚙️ تنظیمات' }
    ];

    return (
      '<div class="admin-shell">' +
        '<aside class="admin-side">' +
          '<div class="brand"><div class="m">🛍️</div><span>' + esc(DB.settings.siteName) + '</span></div>' +
          navItems.map(n => {
            const active = (tab === n.k) || (tab === 'product' && n.k === 'products');
            return '<button class="admin-nav ' + (active ? 'active' : '') + '" data-nav="#/admin/' + n.k + '">' + n.t + '</button>';
          }).join('') +
          '<div class="spacer"></div>' +
          '<button class="admin-nav" data-nav="#/">🏠 مشاهده سایت</button>' +
          '<button class="admin-nav" id="logoutBtn">🚪 خروج از پنل</button>' +
        '</aside>' +
        '<main class="admin-main">' + content + '</main>' +
      '</div>'
    );
  }

  function adminLoginView() {
    return (
      '<div class="admin-login">' +
        '<div class="admin-login-card">' +
          '<div class="lock">🔐</div>' +
          '<h2>ورود به پنل مدیریت</h2>' +
          '<p>برای دسترسی کامل به مدیریت فروشگاه، رمز عبور را وارد کنید</p>' +
          '<form id="adminLoginForm">' +
            '<input type="password" id="adminPassInput" placeholder="رمز عبور" autocomplete="off" required>' +
            '<button type="submit" class="btn btn-primary btn-block" style="margin-top:16px">ورود به پنل</button>' +
          '</form>' +
          '<div class="admin-hint">رمز پیش‌فرض: <b>admin123</b> (قابل تغییر در تنظیمات)</div>' +
        '</div>' +
      '</div>'
    );
  }

  function adminDashboard() {
    const totalStock = DB.products.reduce((s, p) => s + Math.max(0, p.stock), 0);
    const lowStock = DB.products.filter(p => p.stock > 0 && p.stock <= 5);
    const outStock = DB.products.filter(p => p.stock <= 0);
    const revenue = DB.orders.reduce((s, o) => s + o.total, 0);

    return (
      '<div class="admin-head">' +
        '<div><h1>داشبورد مدیریت</h1><p>نمای کلی فروشگاه ' + esc(DB.settings.siteName) + '</p></div>' +
        '<button class="btn btn-primary btn-sm" data-nav="#/admin/product/new">+ افزودن محصول جدید</button>' +
      '</div>' +

      '<div class="stat-grid">' +
        '<div class="stat"><div class="si p">📦</div><div><b>' + fa(DB.products.length) + '</b><span>کل محصولات</span></div></div>' +
        '<div class="stat"><div class="si b">📊</div><div><b>' + fa(totalStock) + '</b><span>مجموع موجودی انبار</span></div></div>' +
        '<div class="stat"><div class="si y">🧾</div><div><b>' + fa(DB.orders.length) + '</b><span>سفارش‌های ثبت‌شده</span></div></div>' +
        '<div class="stat"><div class="si g">💰</div><div><b>' + money(revenue) + '</b><span>مجموع فروش</span></div></div>' +
      '</div>' +

      '<div class="panel" style="margin-bottom:22px">' +
        '<div class="panel-head"><h3>⚠️ هشدار موجودی انبار (کمبود یا ناموجود)</h3></div>' +
        '<div class="table-wrap"><table class="data">' +
          '<thead><tr><th>تصویر</th><th>نام محصول</th><th>دسته‌بندی</th><th>قیمت</th><th>موجودی</th><th>عملیات</th></tr></thead>' +
          '<tbody>' +
            (lowStock.length || outStock.length
              ? lowStock.concat(outStock).map(p =>
                  '<tr>' +
                    '<td>' + imgHtml((p.images && p.images[0]) || '', p.name) + '</td>' +
                    '<td><b>' + esc(p.name) + '</b></td>' +
                    '<td>' + esc(catName(p.category)) + '</td>' +
                    '<td>' + money(p.price) + '</td>' +
                    '<td>' + (p.stock <= 0 ? '<span class="tag bad">ناموجود</span>' : '<span class="tag warn">' + fa(p.stock) + ' عدد</span>') + '</td>' +
                    '<td><button class="btn btn-ghost btn-sm" data-nav="#/admin/product/' + p.id + '">ویرایش</button></td>' +
                  '</tr>'
                ).join('')
              : '<tr><td colspan="6" style="text-align:center;color:var(--muted)">موجودی تمامی محصولات مناسب است ✅</td></tr>') +
          '</tbody>' +
        '</table></div>' +
      '</div>' +

      '<div class="panel">' +
        '<div class="panel-head"><h3>🕒 آخرین سفارش‌ها</h3><button class="btn btn-ghost btn-sm" data-nav="#/admin/orders">مشاهده همه</button></div>' +
        '<div class="table-wrap"><table class="data">' +
          '<thead><tr><th>کد پیگیری</th><th>مشتری</th><th>تلفن</th><th>مبلغ</th><th>وضعیت</th></tr></thead>' +
          '<tbody>' +
            (DB.orders.length
              ? DB.orders.slice().reverse().slice(0, 6).map(o => {
                  const st = STATUS[o.status] || STATUS.pending;
                  return '<tr>' +
                    '<td><b>' + esc(o.id) + '</b></td>' +
                    '<td>' + esc(o.customer.name) + '</td>' +
                    '<td>' + esc(o.customer.phone) + '</td>' +
                    '<td>' + money(o.total) + '</td>' +
                    '<td><span class="tag ' + st.c + '">' + st.t + '</span></td>' +
                  '</tr>';
                }).join('')
              : '<tr><td colspan="5" style="text-align:center;color:var(--muted)">هنوز سفارشی ثبت نشده است</td></tr>') +
          '</tbody>' +
        '</table></div>' +
      '</div>'
    );
  }

  function adminProductsList() {
    return (
      '<div class="admin-head">' +
        '<div><h1>مدیریت محصولات</h1><p>افزودن، ویرایش، حذف و مدیریت موجودی انبار</p></div>' +
        '<button class="btn btn-primary" data-nav="#/admin/product/new">+ افزودن محصول جدید</button>' +
      '</div>' +
      '<div class="panel"><div class="table-wrap"><table class="data">' +
        '<thead><tr>' +
          '<th>تصویر</th><th>نام محصول</th><th>دسته‌بندی</th><th>قیمت</th><th>قیمت قبلی</th><th>موجودی انبار</th><th>ویژه</th><th>عملیات</th>' +
        '</tr></thead>' +
        '<tbody>' +
          DB.products.map(p =>
            '<tr>' +
              '<td>' + imgHtml((p.images && p.images[0]) || '', p.name) + '</td>' +
              '<td><b>' + esc(p.name) + '</b><div style="font-size:.72rem;color:var(--muted)">' + esc(p.brand || '') + '</div></td>' +
              '<td>' + esc(catName(p.category)) + '</td>' +
              '<td>' + money(p.price) + '</td>' +
              '<td>' + (p.oldPrice ? money(p.oldPrice) : '—') + '</td>' +
              '<td>' + (p.stock <= 0 ? '<span class="tag bad">ناموجود</span>' : (p.stock <= 5 ? '<span class="tag warn">' + fa(p.stock) + '</span>' : '<span class="tag ok">' + fa(p.stock) + ' عدد</span>')) + '</td>' +
              '<td>' + (p.featured ? '⭐' : '—') + '</td>' +
              '<td><div class="row-actions">' +
                '<button class="mini-btn" title="ویرایش" data-nav="#/admin/product/' + p.id + '">✏️</button>' +
                '<button class="mini-btn" title="مشاهده در سایت" data-nav="#/product/' + p.id + '">👁️</button>' +
                '<button class="mini-btn danger" title="حذف" data-del-product="' + p.id + '">🗑️</button>' +
              '</div></td>' +
            '</tr>'
          ).join('') +
        '</tbody>' +
      '</table></div></div>'
    );
  }

  function adminProductForm(id) {
    const editing = id ? findProduct(id) : null;
    if (editing) {
      TEMP_IMAGES = (editing.images || []).map(resolveImg);
      TEMP_SPECS = (editing.specs || []).map(s => ({ k: s.k, v: s.v }));
    } else {
      TEMP_IMAGES = [];
      TEMP_SPECS = [{ k: '', v: '' }];
    }

    const presetLabels = [
      ['هدفون', '#7c3aed', '#2563eb'],
      ['پاوربانک', '#2563eb', '#38bdf8'],
      ['ساعت هوشمند', '#f59e0b', '#facc15'],
      ['کیبورد', '#5b21b6', '#7c3aed'],
      ['ماوس', '#a855f7', '#ec4899'],
      ['اسپیکر', '#0ea5e9', '#6366f1'],
      ['قاب موبایل', '#8b5cf6', '#22d3ee'],
      ['شارژر', '#facc15', '#f59e0b']
    ];

    return (
      '<div class="admin-head">' +
        '<div><h1>' + (editing ? 'ویرایش محصول' : 'افزودن محصول جدید') + '</h1><p>چندین تصویر، موجودی انبار و مشخصات را کامل وارد کنید</p></div>' +
        '<button class="btn btn-outline btn-sm" data-nav="#/admin/products">← بازگشت به لیست</button>' +
      '</div>' +

      '<form id="productForm" class="form-card">' +
        '<input type="hidden" name="id" value="' + (editing ? editing.id : '') + '">' +
        '<div class="form-grid">' +
          '<div class="field"><label>نام محصول *</label>' +
            '<input type="text" name="name" required value="' + esc(editing ? editing.name : '') + '" placeholder="مثلاً هدفون بلوتوثی"></div>' +
          '<div class="field"><label>برند</label>' +
            '<input type="text" name="brand" value="' + esc(editing ? editing.brand : '') + '" placeholder="مثلاً SoundX"></div>' +
          '<div class="field"><label>دسته‌بندی *</label>' +
            '<select name="category" required>' +
              DB.categories.map(c =>
                '<option value="' + c.id + '" ' + (editing && editing.category === c.id ? 'selected' : '') + '>' + c.icon + ' ' + esc(c.name) + '</option>'
              ).join('') +
            '</select></div>' +
          '<div class="field"><label>موجودی انبار (عدد) *</label>' +
            '<input type="number" name="stock" min="0" required value="' + (editing ? editing.stock : 10) + '"></div>' +
          '<div class="field"><label>قیمت فروش (تومان) *</label>' +
            '<input type="number" name="price" min="0" required value="' + (editing ? editing.price : '') + '"></div>' +
          '<div class="field"><label>قیمت قبل از تخفیف (اختیاری)</label>' +
            '<input type="number" name="oldPrice" min="0" value="' + (editing && editing.oldPrice ? editing.oldPrice : '') + '"></div>' +
          '<div class="field"><label>امتیاز (۱ تا ۵)</label>' +
            '<input type="number" name="rating" step="0.1" min="1" max="5" value="' + (editing ? (editing.rating || 4.5) : 4.5) + '"></div>' +
          '<div class="field"><label>تعداد فروش ثبت‌شده</label>' +
            '<input type="number" name="sold" min="0" value="' + (editing ? (editing.sold || 0) : 0) + '"></div>' +
          '<div class="field full"><label>توضیحات محصول</label>' +
            '<textarea name="desc" placeholder="ویژگی‌ها و توضیحات کامل...">' + esc(editing ? editing.desc : '') + '</textarea></div>' +
          '<div class="field full"><label class="f-check">' +
            '<input type="checkbox" name="featured" ' + (editing && editing.featured ? 'checked' : '') + '> نمایش در بخش محصولات ویژه</label></div>' +
        '</div>' +

        '<div style="margin-top:22px">' +
          '<label style="font-weight:700;font-size:.9rem;display:block;margin-bottom:10px">🖼️ تصاویر محصول (چند تصویر مجاز است)</label>' +

          /* باکس آپلود با ورودی فایل واقعی و قابل لمس مستقیم (بدون display:none) */
          '<div class="upload-box" id="uploadBox">' +
            '<input type="file" id="prodImagesInput" accept="image/*" multiple class="file-overlay">' +
            '<div class="ub-ico">📤</div>' +
            '<b>برای بارگذاری تصاویر کلیک کنید یا فایل‌ها را اینجا رها کنید</b>' +
            '<span>می‌توانید چندین تصویر را همزمان انتخاب کنید (فشرده‌سازی خودکار)</span>' +
          '</div>' +

          /* ورودی فایل مستقیم و قابل مشاهده برای وب‌ویوهای موبایل */
          '<div style="margin-top:12px; background:#faf9ff; border:1.5px solid var(--line); border-radius:12px; padding:12px;">' +
            '<div style="font-size:.8rem; font-weight:700; margin-bottom:6px;">📱 انتخاب مستقیم فایل تصویر (پشتیبانی کامل موبایل):</div>' +
            '<input type="file" id="prodImagesFallbackInput" accept="image/*" multiple ' +
              'style="display:block; width:100%; font-size:.85rem; padding:8px; border:1.5px solid var(--line); border-radius:10px; background:#fff; cursor:pointer;">' +
          '</div>' +

          '<div style="display:flex;gap:8px;margin-top:10px;flex-wrap:wrap">' +
            '<input type="text" id="imgUrlInput" placeholder="یا لینک مستقیم تصویر (https://...) را وارد کنید" ' +
              'style="flex:1;min-width:200px;padding:10px 13px;border-radius:11px;border:1.5px solid var(--line);background:#faf9ff;outline:none;font-size:.84rem">' +
            '<button type="button" class="btn btn-ghost btn-sm" id="addImgUrlBtn">+ افزودن از لینک</button>' +
          '</div>' +

          '<div style="margin-top:16px">' +
            '<div style="font-size:.8rem;font-weight:700;margin-bottom:8px;color:var(--muted)">🎨 یا انتخاب سریع از گالری تصاویر آماده:</div>' +
            '<div class="preset-grid">' +
              presetLabels.map((item, idx) =>
                '<div class="preset-item" data-preset="' + idx + '" title="' + item[0] + '">' +
                  imgHtml(ph(item[0], item[1], item[2]), item[0]) +
                '</div>'
              ).join('') +
            '</div>' +
          '</div>' +

          '<div class="img-preview" id="imgPreview"></div>' +
        '</div>' +

        '<div style="margin-top:22px">' +
          '<label style="font-weight:700;font-size:.9rem;display:block;margin-bottom:10px">📋 مشخصات فنی</label>' +
          '<div id="specsContainer"></div>' +
          '<button type="button" class="btn btn-ghost btn-sm" id="addSpecBtn" style="margin-top:6px">+ افزودن ردیف مشخصات</button>' +
        '</div>' +

        '<div style="display:flex;gap:10px;margin-top:24px;flex-wrap:wrap">' +
          '<button type="submit" class="btn btn-primary">💾 ذخیره محصول</button>' +
          '<button type="button" class="btn btn-outline" data-nav="#/admin/products">انصراف</button>' +
        '</div>' +
      '</form>'
    );
  }

  function renderProductImagesPreview() {
    const box = $('#imgPreview');
    if (!box) return;
    box.innerHTML = TEMP_IMAGES.map((img, i) =>
      '<div class="img-thumb">' +
        imgHtml(img, 'تصویر ' + fa(i + 1)) +
        '<button type="button" class="rm" data-rm-img="' + i + '">✕</button>' +
        (i === 0 ? '<span class="main-tag">تصویر اصلی</span>' : '') +
      '</div>'
    ).join('');
  }

  function renderSpecRows() {
    const c = $('#specsContainer');
    if (!c) return;
    if (!TEMP_SPECS.length) TEMP_SPECS.push({ k: '', v: '' });
    c.innerHTML = TEMP_SPECS.map((sp, i) =>
      '<div class="spec-row">' +
        '<input type="text" placeholder="عنوان (مثلاً وزن)" value="' + esc(sp.k) + '" data-spec-k="' + i + '">' +
        '<input type="text" placeholder="مقدار (مثلاً ۲۴۰ گرم)" value="' + esc(sp.v) + '" data-spec-v="' + i + '">' +
        '<button type="button" class="mini-btn danger" data-rm-spec="' + i + '">🗑️</button>' +
      '</div>'
    ).join('');
  }

  function adminCategories() {
    return (
      '<div class="admin-head"><div><h1>مدیریت دسته‌بندی‌ها</h1><p>افزودن و حذف دسته‌بندی محصولات</p></div></div>' +
      '<div class="panel" style="margin-bottom:22px"><div class="panel-body">' +
        '<form id="catForm" style="display:flex;gap:10px;flex-wrap:wrap;align-items:flex-end">' +
          '<div class="field" style="flex:1;min-width:160px"><label>نام دسته‌بندی</label><input type="text" id="catNameInput" required placeholder="مثلاً لوازم گیمینگ"></div>' +
          '<div class="field" style="width:120px"><label>آیکون (ایموجی)</label><input type="text" id="catIconInput" value="🎮" maxlength="4"></div>' +
          '<button type="submit" class="btn btn-primary">+ افزودن دسته</button>' +
        '</form>' +
      '</div></div>' +
      '<div class="panel"><div class="table-wrap"><table class="data">' +
        '<thead><tr><th>آیکون</th><th>نام دسته‌بندی</th><th>تعداد محصولات</th><th>عملیات</th></tr></thead>' +
        '<tbody>' +
          DB.categories.map(c => {
            const count = DB.products.filter(p => p.category === c.id).length;
            return '<tr>' +
              '<td style="font-size:1.4rem">' + c.icon + '</td>' +
              '<td><b>' + esc(c.name) + '</b></td>' +
              '<td>' + fa(count) + ' محصول</td>' +
              '<td><button class="mini-btn danger" data-del-cat="' + c.id + '" title="حذف">🗑️</button></td>' +
            '</tr>';
          }).join('') +
        '</tbody>' +
      '</table></div></div>'
    );
  }

  function adminOrders() {
    return (
      '<div class="admin-head"><div><h1>مدیریت سفارش‌ها</h1><p>تغییر وضعیت سفارش و مشاهده جزئیات مشتریان</p></div></div>' +
      '<div class="panel"><div class="table-wrap"><table class="data">' +
        '<thead><tr><th>کد پیگیری</th><th>مشتری</th><th>تلفن</th><th>آدرس</th><th>اقلام</th><th>مبلغ کل</th><th>وضعیت</th><th>حذف</th></tr></thead>' +
        '<tbody>' +
          (DB.orders.length
            ? DB.orders.slice().reverse().map(o =>
                '<tr>' +
                  '<td><b>' + esc(o.id) + '</b></td>' +
                  '<td>' + esc(o.customer.name) + '</td>' +
                  '<td>' + esc(o.customer.phone) + '</td>' +
                  '<td style="max-width:200px;font-size:.78rem">' + esc(o.customer.address) + '</td>' +
                  '<td>' + o.items.map(it => esc(it.name) + '×' + fa(it.qty)).join('، ') + '</td>' +
                  '<td><b>' + money(o.total) + '</b></td>' +
                  '<td><select data-order-status="' + o.id + '" style="padding:7px 10px;border-radius:9px;border:1.5px solid var(--line)">' +
                    Object.keys(STATUS).map(k =>
                      '<option value="' + k + '" ' + (o.status === k ? 'selected' : '') + '>' + STATUS[k].t + '</option>'
                    ).join('') +
                  '</select></td>' +
                  '<td><button class="mini-btn danger" data-del-order="' + o.id + '">🗑️</button></td>' +
                '</tr>'
              ).join('')
            : '<tr><td colspan="8" style="text-align:center;color:var(--muted)">سفارشی ثبت نشده است</td></tr>') +
        '</tbody>' +
      '</table></div></div>'
    );
  }

  function adminCoupons() {
    return (
      '<div class="admin-head"><div><h1>کدهای تخفیف</h1><p>ایجاد و مدیریت کدهای تخفیف فروشگاه</p></div></div>' +
      '<div class="panel" style="margin-bottom:22px"><div class="panel-body">' +
        '<form id="couponForm" style="display:flex;gap:10px;flex-wrap:wrap;align-items:flex-end">' +
          '<div class="field" style="flex:1;min-width:160px"><label>کد تخفیف</label><input type="text" id="couponCodeInput" required placeholder="مثلاً SPRING20" style="text-transform:uppercase"></div>' +
          '<div class="field" style="width:150px"><label>درصد تخفیف</label><input type="number" id="couponPctInput" min="1" max="90" required value="10"></div>' +
          '<button type="submit" class="btn btn-primary">+ افزودن کد</button>' +
        '</form>' +
      '</div></div>' +
      '<div class="panel"><div class="table-wrap"><table class="data">' +
        '<thead><tr><th>کد تخفیف</th><th>درصد تخفیف</th><th>وضعیت</th><th>عملیات</th></tr></thead>' +
        '<tbody>' +
          DB.coupons.map((c, i) =>
            '<tr>' +
              '<td><b>' + esc(c.code) + '</b></td>' +
              '<td>' + fa(c.percent) + '٪</td>' +
              '<td>' + (c.active ? '<span class="tag ok">فعال</span>' : '<span class="tag bad">غیرفعال</span>') + '</td>' +
              '<td><div class="row-actions">' +
                '<button class="btn btn-ghost btn-sm" data-toggle-coupon="' + i + '">' + (c.active ? 'غیرفعال کردن' : 'فعال کردن') + '</button>' +
                '<button class="mini-btn danger" data-del-coupon="' + i + '">🗑️</button>' +
              '</div></td>' +
            '</tr>'
          ).join('') +
        '</tbody>' +
      '</table></div></div>'
    );
  }

  function adminSettings() {
    const s = DB.settings;
    return (
      '<div class="admin-head"><div><h1>تنظیمات فروشگاه</h1><p>اطلاعات سایت، هزینه ارسال و رمز مدیریت</p></div></div>' +
      '<form id="settingsForm" class="form-card">' +
        '<div class="form-grid">' +
          '<div class="field"><label>نام سایت</label><input type="text" name="siteName" value="' + esc(s.siteName) + '" required></div>' +
          '<div class="field"><label>شعار سایت</label><input type="text" name="tagline" value="' + esc(s.tagline) + '"></div>' +
          '<div class="field"><label>تلفن تماس</label><input type="text" name="phone" value="' + esc(s.phone) + '"></div>' +
          '<div class="field"><label>ایمیل</label><input type="email" name="email" value="' + esc(s.email) + '"></div>' +
          '<div class="field full"><label>آدرس</label><input type="text" name="address" value="' + esc(s.address) + '"></div>' +
          '<div class="field"><label>هزینه ارسال (تومان)</label><input type="number" name="shippingCost" min="0" value="' + Number(s.shippingCost) + '"></div>' +
          '<div class="field"><label>سقف ارسال رایگان (تومان)</label><input type="number" name="freeShippingFrom" min="0" value="' + Number(s.freeShippingFrom) + '"></div>' +
          '<div class="field full"><label>عنوان بنر اصلی</label><input type="text" name="heroTitle" value="' + esc(s.heroTitle) + '"></div>' +
          '<div class="field full"><label>متن بنر اصلی</label><textarea name="heroText">' + esc(s.heroText) + '</textarea></div>' +
          '<div class="field"><label>رمز عبور پنل مدیریت</label><input type="text" name="adminPass" value="' + esc(s.adminPass) + '" required></div>' +
        '</div>' +
        '<button type="submit" class="btn btn-primary" style="margin-top:20px">💾 ذخیره تنظیمات</button>' +
      '</form>'
    );
  }

  /* ==================== Process Image File ==================== */
  function processImageFile(file) {
    return new Promise(resolve => {
      if (!file) { resolve(null); return; }

      const reader = new FileReader();
      reader.onload = ev => {
        const rawResult = String((ev.target && ev.target.result) || '');
        if (!rawResult || rawResult.indexOf('data:') !== 0) {
          resolve(null);
          return;
        }

        const img = new Image();
        img.onload = () => {
          try {
            const maxSide = 600;
            let w = img.naturalWidth || img.width || 500;
            let h = img.naturalHeight || img.height || 500;
            if (!w || !h) { resolve(rawResult); return; }

            if (w > maxSide || h > maxSide) {
              const scale = maxSide / Math.max(w, h);
              w = Math.max(1, Math.round(w * scale));
              h = Math.max(1, Math.round(h * scale));
            }

            const canvas = document.createElement('canvas');
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            if (!ctx) { resolve(rawResult); return; }

            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, w, h);
            ctx.drawImage(img, 0, 0, w, h);

            let out = '';
            try {
              out = canvas.toDataURL('image/jpeg', 0.78);
            } catch (err) {
              out = '';
            }

            if (out && out.indexOf('data:image/') === 0 && out.length > 60) {
              resolve(out);
            } else {
              resolve(rawResult);
            }
          } catch (err) {
            resolve(rawResult);
          }
        };

        img.onerror = () => {
          // در صورتی که مرورگر نتوانست دیکود کند ولی حجم فایل کم است، خود داده را نگه می‌داریم
          if (rawResult.length < 1500000) resolve(rawResult);
          else resolve(null);
        };

        img.src = rawResult;
      };

      reader.onerror = () => resolve(null);
      reader.readAsDataURL(file);
    });
  }

  /* ==================== Post-Render Listeners ==================== */
  function afterRender(seg) {
    const page = seg[0] || 'home';

    if (page === 'shop' || page === 'category') {
      applyShopFilters();
      ['fq', 'fcat', 'fprice', 'fsort', 'fstock'].forEach(id => {
        const el = $('#' + id);
        if (el) {
          el.addEventListener('input', applyShopFilters);
          el.addEventListener('change', applyShopFilters);
        }
      });
      const reset = $('#freset');
      if (reset) {
        reset.addEventListener('click', () => {
          const q = $('#fq'); if (q) q.value = '';
          const cat = $('#fcat'); if (cat) cat.value = '';
          const pr = $('#fprice'); if (pr) pr.value = '';
          const so = $('#fsort'); if (so) so.value = 'new';
          const st = $('#fstock'); if (st) st.checked = false;
          applyShopFilters();
        });
      }
    }

    if (page === 'product') {
      const input = $('#qtyInput');
      const dec = $('#qtyDec');
      const inc = $('#qtyInc');
      const addBtn = $('#pdAdd');

      if (dec && input) {
        dec.addEventListener('click', () => {
          const v = Math.max(1, Number(input.value || 1) - 1);
          input.value = v;
        });
      }
      if (inc && input) {
        inc.addEventListener('click', () => {
          const max = Number(input.max || 999);
          const v = Math.min(max, Number(input.value || 1) + 1);
          input.value = v;
        });
      }
      if (addBtn && input) {
        addBtn.addEventListener('click', () => {
          const pid = seg[1];
          addToCart(pid, Math.max(1, Number(input.value || 1)));
        });
      }

      const mainImg = $('#mainImage');
      document.querySelectorAll('[data-thumb]').forEach(th => {
        th.addEventListener('click', () => {
          const idx = Number(th.getAttribute('data-thumb'));
          if (mainImg && CURRENT_IMAGES[idx]) {
            mainImg.src = CURRENT_IMAGES[idx];
          }
          document.querySelectorAll('.pd-thumb').forEach(x => x.classList.remove('active'));
          th.classList.add('active');
        });
      });
    }

    if (page === 'cart') {
      const applyBtn = $('#applyCoupon');
      if (applyBtn) {
        applyBtn.addEventListener('click', () => {
          const code = ($('#couponInput') ? $('#couponInput').value : '').trim().toUpperCase();
          if (!code) {
            COUPON = null;
            render();
            return;
          }
          const found = DB.coupons.find(c => c.code.toUpperCase() === code && c.active);
          if (found) {
            COUPON = found;
            toast('🎉 کد تخفیف ' + fa(found.percent) + '٪ اعمال شد');
          } else {
            COUPON = null;
            toast('کد تخفیف نامعتبر یا غیرفعال است', 'bad');
          }
          render();
        });
      }
    }

    if (page === 'checkout') {
      const form = $('#checkoutForm');
      if (form) {
        form.addEventListener('submit', e => {
          e.preventDefault();
          const fd = new FormData(form);
          const { items, subtotal, discount, shipping, total } = cartDetails();
          if (!items.length) return;

          const orderId = 'TJ-' + Math.floor(10000000 + Math.random() * 89999999);
          const order = {
            id: orderId,
            customer: {
              name: String(fd.get('name') || '').trim(),
              phone: String(fd.get('phone') || '').trim(),
              address: String(fd.get('address') || '').trim(),
              postal: String(fd.get('postal') || '').trim(),
              email: String(fd.get('email') || '').trim(),
              note: String(fd.get('note') || '').trim()
            },
            items: items.map(it => ({
              id: it.product.id,
              name: it.product.name,
              price: it.product.price,
              qty: it.qty
            })),
            subtotal,
            discount,
            shipping,
            total,
            status: 'pending',
            createdAt: Date.now()
          };

          items.forEach(it => {
            const p = findProduct(it.product.id);
            if (p) {
              p.stock = Math.max(0, p.stock - it.qty);
              p.sold = Number(p.sold || 0) + it.qty;
            }
          });

          DB.orders.push(order);
          saveDB();
          CART = [];
          COUPON = null;
          saveCart();
          location.hash = '#/success/' + orderId;
        });
      }
    }

    if (page === 'track') {
      const btn = $('#trackBtn');
      if (btn) {
        btn.addEventListener('click', () => {
          const code = ($('#trackCode') ? $('#trackCode').value : '').trim().toUpperCase();
          const res = $('#trackResult');
          if (!res) return;
          const o = DB.orders.find(x => x.id.toUpperCase() === code);
          if (!o) {
            res.innerHTML = '<div class="tag bad" style="padding:10px 14px">سفارشی با این کد یافت نشد</div>';
            return;
          }
          const st = STATUS[o.status] || STATUS.pending;
          res.innerHTML =
            '<div style="border:1.5px solid var(--line);border-radius:14px;padding:16px;background:#faf9ff">' +
              '<div style="display:flex;justify-content:space-between;margin-bottom:8px">' +
                '<b>کد سفارش: ' + esc(o.id) + '</b>' +
                '<span class="tag ' + st.c + '">' + st.t + '</span>' +
              '</div>' +
              '<div style="font-size:.82rem;color:var(--muted)">مشتری: ' + esc(o.customer.name) + ' — ' + esc(o.customer.phone) + '</div>' +
              '<div style="font-size:.82rem;margin:8px 0">آدرس: ' + esc(o.customer.address) + '</div>' +
              '<div style="font-size:.85rem;font-weight:700;color:var(--purple-dark)">مبلغ کل: ' + money(o.total) + '</div>' +
            '</div>';
        });
      }
    }

    if (page === 'admin') {
      const tab = seg[1] || 'dashboard';

      const loginForm = $('#adminLoginForm');
      if (loginForm) {
        loginForm.addEventListener('submit', e => {
          e.preventDefault();
          const val = $('#adminPassInput') ? $('#adminPassInput').value : '';
          if (val === DB.settings.adminPass) {
            localStorage.setItem(LS_AUTH, '1');
            toast('✅ خوش آمدید');
            render();
          } else {
            toast('رمز عبور اشتباه است', 'bad');
          }
        });
      }

      const logout = $('#logoutBtn');
      if (logout) {
        logout.addEventListener('click', () => {
          localStorage.removeItem(LS_AUTH);
          location.hash = '#/';
        });
      }

      if (tab === 'product') {
        renderProductImagesPreview();
        renderSpecRows();

        const uploadBox = $('#uploadBox');
        const fileInputOverlay = $('#prodImagesInput');
        const fileInputFallback = $('#prodImagesFallbackInput');

        const handleFiles = async (files) => {
          const arr = Array.from(files || []);
          if (!arr.length) return;
          toast('در حال پردازش ' + fa(arr.length) + ' تصویر...', 'ok');

          let added = 0;
          for (let i = 0; i < arr.length; i++) {
            const dataUrl = await processImageFile(arr[i]);
            if (dataUrl) {
              TEMP_IMAGES.push(dataUrl);
              added++;
              renderProductImagesPreview();
            }
          }

          if (added > 0) {
            toast('✅ ' + fa(added) + ' تصویر با موفقیت بارگذاری شد');
          } else {
            toast('❌ بارگذاری تصویر ناموفق بود؛ فرمت تصویر را بررسی کنید', 'bad');
          }
        };

        const bindFileInput = (inp) => {
          if (!inp) return;
          const onChange = () => {
            if (inp.files && inp.files.length) {
              const filesCopy = Array.from(inp.files);
              inp.value = '';
              handleFiles(filesCopy);
            }
          };
          inp.addEventListener('change', onChange);
          inp.addEventListener('input', onChange);
        };

        bindFileInput(fileInputOverlay);
        bindFileInput(fileInputFallback);

        if (uploadBox) {
          uploadBox.addEventListener('dragover', e => {
            e.preventDefault();
            uploadBox.classList.add('dragover');
          });
          uploadBox.addEventListener('dragleave', () => {
            uploadBox.classList.remove('dragover');
          });
          uploadBox.addEventListener('drop', e => {
            e.preventDefault();
            uploadBox.classList.remove('dragover');
            if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length) {
              handleFiles(e.dataTransfer.files);
            }
          });
        }

        /* افزودن از لینک */
        const addImgUrlBtn = $('#addImgUrlBtn');
        const imgUrlInput = $('#imgUrlInput');
        if (addImgUrlBtn && imgUrlInput) {
          addImgUrlBtn.addEventListener('click', () => {
            const url = imgUrlInput.value.trim();
            if (!url) return;
            TEMP_IMAGES.push(url);
            imgUrlInput.value = '';
            renderProductImagesPreview();
            toast('✅ لینک تصویر اضافه شد');
          });
        }

        /* انتخاب از گالری آماده */
        const presetData = [
          ph('هدفون', '#7c3aed', '#2563eb'),
          ph('پاوربانک', '#2563eb', '#38bdf8'),
          ph('ساعت هوشمند', '#f59e0b', '#facc15'),
          ph('کیبورد', '#5b21b6', '#7c3aed'),
          ph('ماوس', '#a855f7', '#ec4899'),
          ph('اسپیکر', '#0ea5e9', '#6366f1'),
          ph('قاب موبایل', '#8b5cf6', '#22d3ee'),
          ph('شارژر', '#facc15', '#f59e0b')
        ];
        document.querySelectorAll('[data-preset]').forEach(el => {
          el.addEventListener('click', () => {
            const idx = Number(el.getAttribute('data-preset'));
            if (presetData[idx]) {
              TEMP_IMAGES.push(presetData[idx]);
              renderProductImagesPreview();
              toast('✅ تصویر آماده اضافه شد');
            }
          });
        });

        /* Paste تصویر از کلیپ‌بورد */
        const onPaste = (ev) => {
          const items = ev.clipboardData && ev.clipboardData.items ? Array.from(ev.clipboardData.items) : [];
          const files = [];
          items.forEach(it => {
            if (it.kind === 'file' && it.type && it.type.indexOf('image/') === 0) {
              const f = it.getAsFile();
              if (f) files.push(f);
            }
          });
          if (files.length) {
            ev.preventDefault();
            handleFiles(files);
          }
        };
        document.addEventListener('paste', onPaste);

        /* مشخصات */
        const addSpecBtn = $('#addSpecBtn');
        if (addSpecBtn) {
          addSpecBtn.addEventListener('click', () => {
            TEMP_SPECS.push({ k: '', v: '' });
            renderSpecRows();
          });
        }

        const pForm = $('#productForm');
        if (pForm) {
          pForm.addEventListener('submit', e => {
            e.preventDefault();
            const fd = new FormData(pForm);
            const pid = String(fd.get('id') || '');
            const name = String(fd.get('name') || '').trim();
            const brand = String(fd.get('brand') || '').trim();
            const category = String(fd.get('category') || '');
            const stock = Math.max(0, Number(fd.get('stock') || 0));
            const price = Math.max(0, Number(fd.get('price') || 0));
            const oldPrice = Math.max(0, Number(fd.get('oldPrice') || 0));
            const rating = Math.max(1, Math.min(5, Number(fd.get('rating') || 4.5)));
            const sold = Math.max(0, Number(fd.get('sold') || 0));
            const desc = String(fd.get('desc') || '').trim();
            const featured = fd.get('featured') === 'on';

            const specs = TEMP_SPECS
              .map(s => ({ k: s.k.trim(), v: s.v.trim() }))
              .filter(s => s.k && s.v);

            const images = TEMP_IMAGES.length
              ? TEMP_IMAGES.slice()
              : [ph(name || 'محصول', '#7c3aed', '#2563eb')];

            if (pid) {
              const p = findProduct(pid);
              if (p) {
                p.name = name;
                p.brand = brand;
                p.category = category;
                p.stock = stock;
                p.price = price;
                p.oldPrice = oldPrice;
                p.rating = rating;
                p.sold = sold;
                p.desc = desc;
                p.featured = featured;
                p.specs = specs;
                p.images = images;
              }
              if (saveDB()) toast('✅ محصول ویرایش شد');
            } else {
              const newId = 'p' + Date.now().toString(36);
              DB.products.unshift({
                id: newId,
                name, brand, category, stock, price, oldPrice,
                rating, sold, desc, featured, specs, images,
                createdAt: Date.now()
              });
              if (saveDB()) toast('✅ محصول جدید اضافه شد');
            }
            location.hash = '#/admin/products';
          });
        }
      }

      const catForm = $('#catForm');
      if (catForm) {
        catForm.addEventListener('submit', e => {
          e.preventDefault();
          const name = String($('#catNameInput') ? $('#catNameInput').value : '').trim();
          const icon = String($('#catIconInput') ? $('#catIconInput').value : '📦').trim() || '📦';
          if (!name) return;
          DB.categories.push({ id: 'c' + Date.now().toString(36), name, icon });
          saveDB();
          toast('✅ دسته‌بندی اضافه شد');
          render();
        });
      }

      if (tab === 'orders') {
        document.querySelectorAll('[data-order-status]').forEach(sel => {
          sel.addEventListener('change', () => {
            const oid = sel.getAttribute('data-order-status');
            const o = DB.orders.find(x => x.id === oid);
            if (o) {
              o.status = sel.value;
              saveDB();
              toast('وضعیت سفارش به‌روزرسانی شد');
            }
          });
        });
      }

      const couponForm = $('#couponForm');
      if (couponForm) {
        couponForm.addEventListener('submit', e => {
          e.preventDefault();
          const code = String($('#couponCodeInput') ? $('#couponCodeInput').value : '').trim().toUpperCase();
          const percent = Math.max(1, Math.min(90, Number($('#couponPctInput') ? $('#couponPctInput').value : 10)));
          if (!code) return;
          if (DB.coupons.some(c => c.code.toUpperCase() === code)) {
            toast('این کد قبلاً وجود دارد', 'warn');
            return;
          }
          DB.coupons.push({ code, percent, active: true });
          saveDB();
          toast('✅ کد تخفیف اضافه شد');
          render();
        });
      }

      const settingsForm = $('#settingsForm');
      if (settingsForm) {
        settingsForm.addEventListener('submit', e => {
          e.preventDefault();
          const fd = new FormData(settingsForm);
          DB.settings.siteName = String(fd.get('siteName') || '').trim() || 'طاها جانبی';
          DB.settings.tagline = String(fd.get('tagline') || '').trim();
          DB.settings.phone = String(fd.get('phone') || '').trim();
          DB.settings.email = String(fd.get('email') || '').trim();
          DB.settings.address = String(fd.get('address') || '').trim();
          DB.settings.shippingCost = Math.max(0, Number(fd.get('shippingCost') || 0));
          DB.settings.freeShippingFrom = Math.max(0, Number(fd.get('freeShippingFrom') || 0));
          DB.settings.heroTitle = String(fd.get('heroTitle') || '').trim();
          DB.settings.heroText = String(fd.get('heroText') || '').trim();
          const pass = String(fd.get('adminPass') || '').trim();
          if (pass) DB.settings.adminPass = pass;
          if (saveDB()) toast('✅ تنظیمات ذخیره شد');
          render();
        });
      }
    }
  }

  /* ==================== Global Event Delegation ==================== */
  document.addEventListener('click', e => {
    const target = e.target instanceof Element ? e.target : null;
    if (!target) return;

    // اگر روی ورودی‌های فایل کلیک شد، اجازه بده خود مرورگر پنجره انتخاب فایل را باز کند
    if (target.id === 'prodImagesInput' || target.id === 'prodImagesFallbackInput') return;
    if (target.closest('#prodImagesInput') || target.closest('#prodImagesFallbackInput')) return;

    const addBtn = target.closest('[data-add]');
    if (addBtn) {
      e.stopPropagation();
      addToCart(addBtn.getAttribute('data-add'), 1);
      return;
    }

    const wishBtn = target.closest('[data-wish]');
    if (wishBtn) {
      e.stopPropagation();
      toggleWish(wishBtn.getAttribute('data-wish'));
      return;
    }

    const rmImg = target.closest('[data-rm-img]');
    if (rmImg) {
      const idx = Number(rmImg.getAttribute('data-rm-img'));
      TEMP_IMAGES.splice(idx, 1);
      renderProductImagesPreview();
      return;
    }

    const rmSpec = target.closest('[data-rm-spec]');
    if (rmSpec) {
      const idx = Number(rmSpec.getAttribute('data-rm-spec'));
      TEMP_SPECS.splice(idx, 1);
      if (!TEMP_SPECS.length) TEMP_SPECS.push({ k: '', v: '' });
      renderSpecRows();
      return;
    }

    const delProd = target.closest('[data-del-product]');
    if (delProd) {
      const id = delProd.getAttribute('data-del-product');
      if (confirm('آیا از حذف این محصول مطمئن هستید؟')) {
        DB.products = DB.products.filter(p => p.id !== id);
        CART = CART.filter(i => i.id !== id);
        saveDB();
        saveCart();
        toast('محصول حذف شد');
        render();
      }
      return;
    }

    const delCat = target.closest('[data-del-cat]');
    if (delCat) {
      const id = delCat.getAttribute('data-del-cat');
      if (DB.products.some(p => p.category === id)) {
        toast('ابتدا محصولات این دسته را جابه‌جا یا حذف کنید', 'warn');
        return;
      }
      if (confirm('حذف این دسته‌بندی؟')) {
        DB.categories = DB.categories.filter(c => c.id !== id);
        saveDB();
        toast('دسته‌بندی حذف شد');
        render();
      }
      return;
    }

    const delOrder = target.closest('[data-del-order]');
    if (delOrder) {
      const id = delOrder.getAttribute('data-del-order');
      if (confirm('حذف این سفارش؟')) {
        DB.orders = DB.orders.filter(o => o.id !== id);
        saveDB();
        toast('سفارش حذف شد');
        render();
      }
      return;
    }

    const toggleCoupon = target.closest('[data-toggle-coupon]');
    if (toggleCoupon) {
      const idx = Number(toggleCoupon.getAttribute('data-toggle-coupon'));
      if (DB.coupons[idx]) {
        DB.coupons[idx].active = !DB.coupons[idx].active;
        saveDB();
        render();
      }
      return;
    }

    const delCoupon = target.closest('[data-del-coupon]');
    if (delCoupon) {
      const idx = Number(delCoupon.getAttribute('data-del-coupon'));
      if (confirm('حذف این کد تخفیف؟')) {
        DB.coupons.splice(idx, 1);
        saveDB();
        toast('کد تخفیف حذف شد');
        render();
      }
      return;
    }

    const incBtn = target.closest('[data-inc]');
    if (incBtn) {
      const id = incBtn.getAttribute('data-inc');
      const it = CART.find(x => x.id === id);
      if (it) setQty(id, it.qty + 1);
      render();
      return;
    }

    const decBtn = target.closest('[data-dec]');
    if (decBtn) {
      const id = decBtn.getAttribute('data-dec');
      const it = CART.find(x => x.id === id);
      if (it) setQty(id, it.qty - 1);
      render();
      return;
    }

    const rmCart = target.closest('[data-remove]');
    if (rmCart) {
      const id = rmCart.getAttribute('data-remove');
      setQty(id, 0);
      render();
      return;
    }

    const navEl = target.closest('[data-nav]');
    if (navEl) {
      e.preventDefault();
      location.hash = navEl.getAttribute('data-nav');
    }
  });

  document.addEventListener('change', e => {
    const target = e.target instanceof Element ? e.target : null;
    if (!target) return;

    const qtyIn = target.closest('[data-qty-input]');
    if (qtyIn) {
      const id = qtyIn.getAttribute('data-qty-input');
      setQty(id, Number(qtyIn.value || 1));
      render();
      return;
    }

    const sk = target.closest('[data-spec-k]');
    if (sk) {
      const idx = Number(sk.getAttribute('data-spec-k'));
      if (TEMP_SPECS[idx]) TEMP_SPECS[idx].k = sk.value;
      return;
    }

    const sv = target.closest('[data-spec-v]');
    if (sv) {
      const idx = Number(sv.getAttribute('data-spec-v'));
      if (TEMP_SPECS[idx]) TEMP_SPECS[idx].v = sv.value;
    }
  });

  document.addEventListener('input', e => {
    const target = e.target instanceof Element ? e.target : null;
    if (!target) return;

    const sk = target.closest('[data-spec-k]');
    if (sk) {
      const idx = Number(sk.getAttribute('data-spec-k'));
      if (TEMP_SPECS[idx]) TEMP_SPECS[idx].k = sk.value;
      return;
    }

    const sv = target.closest('[data-spec-v]');
    if (sv) {
      const idx = Number(sv.getAttribute('data-spec-v'));
      if (TEMP_SPECS[idx]) TEMP_SPECS[idx].v = sv.value;
    }
  });

  document.addEventListener('keydown', e => {
    if (e.key === 'Enter') {
      const target = e.target instanceof Element ? e.target : null;
      if (target && target.id === 'searchInput') {
        e.preventDefault();
        const q = target.value.trim();
        location.hash = q ? '#/shop?q=' + encodeURIComponent(q) : '#/shop';
      }
    }
  });

  window.addEventListener('hashchange', render);

  /* ==================== Init ==================== */
  if (!location.hash) location.hash = '#/';
  render();
})();
</script>
</body>
</html>
