<!DOCTYPE html>
<html lang="en" dir="ltr" data-live="0">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>BOLTX</title>
<meta name="description" content="BOLTX – official links">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@800;900&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg1:#3b0a6b;
  --bg2:#6a1fc4;
  --bg3:#9b4dff;
  --text:#ffffff;
  --muted:#e4d3ff;
  --card:rgba(255,255,255,.12);
  --card-border:rgba(255,255,255,.28);
  --kick:#53fc18;
  --yt:#ff2a2a;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg1:#2a0650;--bg2:#5518a8;--bg3:#8a3ff0;}
}
:root[data-theme="dark"]{--bg1:#2a0650;--bg2:#5518a8;--bg3:#8a3ff0;}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{
  min-height:100vh;
  font-family:'Inter',system-ui,-apple-system,'Segoe UI',Arial,sans-serif;
  color:var(--text);
  background:var(--bg2);
  background:radial-gradient(circle at 20% 10%,var(--bg3) 0%,var(--bg2) 40%,var(--bg1) 100%);
  display:flex;justify-content:center;
  padding:48px 20px;
}
main{width:100%;max-width:560px;text-align:center}
h1{
  font-family:'Orbitron','Arial Black',Impact,sans-serif;
  font-weight:900;
  font-size:clamp(3rem,16vw,5.5rem);
  letter-spacing:.08em;
  text-transform:uppercase;
  text-shadow:0 0 28px rgba(255,255,255,.35),0 6px 0 rgba(0,0,0,.18);
  margin-bottom:14px;
}
.email{
  display:inline-block;
  color:var(--muted);
  text-decoration:none;
  font-size:1.05rem;
  font-weight:500;
  padding:10px 18px;
  border-radius:999px;
  background:var(--card);
  border:1px solid var(--card-border);
  word-break:break-a
