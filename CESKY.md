# Jak jsem dostal AUX do původního kazetového rádia v Suburbanu

[English version](README.md) · GM/ELECLA 93425101 · Chevrolet Suburban 1996 (GMT400) · TDA7313D

Pět páček ekvalizéru, kazeta uprostřed… Tohle rádio jsem prostě chtěl v autě nechat. Jen jsem do něj potřeboval dostat zvuk z obrazovky Carpuride. Nakonec stačilo pár součástek na kousku destičky a zdířka na zadní straně. Zepředu na rádiu úpravu nepoznáte.

<img src="photos/front.webp" alt="Původní GM rádio s pětipásmovým ekvalizérem a tlačítkem DNR" width="510">

**Co už mi hraje:** stereo z Carpuride W701 Plus přes vlastnoručně vyrobený třímetrový kabel. Využil jsem vstup, kam normálně přichází zvuk z kazetového předzesilovače. Má to jeden háček. Po téhle úpravě už hudbu z kazety neuslyšíte. Kazeta může dál sloužit jako přepínač.

## Nejdřív se podívejte pod kryt

Moje rádio je z mexické verze Suburbanu a má označení **GM/ELECLA 93425101**. U podobných rádií Delco může být uvnitř jiná deska. Na fotce hledejte uprostřed čip **TDA7313D**. Fotil jsem to během práce, takže podle volných drátků na fotce raději nepájejte.

![Detail desky s čipem TDA7313D uprostřed](photos/tda7313d.webp)

U mě vede zvuk kazety na **pin 13 (L3, levý)** a **pin 9 (R3, pravý)**. [Rozložení vývodů TDA7313 najdete na první straně, pohled shora](https://www.ame.cz/TDA7313-a261375.pdf#page=1). Než něco odpojíte, najděte značku pinu 1 a projděte si cesty na své desce. Čip má tři páry vstupů a u jiného rádia může být kazeta na jiném páru.

Tady jsou přímo plošky na mé desce, označené **13 = levý (L)** a **9 = pravý (R)** kanál. Vedou ke vstupům čipu, takže není potřeba pájet přímo na jeho drobné nožičky.

<img src="photos/tda7313d-pins.jpg" alt="Plošky vstupů TDA7313D označené 13 (levý) a 9 (pravý)" width="500">

## Co stačilo koupit

- 2× odpor 47 kΩ a 2× odpor 10 kΩ
- 2× elektrolytický kondenzátor 10 µF / 50 V
- 1× panelová stereo zásuvka jack 3,5 mm
- Stíněná dvoulinka a kousek univerzální destičky, mně stačilo asi 3 × 3 cm

![Levý a pravý kanál s děliči a vazebními kondenzátory](wiring.svg)

## Jak jsem to zapojil

1. Rádio před rozebráním a pájením odpojte od napájení. Najděte obě cesty od kazetového předzesilovače ke vstupům čipu. Odpájel jsem oba původní vazební kondenzátory v cestě od kazetového předzesilovače, jeden pro každý kanál. Na odpojeném rádiu si proměřte, která ploška po odstraněném kondenzátoru vede k pinu 13 nebo 9. Do těchto plošek na straně čipu jsem napájel malé kolíky, abych mohl AUX destičku kdykoliv odpojit. Nenechávejte oba zdroje spojené a nepřipojujte jack k magnetické hlavě.
2. Špička jacku (Tip) je levý kanál, prostřední kroužek (Ring) pravý a zbytek (Sleeve) společná zem. U zásuvky si kontakty proměřte se zasunutým konektorem. Obě značky Sleeve ve schématu jsou stejná zem. V rádiu použijte ověřenou signálovou zem. Mínus reproduktoru sem nepatří.
3. Z jacku jsem vedl každý kanál přes 47 kΩ. Za tímto odporem se cesta větví. Přes 10 kΩ vede na zem a přes kondenzátor 10 µF do rádia. **Plus kondenzátoru patří směrem k rádiu.** Na obou vstupech jsem naměřil asi 4,3 V stejnosměrných při FM i TAPE. Kondenzátor tohle napětí oddělí od přehrávače.
4. Na samotné destičce bez rádia a přehrávače by mezi každým vstupem a zemí mělo být přibližně 57 kΩ. Zkontrolujte i případné zkraty. Před vrtáním sundejte plech, ať piliny neskončí na desce. Ověřte si místo na zasunutý jack za palubkou. Destičku zaizolujte a upevněte.

<img src="photos/jack.webp" alt="Hotová zdířka AUX 3,5 mm vzadu na rádiu" width="460">

Takhle vypadají oba napájené kolíky. Signál z naší AUX destičky k nim vede přes její vlastní vazební kondenzátory. Ověřenou signálovou zem jsem připojil zvlášť vodičem.

<img src="photos/tda7313d-headers.jpg" alt="Dva napájené kolíky v ploškách původních kondenzátorů pro rozpojitelné vodiče AUX" width="500">

## Destička proti přebuzení

Při vyšší hlasitosti telefonu to chrčelo. Dělič ze 47 kΩ a 10 kΩ pustí dál asi 18 % původního napětí, když nepočítám zatížení vstupem rádia. Takhle jsem obě větve poskládal na destičku se samostatnými měděnými ploškami.

A takhle vypadá moje hotová destička. Žádná věda: čtyři odpory, dva kondenzátory a dvě pinové lišty na kousku univerzálního plošňáku.

<img src="photos/aux-perfboard.jpg" alt="Hotová napájená destička AUX se čtyřmi odpory, dvěma kondenzátory a pinovými lištami" width="510">

![Rozmístění součástek a pohled ze strany pájení](perfboard-cs.webp)

[Anglický nákres](perfboard-en.svg) · Destičku otočte jako stránku v knížce. Řádek 10 zůstane nahoře.

| Kanál | 47 kΩ | 10 kΩ | Kondenzátor − / + | Izolované propojky |
|---|---|---|---|---|
| Levý | B09–E09 | B07–E07 | G09 / H09 | A08–B09, E07–E09–G09, H09–J08 |
| Pravý | B05–E05 | B03–E03 | G05 / H05 | A07–B05, E03–E05–G05, H05–J07 |

Body A06, B07, B03 a J06 spojte na společnou zem. Vedl jsem ji podél řádku 01.

## Co jsem odpájel u mechaniky

![Boční destička TOM-1 na kazetové mechanice](photos/tape-board.webp)

Tady je ta malá boční destička, kterou jsem celou odpájel od kabeláže mechaniky. Nejdřív si vyfoťte a označte vodiče. Nechte si oba drátky ke spínači na další fotce. Čip TDA7313D zůstává na hlavní desce.

## Čím přepínat FM a AUX?

![Spínač vložení kazety na původním držáku](photos/tape-switch.webp)

**Kazetou.** Když jsem sepnul původní kontakt detekce kazety, rádio přešlo na TAPE a hrál AUX. Po rozepnutí se vrátilo FM. Před úplným zasunutím kazety si ověřte, že ji s odpojeným motorkem zvládnete i vytáhnout.

**Vlastním tlačítkem.** Pokud máte obyčejný kontakt, který zůstane po vložení kazety sepnutý, můžete ho nahradit tlačítkem s aretací. Na odpojeném rádiu nejdřív proměřte, které dva kontakty se při vložení spojí a při vysunutí rozpojí. Tlačítko má jen spojit stejné dva body. Nepřivádějte tam 12 V. Pokud rádio hlídá i otáčení mechaniky, samotný kontakt nemusí stačit. Tuhle variantu jsem zatím nestavěl.

## První poslech

Stáhněte hlasitost rádia i přehrávače, přepněte na TAPE a zkuste nahrávku, která střídá levý a pravý kanál. Pak pomalu přidávejte. Nejdřív jsem dal do cesty jen sériové odpory. Když jsem telefon pořádně zesílil, zvuk pořád zkresloval. Nejvíc pomohlo přidat těch 10 kΩ na zem do každého kanálu. Pokud to u hlasitých skladeb začne chrčet, zkuste nejdřív ubrat na zdroji.

Hotové rádio hraje! Vyzkoušel jsem ho s Carpuride W701 Plus přes třímetrový stereo kabel do zadní zdířky. Rušení s nastartovaným motorem ještě musím vyzkoušet. Jestli to rozchodíte na jiném rádiu, přidejte prosím číslo ze štítku, fotku desky a na které piny vám vede kazeta. Dalšímu člověku to ušetří dost hledání.
