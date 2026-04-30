<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: sans-serif; background: #f5f5f5; }
    #bar { display: flex; gap: 8px; padding: 10px; background: #fff; border-bottom: 1px solid #ddd; }
    #bar input { flex: 1; padding: 6px 10px; font-size: 14px; border: 1px solid #ccc; border-radius: 6px; }
    #bar button { padding: 6px 14px; font-size: 14px; border: 1px solid #ccc; border-radius: 6px; cursor: pointer; }
    iframe { width: 100%; height: calc(100vh - 50px); border: none; display: block; }
    #placeholder { display: flex; align-items: center; justify-content: center; height: calc(100vh - 50px); color: #888; }
  </style>
</head>
<body>
  <div id="bar">
    <input id="url" type="text" placeholder="Enter URL, e.g. https://example.com" />
    <button onclick="load()">Go</button>
    <button onclick="clear()">Clear</button>
  </div>
  <div id="placeholder">Enter a URL above and press Go</div>
  <script>
    function load() {
      let url = document.getElementById('url').value.trim();
      if (!url) return;
      if (!/^https?:\/\//i.test(url)) url = 'https://' + url;
      document.getElementById('placeholder').remove();
      const f = document.createElement('iframe');
      f.src = url;
      f.setAttribute('sandbox', 'allow-scripts allow-same-origin allow-forms allow-popups');
      document.body.appendChild(f);
    }
    function clear() {
      document.getElementById('url').value = '';
      const f = document.querySelector('iframe');
      if (f) f.remove();
      document.body.innerHTML += '<div id="placeholder">Enter a URL above and press Go</div>';
    }
    document.getElementById('url').addEventListener('keydown', e => { if (e.key === 'Enter') load(); });
  </script>
</body>
</html>
