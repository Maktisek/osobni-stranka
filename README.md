# Matěj Pospíšil – osobní stránka

Osobní webová prezentace vytvořená v čistém HTML5 a CSS3 s důrazem na sémantiku, responzivní design, podporu uživatelských preferencí (media rules) a přístupnost podle standardu WCAG 2.2 na úrovni AA.

## Nasazená verze

Stránka je dostupná na GitHub Pages:  
👉 [https://maktisek.github.io/osobni-stranka/](https://maktisek.github.io/osobni-stranka/)

## Media rules

Přehled implementovaných CSS media pravidel pro přizpůsobení vzhledu a chování stránky nastavením uživatele:

| Media rule | Co se mění | Proč |
| --- | --- | --- |
| `prefers-color-scheme: dark` | Přepne barevné proměnné v `:root` na tmavé pozadí (`#12151a`) a světlý text (`#e6e8ec`). | Snižuje únavu očí při prohlížení stránky v tmavém prostředí a respektuje systémový tmavý režim. |
| `prefers-reduced-motion: reduce` | Vypne plynulé posouvání stránky (`scroll-behavior: auto`) a odstraní animované zvětšování odkazů při najetí. | Chrání uživatele citlivé na pohyb a animace před nevolností nebo rušivými efekty. |
| `prefers-reduced-transparency: reduce` | Nahradí poloprůhledné `rgba` pozadí karet a hlavičky plnými, neprůhlednými barvami (pro světlý i tmavý režim). | Zvyšuje čitelnost textu pro uživatele, kterým dělá problém průhlednost a splývání prvků na pozadí. |
| `prefers-contrast: more` | Nastaví maximální kontrast barev (černá/bílá), výrazné ohraničení a podtrhne všechny odkazy. | Zajišťuje dobrou čitelnost obsahu a rozlišení odkazů pro uživatele se slabším zrakem. |
| `forced-colors: active` | Vynutí systémové barvy rozhraní (`CanvasText`, `Highlight`) a přidá viditelné ohraničení karet, tabulky i fokusu. | Zachovává přehlednou strukturu a viditelnost interaktivních prvků v režimu vysokého kontrastu Windows. |
| Kombinace (`dark` + `reduced-transparency` / `contrast: more`) | Kombinuje tmavý režim s neprůhledným pozadím nebo s maximálním kontrastem textu a odkazů. | Zaručuje, že se jednotlivá uživatelská nastavení navzájem nepřebíjí, když jsou zapnutá současně. |

## Další dokumentace

* [Zpráva o přístupnosti (WCAG 2.2 AA)](ACCESSIBILITY.md)