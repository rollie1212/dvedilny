# Dvě dílny

Neoficiální návrh českého webu truhlářské a tesařské dílny. Statické HTML, CSS a JavaScript bez sestavení a bez serverových závislostí.

## Místní náhled

```sh
python3 -m http.server 8000
```

Otevřete `http://localhost:8000`. Funguje i přímé otevření `index.html`.

## Co je v návrhu

- Responzivní úvodní stránka, přehled služeb a šest realizací s kategoriemi.
- Poptávkový formulář připraví zprávu v e-mailové aplikaci. Stránka žádné údaje neposílá ani neukládá. Fotky a náčrty se přikládají až v aplikaci.
- Fotografie jsou odkazované z původního portfolia [dvedilny.cz](https://www.dvedilny.cz/projekty), nikoliv uložené v tomto repozitáři.

## Před spuštěním na ostré doméně

Nechte majitele schválit fotografie, texty a kontakty. Případné přímé odesílání a nahrávání příloh zavádějte až s domluvenou destinací a ochranou osobních údajů. Po schválení odstraňte příznak `noindex,nofollow` a označení návrhu.
