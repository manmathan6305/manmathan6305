#!/usr/bin/env python3
"""Generates all custom SVG art for the profile README into ../art/.
Run:  python tools/build_art.py
GitHub renders SVGs loaded via <img> with their internal CSS/SMIL animations,
but blocks external fonts/images, so everything here is self-contained."""
import os

ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
ART = os.path.join(ROOT, "art")
os.makedirs(ART, exist_ok=True)

SANS = "'Segoe UI','Helvetica Neue',Arial,sans-serif"
MONO = "'SFMono-Regular',Consolas,'Liberation Mono',Menlo,monospace"
CW = 1112  # shared canvas width (1100 content + 12 depth)


def esc(s):
    return s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")


COMMON_DEFS = """
<linearGradient id="gC" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#22D3EE"/><stop offset="1" stop-color="#3B82F6"/></linearGradient>
<linearGradient id="gV" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#6D28D9"/><stop offset="1" stop-color="#22D3EE"/></linearGradient>
<linearGradient id="gTxt" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#A5F3FC"/><stop offset=".5" stop-color="#22D3EE"/><stop offset="1" stop-color="#818CF8"/></linearGradient>
<linearGradient id="gPanel" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff" stop-opacity=".08"/><stop offset="1" stop-color="#fff" stop-opacity=".015"/></linearGradient>
<linearGradient id="gStroke" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#22D3EE" stop-opacity=".7"/><stop offset=".6" stop-color="#6D28D9" stop-opacity=".35"/><stop offset="1" stop-color="#3B82F6" stop-opacity=".6"/></linearGradient>
<linearGradient id="gSweep" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#22D3EE" stop-opacity="0"/><stop offset=".5" stop-color="#67E8F9"/><stop offset="1" stop-color="#22D3EE" stop-opacity="0"/></linearGradient>
<linearGradient id="aT" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#A5F3FC"/><stop offset="1" stop-color="#22D3EE"/></linearGradient>
<linearGradient id="aL" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0891B2"/><stop offset="1" stop-color="#1E3A8A"/></linearGradient>
<linearGradient id="aR" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#3B82F6"/><stop offset="1" stop-color="#312E81"/></linearGradient>
<linearGradient id="bT" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#DDD6FE"/><stop offset="1" stop-color="#8B5CF6"/></linearGradient>
<linearGradient id="bL" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#5B21B6"/><stop offset="1" stop-color="#1E1B4B"/></linearGradient>
<linearGradient id="bR" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#A78BFA"/><stop offset="1" stop-color="#4C1D95"/></linearGradient>
<filter id="glow" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="4" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
<filter id="soft" x="-60%" y="-60%" width="220%" height="220%"><feGaussianBlur stdDeviation="18"/></filter>
"""

BASE_CSS = (
    "text{font-family:" + SANS + "}.m{font-family:" + MONO + "}"
    "@keyframes fl{0%,100%{transform:translateY(0)}50%{transform:translateY(-14px)}}"
    ".f1{animation:fl 6s ease-in-out infinite}.f2{animation:fl 7.5s ease-in-out -2s infinite}"
    ".f3{animation:fl 5s ease-in-out -1s infinite}.f4{animation:fl 9s ease-in-out -4s infinite}"
    "@keyframes bl{0%,49%{opacity:1}50%,100%{opacity:0}}.cur{animation:bl 1.1s steps(1) infinite}"
    "@keyframes pu{0%,100%{opacity:.35}50%{opacity:1}}.pulse{animation:pu 2s ease-in-out infinite}"
    "@keyframes da{to{stroke-dashoffset:-96}}.dash{animation:da 6s linear infinite}"
    "@media (prefers-reduced-motion:reduce){*{animation:none!important}}"
)


def svg(w, h, body, defs="", css="", title=""):
    return (
        f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {w} {h}" width="{w}" height="{h}" '
        f'role="img" aria-label="{esc(title)}"><title>{esc(title)}</title>'
        f"<defs>{COMMON_DEFS}{defs}</defs><style>{BASE_CSS}{css}</style>{body}</svg>"
    )


def save(name, content):
    with open(os.path.join(ART, name), "w", encoding="utf-8") as f:
        f.write(content)
    print("wrote", name)


def P(*pts):
    return " ".join(f"{x:.1f},{y:.1f}" for x, y in pts)


def cube(cx, cy, s, pal="a", op=0.92, glow=True):
    k = 0.866 * s
    top = P((cx, cy - s), (cx + k, cy - s / 2), (cx, cy), (cx - k, cy - s / 2))
    left = P((cx - k, cy - s / 2), (cx, cy), (cx, cy + s), (cx - k, cy + s / 2))
    right = P((cx, cy), (cx + k, cy - s / 2), (cx + k, cy + s / 2), (cx, cy + s))
    hexp = P((cx, cy - s), (cx + k, cy - s / 2), (cx + k, cy + s / 2), (cx, cy + s), (cx - k, cy + s / 2), (cx - k, cy - s / 2))
    col = "#22D3EE" if pal == "a" else "#8B5CF6"
    st = 'stroke="#fff" stroke-opacity=".4" stroke-width="1" stroke-linejoin="round"'
    out = f'<polygon points="{hexp}" fill="{col}" opacity=".38" filter="url(#soft)"/>' if glow else ""
    out += f'<polygon points="{left}" fill="url(#{pal}L)" {st} opacity="{op}"/>'
    out += f'<polygon points="{right}" fill="url(#{pal}R)" {st} opacity="{op}"/>'
    out += f'<polygon points="{top}" fill="url(#{pal}T)" {st} opacity="{op}"/>'
    return out


def glass(x, y, w, h, r=18, depth=True):
    s = ""
    if depth:
        s += f'<rect x="{x+11}" y="{y+11}" width="{w}" height="{h}" rx="{r}" fill="url(#gV)" fill-opacity=".10" stroke="#6D28D9" stroke-opacity=".28"/>'
        s += f'<rect x="{x+5.5}" y="{y+5.5}" width="{w}" height="{h}" rx="{r}" fill="url(#gC)" fill-opacity=".10" stroke="#22D3EE" stroke-opacity=".28"/>'
    s += f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="{r}" fill="#0A1226"/>'
    s += f'<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="{r}" fill="url(#gPanel)" stroke="url(#gStroke)" stroke-width="1.2"/>'
    s += f'<path d="M{x+r},{y+.6}H{x+w-r}" stroke="#fff" stroke-opacity=".28"/>'
    return s


def chips(items, x0, y0, maxx, h=30, gap=10, fs=14):
    x, y, out = x0, y0, []
    for t in items:
        w = len(t) * (fs * 0.56) + 26
        if x + w > maxx:
            x, y = x0, y + h + gap
        out.append(
            f'<rect x="{x:.1f}" y="{y}" width="{w:.1f}" height="{h}" rx="10" fill="#22D3EE" fill-opacity=".09" stroke="#22D3EE" stroke-opacity=".42"/>'
            f'<text x="{x+w/2:.1f}" y="{y+h/2+5}" font-size="{fs}" font-weight="600" fill="#E2E8F0" text-anchor="middle">{esc(t)}</text>'
        )
        x += w + gap
    return "".join(out), y + h


def diamond(x, y, r=4, fill="#22D3EE"):
    return f'<polygon points="{x},{y-r} {x+r},{y} {x},{y+r} {x-r},{y}" fill="{fill}"/>'


# ───────────────────────── HERO ─────────────────────────
def hero():
    W, H = 1200, 480
    y0, vx, vy = 292, 600, 232
    g = []
    for i in range(-16, 17):
        g.append(f"M{vx},{vy}L{vx + i * W / 9:.0f},{H}")
    for j in range(9):
        y = y0 + (H - y0) * (j / 8) ** 1.7
        g.append(f"M0,{y:.1f}H{W}")
    grid = f'<g clip-path="url(#fclip)" mask="url(#fm)"><path d="{"".join(g)}" stroke="#22D3EE" stroke-width=".8" fill="none" opacity=".5"/></g>'

    defs = (
        f'<linearGradient id="bgH" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#040814"/><stop offset="1" stop-color="#0A1330"/></linearGradient>'
        '<radialGradient id="orbC"><stop offset="0" stop-color="#22D3EE" stop-opacity=".30"/><stop offset="1" stop-color="#22D3EE" stop-opacity="0"/></radialGradient>'
        '<radialGradient id="orbV"><stop offset="0" stop-color="#7C3AED" stop-opacity=".32"/><stop offset="1" stop-color="#7C3AED" stop-opacity="0"/></radialGradient>'
        f'<clipPath id="fclip"><rect x="0" y="{y0}" width="{W}" height="{H-y0}"/></clipPath>'
        '<linearGradient id="fg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#fff" stop-opacity=".9"/></linearGradient>'
        f'<mask id="fm"><rect x="0" y="{y0}" width="{W}" height="{H-y0}" fill="url(#fg)"/></mask>'
    )

    b = [f'<rect width="{W}" height="{H}" fill="url(#bgH)"/>']
    b.append('<circle cx="880" cy="230" r="270" fill="url(#orbC)"/><circle cx="1120" cy="430" r="210" fill="url(#orbV)"/><circle cx="90" cy="40" r="230" fill="url(#orbV)" opacity=".55"/>')
    b.append(grid)
    # HUD corners
    for d in ("M22,52V22H52", "M1178,52V22H1148", "M22,428V458H52", "M1178,428V458H1148"):
        b.append(f'<path d="{d}" stroke="#22D3EE" stroke-opacity=".55" stroke-width="2" fill="none"/>')
    # floor shadow
    b.append('<ellipse cx="860" cy="398" rx="130" ry="22" fill="#22D3EE" opacity=".28" filter="url(#soft)" class="pulse"/>')
    # orbits
    b.append('<ellipse cx="860" cy="262" rx="250" ry="62" transform="rotate(-18 860 262)" fill="none" stroke="url(#gC)" stroke-opacity=".6" stroke-dasharray="3 9" class="dash"/>')
    b.append('<ellipse cx="860" cy="262" rx="190" ry="46" transform="rotate(22 860 262)" fill="none" stroke="url(#gV)" stroke-opacity=".55" stroke-dasharray="2 8" class="dash"/>')
    b.append('<g transform="rotate(-18 860 262)"><circle r="5" fill="#67E8F9" filter="url(#glow)"><animateMotion dur="9s" repeatCount="indefinite" path="M610,262 a250,62 0 1,0 500,0 a250,62 0 1,0 -500,0"/></circle></g>')
    # wire cube behind
    k = 0.866 * 118
    b.append(f'<polygon points="{P((860,262-118),(860+k,262-59),(860+k,262+59),(860,262+118),(860-k,262+59),(860-k,262-59))}" fill="none" stroke="#22D3EE" stroke-opacity=".35" stroke-dasharray="4 6"/>')
    # cubes
    b.append(f'<g class="f1">{cube(860, 250, 92, "a")}</g>')
    b.append(f'<g class="f2">{cube(1010, 160, 48, "b")}</g>')
    b.append(f'<g class="f3">{cube(790, 112, 32, "a")}</g>')
    b.append(f'<g class="f4">{cube(1050, 345, 36, "b")}</g>')
    b.append(f'<g class="f3">{cube(950, 420, 24, "a")}</g>')

    def pill(cx, cy, label, cls):
        w = len(label) * 8.6 + 36
        return (
            f'<g class="{cls}"><rect x="{cx-w/2:.1f}" y="{cy-16}" width="{w:.1f}" height="32" rx="16" fill="#0B1530" fill-opacity=".78" stroke="url(#gStroke)" stroke-width="1.2"/>'
            f'<circle cx="{cx-w/2+16:.1f}" cy="{cy}" r="4" fill="#22D3EE"/>'
            f'<text class="m" x="{cx-w/2+28:.1f}" y="{cy+5}" font-size="14" font-weight="600" fill="#E2E8F0">{label}</text></g>'
        )

    b.append(pill(690, 290, "Java", "f2"))
    b.append(pill(1090, 262, "React", "f4"))
    b.append(pill(1100, 80, "Node.js", "f3"))
    b.append(pill(805, 395, "MySQL", "f1"))

    # left text
    b.append('<text class="m" x="72" y="104" font-size="15" letter-spacing="3" fill="#22D3EE">// HELLO WORLD, I AM</text>')
    cols = ["#0E7490", "#0D6580", "#0C5670", "#0B4A63", "#0B3F57", "#0A354B", "#0A2D40", "#09263A", "#081F32", "#071A2B"]
    for i in range(len(cols), 0, -1):
        b.append(f'<text x="{72+i*0.9:.1f}" y="{206+i*0.9:.1f}" font-size="78" font-weight="800" fill="{cols[i-1]}" textLength="560" lengthAdjust="spacingAndGlyphs">MANMATHAN S</text>')
    b.append('<text x="72" y="206" font-size="78" font-weight="800" fill="url(#gTxt)" filter="url(#glow)" textLength="560" lengthAdjust="spacingAndGlyphs">MANMATHAN S</text>')
    b.append('<text x="72" y="256" font-size="30" font-weight="600" fill="#E2E8F0">Aspiring <tspan fill="url(#gTxt)">Full Stack Developer</tspan></text>')

    lines = [
        "Turning Ideas into Digital Experiences",
        "Full Stack Web Developer in Progress",
        "Java | JavaScript | React | Node.js",
        "DSA | OOP | REST APIs | MySQL",
        "B.Tech CSBS @ BIT | Class of 2027",
        "Open to Internships & Opportunities",
    ]
    css = "@keyframes show{0%{opacity:0}2%{opacity:1}14%{opacity:1}16.6%,100%{opacity:0}}.t{opacity:0;animation:show 18s linear infinite}"
    for i, t in enumerate(lines):
        css += f".t{i}{{animation-delay:{i*3}s}}"
        b.append(
            f'<text class="m t t{i}" x="72" y="306" font-size="19" fill="#67E8F9"><tspan fill="#8B5CF6">$ </tspan>{esc(t)}<tspan class="cur" fill="#22D3EE">_</tspan></text>'
        )
    b.append('<text x="72" y="350" font-size="16" fill="#94A3B8">B.Tech CSBS at Bannari Amman Institute of Technology · Tamil Nadu, India</text>')
    b.append('<text x="72" y="374" font-size="16" fill="#94A3B8">Building full stack web apps with React, Node.js, Express and MySQL.</text>')
    b.append('<rect x="72" y="398" width="340" height="36" rx="18" fill="#22C55E" fill-opacity=".08" stroke="#22C55E" stroke-opacity=".5"/>')
    b.append('<circle cx="94" cy="416" r="5" fill="#22C55E" class="pulse"/>')
    b.append('<text class="m" x="110" y="421" font-size="13" font-weight="600" letter-spacing=".5" fill="#BBF7D0">OPEN TO INTERNSHIPS &amp; OPPORTUNITIES</text>')
    save("hero.svg", svg(W, H, "".join(b), defs, css, "Manmathan S — Aspiring Full Stack Developer"))


# ───────────────────────── SECTION BANNERS ─────────────────────────
def banner(fn, num, title, sub):
    b = [f'<clipPath id="bc"><rect width="{CW}" height="84" rx="18"/></clipPath>' if False else ""]
    defs = f'<clipPath id="bc"><rect width="{CW}" height="84" rx="18"/></clipPath>'
    body = (
        f'<rect width="{CW}" height="84" rx="18" fill="#080F22"/>'
        f'<rect width="{CW}" height="84" rx="18" fill="url(#gPanel)" stroke="url(#gStroke)" stroke-width="1.2"/>'
        f'<g clip-path="url(#bc)"><circle cx="1020" cy="20" r="90" fill="url(#gV)" opacity=".16"/>'
        f'<rect x="-240" y="80" width="240" height="4" fill="url(#gSweep)"><animate attributeName="x" from="-240" to="{CW}" dur="4.5s" repeatCount="indefinite"/></rect></g>'
        f'<g class="f3">{cube(52, 42, 18, "a")}</g>'
        f'<text class="m" x="92" y="33" font-size="13" letter-spacing="3" fill="#22D3EE">{num} /</text>'
        f'<text x="92" y="64" font-size="27" font-weight="700" fill="#F1F5F9">{esc(title)}</text>'
        f'<text class="m" x="1068" y="50" font-size="14" text-anchor="end" fill="#64748B">{esc(sub)}</text>'
    )
    save(fn, svg(CW, 84, body, defs, "", title))


# ───────────────────────── ABOUT CARD ─────────────────────────
def about():
    W, H = 640, 360
    rows = [
        ("name", "Manmathan S"),
        ("title", "Aspiring Full Stack Developer"),
        ("degree", "B.Tech — Computer Science & Business Systems"),
        ("college", "Bannari Amman Institute of Technology"),
        ("grad_yr", "2027"),
        ("location", "Tamil Nadu, India"),
        ("focus", "Full Stack Web Development"),
        ("status", "Open to Internships & Opportunities"),
    ]
    b = [glass(0, 0, W - 12, H - 12)]
    b.append(f'<path d="M0,52H{W-12}" stroke="#22D3EE" stroke-opacity=".18"/>')
    for i, c in enumerate(("#FF5F56", "#FFBD2E", "#27C93F")):
        b.append(f'<circle cx="{26+i*20}" cy="27" r="6" fill="{c}"/>')
    b.append(f'<text class="m" x="{(W-12)/2}" y="32" font-size="13" text-anchor="middle" fill="#64748B">profile.yaml</text>')
    cw = 9.2
    for i, (k, v) in enumerate(rows):
        y = 92 + i * 30
        col = "#BBF7D0" if k == "status" else "#F1F5F9"
        b.append(f'<text class="m" x="24" y="{y}" font-size="13" fill="#334155">{i+1}</text>')
        b.append(f'<text class="m" x="58" y="{y}" font-size="15" fill="#22D3EE">{k}</text>')
        b.append(f'<text class="m" x="{58+9*cw:.1f}" y="{y}" font-size="15" fill="#64748B">:</text>')
        b.append(f'<text class="m" x="{58+11*cw:.1f}" y="{y}" font-size="15" fill="{col}">{esc(v)}</text>')
    b.append('<text class="m" x="24" y="332" font-size="13" fill="#334155">9</text>')
    b.append('<rect class="cur" x="58" y="318" width="9" height="18" fill="#22D3EE"/>')
    b.append(f'<g class="f2">{cube(W-60, 330, 12, "b", glow=False)}</g>')
    save("about-card.svg", svg(W, H, "".join(b), "", "", "Profile card for Manmathan S"))


# ───────────────────────── HIGHLIGHTS ─────────────────────────
def highlights():
    tiles = [
        ("SE 17", "Oracle Certified", "Java SE 17 Certification"),
        ("3", "Featured Projects", "Hostel · AI Resume · Wellness"),
        ("5", "Member Dev Team", "Crayon'D internship · 2025"),
        ("2027", "B.Tech Graduation", "CSBS · Bannari Amman Institute"),
    ]
    b = []
    for i, (v, l, s) in enumerate(tiles):
        x = i * 281
        b.append(glass(x, 0, 257, 150))
        b.append(f'<g class="f{i%4+1}" opacity=".9">{cube(x+215, 44, 22, "a" if i % 2 == 0 else "b", glow=False)}</g>')
        b.append(f'<text x="{x+24}" y="72" font-size="42" font-weight="800" fill="url(#gTxt)">{esc(v)}</text>')
        b.append(f'<text x="{x+24}" y="102" font-size="17" font-weight="700" fill="#F1F5F9">{esc(l)}</text>')
        b.append(f'<text x="{x+24}" y="126" font-size="13" fill="#94A3B8">{esc(s)}</text>')
    save("highlights.svg", svg(CW, 162, "".join(b), "", "", "Highlights"))


# ───────────────────────── EXPERIENCE + CERTS ─────────────────────────
def expcert():
    H = 302
    b = [glass(0, 0, 640, 290), glass(660, 0, 440, 290)]
    b.append('<text class="m" x="28" y="38" font-size="13" letter-spacing="3" fill="#22D3EE">EXPERIENCE</text>')
    b.append('<line x1="40" y1="112" x2="40" y2="258" stroke="url(#gC)" stroke-opacity=".5" stroke-dasharray="3 5"/>')
    b.append('<circle cx="40" cy="96" r="11" fill="#22D3EE" fill-opacity=".18"/><circle cx="40" cy="96" r="5.5" fill="#22D3EE" filter="url(#glow)"/>')
    b.append('<text x="66" y="92" font-size="22" font-weight="700" fill="#F1F5F9">Frontend / Full Stack Developer Intern</text>')
    b.append("<text x=\"66\" y=\"120\" font-size=\"16\" font-weight=\"600\" fill=\"#22D3EE\">Crayon'D — Remote</text>")
    b.append('<text class="m" x="66" y="144" font-size="13" letter-spacing="1" fill="#94A3B8">MARCH – MAY 2025</text>')
    for i, t in enumerate(
        [
            "Built and maintained frontend and full-stack features",
            "Collaborated with a 5-member development team",
            "Worked on production web application workflows",
        ]
    ):
        y = 188 + i * 32
        b.append(diamond(70, y - 5) + f'<text x="88" y="{y}" font-size="15" fill="#E2E8F0">{esc(t)}</text>')
    b.append('<text class="m" x="688" y="38" font-size="13" letter-spacing="3" fill="#22D3EE">CERTIFICATIONS</text>')
    certs = [
        ("ORACLE · JAVA CERTIFICATION", "Java SE 17", "a"),
        ("HACKERRANK", "Java (Basic)", "b"),
        ("HACKERRANK", "Frontend Developer (React)", "a"),
        ("IBM SKILLSBUILD", "Web Development Fundamentals", "b"),
    ]
    for i, (iss, name, pal) in enumerate(certs):
        y = 84 + i * 52
        b.append(cube(698, y + 6, 12, pal, glow=False))
        b.append(f'<text class="m" x="726" y="{y}" font-size="12" letter-spacing="1" fill="#67E8F9">{esc(iss)}</text>')
        b.append(f'<text x="726" y="{y+22}" font-size="16" font-weight="700" fill="#F1F5F9">{esc(name)}</text>')
    save("experience-certs.svg", svg(CW, H, "".join(b), "", "", "Experience and certifications"))


# ───────────────────────── SKILLS ─────────────────────────
def skills():
    row1 = [
        ("LANGUAGES", ["Java", "Python", "JavaScript", "TypeScript", "C++"]),
        ("FRONTEND", ["HTML5", "CSS3", "React.js", "Next.js", "Tailwind CSS", "Vite"]),
        ("BACKEND & DATABASES", ["Node.js", "Express.js", "REST APIs", "Spring Boot", "MySQL", "SQL"]),
    ]
    row2 = [
        ("TOOLS & PLATFORMS", ["Git", "GitHub", "VS Code", "Vercel", "Render", "Postman"]),
        ("CORE FUNDAMENTALS", ["OOP", "Data Structures & Algorithms", "Database Management", "Software Dev Lifecycle"]),
    ]
    body, y = [], 0
    for row, w, gap in ((row1, 350, 25), (row2, 537, 26)):
        bottoms = [chips(items, 24, 66, w - 24)[1] for _, items in row]
        h = max(bottoms) + 24
        for i, (title, items) in enumerate(row):
            x = i * (w + gap)
            body.append(f'<g transform="translate({x},{y})">' + glass(0, 0, w, h))
            body.append(f'<text class="m" x="24" y="34" font-size="13" letter-spacing="2.5" fill="#22D3EE">{esc(title)}</text>')
            body.append(f'<g class="f{i%4+1}">{cube(w-36, 28, 11, "b" if i % 2 else "a", glow=False)}</g>')
            body.append(f'<path d="M24,48H{w-24}" stroke="#22D3EE" stroke-opacity=".18"/>')
            body.append(chips(items, 24, 66, w - 24)[0] + "</g>")
        y += h + 30
    save("skills.svg", svg(CW, y - 18, "".join(body), "", "", "Technical skills"))


# ───────────────────────── PROJECT CARDS ─────────────────────────
def project(fn, num, title, tagline, feats, stack):
    lh = 166 + (len(feats) - 1) * 30 + 34
    H = max(lh, 250)
    b = [glass(0, 0, 660, H), glass(680, 0, 420, H)]
    b.append(f'<text class="m" x="28" y="38" font-size="13" letter-spacing="3" fill="#22D3EE">PROJECT {num}</text>')
    b.append(f'<text x="28" y="76" font-size="30" font-weight="800" fill="url(#gTxt)">{esc(title)}</text>')
    b.append(f'<text x="28" y="102" font-size="14" font-style="italic" fill="#94A3B8">{esc(tagline)}</text>')
    b.append('<text class="m" x="28" y="136" font-size="12" letter-spacing="2" fill="#A78BFA">WHAT IT DOES</text>')
    for i, f in enumerate(feats):
        y = 166 + i * 30
        b.append(diamond(34, y - 5) + f'<text x="52" y="{y}" font-size="15" fill="#E2E8F0">{esc(f)}</text>')
    b.append('<text class="m" x="708" y="38" font-size="13" letter-spacing="3" fill="#22D3EE">TECH STACK</text>')
    b.append('<path d="M708,52H1072" stroke="#22D3EE" stroke-opacity=".18"/>')
    b.append(chips(stack, 708, 72, 1072)[0])
    b.append(f'<g class="f2">{cube(985, H-84, 38, "a")}</g><g class="f4">{cube(1050, H-132, 20, "b")}</g><g class="f3">{cube(905, H-48, 16, "b", glow=False)}</g>')
    save(fn, svg(CW, H + 12, "".join(b), "", "", title))


# ───────────────────────── FOOTER ─────────────────────────
def footer():
    W, H = CW, 170
    y0, vx, vy = 70, W / 2, 20
    g = []
    for i in range(-16, 17):
        g.append(f"M{vx},{vy}L{vx + i * W / 9:.0f},{H}")
    for j in range(7):
        g.append(f"M0,{y0 + (H - y0) * (j / 6) ** 1.6:.1f}H{W}")
    defs = (
        f'<clipPath id="fc"><rect width="{W}" height="{H}" rx="18"/></clipPath>'
        '<linearGradient id="ff" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#fff" stop-opacity=".85"/></linearGradient>'
        f'<mask id="fm"><rect y="{y0}" width="{W}" height="{H-y0}" fill="url(#ff)"/></mask>'
    )
    b = [
        f'<g clip-path="url(#fc)"><rect width="{W}" height="{H}" fill="#060C1C"/>'
        f'<circle cx="{W/2}" cy="60" r="260" fill="url(#gV)" opacity=".16"/>'
        f'<g mask="url(#fm)"><path d="{"".join(g)}" stroke="#22D3EE" stroke-width=".8" fill="none" opacity=".5"/></g></g>',
        f'<rect width="{W}" height="{H}" rx="18" fill="none" stroke="url(#gStroke)" stroke-width="1.2"/>',
        f'<g class="f1">{cube(150, 70, 26, "a")}</g><g class="f3">{cube(W-150, 62, 26, "b")}</g>',
        f'<g class="f2">{cube(260, 110, 12, "b", glow=False)}</g><g class="f4">{cube(W-260, 104, 12, "a", glow=False)}</g>',
        f'<text x="{W/2}" y="84" font-size="30" font-weight="800" letter-spacing="5" text-anchor="middle" fill="url(#gTxt)" filter="url(#glow)">LEARN  →  BUILD  →  IMPROVE  →  REPEAT</text>',
        f'<text class="m" x="{W/2}" y="122" font-size="14" letter-spacing="2" text-anchor="middle" fill="#64748B">thanks for stopping by<tspan class="cur" fill="#22D3EE"> _</tspan></text>',
    ]
    save("footer.svg", svg(W, H, "".join(b), defs, "", "Learn, Build, Improve, Repeat"))


if __name__ == "__main__":
    hero()
    banner("sec-about.svg", "01", "About Me", "// about.me")
    banner("sec-experience.svg", "02", "Experience, Achievements & Certifications", "// career.log")
    banner("sec-stack.svg", "03", "Tech Stack", "// stack.init()")
    banner("sec-projects.svg", "04", "Featured Projects", "// git log --projects")
    banner("sec-analytics.svg", "05", "GitHub Analytics", "// live stats")
    banner("sec-snake.svg", "06", "Contribution Snake", "// commits.eat()")
    banner("sec-connect.svg", "07", "Connect & Collaborate", "// say.hello()")
    about()
    highlights()
    expcert()
    skills()
    project(
        "project-hostel.svg", "01", "Hostel Management Portal",
        "A comprehensive role-based hostel management system for academic institutions",
        [
            "Multi-role dashboards — Admin, Warden and Student portals",
            "Room allocation and hostel operations management",
            "Mess menu, complaints, leave and room-change request workflows",
            "Payment records, visitor management and gate logs",
            "Full MySQL database integration with Sequelize ORM",
        ],
        ["React", "Vite", "Node.js", "Express", "MySQL"],
    )
    project(
        "project-resume.svg", "02", "AI Resume Builder",
        "An AI-assisted resume creation platform with smart structuring",
        [
            "AI-powered resume generation with structured content guidance",
            "A4 resume preview and PDF export functionality",
            "Modern React/TypeScript interface with smooth UX",
            "Backend API integration for AI processing",
            "Clean, professional resume templates",
        ],
        ["React", "TypeScript", "Vite", "FastAPI"],
    )
    project(
        "project-mental.svg", "03", "Mental Health Prediction",
        "Academic web project exploring AI-assisted mental health awareness",
        [
            "Interactive web interface for user wellness input",
            "Prediction-oriented workflows with visual feedback",
            "Deployed web application with clean frontend design",
            "Raises awareness around mental health through technology",
        ],
        ["JavaScript", "HTML5", "CSS3", "Python"],
    )
    footer()
