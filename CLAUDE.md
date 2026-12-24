# el-cena — norādes Claude Code darbam

Elektrības cenu displejs (Nord Pool LV). Pilnais konteksts par mājām un
Home Assistant pusi dzīvo `~/dev/tools/homeassistant/CLAUDE.md` — šeit tikai
tas, kas vajadzīgs lapas darbam.

## Arhitektūra: viens avots, trīs izvietojumi

- `index.html` — vienīgais UI avots, divi datu režīmi pēc blakus esošā
  `elektriba-config.js`: publiskais (repo tukšais aizvietotājs → `cenas.json`)
  un mājas HA (`config/www/elektriba-config.js` ar tokenu — git repo tas
  NEKAD nenonāk).
- `cenas.json` — GitHub Actions (`atjauno-cenas.yml` → `atjauno_cenas.py`)
  no Elering publiskā API. GitHub cron kavē par 3–9 h, tāpēc darbu palaiž
  M19 mini launchd (`lv.stabingis.el-cena-atjauno.plist` →
  `palaid-atjauno.sh`, 14:15/15:15/16:30 Rīgā, tikai ja rītdienas vēl nav;
  žurnāls `~/Library/Logs/el-cena-atjauno.log`); cron paliek kā rezerve.
  Elering CORS neatdod — lapa datus drīkst ņemt tikai no sava domēna.
- Izvietošana: `git push` (Pages atjaunojas ~1 min) + `./izvieto.sh` (nokopē
  lapu un ikonas uz abu māju HA `config/www`; mājas `elektriba-config.js`
  NEAIZTIKT). Pēc push pavilkt arī šo darba kopiju, ja strādāts citur.

## Dizaina sistēma (nepārkāpt bez vajadzības)

- Izkārtojumi: ainava (2 kolonnas + grafiks apakšā) / portrets (stabs,
  vērtējums VIRS cenas). Izmēru līmeņi: telefons <600 px (lielie burti,
  grafiks 1/3 — svētā 2/3 proporcija), planšete ≥600 px (kompakti, grafiks
  35 %), garš (attiecība >1.5) vai plats (≥1100 px) datora logs — elastīgs
  grafiks līdz 55 %.
- MINI režīms: logs zemāks par 460 px — bez grafika, 2 tuvākās rindas,
  vertikāli centrēts (datora “widget” logs, guļus telefons).
- Fontiem dubultdeklarācija `font-size:Xvmin; font-size:min(Xvmin,Ypx)` —
  vecais iPad Safari `min()` neprot un paliek pie vmin. Viss JS ir ES5
  (vecie Safari uz sienas planšetēm).
- Grafika asu burti (`axFH`): planšetē un datorā tikpat lieli kā lēto logu rindas
  `.nextrow` (ainavā 4.3vmin/38px, portretā 3.4vmin/30px), bez bolda — Ansis
  2026-12-24, lai salasa no attāluma; mainot vienu, mainīt abus. Telefons 4.2vmin.
  Ja cipari neietilpst, paraksti retinās paši (stundas ik 4, cenas ik 10 c).
- Decimāldaļas kāpne: <1 c → 95 % (`.zem-viena`), 1–10 c → 75 %
  (`.viencipara`), ≥10 c → 55 %.
- Krāsas (kopš 2026-11-03, variants “B”): 8 varavīksnes soļi pēc FIKSĒTĀM
  robežām `PRICE_STEPS` [2, 5, 10, 15, 20, 30, 40] c/kWh — stabiņi, cena,
  etiķete `QNAMES` (8 vārdi) un lēto logu rindas lieto vienu `priceBin()`.
  Agrāk bija 4 kvartiles pret 7 dienām — 19,4 c vienu dienu sarkans, citu
  zils (ģimene apjuka). Auksts = lēts, karsts = dārgs. 8 soļi CVD pārbaudi
  neiztur (oranžā↔sinepju) — apzināti; kontrasts pret fonu ≥3,3:1 dienā,
  ≥4:1 naktī. Salīdzinājuma paraugs: https://claude.ai/artifact/PRjpU2QMSszzn9ZRAEbHkF
  Lētā posma (Otsu) rinda kopš tās pašas dienas raksta “ap X” (posma vidējā)
  un krāsojas pēc tās — vārds “lēti” pie 20 c sajaucās ar skalu, kur 20–30 = DĀRGI.
- Pelēkā boilera josla: ja mājas `elektriba-config.js` ir `boilerPlanEntity`
  (M19: `sensor.boiler_heating_plan`, atribūts `periodi` = [[sākums, beigas]]),
  josla rāda ĪSTO boilera plānu (ievēro režīmu un nakts bloku); citādi
  (publiski, Lauciņi) joslas NAV — agrākā “šodienas 25 %” rezerve rādīja
  sildīšanu, kuras nav, un to nolasīja kā “boileris silda tagad”.
- Panelis `DIENAS LĒTĀKAIS` (līdz 2026-09-01 „LĒTIE LAIKI”): sliekšņu rindas
  pēc `LADDER`. Trīs noteikumi, kas tur to godīgu — (1) logs, kuram līdz datu
  malai atlicis mazāk par 4 periodiem, nav logs (tirgus dienas aste Rīgā ir
  nākamajā datumā, citādi katru dienu rastos logs, kura nav); (2) „zem 20” kā
  dziļākais slieksnis netiek rādīts — tukšs apgalvojums; (3) ja nepaliek
  neviena rinda, rāda lētāko 2 h logu ar vidējo cenu, krāsotu pēc tās pašas
  kāpnes. Ekrāns ir vienmēr ieslēgts pie sienas, tāpēc tukšums der tikpat maz
  kā nepatiess solījums.
- Portretā lēto logu rindas ir pogas (skats uz rindas laiku ±30 min, min
  4,5 h). Grafiks bīdāms/tālummaināms ar pirkstiem visos izkārtojumos (ainavā
  kopš 2026-11-03, Anša lēmums; ainavas AUTO skats — 2–8 h vēsture + viss
  pārējais — paliek pikselī tāds pats); 2 min bez pieskāriena — atpakaļ uz AUTO.

## Testēšana

Lokāli: `python3 -m http.server` šajā mapē + Playwright. Obligātie skati:
360×640 (telefons), 768×1024 (planšete portretā), 1024×768 (siena), garš
logs (830×1800), mini (900×420). JS sintakse: `node --check` pret `<script>`
saturu.

## Keši

GitHub Pages `index.html` ~10 min; māju HA `/local` — 31 diena (pārlāde ar
`?v=` vai Fully Kiosk Clear cache; iPad pats pārlādējas 03:33). `cenas.json`
lapa pati apiet ar `?t=`.
