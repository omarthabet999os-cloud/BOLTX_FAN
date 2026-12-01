cd /mnt/user-data/outputs && python3 - <<'EOF'
import re,json
s=open('boltx.html',encoding='utf-8').read()
m=re.search(r'<script id="app">.*?</script>',s,flags=re.S)
app=m.group(0)[len('<script id="app">'):-len('</script>')]
tmpl=s[:m.start()]+'<script id="app">@@APP@@</script>'+s[m.end():]
tmpl=tmpl.replace('data-live="0"','data-live="@@LIVE@@"',1)
stops='<stop offset="0" stop-color="#feda75"/><stop offset=".25" stop-color="#fa7e1e"/><stop offset=".5" stop-color="#d62976"/><stop offset=".75" stop-color="#962fbf"/><stop offset="1" stop-color="#4f5bd5"/>'
big=('<svg class="igsvg" viewBox="0 0 260 44" role="img" aria-label="Instagram"><defs><linearGradient id="igg" gradientUnits="userSpaceOnUse" x1="20" y1="40" x2="240" y2="4">'+stops+
'</linearGradient></defs><text x="130" y="33" text-anchor="middle" font-family="Orbitron,\'Arial Black\',sans-serif" font-size="32" font-weight="800" fill="url(#igg)">Instagram</text></svg>')
small=('<svg class="igbtn" viewBox="0 0 62 12" role="img" aria-label="GO EXPLOR"><defs><linearGradient id="igb" gradientUnits="userSpaceOnUse" x1="0" y1="12" x2="62" y2="0">'+stops+
'</linearGradient></defs><text x="31" y="9.5" text-anchor="middle" font-family="Inter,Arial,sans-serif" font-size="10.4" font-weight="700" fill="url(#igb)">GO EXPLOR</text></svg>')
assert '<h2>Instagram</h2>' in tmpl and '>GO EXPLOR</a>' in tmpl
tmpl=tmpl.replace('<h2>Instagram</h2>','<h2>'+big+'</h2>',1)
tmpl=tmpl.replace('>GO EXPLOR</a>','>'+small+'</a>',1)
tmpl=tmpl.replace('footer{','.igsvg{display:block;margin:0 auto;width:230px;max-width:100%;height:auto}\n.card a.cardbtn.x svg{display:block;width:62px;height:12px}\nfooter{',1)
T=json.dumps(tmpl).replace('<','\\u003c')
app=re.sub(r'var T=.*?;\n  var root',lambda _:'var T='+T+';\n  var root',app,count=1,flags=re.S)
open('boltx.html','w',encoding='utf-8').write(tmpl.replace('@@LIVE@@','0').replace('@@APP@@',app))
print('ok')
EOF
