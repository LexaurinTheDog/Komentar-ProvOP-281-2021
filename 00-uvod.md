# Komentář k vyhlášce č. 281/2021 Sb., k provedení zákona o občanských průkazech a některých ustanovení zákona o cestovních dokladech a zákona o základních registrech

> **Znění účinné od 1. ledna 2026** (dokument e-Sbírky `SB-2021-00281_2026-01-01`), tj. ve znění vyhlášek č. 175/2023 Sb., č. 431/2023 Sb. a č. 450/2025 Sb. Komentář je zpracován **výhradně z lokálních materiálů**; nevyužívá živé komerční právní databáze.
>
> **Metodická poznámka:** Místní konsolidace vyhlášky konec účinnosti neuvádí; pozdější novely, které místní sbírka nezachycuje, nelze tvrdit ani vyloučit. Prováděný zákon č. 269/2021 Sb., o občanských průkazech (dále „**zákon o občanských průkazech**" nebo „**zákon**"), je citován podle místní konsolidace účinné od 1. listopadu 2026. Repozitář neobsahuje místní judikaturu k vyhlášce a komentář nepracuje s žádnými spisovými značkami — výklad vychází z textu vyhlášky, z prováděných zákonů, z přímo použitelných předpisů Evropské unie dostupných v místní sbírce a z obecných výkladových zásad. Obrazové vzory v přílohách č. 1 až 9 nejsou místně k dispozici (místní text zachycuje jen jejich nadpisy a doprovodné věty) a stejně tak nejsou dostupné technické standardy, na které vyhláška odkazuje (FIPS PUB 180-4, PKCS #1 v2.1, FIPS Publication 186-4, IETF RFC 5753, RFC 5280, ETSI TS 119 312 V1.3.1), ani dokument ICAO 9303; komentář z nich proto nic nedovozuje a jejich obsah nedomýšlí.

---

## Co tento předpis je

Vyhláška č. 281/2021 Sb., k provedení zákona o občanských průkazech a některých ustanovení zákona o cestovních dokladech a zákona o základních registrech (dále „**vyhláška**"), je **prováděcím právním předpisem Ministerstva vnitra** (dále „**ministerstvo**"), vydaným podle čl. 79 odst. 3 Ústavy, podle něhož mohou ministerstva „na základě a v mezích zákona" vydávat právní předpisy, jsou-li k tomu zákonem zmocněna. Jde o **souhrnnou prováděcí vyhlášku tří zákonů**: v převážné části (§ 1 až 28) provádí zákon č. 269/2021 Sb., o občanských průkazech, v části druhé (§ 29 až 32) zákon č. 329/1999 Sb., o cestovních dokladech, a v části třetí (§ 33) zákon č. 111/2009 Sb., o základních registrech.

Vyhláška nastoupila **současně s novým zákonem o občanských průkazech** — oba předpisy nabyly účinnosti dnem 2. srpna 2021 (§ 35 vyhlášky, § 74 zákona). Podle § 73 zákona č. 269/2021 Sb. se přitom zrušuje dosavadní zákon č. 328/1999 Sb., o občanských průkazech (bod 2), a samostatná vyhláška č. 386/2015 Sb., o náležitostech kryptografických klíčů a autentizačního certifikátu (bod 31), jejíž věcnou náplň dnes nese § 15 vyhlášky.

Obsahově je vyhláška **technicko-organizační doplněk zákona**. Zákon stanoví, jaké údaje občanský průkaz obsahuje, kdo jej vydává, jak se o něj žádá a jak se vede evidence; vyhláška k tomu doplňuje to, co zákon výslovně ponechal prováděcímu předpisu:

- **podobu dokladů a formulářů** — vzory občanského a dočasného občanského průkazu, cestovního pasu, jiných cestovních dokladů vydávaných na základě mezinárodní smlouvy a formulářů či tiskopisů žádostí (§ 1, 18, 29 až 31 a přílohy č. 1 až 9),
- **datovou architekturu občanského průkazu** — které údaje se uvádějí strojově čitelně, jaké nosiče dat průkaz má, co je v nich uloženo, a jaká státní a ostatní data pro elektronické využití průkazu se do něj ukládají (§ 2 až 10),
- **pravidla elektronického využití** — identifikační certifikát, kvalifikovaný certifikát pro elektronický podpis, autentizační certifikát a soustavu osobních kódů, které jejich použití podmiňují, včetně kryptografických požadavků (§ 11 až 17),
- **procesní a technické postupy** — pořízení podoby a otisků prstů, zabezpečení datového souboru se žádostí, vyrozumění o možnosti převzetí, oddělení vyznačené části průkazu a jeho znehodnocení (§ 19 až 26),
- **evidenční pravidla** — údaje o nosičích dat vedené v evidenci občanských průkazů, negativní vymezení státních dat v této evidenci a bezpečnostní osobní kód v základním registru obyvatel (§ 27, 28 a 33).

Adresáty vyhlášky jsou především **správní orgány** — podací místa, správní orgány příslušné k předání průkazu, pověřené úřady a pověřené zastupitelské úřady, ministerstvo a obecní úřady obcí s rozšířenou působností u cestovních dokladů — a dále **držitel občanského průkazu**, jemuž vyhláška otevírá možnosti volby (aktivace funkcí, volba kombinací kódů, ukládání ostatních dat) a jehož úkony podmiňuje zadáním kódů. Nepřímo dopadá i na **kvalifikované poskytovatele služeb vytvářejících důvěru**, kteří ukládají do průkazu certifikáty podle § 5.

## Zmocnění a vztah k prováděným zákonům

Vyhláška se opírá o zmocnění ve třech zákonech. Jádrem je **§ 71 zákona o občanských průkazech**, jehož jednotlivá písmena odpovídají jednotlivým ustanovením vyhlášky:

| Zmocnění (§ 71 zákona, dnešní znění) | Předmět | Ustanovení vyhlášky |
|---|---|---|
| písm. a) | vzor občanského průkazu | § 1, přílohy č. 1 a 2 |
| písm. b) | data pro elektronické využití občanského průkazu | § 4, 5, 11 až 17 |
| písm. c) | údaje podle § 6 odst. 1 zákona uváděné rovněž strojově čitelně v nosiči dat | § 2 |
| písm. d) | způsob uvedení údajů podle § 6 odst. 2 zákona | § 3 |
| písm. e) | nosiče dat, požadavky na ně a rozvržení dat a údajů do nosičů | § 6 až 10 |
| písm. f) | pravidla uvedení, uložení, správy, využití a výmazu údajů a dat v nosiči dat | § 9, 11 až 17 |
| písm. g) | vzor formuláře žádosti o vydání občanského průkazu | § 18, přílohy č. 3 a 4 |
| písm. h) | způsob vyrozumění o možnosti převzetí a kontaktní údaje | § 24 |
| písm. i) a j) | technické podmínky a postup při pořízení a zpracování biometrických údajů; požadavky na pořízení podoby | § 19 až 22, příloha č. 5 |
| písm. k) | způsob oddělení vyznačené části a způsob znehodnocení průkazu | § 25 a 26 |
| písm. l) | údaje o nosiči dat vedené v evidenci občanských průkazů | § 27 |
| písm. m) | státní data pro elektronické využití vedená v evidenci občanských průkazů | § 28 |

Písmena l) a m) byla do 31. prosince 2025 označena jako m) a n); dosavadní písm. l) bylo zrušeno a písmena přeznačena čl. XV bodem 13 zákona č. 235/2025 Sb. s účinností od 1. ledna 2026. V místní konsolidaci zákona účinné od 1. listopadu 2026 zmocnění trvá, vyhláška tedy nadále má zákonný základ.

Část druhá se opírá o **zákon o cestovních dokladech**: o § 5 odst. 5 písm. a) (vzory cestovního pasu a jiných cestovních dokladů vydávaných na základě mezinárodní smlouvy, nestanoví-li je tato smlouva) a o § 20 odst. 9, které cituje úvodní věta vyhlášky. Věcným zmocněním pro vzory tiskopisů žádostí (§ 31) je však § 20 odst. 8 zákona o cestovních dokladech, které úvodní věta neuvádí; komentář tento formální nedostatek rozebírá u § 31 a řeší jej ve prospěch použitelnosti ustanovení, neboť rozhodující je existence zmocnění, nikoli jeho citace. Nové znění § 32 bylo vydáno vyhláškou č. 450/2025 Sb., jejíž úvodní věta uvádí rovněž § 20 odst. 5 zákona o cestovních dokladech. Vzory diplomatického pasu, služebního pasu a cestovního průkazu a tiskopisů žádostí o ně stanoví Ministerstvo zahraničních věcí a do této vyhlášky nepatří.

Část třetí byla vydána podle **§ 69 odst. 3 písm. d) zákona o základních registrech** „ve znění zákona č. 261/2021 Sb.", kdy zmocnění svědčilo Ministerstvu vnitra. Čl. XIII bodem 8 zákona č. 471/2022 Sb. bylo zmocnění s účinností od 1. dubna 2023 převedeno na **Digitální a informační agenturu**. Přechod zmocnění platnost již vydaného § 33 nezpochybňuje; kdo by jej dnes mohl měnit nebo zrušit, je výkladovou otázkou, kterou komentář řeší spíše ve prospěch Agentury.

Z povahy prováděcího předpisu plynou **meze zmocnění**: vyhláška nemůže zakládat povinnosti, které zákon nepředpokládá, ani přidávat do průkazu údaje, které zákon nezná. Soud je podle čl. 95 odst. 1 Ústavy oprávněn posoudit soulad jiného právního předpisu se zákonem a ustanovení, které by meze zmocnění překročilo, by v konkrétní věci nepoužil. Komentář na tyto meze opakovaně upozorňuje — u vzoru, který smí údaje stanovené zákonem jen graficky provést (§ 1), u formuláře žádosti, který nemůže založit povinnost sdělit údaj, jejž zákon nevyžaduje (§ 18), u řetězení kódů, které podmiňuje využití ostatních dat aktivovaným identifikačním osobním kódem (§ 17), nebo u příslušnosti ke znehodnocení, kterou určuje zákon, a nikoli vyhláška (§ 26).

Zvláštní výkladový problém představuje **nesoulad unijních odkazů**. Vyhláška ve znění vyhlášky č. 450/2025 Sb. od 1. ledna 2026 odkazuje v § 7 a § 10 na nařízení Rady (EU) 2025/1208 o posílení zabezpečení průkazů totožnosti (legislativní zkratka „nařízení o posílení zabezpečení"), kdežto zákon v místní konsolidaci (§ 5 odst. 1 písm. a) bod 11 a písm. c) body 2 a 6) dosud odkazuje na nařízení Evropského parlamentu a Rady (EU) 2019/1157. Komentář u § 7 uvádí, že čl. 3 odst. 1 a 2 obou nařízení zní v místních textech shodně, takže nesoulad obsah kódů nemění; vyhláška však obsah zákonného odkazu sama změnit nemůže.

## Časové vrstvy, novely a přechodná ustanovení

Vyhláška nabyla účinnosti **dnem 2. srpna 2021**, s výjimkou § 12 odst. 4 písm. c), § 12 odst. 5 písm. b) a § 12 odst. 8, které nabyly účinnosti **dnem 1. ledna 2023** (§ 35). Odložená ustanovení se týkají aktivace, změny a odblokování bezpečnostního osobního kódu prostřednictvím elektronické aplikace po prokázání totožnosti s využitím kvalifikovaného systému elektronické identifikace; do 31. prosince 2022 bylo tyto úkony možné činit jen za asistence úřední osoby.

Místní sbírka zachycuje tři novely:

| Novela | Účinnost | Obsah |
|---|---|---|
| vyhláška č. 175/2023 Sb. | 1. 7. 2023 | nové znění přílohy č. 1 (vzor občanského průkazu) |
| vyhláška č. 431/2023 Sb. | 1. 1. 2024 | doplnění bodu 8 „rodné číslo" do § 2 písm. a) a § 11 odst. 3 písm. a); zrušení dosavadního § 34 odst. 2 a přeznačení dalších odstavců |
| vyhláška č. 450/2025 Sb. | 1. 1. 2026 | odkazy na nařízení Rady (EU) 2025/1208 v § 7 a § 10; zrušení § 23; nové znění § 32; změna doprovodného textu přílohy č. 1 (registrované partnerství); nové znění příloh č. 2 až 6 |

**Přechodná ustanovení** (§ 34) mají dvojí funkci. Odstavec 1 odkládá použití vyhlášky ve vztahu k pověřeným zastupitelským úřadům na 1. ledna 2025, souběžně s § 72 odst. 9 zákona. Odstavce 2 a 3 vylučují pro občanské průkazy vydané před 1. červencem 2018 použití kryptografických požadavků (§ 14, § 15 odst. 3 až 8), části úpravy osobního přístupového kódu (§ 16 odst. 6 až 9), úpravy osobního kódu pro odblokování (§ 17) a celé úpravy kódu pro podepisování, identifikačního osobního kódu a deblokačního osobního kódu. Bezpečnostní osobní kód mezi vyloučenými ustanoveními není, což komentář označuje za výkladovou otázku.

Pro posouzení konkrétního jednání je proto vždy rozhodné **znění účinné v rozhodné době** — například zda šlo o průkaz vyráběný před doplněním rodného čísla do nosičů dat (do 31. 12. 2023), zda bylo možné spravovat bezpečnostní osobní kód v aplikaci (od 1. 1. 2023), nebo zda se na úkon u zastupitelského úřadu vyhláška vůbec použila (od 1. 1. 2025).

## Systematika vyhlášky

Vyhláška má **35 paragrafů** (§ 23 byl s účinností od 1. ledna 2026 zrušen a nekomentuje se) členěných do pěti částí a **9 příloh**:

| Část | Rubrika | Paragrafy | Kapitola komentáře |
|---|---|---|---|
| první | Provedení zákona o občanských průkazech — vzor, údaje a data, nosiče dat, certifikáty a osobní kódy | § 1–17 | [01](01-obcansky-prukaz-data-nosice-kody.md) |
| první (dokončení) | Provedení zákona o občanských průkazech — formulář žádosti, biometrické údaje a podoba, vyrozumění, oddělení vyznačené části, znehodnocení, evidence | § 18–28 | [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) |
| druhá | Provedení zákona o cestovních dokladech | § 29–32 | [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) |
| třetí | Provedení zákona o základních registrech | § 33 | [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) |
| čtvrtá | Přechodná ustanovení | § 34 | [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) |
| pátá | Účinnost | § 35 | [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) |
| přílohy | Vzory dokladů a formulářů, umístění objektivu snímací soustavy | přílohy č. 1–9 | [03](03-prilohy.md) |

Část první postupuje od **obsahu průkazu** k **jeho životnímu cyklu**: nejprve vymezuje, co průkaz nese (vzor, údaje, data, nosiče), poté pravidla elektronického využití (certifikáty a kódy), dále postup od žádosti a pořízení biometrických údajů přes vyrozumění o převzetí až po oddělení vyznačené části a znehodnocení, a nakonec evidenční stopu. Části druhá a třetí jsou samostatnými bloky provádějícími jiné zákony; přílohy jsou společné pro části první a druhou.

## Klíčové instituty — datová architektura občanského průkazu

- **Údaje strojově čitelné** (§ 2 a 3) — § 2 konkretizuje zákonnou možnost uvést údaje podle § 6 odst. 1 zákona rovněž strojově čitelně; vychází z toho, že ve strojově čitelné podobě se uvádějí všechny tyto údaje s výjimkou podoby a podpisu. § 3 volí ze zákonné alternativy pro kód dokladu, kód České republiky a kontrolní údaje variantu „výlučně" strojově čitelnou; grafický rozlišovací znak členského státu vyžadovaný nařízením (EU) 2025/1208 tím dotčen není.
- **Státní a ostatní data pro elektronické využití** (§ 4 a 5) — státní data se ukládají z moci úřední: identifikační certifikát vždy, bezpečnostní, identifikační a deblokační osobní kód jen po aktivaci jejich funkce. Ostatní data — kvalifikovaný certifikát pro elektronický podpis a autentizační certifikát s příslušnými kódy — závisejí výhradně na vůli držitele; ukládá je sám držitel nebo na jeho požadavek poskytovatel.
- **Čtyři nosiče dat** (§ 6 až 10) — uzavřený výčet: strojově čitelná zóna (dvanáct položek v závazném pořadí), 2D kód (jen číslo průkazu), kontaktní elektronický čip (certifikáty, kódy a číslo průkazu) a nosič biometrických údajů (zobrazení obličeje, otisky prstů, lze-li je pořídit, a identifikační jádro průkazu). Rozvržení údajů je odstupňované: citlivější údaje (rodné číslo, adresa, místo narození) jsou strojově dostupné jen v identifikačním certifikátu, jehož využití podmiňuje autentizace držitele.
- **Identifikační certifikát** (§ 11) — jádro státní elektronické identifikace průkazem, sloužící k autentizaci při dálkovém přístupu postupem podle zákona č. 250/2017 Sb., o elektronické identifikaci; jeho obsah se doslovně kryje s výčtem v § 2. Využití podmiňuje aktivace držitelem a autentizace identifikačním osobním kódem; aktivace je možná jen za asistence úřední osoby.
- **Kryptografické požadavky** (§ 14 a 15) — statické odkazy na konkrétní verze standardů (SHA-2, RSA nebo ECC, formát X.509 podle RFC 5280, délky podle ETSI TS 119 312 V1.3.1); autentizační certifikát musí vydat kvalifikovaný poskytovatel služeb vytvářejících důvěru a jeho povinný obsah je oproti identifikačnímu certifikátu minimalistický.

**Soustava osobních kódů** (§ 12, 13, 16 a 17) tvoří stupňovitý systém ochrany:

| Kód | Funkce | Délka | Zablokování | Odblokování |
|---|---|---|---|---|
| bezpečnostní osobní kód | dodatečná autentizace při fyzickém prokázání totožnosti; autentizace při elektronickém ohlášení ztráty nebo odcizení | 4–10 číslic | po 3. chybném zadání | pověřený úřad / pověřený zastupitelský úřad, nebo aplikace po prokázání totožnosti v kvalifikovaném systému |
| identifikační osobní kód | autentizace při využití identifikačního certifikátu | 4–10 číslic | po 3. chybném zadání | zadáním deblokačního osobního kódu |
| deblokační osobní kód | odblokování identifikačního osobního kódu | 4–10 číslic | po 10. chybném zadání nutné nové kódy | jen zadáním nových kódů, které umožní pověřený úřad / pověřený zastupitelský úřad |
| osobní přístupový kód | schválení úkonů s oběma certifikáty | 5–15 číslic | po 3. chybném zadání | osobním kódem pro odblokování v aplikaci |
| kód pro podepisování kvalifikovaným elektronickým podpisem | schválení vytvoření kvalifikovaného elektronického podpisu | 5–15 číslic | po 3. chybném zadání | osobním kódem pro odblokování v aplikaci |
| osobní kód pro odblokování | nastavení nebo odblokování osobního přístupového kódu a kódu pro podepisování | 8–15 číslic | po 5. chybném zadání **trvale** | vyhláška cestu nestanoví |

Bezpečnostní osobní kód není uložen v kontaktním čipu, nýbrž se vede v základním registru obyvatel (§ 33); s průkazem je „spojen" ve smyslu § 5 odst. 3 věty druhé zákona. Kódy chránící ostatní data jsou řetězeny na státní identifikační osobní kód (§ 17 odst. 4), což komentář označuje za výkladovou otázku mezí zmocnění.

## Klíčové instituty — žádost, biometrické údaje a evidence

- **Formulář žádosti** (§ 18) — závazná struktura žádosti, kterou vyhotovuje úřední osoba podacího místa za asistence žadatele s využitím údajů z informačních systémů veřejné správy; žadatel jej nevyplňuje předem, ale kontroluje a podepisuje digitalizovaným podpisem. Obsah žádosti určuje zákon, nikoli vzor.
- **Pořízení biometrických údajů a podoby** (§ 19 až 21) — digitální pořízení přímo na podacím místě (žadatel o občanský průkaz nepředkládá fotografii), podrobné požadavky na čelný pohled, výraz, brýle, pozadí a geometrii snímku, zákaz retuší, výjimka pro pokrývku hlavy nošenou ze zdravotních nebo náboženských důvodů a pojistka, že podoba se pořídí i u osoby s neobvyklými anatomickými nebo fyziologickými předpoklady. Otisky se snímají z jednoho prstu každé ruky ve stanoveném pořadí (ukazovák, palec, prostředník, prsteník).
- **Zabezpečení datového souboru** (§ 22) — dvoustupňová ochrana: datový soubor z biometrických údajů uzavřený ochranným kódem a spojený se žádostí, poté opatřený bezpečnostním kódem a podepsaný kvalifikovaným elektronickým podpisem úřední osoby.
- **Vyrozumění o možnosti převzetí** (§ 24) — služba na žádost; tři kanály (SMS, e-mail, datová schránka) a vždy jeden kontaktní údaj.
- **Oddělení vyznačené části a znehodnocení** (§ 25 a 26) — u současných průkazů část A při změně adresy a část B při změně ostatních údajů, u starších typů určené rohy; znehodnocení výhradně proděravěním, u průkazů s nosiči dat i proděravěním těchto nosičů. Oddělení samo o platnosti nerozhoduje; ta končí ze zákona.
- **Evidence** (§ 27 a 28) — o kontaktním čipu se vedou jen číslo a datum a čas aktivace a deaktivace, o nosiči biometrických údajů číslo a kryptografické otisky; státní data pro elektronické využití se v evidenci občanských průkazů nevedou vůbec.

## Klíčové instituty — cestovní doklady a základní registr obyvatel

- **Cestovní pas** (§ 29) — vzor v příloze č. 6 doplněný pravidly o strojově čitelné zóně v dolní části datové stránky, o nosiči dat s biometrickými údaji jako nedílné součásti datové stránky, o úředních záznamech s nezkrácenou podobou jména na straně 3, o rejstříku překladů na stranách 4 a 5 a o rozsahu 34 stran.
- **Jiné cestovní doklady vydávané na základě mezinárodní smlouvy** (§ 30 a 31, přílohy č. 7 a 9) — hraniční průkaz pro překračování státních hranic mezi Českou republikou a Polskou republikou a cestovní příloha; vzor ve vyhlášce je subsidiární vůči vzoru stanovenému samotnou mezinárodní smlouvou.
- **Tiskopisy žádostí** (§ 31, přílohy č. 8 a 9) — u cestovního pasu jde fakticky o podobu žádosti vyhotovené úřadem ve speciálním aplikačním programu, u jiných cestovních dokladů o skutečné tiskopisy, které občan vyplňuje a podepisuje.
- **Fotografie** (§ 32) — technické požadavky jen pro cestovní doklady bez strojově čitelných údajů a bez nosiče dat s biometrickými údaji (rozměr 35 mm x 45 mm, barevné provedení, hladký povrch, tloušťka, poloměr zaoblených rohů a geometrie podle § 20 odst. 2).
- **Bezpečnostní osobní kód v základním registru obyvatel** (§ 33) — z dat potřebných pro elektronickou identifikaci a autentizaci podle § 18 odst. 1 písm. n) zákona o základních registrech vyhláška určuje jediný údaj; vede se jako neveřejný autentizační údaj v jednosměrně šifrované podobě.

## Vazby na jiné předpisy

- **Ústava** — čl. 79 odst. 3 (zákonný základ a meze prováděcího předpisu ministerstva) a čl. 95 odst. 1 (oprávnění soudu posoudit soulad jiného právního předpisu se zákonem); **Listina základních práv a svobod** — čl. 16 odst. 1 (svoboda projevu náboženství) u pokrývky hlavy při pořizování podoby (§ 20 odst. 3).
- **Zákon č. 269/2021 Sb., o občanských průkazech** — vymezení údajů v průkazu (§ 5 až 7), žádost (§ 10, 16 až 20), předání a znehodnocení (§ 29, 31), státní data a práva držitele (§ 32, 37), platnost (§ 33, 34), oddělení vyznačené části (§ 36), zákazy nakládání s průkazem (§ 39, 40), dočasný průkaz (§ 42 až 51), evidence (§ 56 až 58), zmocnění (§ 71) a přechodná ustanovení (§ 72).
- **Zákon č. 329/1999 Sb., o cestovních dokladech** — druhy dokladů (§ 5), údaje v dokladu (§ 6), příslušnost (§ 16), žádost a fotografie (§ 19 až 21a) a zmocnění (§ 5 odst. 5, § 20 odst. 5, 8 a 9).
- **Zákon č. 111/2009 Sb., o základních registrech** — údaje vedené v registru obyvatel (§ 18 odst. 1 písm. n) a o), odst. 3), zápis údajů (§ 19) a zmocnění (§ 69 odst. 3 písm. d)).
- **Zákon č. 250/2017 Sb., o elektronické identifikaci** — kvalifikovaný systém elektronické identifikace, na který odkazuje § 11 odst. 1 a § 12 odst. 4 písm. c) vyhlášky.
- **Zákon č. 297/2016 Sb., o službách vytvářejících důvěru pro elektronické transakce**, a **nařízení (EU) č. 910/2014 (eIDAS)** — pojmy kvalifikovaného certifikátu, kvalifikovaného elektronického podpisu a kvalifikovaného poskytovatele služeb vytvářejících důvěru (§ 5, 14, 15 a 22 vyhlášky).
- **Nařízení Rady (EU) 2025/1208** (dříve nařízení (EU) 2019/1157) — strojově čitelná zóna, vysoce zabezpečený nosič biometrických údajů, osvobození od otisků prstů a oddělení vnitrostátních dat od biometrických údajů (§ 6, 7, 9, 10, 19 a 21 vyhlášky); **nařízení Rady (ES) č. 2252/2004** — nosič biometrických údajů v cestovním pasu (§ 29).

## Doslovné znění § 1

> **§ 1 — Vzor občanského průkazu**
>
> (1) Vzor občanského průkazu je uveden v příloze č. 1 k této vyhlášce.
>
> (2) Vzor dočasného občanského průkazu je uveden v příloze č. 2 k této vyhlášce.
>
> (3) Název položky na zadní straně občanského průkazu se uvede pouze v případě, je-li obsah položky vyplněn.
>
> (4) Úřední záznam, který obsahuje nezkrácenou podobu jména nebo složeného příjmení, se uvede na zadní straně občanského průkazu.

## Struktura komentáře

Vyhláška má **35 paragrafových jednotek** (§ 1 až § 35, z toho § 23 zrušen) a **9 příloh**. Komentář je zpracován ve třech kapitolách:

| Kapitola | Předmět | Ustanovení |
|---|---|---|
| [01](01-obcansky-prukaz-data-nosice-kody.md) | **Občanský průkaz — vzor, údaje a data, nosiče dat, certifikáty a osobní kódy** — vzor průkazu, strojově čitelné údaje, státní a ostatní data, strojově čitelná zóna, 2D kód, kontaktní čip, nosič biometrických údajů, identifikační, kvalifikovaný a autentizační certifikát, bezpečnostní, identifikační, deblokační a další osobní kódy | § 1–17 |
| [02](02-zadost-evidence-cestovni-doklady-zaverecna.md) | **Žádost, biometrické údaje, vyrozumění, znehodnocení a evidence; cestovní doklady; základní registr obyvatel; přechodná ustanovení a účinnost** | § 18–35 |
| [03](03-prilohy.md) | **Přílohy** — vzory občanského a dočasného občanského průkazu, formulářů žádostí, umístění objektivu snímací soustavy, vzor cestovního pasu, jiných cestovních dokladů a tiskopisů žádostí | přílohy č. 1–9 |

## Poznámka k metodě

- U každého paragrafu a každé přílohy je v citačním bloku uvedeno **úplné doslovné znění** (bez elips; u příloh nadpis, název vzoru a doprovodný text), pod ním oddíl `**Výklad:**` a dále oddíly F. Kazuistika (modelové, výslovně hypotetické situace), G. Protiargumenty a rizika, H. Praktický závěr a kontrolní checklist.
- Výklad pracuje s časovými vrstvami předpisu (novely č. 175/2023 Sb., 431/2023 Sb. a 450/2025 Sb., odložená účinnost části § 12, přechodná ustanovení § 34) i se změnami prováděných zákonů (přeznačení písmen § 71 zákona zákonem č. 235/2025 Sb., přechod zmocnění podle zákona o základních registrech na Agenturu).
- Komentář pro přehlednost užívá zkratky BOK (bezpečnostní osobní kód), IOK (identifikační osobní kód) a DOK (deblokační osobní kód); vyhláška sama tyto zkratky nezavádí.
- Komentář neobsahuje judikaturu ani spisové značky; tam, kde text vyhlášky nedává jednoznačnou odpověď (např. vztah k nařízení (EU) 2019/1157, uložení bezpečnostního osobního kódu, trvalé zablokování osobního kódu pro odblokování, příslušnost ke znehodnocení), je otázka výslovně označena jako **výkladová otázka** nebo **místo k ověření**, nikoli rozhodnuta s předstíranou jistotou.
- Doprovodné soubory [ZASADY.md](ZASADY.md) a [PRAVNI-MODALITY.md](PRAVNI-MODALITY.md) shrnují právní zásady a normativní modality předpisu výhradně na základě doslovných citací z kapitol tohoto repozitáře.

---

> **Upozornění:** Komentář slouží odbornému a vzdělávacímu účelu. Vychází ze znění vyhlášky účinného od 1. 1. 2026 a ze znění zákona o občanských průkazech účinného od 1. 11. 2026; pozdější změny nemusí být zohledněny. Nejde o právní službu ani závazné právní stanovisko.
