<!--
How to use
1) Save this file as index.html
2) Upload it to GitHub Pages or any static host
3) It will auto-redirect to your Play Store app page
-->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Opening…</title>
  <meta http-equiv="refresh" content="3;url=https://play.google.com/store/apps/details?id=com.niotron.sharukhalam356.TicTacToe" />
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;display:flex;min-height:100dvh;align-items:center;justify-content:center;margin:0;background:#0b1220;color:#fff}
    .card{max-width:680px;width:92%;background:#111a2b;border-radius:24px;padding:28px;box-shadow:0 10px 30px rgba(0,0,0,.35)}
    h1{font-size:1.25rem;margin:0 0 .5rem}
    p{opacity:.9;margin:.35rem 0}
    .tiny{opacity:.65;font-size:.9rem;margin-top:.75rem}
    a{color:#7ec8ff}
    .spinner{width:22px;height:22px;border:3px solid rgba(255,255,255,.25);border-top-color:#fff;border-radius:50%;animation:spin .9s linear infinite;display:inline-block;vertical-align:-3px;margin-right:8px}
    @keyframes spin{to{transform:rotate(360deg)}}
  </style>
  <script>
    (function(){
      const APP_ID = "com.niotron.sharukhalam356.TicTacToe";
      const playWeb = `https://play.google.com/store/apps/details?id=${APP_ID}`;
      const playIntent = `intent://details?id=${APP_ID}#Intent;scheme=market;package=com.android.vending;end`;
      const ua = navigator.userAgent || "";
      const isAndroid = /Android/i.test(ua);
      function openURL(url){
        try { window.location.replace(url); }
        catch(e){ window.location.href = url; }
      }
      function kickOut(){
        if(isAndroid){
          openURL(playIntent);
          setTimeout(()=>openURL(playWeb), 900);
        } else {
          openURL(playWeb);
        }
      }
      window.addEventListener('load', function(){
        setTimeout(kickOut, 120);
      });
    })();
  </script>
</head>
<body>
  <div class="card">
    <h1><span class="spinner"></span> Opening the app page…</h1>
    <p>If nothing happens, <a href="https://play.google.com/store/apps/details?id=com.niotron.sharukhalam356.TicTacToe" rel="noopener">tap here</a>.</p>
    <p class="tiny">Tip: Share or bookmark this link. On Android it opens Play Store, otherwise the web page.</p>
    <noscript>
      <p>JavaScript is required for auto-redirect. Please click this link: <a href="https://play.google.com/store/apps/details?id=com.niotron.sharukhalam356.TicTacToe" rel="noopener">Open on Google Play</a></p>
    </noscript>
  </div>
</body>
</html>
