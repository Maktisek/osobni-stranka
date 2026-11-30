# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami                                                                                  | Po opravách                                   |
| --- |------------------------------------------------------------------------------------------------|-----------------------------------------------|
| Lighthouse (Accessibility) | 100                                                                                            | Nebylo třeba žádných oprav - vše je v pořádku |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors                                                                    | Nebylo třeba žádných oprav - vše je v pořádku |
| Test klávesnicí | Všechny odkazy jsou jasně zvýrazněny, když na ně uživatel najede, po stránce se hezky pohybuje | Nebylo třeba oprav                            |

## Nalezené problémy a jejich opravy

| Problém                                                | Jak jsem ho našel        | Oprava (commit) | Kritérium WCAG                                                     |
|--------------------------------------------------------|--------------------------| --- |--------------------------------------------------------------------|
| Gramatické chyby v textu                               | Kontrola skrze Gemini AI | `bdd5f78` | --------------------------------------------------------                                              |
| Zduplikované media query pro reduced transparency      | W3C CSS Validator        | `b4ecb92` | --------------------------------------------------------                                              |
| Na menších zařízení byly některé odkazy až příliš malé | Rada od Gemini AI        | `4664be1` | `1.4.4` (velikost písma ve figcaption) a  `2.5.8` (klikací plocha) |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, bílý text, tmavší odstíny modré | ANO |
| prefers-contrast: more | Vyšší kontrast mezi textem a pozadím, vynikající a podtržené odkazy | ANO, jak pro white tak dark mode |
| prefers-reduced-motion: reduce | Při najetí na odkaz se text odkazu nezvětšil, barvy se při najetí mění instantně a po kliknutí na odkaz jsem byl přesměrován hned | ANO |
| prefers-reduced-transparency: reduce | Poloprůhledná pozadí karet a hlavičky (rgba) se nahradila plnou neprůhlednou barvou a vypnulo se rozostření (backdrop-filter: none). | ANO |
| forced-colors: active | Prohlížeč vynutil systémové barvy a zmizely stíny; okraje karet, tabulky, hlavičky i fokus při ovládání klávesnicí zůstaly jasně viditelné. | ANO |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`img/ja.webp`, `LastMemory.webp`, `ForestMarket.webp`, `Radiace.webp`) mají vyplněný popisný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce se nenachází žádné předtočené čistě zvukové ani čistě obrazové záznamy. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná videa se zvukovou stopou, která by vyžadovala titulky. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná synchronizovaná multimédia (videa). |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje žádné živé audio ani video vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje žádná předtočená videa vyžadující audiokomentář. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<figure>`, `<figcaption>`), hierarchie nadpisů `<h1>`–`<h3>` a tabulka dovedností má `<caption>`, `<thead>`, `<tbody>` a atributy `scope="col"` / `scope="row"`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí elementů v DOMu přesně odpovídá vizuálnímu čtení shora dolů (hlavička, navigace, O mně, Projekty, Dovednosti, Kontakt, patička). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádné instrukce ani texty na stránce neodkazují pouze na tvar, barvu, velikost nebo vizuální umístění prvku. |
| 1.3.4 | Orientation | AA | Splněno | CSS v `style.css` neblokuje zobrazení na výšku ani na šířku; flexbox a responzivní breakpointy (`40em`, `60em`, `80em`) fungují v obou orientacích. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje žádné vstupní formulářové prvky (`<input>`, `<select>`, `<textarea>`). |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným nositelem informace; nadpisy a sekce jsou odděleny rámečky a strukturou, v režimu `prefers-contrast: more` jsou odkazy navíc podtržené. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu vůči pozadí splňuje minimálně 4,5:1 ve světlém (`#000000` na `#e8e8e8`) i tmavém (`#e6e8ec` na `#12151a`) režimu, ověřeno v Lighthouse. |
| 1.4.4 | Resize Text | AA | Splněno | Písmo je definováno v relativních jednotkách `rem` (`0.9rem` až `2.4rem`) a při přiblížení na 200 % zůstává veškerý obsah čitelný bez ztráty informací. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je řešen jako skutečný HTML text stylovaný přes CSS, obrázky jsou použity jen jako fotografie a náhledy projektů. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce viewportu 320 px (odpovídá 400 % zoomu) se layout díky `flex-direction: column` a relativním šířkám přeskupí do jednoho sloupce bez horizontálního posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ovládací prvky, focus rámečky a ohraničení karet/tabulek (`--border-color`) mají dostatečný kontrast vůči pozadí, navíc podporují `prefers-contrast: more` a `forced-colors: active`. |
| 1.4.12 | Text Spacing | AA | Splněno | Kontejnery karet a odstavců nemají fixní výšku (`height`), takže při zvětšení řádkování či mezer mezi písmeny nedochází k oříznutí ani překrytí textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje žádný dodatečný vyskakovací obsah (tooltipy, rozbalovací menu) při najetí myší nebo zaměření fokusem. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (skip-link, navigační odkazy, e-mail, GitHub, odkaz zpět na začátek) jsou běžné elementy `<a>` plně ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky klávesou `Tab` a `Shift+Tab` fokus plynule projde všemi odkazy bez zacyklení v jakékoli části stránky. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje žádné časové limity pro čtení ani interakci. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky se pohybující, blikající ani rolující obsah (pouze přechody při interakci uživatele, které respektují `prefers-reduced-motion`). |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající animace ani prvky, které by blikaly více než třikrát za sekundu. |
| 2.4.1 | Bypass Blocks | A | Splněno | Hned jako první prvek v `<body>` je umístěn odkaz `<a class="skip-link" href="#obsah">Přejít na obsah</a>`, který přeskočí hlavičku a navigaci přímo na `<main id="obsah">`. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má v `<head>` výstižný titulek `<title>Matěj Pospíšil – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu při tabulování odpovídá logické struktuře stránky: skip-link -> navigace -> kontakty -> odkaz zpět na začátek v patičce. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají srozumitelné textové popisky vyjadřující jejich cíl (např. „O mně“, „Projekty“, „Matěj Pospíšil - GitHub“, „Zpět na začátek“). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci (single-page), nikoli o web složený ze sady více samostatných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Každá sekce má jasný a výstižný nadpis (`<h1>Matěj Pospíšil</h1>`, `<h2>O mně</h2>`, `<h2>Projekty</h2>`, `<h2>Dovednosti</h2>`, `<h2>Kontakt</h2>`) a podsekce projektů mají `<h3>`. |
| 2.4.7 | Focus Visible | AA | Splněno | Při navigaci klávesnicí je fokus na odkazech viditelný (styl `:focus-visible`, výchozí obrys prohlížeče a v `forced-colors: active` explicitní `outline: 3px solid Highlight`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá fixní lišty ani překrývající modální okna, takže prvek s fokusem není nikdy zakrytý jiným obsahem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková gesta ani tahy po dráze; vše funguje na prosté kliknutí/klepnutí. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Všechny odkazy používají standardní chování prohlížeče, kdy se akce provede až po uvolnění tlačítka myši/dotyku (`click`), nikoli při stisknutí (`down-event`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se plně shoduje s jejich přístupným názvem (nejsou přepisovány nekonzistentním `aria-label`). |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá žádné funkce ovládané pohybem zařízení nebo uživatele. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetažením (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační i kontaktní odkazy jsou odděleny mezerami (`gap: 10px 15px`) a mají dostatečnou klikací plochu alespoň 24 × 24 px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk dokumentu je definován v kořenovém elementu `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Text stránky je konzistentně v češtině; vlastní názvy projektů a technologií (Java, GitHub, Forest Market) nevyžadují změnu čtecího profilu. |
| 3.2.1 | On Focus | A | Splněno | Zaměření jakéhokoli odkazu fokusem nevyvolá nečekanou změnu kontextu, přesměrování ani otevření okna. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje žádné formulářové prvky, jejichž změna hodnoty by mohla vyvolat změnu kontextu. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web je tvořen jedinou HTML stránkou, takže se zde neopakuje navigace napříč více stránkami. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí (např. karty projektů `.card` nebo navigační odkazy) jsou označeny a stylovány jednotně po celé stránce. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaje (`<section id="kontakt">`) jsou umístěny na stálém, logickém místě v závěru hlavního obsahu a odkazuje na ně hlavní navigace. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje žádné formuláře ani uživatelské vstupy, u kterých by mohla nastat chyba zadání. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné vstupní prvky vyžadující popisky nebo instrukce k vyplnění. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře, kde by bylo možné navrhovat opravy chybných vstupů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí žádné právní, finanční ani datové transakce uživatele. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový proces zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje žádné přihlašování ani autentizaci uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity výhradně nativní HTML prvky (`<a>`, `<table>`, `<th>`, `<td>`) se správnými atributy (`href`, `aria-label`, `aria-labelledby`, `scope`), takže čtečky obrazovky znají jejich roli i název. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky negeneruje žádné stavové zprávy ani notifikace. |