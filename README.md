# Florbal Ňuňísků

Hra pro Lucii (florbal s plyšovými Ňuňísky). Ahoj tati, tady je kontext, ať se v tom rychle zorientuješ. 🙂

**Hraje se na:** https://luciehavrankovacz-hub.github.io/florbal-nunisci/
**Zdroják:** jeden soubor `index.html` (HTML + CSS + JS, canvas, žádné závislosti, žádný build krok).

## Jak nasadit změnu

Uprav `index.html` a pushni do `main` — GitHub Pages se aktualizuje samo (může trvat ~1 minutu, případně Ctrl+F5).

```
git clone https://github.com/luciehavrankovacz-hub/florbal-nunisci.git
# uprav index.html
git add index.html
git commit -m "popis změny"
git push
```

Lokálně stačí `index.html` otevřít v prohlížeči (`file://`), žádný server není potřeba.

## Jak to funguje (přehled kódu)

Vše je v `index.html`, žádné děleni na díly (na rozdíl od Země Ňuňísků). Zhruba odshora dolů:

- **`TEAMS`** — 8 týmů podle skutečných plyšáků (pandici/bobrici/cici/vlcci/clawsby/veverky/mysky/pejsci), každý má `furs[]` (barvy srsti), `jersey` (barva dresu), `captain` (jméno kapitána) a `names[]`. Hráč si v menu vybírá `keyA`/`keyB`.
- **`P(...)`** — tovární funkce na jednu postavičku (hráč nebo rozhodčí). `makeTeams()` postaví sestavu 5+1 podle `FORM` (pozice v poli), `assignNums()` rozdá čísla (kapitán = 7, viz `p.captain`), kapitán navíc naskočí doprostřed hřiště místo do formace vzadu.
- **Svět je větší než plátno**: `FW×FH` (2500×1350) vs. viditelné okno `VW×VH` (1360×760). `cam` sleduje `me` (postavu pod kontrolou), `drawMinimap()` kreslí mapku vpravo nahoře.
- **`me`** = postava, kterou hráč ovládá. Nastavuje se v `pickMe()` (auto-přepnutí, jen když tvůj tým získá míček) a `switchPlayer()` (ruční přepnutí na klávesu **Z** / tlačítko VYSTŘÍDAT — vybere nejbližšího k míčku).
- **`step()`** — hlavní herní smyčka (60×/s): pohyb hráčů/AI (`aiTarget()`), fyzika míčku, kolize, brankářské zákroky, časovač, případně nájezdy.
- **`stealCheck()`** — kdokoliv z opačného týmu může náhodně vypíchnout míček držiteli (i tobě, i bot brankář, ale **brankář jen blízko vlastní branky** — kontrola `Math.abs(o.x-gx)>240`). Šance na krádež škáluje s `diff` (0/1/2 = lehký/střední/těžký bot).
- **`foul()`** — část krádeží (16 %) rozhodčí odpíská jako faul → nájezd (`mode='shootout'`) pro faulovaný tým.
- **Nájezdy**: `setupPen()`/`penNext()`/`penEnd()`. Když střílí soupeř, hráč přebírá kontrolu nad **svým brankářem** (viz `me=turn==='A'?players[1]:players[0]` v `setupPen`).
- **Brankáři jsou záměrně mnohem rychlejší a reaktivnější** než hráči v poli (`sp:9.5` vs. běžných `3.7–4.8`, zrychlení `acc=2.2` vs. `0.55`) a předvídají dráhu letícího míčku (`aiTarget()`, blok `if(!ball.owner&&ball.vx*dir>0.5)`). Bez toho byly góly prakticky nechytatelné — bylo to hlášeno jako problém a takhle je to teď vyladěné. Neredukovat bez otestování, jestli se pořád dá chytat.
- **Kreslení**: `drawPlush()` kreslí jednu postavičku (uši podle `type`: cica/pejsek/zajic/medvidek/panda-rozhodčí), `drawField()` hřiště a tribuny, `drawHud()` skóre/čas/ovládání, `drawExtras()` pauza/ukazatel síly střely/energie/šipka k míčku, `drawEffects()` konfety a ohon míčku.
- **Zvuky** jsou generované přes WebAudio (`beep()`/`SFX`), žádné zvukové soubory, tlačítko/klávesa M ztlumí (`ticho`, `localStorage.florbalTicho`).
- **Komentátor** (`hlas(skupina,priorita)`, texty v `HLASKY`): dramatické hlášky namluvené neuronovým hlasem (Pocket TTS CZ), MP3 v `komentator.js` (musí ležet vedle hry; bez něj hra jen mlčí). **Florbalky** kreslí `hokejkaObr()`.
- **`localStorage`**: `florbalRekord` (nejlepší skóre), `florbalDres` (vybraný vzor dresu — normální/pruhovaný/duhový/zlatý), `florbalSerie` + `florbalZlata` (série výher po sobě, 3 odemknou zlatý třpytivý dres).
- **Kapitán (`assignNums`/`num===7`)**: žlutý odznak „C" a jméno „(C) Jméno" v `drawPlush()`, vysvětlivka v menu.
- **Trenéři (`coachA`/`coachB`, `drawCoach()`)** a **oslava po výhře (`celebrateTeam`)** — kosmetika, žádný vliv na hru.
- **`stumble`** — vtipné zavrávorání s hvězdičkami při tvrdé srážce dvou hráčů (viz `rozestup()`/kolizní smyčka v `step()`), na chvíli je hráč pomalejší.

## Ovládání (pro hráče)

Šipky/WASD nebo myš = pohyb, mezerník (držet) = nabitá střela, V = vypíchnout, N = nahrát (chytřejší nahrávka — hledá volného spoluhráče vepředu, ne jen nejbližšího), B = stop, Shift = sprint (ubývá energie), Z = vystřídat hráče, P/Esc = pauza (P/Esc a Z jsou v multiplayeru vypnuté, viz níž).

## Hraní přes internet — ZAPOJENO (2026-08-03)

Ve složce **`multiplayer/`** je `sit.js` (celé spojení, beze změny — pořád
stejný kód jako v Zemi Ňuňísků) + `ukazka.html`/`zkouska.py` na ověření, že
spojení jede samo o sobě. `index.html` teď na `sit.js` odkazuje a menu má
tlačítka **Založit hru** / **Připojit se**.

**Jak je to udělané** (přesně podle `NAVOD.md`, jen zapsané do skutečné hry):
- Kamarád vždycky ovládá **`players[7]`** — první hráč v poli týmu B (ne
  brankář) — přes klávesy, nikdy nepočítá svět sám (`jsemKlient` v
  `jedenKrok()` vynechá `step()`, jen dojíždí k přijatým pozicím).
- Hostitel **přijaté klávesy** (`ciziKlavesy`, bitový řetězec 9 znaků) používá
  přesně jako `keys` pro `me` — viz nová větev `p===kamarad` v pohybové
  smyčce `step()`. Hrany (stisk/pušení) spouští `poke(kamarad)`/`pass(kamarad)`/
  `stopIt(kamarad)`/`shoot(kamaradCharge,kamarad)` v `SIT.kdyzPrijde`.
- `shoot/pass/poke/stopIt` teď berou parametr `who` (default `me`) — ovládají
  buď lokálního hráče, nebo kamaráda, a na klientovi jsou samy o sobě no-op
  (`if(SIT.zapnuto&&!SIT.jsemHost)return;`), aby si klient nikdy nepočítal
  vlastní verzi pravdy.
- **`resetPositions()` po každém gólu staví `players` znova** (nové objekty) —
  proto tam musí být `if(SIT.zapnuto&&SIT.jsemHost)kamarad=players[7];`, jinak
  by hostitel po prvním gólu ovládal zahozenou neviditelnou postavičku.
- Hostitel 20×/s posílá `rozesliStav()` (pozice/dx/dy/číslo/stumble všech
  hráčů, míček, skóre, čas, rozhodčí, cheer/shake/celebrace) přes `SIT.rychle`;
  klient dojíždí k přijatým `cx/cy` (ne skok, viz `jedenKrok()`). `say()`
  navíc pošle hlášku (`t:'msg'`) a `goal()` pošle `t:'gol'` na konfety+zvuk.
- **Nefunguje/neřešeno zatím**: nájezdy v multiplayeru (tlačítko je schválně
  zablokované), myš/tažení a HUD tlačítka (STŘÍLET/VYPÍCHNOUT/…) pro
  kamaráda — ten musí ovládat klávesnicí. Víc než jeden kamarád (sit.js to
  umí, hra zatím ne — `od===1` je natvrdo).
- **Ověřeno** dvěma headless Chromy proti sobě (stejný trik jako
  `zkouska.py`) — hostitel i kamarád skončili se stejnou pozicí kamaráda
  i míčku (na pixel přesně po doježdění), a klávesy V/N/mezerník/B na
  kamarádovi proběhly bez pádu. Skutečné hraní na dvou počítačích přes
  internet (ne jen localhost) jsem needělala — to by chtělo vyzkoušet.

## Nápady na vylepšení (neřešeno)

- Nájezdy v multiplayeru.
- Myš/dotyk a HUD tlačítka pro kamarádova hráče (zatím jen klávesnice).
- Víc než jeden kamarád najednou (sit.js umí až 7).
- Vlastní editor sestavy (kdo hraje na jaké pozici).
- Uložení nejlepšího skóre per obtížnost, ne jen jedno globální číslo.

## Chytřejší boti a Legenda (6. 12. 2026)
- Boti jsou o dost lepší: rychlejší, přesnější, tvrdší střelba, víc kradou míček, brankář chytá lépe a chytře míří do rohů.
- Nová obtížnost 😈 **Legenda** (nejtěžší) + počítadlo výher za každou obtížnost.
- V nájezdech boti vždy střílejí naplno.

## Oslavy (7. 12. 2026)
- Po gólu střelec utíká, spoluhráči ho honí, a když ho doženou, radují se kolem něj.
- Po výhře celý vítězný tým honí svého brankáře (i po nájezdech).
- Kód: `zacniOslavu(vudce,typ,konec)` a `oslavaKrok()` v `index.html`.

## Hala (7. 12. 2026)
- Místo fotbalového trávníku se hraje v hale: dřevěné parkety, odlesky světel, bílé mantinely s reklamami, tribuny a florbalové čáry. Velikost hřiště a branky zůstaly.

## Skóre a čas (7. 12. 2026)
- Hra se přizpůsobí výšce okna, takže se nahoře neschová výsledková tabule.
- Větší tabule se skóre a nápisem „Zbývá do konce“; posledních 30 vteřin čas bliká.

## Střídačka (7. 12. 2026)
- Při nájezdu sedí ostatní hráči u horního mantinelu (`stridacka`). Když nájezd padne (tvůj i botův), vyběhnou a radují se se střelcem. Ve hře po internetu zatím ne.

## Třetiny, fauly a plynulé oslavy (7. 12. 2026)
- 3 třetiny po 1 minutě, čistý čas (hodiny stojí), mezi nimi přestávka a vhazování ve středu.
- Tlačítko V proti soupeři s míčkem: 5 % tvrdý faul (nájezd), 20 % volný úder soupeře, jinak vypíchnutí. Boti: viz níže.
- Volný úder podle pravidel IFF 2026 (506): z místa přestupku, mimo brankoviště, soupeři 3 m daleko, smí se střílet přímo na bránu.
- Oslavy: 6 různých stylů běhu, plynulý pohyb.
- Zatím bez výměny stran mezi třetinami.

## Online a mobil (7. 12. 2026)
- Každý hráč má svůj tým: kamarád posílá volbu `tym`, stejný tým se odmítne. Verze spojení `f2` (obě strany musí mít novou hru).
- Stav 30×/s + zpráva `sestava`, když se změní hráči na hřišti; kamarád přehrává se zpožděním 100 ms a prokládá polohy.
- Mobil: joystick a tlačítka (`#dotyk`) jen napodobují klávesy.
- Omezení: svět počítá zakladatel – nesmí okno schovat. Bez TURN serveru nemusí spojení projít přes některá mobilní data / školní sítě. Samostatné nájezdy ve dvou nejsou.
- Rozehrávka: klikne se (ťukne) na cíl – `rozehrajNa(x,y)`; blízko brány = střela, jinak přihrávka a spoluhráč si pro ni doběhne. Kamarád posílá zprávu `klik`.
- Soupeřův bot při braní míčku (proti botům): 10 % nájezd, 40 % volný úder (přání z 7. 12.). Tvoji spoluhráči a boti ve hře s kamarádem: 2 % / 5 %.

## Legendární oslavy (8. 12. 2026)
- Gól na vyrovnání nebo na vedení o jeden (`jeLegendarni`) = velká oslava (~10 s): přiběhne trenér a 4 náhradníci, vyhazování střelce se saltem, kolotoč, ohňostroj, reflektory, nadpis. Ostatní góly jako dřív.
- Výhra (~15 s): totéž s víc hody, zlatým deštěm, pohárem a týmovou fotkou.
- Jde přeskočit: Enter / klik / ťuknutí (po 1 s; u hry s kamarádem jen zakladatel).
- Jména náhradníků jsou v `NAHRADNICI` (vymyšlená, dají se přepsat).
- Rozhodující gól po siréně nebo v rozstřelu jde rovnou do oslavy vítězů.
- Verze spojení `f4` (obě strany musí mít novou hru).

## Statistiky, záznam, šampionát, tresty a střídání (8. 12. 2026)
- **Statistiky po zápase:** ocenění (hvězda zápasu, střelec, nahrávač, brankář…), porovnání týmů, průběh gólů, tabulka hráčů. `dataStatistik()` / `ukazStatistiky()`; kamarádovi online se posílají se zprávou `konec`.
- **Zpomalený záznam gólu:** po oslavě, přeskočí se Enterem / klikem (`prehrajZaznam`).
- **Šampionát:** čtvrtfinále–semifinále–finále, třetiny 30 s (`delkaTretiny`), ostatní zápasy losem. Remíza = rozstřel, po 17 kolech los. Jen proti botům; po obnovení stránky se rozehraný šampionát ztratí.
- **Trest 20 s:** tlačítko V 3 % (nájezd 5 %), soupeřův bot 5 % (nájezd 10 %), ostatní boti 1 % (nájezd 2 %). Končí dřív po gólu v přesilovce; nejvýš 2 na tým.
- **Střídání:** kádr 10 plyšáků, kondice; boti se střídají sami, svůj hráč klávesou **C** (mobil tlačítko STŘÍDEJ), sám až pod 6.
- Verze spojení `f5` (obě strany musí mít novou hru).

## Oprava: hráči se divně otáčeli (8. 12. 2026)
- Hráč se dřív bleskově natočil po každém drobném pohybu a na svém místě přešlapoval sem a tam.
- Teď se otáčí plynule (`otoc` / `natocHrace`): kdo běží, kouká kam běží, kdo stojí, kouká na míček. Bot na svém místě dobrzdí a zůstane stát. Hokejka se už u svislé polohy nepřeklápí sem a tam.
- Platilo to pro celou hru, nejen pro přesilovku. Verze spojení zůstává `f5`.

## Mistrovství světa (8. 12. 2026)
- Tlačítko **🌍 MISTROVSTVÍ SVĚTA**: výběr týmu a obtížnosti (Lehké = soupeři lehcí/střední, Normální = i těžcí, Těžké = i legendy). Náhodný los do skupin A/B po 4.
- Skupina: 3 zápasy, body 3 / 2 (výhra na nájezdy) / 1 / 0. Druhá skupina se ukáže až po dohrání té tvojí. Play-off křížem: A1–B4, B2–A3, B1–A4, A2–B3, pak semifinále a finále (o 3. místo se nehraje).
- Zápasy botů se „odehrají“ losem, těžší obtížnost vyhrává výrazně častěji (`odehrajBoty`, 82 / 94 / 98 %).
- Třetiny 30 s, finále 1 min, remíza = nájezdy.
- **Ukládání** (`localStorage` `florbalMS`): tlačítko 💾 i uprostřed zápasu, průběžně každých 1,5 s a při zavření stránky. Po návratu odpočet 3 s. Ukládá se jen v tomto prohlížeči.
- **Mega oslava** po finále (~45 s, jde přeskočit): stupně, obří pohár, předávání všem, čestné kolečko, medaile a fotka (`megaKrok`, `kresliPoharMS`). Když ve finále nehraješ, pustíš ji tlačítkem OSLAVA MISTRŮ.
- Nové hlášky `ms…` v `komentator.js`. Verze spojení zůstává `f5`.

## 🏛️ Síň slávy

V menu je nové tlačítko **Síň slávy** – vitrína se vším, co jsi vyhrál:

- 🌍 pohár mistrů světa, 🏆 pohár ze šampionátu, 🥈 stříbrná medaile za prohrané finále
- u každého je, **za jaký tým**, **na jaké obtížnosti**, výsledek finále a datum
- poháry vyhrané dřív se ukážou taky (jen bez podrobností)

Ukládá se do prohlížeče (`localStorage` klíč `florbalSin`).

## 💪 Trénink

Nové tlačítko **Trénink** v menu, tři disciplíny, u každé rekord a medaile:

| Disciplína | O co jde | 🥉 / 🥈 / 🥇 |
|---|---|---|
| 🎯 Střelba na terče | šipka jezdí po bráně, vystřel, když míří na terč (30 s, zlatý terč za 3) | 12 / 24 / 36 bodů |
| 🚧 Slalom s míčkem | proběhni 7 branek z kuželů a dej gól, sražený kužel = +1 s | do 25 / 19 / 15,5 s |
| 🧤 Chytání v bráně | střely jsou čím dál tvrdší, po 3. gólu konec | 5 / 12 / 20 zákroků |

Trénink má vlastní krok i kreslení (`mode='trenink'`, funkce `treninkKrok`), do zápasů nezasahuje.
Rekordy jsou v `localStorage` pod klíčem `florbalTrenink`.

## 🥉 Zápas o bronz a stupně vítězů

- V **mistrovství světa** i v **šampionátu** hrají poražení ze semifinále o 3. místo (třetiny 30 s).
- Když turnaj skončí, po oslavě se ukážou **stupně vítězů**: bronz, stříbro a nakonec zlato s pohárem.
  Z okna turnaje se dají pustit znovu tlačítkem „🏅 Stupně vítězů“.
- Bronzová medaile se ukládá do Síně slávy.

Dřív uložené rozehrané mistrovství funguje dál (zápas o bronz se v něm doplní sám).

## 💀 Extrémní bot a Legendární mistrovství

- Nová síla bota **Extrémní**: rychlejší, přesnější, víc krade míček a má nejlepšího brankáře.
- V mistrovství světa nová obtížnost **👑 Legendární**: soupeři jsou lehcí, střední, těžcí, legendy i extrémní.

## 🤪 Šílený bot, pokřik o přestávce a vyloučení

- Řídíš vždycky hráče, který je **nejblíž míčku** (Z = vzít si jiného).
- Spoluhráči **uhýbají z cesty** tomu, kdo nese míček, a neblokují ho.
- Po 1. a 2. třetině týmy doběhnou k lavičkám, udělají kolečko a zakřičí (Enter = přeskočit).
- Při vyloučení se ukáže cedule, hráč dojde na trestnou lavici a po trestu se zase vrátí.
- Nová síla bota **🤪 Šílený** a mistrovství **🤪 Šílené** (jen těžcí, legendy, extrémní a šílení).

## Trestná lavice, přihrávky a buly

- U spodního mantinelu jsou dvě **trestné lavice** a hráč na nich sedí klidně.
- Přihrávka (**N**) jde nejbližšímu spoluhráči ve směru, kam běžíš.
- Po přestávce obraz skočí rovnou na **buly** a před vhazováním je krátké odpočítávání.

## 🧤 Hod brankáře

Když tvůj brankář chytí míček, hra se zastaví (jako u volného úderu) a **kliknutím nebo ťuknutím** vybereš, kam ho hodí.
Po 8 sekundách hodí sám. Rukou se gól dát nedá.

## 👕 Hráči

Nové tlačítko v menu: **soupisky všech 8 týmů** (10 hráčů v každém) a **tabulka všech hráčů** od prvního po poslední místo
podle bodů (góly + asistence). Sčítá se za celou dobu z odehraných zápasů (i trestná střílení, nájezdy po remíze ne).
Uloženo v `localStorage` pod klíčem `florbalHraci`.

## 🧤 Brankáři zvlášť a zápasy botů

- V okně **Hráči** je nová záložka **Brankáři**: zápasy, zákroky, obdržené góly, úspěšnost, čistá konta a asistence.
  Tabulka hráčů je už jen pro hráče v poli.
- Počítají se i **zápasy, které mezi sebou hrají boti** v mistrovství a šampionátu (góly, asistence a zákroky se rozdělí hráčům).

Brankářská čísla jsou v `localStorage` pod klíčem `florbalBrankari`.

## 🎯 Výběr střelce na nájezd

Po faulu v zápase i v „Nájezdech“ z menu si vybereš, kdo z tvého týmu pojede (i náhradníka). V sérii jede každý jen jednou,
dokud se nevystřídají všichni. Rozhodující nájezdy po remíze jsou beze změny.

## ⚡ Superstřela, 🎵 gólová písnička, ⭐ hráč zápasu

- **Superstřela:** ukazatel pod názvem týmu se nabíjí přihrávkami, zákroky, vypíchnutím a střelami. Plný = **F**.
  Kapitánova ji brankáře smete skoro vždy. Má ji jen tvůj tým, boti ne.
- **Gólová písnička:** po gólu hraje písnička týmu od refrénu, dokud se nerozehraje buly. Vlastní mp3 se přidá v menu a zůstane jen v prohlížeči.
  Písničky ze složky `pisnicky/` vedle hry se na web nenahrávají.
- **Hráč zápasu:** po zápase se vyhlásí nejlepší hráč s pohárem; hvězdy se počítají v tabulce hráčů.
- Po spuštění z počítače má menu gólové písničky tlačítko na Suno a volbu „po gólu nic nehrát“.

## 🎩 Kličky, 🎞️ sestřih a 🃏 kartičky

- **Kličky** (s míčkem): **Q** otočka, **E** zorro, **R** jesle; **X** nebo tlačítko 🎩 vybere sama. Během kličky míček nikdo nesebere, boti je neumí.
- **Sestřih:** po zápase se přehrají góly a velké zákroky (nejvýš 6). Enter nebo klik ho přeskočí, v menu jde pustit znovu.
- **Kartičky:** za zápas balíček (výhra 3, remíza 2, prohra 1), album 80 hráčů, čtyři vzácnosti. Uloženo v `localStorage` (`florbalKarty`).

## 🏅 Měsíční liga

- Liga trvá měsíc, odpočet je nahoře v menu. Na konci se vyhlásí 3 nejlepší hráči a 3 nejlepší golmani, jejich týmy dostanou tituly a začne se od nuly.
- Při prvním spuštění téhle verze se dosavadní statistiky vyhodnotí jako liga č. 1. Nic se nemaže: v okně Hráči jde přepnout na celou kariéru. Uloženo v `localStorage` (`florbalLiga`).
