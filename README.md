"""build.py - generates the 3 animated SVGs for the profile README.
Usage:  python build.py   ->  creates assets/about.svg, assets/currently.svg, assets/stack.svg
"""
import os, random
os.makedirs("assets", exist_ok=True)
random.seed(7)
F = "'Fira Code','JetBrains Mono',Consolas,'Courier New',monospace"
SANS = "'Segoe UI','Inter',Helvetica,Arial,sans-serif"
DEFS = '''<defs>
<linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#0d1117"/><stop offset="1" stop-color="#1a1033"/></linearGradient>
<linearGradient id="acc" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#6C63FF"/><stop offset="1" stop-color="#F472B6"/></linearGradient>
</defs>'''

# ---------- ABOUT (terminal) ----------
W,H=900,330
lines=[("$ whoami","p"),("Sujith S  —  Full-Stack Developer","o"),
("$ cat location.txt","p"),("India  ·  open to remote work","o"),
("$ cat education.txt","p"),("MCA  ·  NMAM Institute of Technology, Nitte University  (2025)","o"),
("$ echo $PASSION","p"),("design + code + AI  =  products people enjoy using","o"),
("$ cat lookingfor.txt","p"),("collabs on MERN + AI projects  →  say hi!","o")]
cw=9.0
out=[f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">',DEFS]
out.append(f'<rect x="1" y="1" width="{W-2}" height="{H-2}" rx="16" fill="url(#bg)" stroke="url(#acc)" stroke-width="2"/>')
out.append(f'<rect x="1" y="1" width="{W-2}" height="40" rx="16" fill="#ffffff" fill-opacity="0.05"/>')
for i,c in enumerate(["#FF5F56","#FFBD2E","#27C93F"]):
    out.append(f'<circle cx="{28+i*22}" cy="21" r="6" fill="{c}"/>')
out.append(f'<text x="{W/2}" y="26" text-anchor="middle" font-family="{F}" font-size="13" fill="#8b949e">sujith@portfolio: ~/about</text>')
for cx,cy,r,col,d in [(790,110,60,"#6C63FF",7),(840,250,45,"#F472B6",9)]:
    out.append(f'<circle cx="{cx}" cy="{cy}" r="{r}" fill="{col}" opacity="0.10"><animate attributeName="cy" values="{cy};{cy-18};{cy}" dur="{d}s" repeatCount="indefinite"/></circle>')
t=0.6; y=76; ly=26
last=None
for i,(txt,k) in enumerate(lines):
    col="#A78BFA" if k=="p" else "#E6EDF3"
    wpx=len(txt)*cw+6
    n=len(txt)
    dur=max(0.5,n*0.045)
    vals=";".join(f"{min(wpx,j*cw):.1f}" for j in range(n+1))
    kt=";".join(f"{j/n:.4f}" for j in range(n+1))
    cid=f"c{i}"
    out.append(f'<clipPath id="{cid}"><rect x="30" y="{y-18}" width="0" height="26"><animate attributeName="width" values="{vals}" keyTimes="{kt}" calcMode="discrete" begin="{t:.2f}s" dur="{dur:.2f}s" fill="freeze"/></rect></clipPath>')
    esc=txt.replace("&","&amp;")
    wt="700" if k=="o" and i==1 else "400"
    out.append(f'<text x="30" y="{y}" clip-path="url(#{cid})" font-family="{F}" font-size="15" font-weight="{wt}" fill="{col}" xml:space="preserve">{esc}</text>')
    last=(30+len(txt)*cw+4,y-14,t+dur)
    t+=dur+0.35; y+=ly+ (6 if k=="o" else 0)
cx,cy,ct=last
out.append(f'<rect x="{cx:.1f}" y="{cy}" width="9" height="18" fill="#F472B6" opacity="0"><animate attributeName="opacity" values="1;0;1" dur="1s" begin="{ct:.2f}s" repeatCount="indefinite"/></rect>')
out.append('</svg>')
open("assets/about.svg","w",encoding="utf-8").write("\n".join(out))


# ================= CURRENTLY: AI LAB =================
W,H=900,410
o=[f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">',DEFS]
o.append(f'<rect x="1" y="1" width="{W-2}" height="{H-2}" rx="16" fill="url(#bg)" stroke="url(#acc)" stroke-width="2"/>')
# header text
o.append(f'<text x="32" y="46" font-family="{F}" font-size="13" letter-spacing="3" fill="#A78BFA">// CURRENTLY</text>')
o.append(f'<text x="32" y="86" font-family="{SANS}" font-size="30" font-weight="800" fill="#F0F6FC">Training on <tspan fill="url(#acc)">AI</tspan><animate attributeName="opacity" values="0;1" dur="1s" fill="freeze"/></text>')
o.append(f'<text x="32" y="112" font-family="{F}" font-size="13" fill="#8b949e">building and learning, one model at a time</text>')
# neural net
layers=[(470,3),(580,5),(690,5),(800,3)]
pts=[]
for x,n in layers:
    top,bot=26,104
    ys=[ (top+bot)/2 ] if n==1 else [top+(bot-top)*i/(n-1) for i in range(n)]
    pts.append([(x,y) for y in ys])
edges=[]
for a in range(len(pts)-1):
    for p in pts[a]:
        for q in pts[a+1]:
            edges.append((p,q)); o.append(f'<line x1="{p[0]}" y1="{p[1]:.1f}" x2="{q[0]}" y2="{q[1]:.1f}" stroke="#6C63FF" stroke-opacity="0.22" stroke-width="1"/>')
for (p,q) in random.sample(edges,16):
    d=random.uniform(1.8,3.2); b=random.uniform(0,3)
    col=random.choice(["#F472B6","#A78BFA","#61DAFB"])
    o.append(f'<circle r="3" fill="{col}" opacity="0"><animate attributeName="cx" values="{p[0]};{q[0]}" dur="{d:.2f}s" begin="{b:.2f}s" repeatCount="indefinite"/><animate attributeName="cy" values="{p[1]:.1f};{q[1]:.1f}" dur="{d:.2f}s" begin="{b:.2f}s" repeatCount="indefinite"/><animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.15;0.85;1" dur="{d:.2f}s" begin="{b:.2f}s" repeatCount="indefinite"/></circle>')
for li,l in enumerate(pts):
    for ni,(x,y) in enumerate(l):
        c="#F472B6" if li in(0,3) else "#A78BFA"
        o.append(f'<circle cx="{x}" cy="{y:.1f}" r="6" fill="#0d1117" stroke="{c}" stroke-width="2"><animate attributeName="r" values="5;7.5;5" dur="{2+0.3*ni}s" begin="{0.4*li}s" repeatCount="indefinite"/></circle>')
o.append(f'<text x="470" y="124" text-anchor="middle" font-family="{F}" font-size="10" fill="#8b949e">input</text><text x="800" y="124" text-anchor="middle" font-family="{F}" font-size="10" fill="#8b949e">output</text>')

def panel(x,y,w,h,col,title,tag):
    s=f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="14" fill="{col}" fill-opacity="0.07" stroke="{col}" stroke-opacity="0.45"/>'
    s+=f'<circle cx="{x+26}" cy="{y+28}" r="10" fill="{col}" opacity="0.3"><animate attributeName="r" values="6;13;6" dur="2s" repeatCount="indefinite"/><animate attributeName="opacity" values="0.5;0;0.5" dur="2s" repeatCount="indefinite"/></circle><circle cx="{x+26}" cy="{y+28}" r="5" fill="{col}"/>'
    s+=f'<text x="{x+44}" y="{y+33}" font-family="{F}" font-size="13" letter-spacing="3" font-weight="700" fill="{col}">{title}</text>'
    s+=f'<text x="{x+w-20}" y="{y+33}" text-anchor="end" font-family="{F}" font-size="11" fill="#8b949e">{tag}</text>'
    return s
PY=146; PH=244
# BUILDING
bx=24; bw=414; col="#6C63FF"
o.append(panel(bx,PY,bw,PH,col,"BUILDING","$ ./ship --ai"))
items=[("AI voice agents","real-time STT → LLM → TTS pipelines"),
       ("LLM-powered web apps","Next.js + React front ends on AI APIs"),
       ("ML-integrated products","models wired into real, usable UIs")]
for i,(t,d) in enumerate(items):
    yy=PY+62+i*58; b=0.3+i*0.5
    o.append(f'<g opacity="0"><animate attributeName="opacity" values="0;1" dur="0.6s" begin="{b}s" fill="freeze"/>')
    o.append(f'<rect x="{bx+18}" y="{yy-8}" width="{bw-36}" height="48" rx="10" fill="#ffffff" fill-opacity="0.04"/>')
    cx=bx+44; cy=yy+16
    o.append(f'<circle cx="{cx}" cy="{cy}" r="13" fill="none" stroke="{col}" stroke-opacity="0.25" stroke-width="3"/>')
    o.append(f'<circle cx="{cx}" cy="{cy}" r="13" fill="none" stroke="{col}" stroke-width="3" stroke-linecap="round" stroke-dasharray="20 62"><animateTransform attributeName="transform" type="rotate" from="0 {cx} {cy}" to="360 {cx} {cy}" dur="{1.6+i*0.3}s" repeatCount="indefinite"/></circle>')
    o.append(f'<text x="{bx+72}" y="{yy+12}" font-family="{SANS}" font-size="16" font-weight="700" fill="#F0F6FC">{t}</text>')
    o.append(f'<text x="{bx+72}" y="{yy+31}" font-family="{F}" font-size="11.5" fill="#8b949e">{d}</text></g>')
# LEARNING
lx=462; lw=414; col2="#F472B6"
o.append(panel(lx,PY,lw,PH,col2,"LEARNING","$ python train.py"))
learn=[("LLMs &amp; prompt engineering",0.72),("AI agents &amp; tool use",0.55),("RAG &amp; vector search",0.4),("ML with Python &amp; TensorFlow",0.62)]
for i,(t,p) in enumerate(learn):
    yy=PY+60+i*44
    o.append(f'<text x="{lx+24}" y="{yy+8}" font-family="{SANS}" font-size="14" font-weight="600" fill="#F0F6FC">{t}</text>')
    o.append(f'<text x="{lx+lw-24}" y="{yy+8}" text-anchor="end" font-family="{F}" font-size="11" fill="{col2}">epoch {i+3}</text>')
    bw2=lw-48; fill=bw2*p; dur=7+i*1.1
    o.append(f'<rect x="{lx+24}" y="{yy+16}" width="{bw2}" height="8" rx="4" fill="#ffffff" fill-opacity="0.08"/>')
    o.append(f'<rect x="{lx+24}" y="{yy+16}" width="0" height="8" rx="4" fill="url(#acc)"><animate attributeName="width" values="0;{fill:.0f};{fill:.0f};{fill:.0f}" keyTimes="0;0.35;0.9;1" dur="{dur}s" repeatCount="indefinite"/></rect>')
    o.append(f'<circle cx="{lx+24}" cy="{yy+20}" r="5" fill="#fff" opacity="0"><animate attributeName="cx" values="{lx+24};{lx+24+fill:.0f};{lx+24+fill:.0f};{lx+24+fill:.0f}" keyTimes="0;0.35;0.9;1" dur="{dur}s" repeatCount="indefinite"/><animate attributeName="opacity" values="1;1;0.4;0" keyTimes="0;0.35;0.9;1" dur="{dur}s" repeatCount="indefinite"/></circle>')
o.append('</svg>')
open("assets/currently.svg","w",encoding="utf-8").write("\n".join(o))


# ================= TECH STACK =================
W,H=900,634
tiles=[
 ("AI & LLM","#F472B6",24,62,548,170,["LLM Integration","RAG Pipelines","FAISS","OpenRouter","Claude","MCP","Agent Skills","Prompt Engineering","Plan Mode"]),
 ("VOICE AI","#A78BFA",588,62,288,170,["Pipecat","LiveKit SDK","Retell AI","STT","TTS","STS"]),
 ("FRONTEND","#61DAFB",24,248,273,212,["React.js","Next.js","HTML5","CSS3","Tailwind CSS"]),
 ("BACKEND","#4ADE80",313,248,273,212,["Node.js","Express.js","FastAPI","Flask",".NET","REST APIs","WebSockets","Socket.IO","JWT Auth"]),
 ("DATA & CLOUD","#FBBF24",602,248,274,212,["MongoDB","MySQL","SQL Server","Supabase","Xano"]),
 ("LANGUAGES","#FB923C",24,476,273,132,["Python","JavaScript","Java","C#"]),
 ("TOOLS","#94A3B8",313,476,563,132,["Git","GitHub","CI/CD","Vercel","Render","Razorpay","Recharts","Codex CLI","Plivo"]),
]
o=[f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">']
o.append('''<defs>
<linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#0d1117"/><stop offset="1" stop-color="#1a1033"/></linearGradient>
<linearGradient id="acc" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#6C63FF"/><stop offset="1" stop-color="#F472B6"/></linearGradient>
</defs>''')
o.append(f'<rect x="1" y="1" width="{W-2}" height="{H-2}" rx="16" fill="url(#bg)" stroke="url(#acc)" stroke-width="2"/>')
o.append(f'<text x="28" y="40" font-family="{F}" font-size="15" font-weight="700" fill="#E6EDF3">&lt;TechStack /&gt;</text>')
o.append(f'<circle cx="{W-34}" cy="35" r="4" fill="#27C93F"><animate attributeName="opacity" values="1;0.2;1" dur="1.6s" repeatCount="indefinite"/></circle><text x="{W-46}" y="40" text-anchor="end" font-family="{F}" font-size="12" fill="#8b949e">all systems running</text>')
gi=0
for ti,(title,col,x,y,w,h,items) in enumerate(tiles):
    cid=f"t{ti}"; t=title.replace("&","&amp;")
    o.append(f'<clipPath id="{cid}"><rect x="{x}" y="{y}" width="{w}" height="{h}" rx="14"/></clipPath>')
    o.append(f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="14" fill="{col}" fill-opacity="0.07" stroke="{col}" stroke-opacity="0.4"/>')
    o.append(f'<g clip-path="url(#{cid})"><rect x="{x-140}" y="{y-10}" width="70" height="{h+20}" fill="#fff" opacity="0.06" transform="skewX(-20)"><animate attributeName="x" values="{x-140};{x+w+160}" dur="{6+ti*0.7:.1f}s" begin="{ti*0.9}s" repeatCount="indefinite"/></rect></g>')
    o.append(f'<circle cx="{x+24}" cy="{y+26}" r="8" fill="{col}" opacity="0.3"><animate attributeName="r" values="5;11;5" dur="2s" begin="{ti*0.3}s" repeatCount="indefinite"/><animate attributeName="opacity" values="0.5;0;0.5" dur="2s" begin="{ti*0.3}s" repeatCount="indefinite"/></circle><circle cx="{x+24}" cy="{y+26}" r="4" fill="{col}"/>')
    o.append(f'<text x="{x+40}" y="{y+31}" font-family="{F}" font-size="12.5" letter-spacing="2.5" font-weight="700" fill="{col}">{t}</text>')
    o.append(f'<text x="{x+w-18}" y="{y+31}" text-anchor="end" font-family="{F}" font-size="12" fill="{col}" opacity="0.7">{len(items):02d}</text>')
    px=x+18; py=y+52; right=x+w-18
    for k,it in enumerate(items):
        pw=len(it)*7.6+26
        if px+pw>right: px=x+18; py+=38
        e=it.replace("&","&amp;")
        d=1.6+k*0.5%1.2
        o.append(f'<g opacity="0"><animate attributeName="opacity" values="0;1" dur="0.5s" begin="{0.2+gi*0.07:.2f}s" fill="freeze"/>')
        o.append(f'<g transform="translate({px:.1f},{py})"><g><animateTransform attributeName="transform" type="translate" values="0 0;0 -2.5;0 0" dur="{3+(gi%5)*0.5:.1f}s" begin="{(gi%7)*0.4:.1f}s" repeatCount="indefinite"/>')
        o.append(f'<rect width="{pw:.1f}" height="28" rx="14" fill="{col}" fill-opacity="0.12" stroke="{col}" stroke-opacity="0.45"><animate attributeName="stroke-opacity" values="0.45;1;0.45" dur="5s" begin="{(gi*0.35)%5:.2f}s" repeatCount="indefinite"/><animate attributeName="fill-opacity" values="0.12;0.3;0.12" dur="5s" begin="{(gi*0.35)%5:.2f}s" repeatCount="indefinite"/></rect>')
        o.append(f'<text x="{pw/2:.1f}" y="18.5" text-anchor="middle" font-family="{SANS}" font-size="13" font-weight="600" fill="#F0F6FC">{e}</text></g></g></g>')
        px+=pw+8; gi+=1
    if py+28>y+h-10: print("OVERFLOW",title,py+28,y+h)
o.append('</svg>')
open("assets/stack.svg","w",encoding="utf-8").write("\n".join(o))

print("done: assets/about.svg, assets/currently.svg, assets/stack.svg")
