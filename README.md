# 🎮 Naše hry

Sbírka jednoduchých her do prohlížeče pro děti. Každá hra je jeden soubor HTML bez knihoven a bez internetu.

| Hra | Složka |
|---|---|
| 🦄 **Jednorožčí dobrodružství**: plošinovka, diamanty a zlaté podkovy, kouzla, klíčky a brány, záchrana královny | [`jednorozci/`](jednorozci/) |
| 🐦 **Ledňáček letí**: letecká arkáda nad řekou i pod vodou, ryby, obchod s vylepšeními, bossové, mláďata | [`lednacek/`](lednacek/) |
| ⚔️ **Rytíř a draci**: bojová plošinovka, meč, kopí, sekera a luk, štít, arény, kovárna s vylepšeními, životy a kontrolní body, pět draků | [`rytir/`](rytir/) |

## Jak hrát

- **Online:** otevři adresu GitHub Pages tohoto repozitáře. Úvodní stránka nabídne výběr her.
- **Offline:** stáhni repozitář a otevři `index.html` v prohlížeči.

Postup se ukládá do prohlížeče (localStorage) v daném zařízení, zvlášť pro každého hráče. Při zavření okna se uloží aktuální místo.

## Ovládání

| | Jednorožci | Ledňáček | Rytíř |
|---|---|---|---|
| Klávesnice | ⬅ ➡ jízda, ⬆ skok (2× dvojskok), mezerník kouzlo, P pauza | šipky / WASD let, mezerník výpad, P pauza | ⬅ ➡ chůze, ⬆ skok, mezerník útok, ⬇ štít, X zvláštní útok, Q zbraň, P pauza |
| Tablet | tlačítka ◀ ▶ ⬆ ✨ | levá strana: táhni prstem, ⚡ výpad | tlačítka ◀ ▶ ⬆ ⚔ 🛡 ✦, ťuknutí na zbraň ji přepne |

## Přidání další hry

1. Vytvoř složku, např. `nova-hra/`, a do ní `index.html`.
2. Na úvodní stránce [`index.html`](index.html) přidej další kartu `<a class="card" href="nova-hra/index.html">…</a>` a náhled `nova-hra/cover.jpg` (16:9).
3. Ulož postup pod vlastním klíčem v localStorage, aby se hry nepřepisovaly.
