# ASCII Skokan

Malá plošinovka v prohlížeči, kde je všechno nakreslené jen ze znaků — žádné textury, žádné obrázky.

```
 ___ _  _____  _  __   _   _  _
/ __| |/ / _ \| |/ /  /_\ | \| |
\__ \ ' < (_) | ' <  / _ \| .` |
|___/_|\_\___/|_|\_\/_/ \_\_|\_|
```

## Jak hrát

Otevři `index.html` v prohlížeči (dvojklik), nebo hraj online přes GitHub Pages.

| Klávesa | Akce |
|---|---|
| `←` `→` / `A` `D` | pohyb |
| `Mezerník` / `↑` / `W` | skok (podržením skočíš výš) |
| `P` | pauza |
| `R` | restart úrovně (stojí život) |

| Znak | Význam |
|---|---|
| `@` | ty |
| `o` | mince (+10, všechny v úrovni = bonus +500) |
| `M` | příšera, skoč jí na hlavu (+100) |
| `^` | ostny |
| `D` | dveře do další úrovně |

## Vlastní úrovně

Úrovně jsou obyčejné textové mapy v poli `LEVELS` v `index.html`:
`#` zeď, `=` plošina, `-` plošina, kterou jde proskočit zespodu, `^` ostny, `o` mince, `E` příšera, `P` start, `D` cíl.
