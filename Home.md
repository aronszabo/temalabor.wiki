# 1. hét (wiki oldal és syllabus)
XUnitPatterns: http://xunitpatterns.com/
# 2. hét (tesztek vizsgálata)
## Forkolás és futtatás
A tesztelhető projektek közül én a JSON in Java (https://github.com/stleary/JSON-java) - t választottam. Készítettem egy forkot a repositoryból, illetve a hozzá tartozó tesztekből, és létrehoztam köréjük egy IntelliJ IDEA projektet. Ahhoz, hogy a tesztekből az eredeti csomag forráskódja is elérhető legyen, készítettem egy symlinket az eredeti csomagra. A tesztek a JUnit keretrendszert használják, így könnyű dolgom volt, mivel az IntelliJ beépített UI-t kínál JUnit tesztek futtatásához.
## Tesztek
Az első szembeötlő dolog az volt, hogy a teszt classek közül az egyik (JSONPointerTest) nem futtatható, NoClassDefFoundError hibát dob. Ez valószínűleg a fejlesztőkörnyezet vagy a classpath hibája, megpróbáltam kijavítani, eddig nem sok sikerrel. A többi teszt sikeresen lefut, és minden tesztelt funkció megfelel az elvárásoknak.
## Tesztek felépítése és észrevételek
A legtöbb teszt felépítése a következő: vagy egy JSON Stringet ad át a könyvtárnak, és a kimenet Java objektumokat ellenőrzi, vagy a bemenet Java objektum JSON-ná fordítását. Hibás bemenet esetén Exception dobást vár el. A data csomag előre elkészített bemeneteket tartalmaz az egyes tesztek számára, például a MyJSONString egy string tagváltozót tartalmaz, amit a JSON könyvtár le tud fordítani. A legtöbb teszt ránézésre átlátható, és a JavaDoc-nak köszönhetően azonnal érthető a működése. Néhány helyen úgy éreztem, hogy habár a tesztmetódus a könyvtár egy függvényét teszteli, a különböző típusú bemenetekkel külön függvénybe kellett volna kerülniük (pl. JSONStringTest.valuesToString). A JSONTokenerTest-ben kódduplikáció van, de az érintett kódrészlet nem olyan hosszú, és a külön függvénybe szervezés csak az átláthatóság rovására menne.
# 3. hét (Új tesztek és lefedettség)
## Saját tesztek
### Escape teszt
A JSONStringerTest tesztben nem találtam olyan tesztmetódust, ami a külöleges karakterek megfelelő escape-elését teszteli. A legelső teszt, amit írtam, egy key-value JSON objektumot hoz létre, amiben a kulcsok és értékek különleges karaktereket tartalmaznak. Az eredmény JSON stringet összehasonlítja az előre megadott, elvárt kimenettel.
### Stack overflow teszt
Ezt a tesztet annak kipróbálására írtam, hogy hogyan viselkedik a könyvtár egy saját magába ágyazott objektum hatására. Sajnos erre az esetre a könyvtár nem lett felkészítve, Stack Overflow Exception-nel elszáll a program. A tesztben végül használtam a @Test(expected = StackOverflowError.class) annotation-t, habár úgy gondolom, hogy ezt az esetet a könyvtárnak tudnia kellene kezelni.
## Code Coverage
A tesztek a forráskód sorainak 90%-át tesztelteték, volt néhány függvény is, ami nem lett tesztelve, de ezek a működés szempontjából nem kritikus függvények voltak. Néhány else és catch ág ugyancsak nem lett kitesztelve.
Néhány osztály lefedettsége meglepően kicsi lett (akár 60% körüli), ennek oka, hogy sok függvény overload-olva volt, és ezek is beleszámítottak a függvények, illetve sorok számlálásába. Természetesen a tesztek nem próbálták ki a függvényparaméterek összes lehetséges kombinációját, ezért a lefedettség alacsony lett. Véleményem szerint nem szükséges a teszteket kibővíteni emiatt, hiszen a legtöbb függvény overload csak a paraméterek alap értékét határozza meg.
# 3. hét (Mock)
## Mock
A külső függőségek elfedésére a Mockito könyvtárat használtam. A JSON könyvtárhoz mellékelt tesztek közül nem találtam olyat, ami külső függőségeket használt volna. Ezért saját teszteket írtam, ami külső függőségeket használ, amit aztán mock-olni lehet.
### Date time
Ez a teszt egy dátumot tárol el JSON-ban, az új Date objektum létrehozáskor a jelenlegi dátumot és időt tárolja el. Így a teszt nem lesz determinisztikus, szükséges az osztályt egy mocsk osztállyal helyettesíteni. A mock Date osztály toString függvénye egy előre meghatározott időt ad vissza, így az eredmény is egyszerűen ellenőrizhető.
### URL
Ezt a tesztet először úgy írtam meg, hogy egy webes REST erőforrásból egy idézetet tölt le (és értelmezi a JSON könyvtár segítségével. Az interneten utánakeresve úgy találtam, hogy az URL osztályt viszonylag nehéz mock-olni, így inkább a BufferedReader-t valósítottam meg mock osztály segítségével. Nem tetszik ez a megoldás, mert sok helyen ki kellett kommenteznem, és nem volt szükség sem az URL, sem az InputStream osztályokra.
# 4-5. hét (Automatikus tesztek)
## EvoSuite
Az automatikus tesztgeneráláshoz az EvoSuite nevű eszközt használtam. Az EvoSuite JUnit teszteket generál a java projekthez, tesztgenerálás során a teljes kódlefedettségre törekszik. A tesztgenerálás a JSON projekthez körülbelül 50 perceig tartott.
## A generált tesztekről
Az EvoSuite minden osztályhoz külön JUnit class-t generált, valamint class-enként egy scaffolding osztályt. A scaffolding osztályok a teszteléshez szükséges, nem teszt kódokat tartalmazzák, ilyenek például tesztelési szálak kezelése, környezezeti változók beállítása. A generált tesztek támaszkodnak az EvoSuite saját programkönyvtárára, ebben a tesztek hatékonyságát elősegítő funkciók szerepelnek. Létrejött továbbá minden osztályhoz egy statisztika fájl is, ebben konfigurációs adatok, generálási sebességek, és lefedettségi statisztikák kerültek. Az adatok ránézésre nehezen értelmezhető formátumban voltak (a lefedettségi adatok pl. 0-k és 1-esek láncaként).
## Futtatás
A tesztek generálása után futtattam őket, még a kód megvizsgálása előtt. Egészen hamar lefutott minden teszt, mind sikeres eredménnyel.
## Tesztek stílusa
A teszt osztályok nevei utalnak azokra az osztályokra, amiket tesztelnek, viszont maguk a teszt függvények csak egy sorszámot kaptak. A tesztek nem törekednek az átláthatóságra, minimális kommentezés szerepel bennük, a tagváltozók is számozottak. Néhány tesztben magic számok, stringek szerepelnek, amikre szinte lehetetlen rájönni, mi célt szolgálnak. A stringek sok esetben, mintha random generátor eredményei lennének. Összehasonlítások, assertek során olyan objektumokat hasonlít össze, amiknél nem világos, miért kellene egyenlőnek lenniük.
## Tesztek tartalma
Alapvetően kétfajta tesztet sikerült felismernem: az egyik egy exception kiváltására megy rá, főként hibás inputok megadásával. Rengeteg ilyen tesztnek nem láttam sok értelmét, a JSONWriter tesztelésénél például egy char változó jelzi az aktuális módot, ami ötféle karakter lehet. Az automatikus tesztek elpocsékoltak tucatnyi tesztet arra, hogy a mód változó valamilyen másfajta karakter. Sok teszt pedig random sztringek és null változók JSON-ként való értelmezésére megy rá, ami ugyancsak felesleges szerintem.   
  
A másik fajta teszt létrehoz 5-6 objektumot, amit aztán keresztben összehasonlít egymással. Itt nem egészen értettem a mélyebb jelentésréteget, nem láttam, mi alapján kellene egyezniük ezeknek az objektumoknak.
## Konklúzió
Szerintem az automatikus tesztek annyira nem hatékonyak, mint a kézzel írtak, mivel a tesztekbe egyébként is bekerülhetnek generálás során a kódban elkövetett hibák, így általában 100%os sikert kapunk a tesztelés során. Bizonyára vannak hibák, amiket ki lehet szűrni ezekkel is, de szerintem semmiképpen nem tudják egészen helyettesíteni a kézzel írt teszteket.
# 6-7-8. hét (Paraméterezés)
## Tesztek generálása csak egy osztályra
Mivel eddig az IntelliJ evosuite pluginját használtam, ami nem teszi lehetővé egyes osztályok külön tesztgenerálását, sőt néhány kivételével beállítások és paraméterek megadását sem, kénytelen voltam az evosuite-ot  a konzolból futtatni. Hosszas próbálkozás után a következő paranccsal sikerült a JSONWriter osztály tesztjeit generálni: `java  -jar  /Users/aronszabo/Documents/evosuite-1.0.5.jar  -class org.json.JSONWriter -projectCP .`.
Fontos, hogy a parancsot az `out/production/json-test` mappából kell kiadni, ami a lefordított class fileokat tartalmazza. Ezt az utasítást lehet a legkülönfélébb paraméterekkel felruházni, a következő formában: `-Dparaméter=érték`. A paraméterek hatását a default beállításokkal hasonlítomössze.
## Minimize paraméter
### Teszt minimalizálása
Mivel minden lehetőség megvizsgálása nagyon sok időt venne igénybe, az evosuite random generátor segítségével generál teszteket. A random tesztek során sok redundancia is keletkezik a kódban, ezért szükség van a redundáns részek kiszűrésére, és a minimalizálás pontosan ezt teszi. Az evosuite forráskódjában (TestSuiteMinimizer.java) látszik, hogy a kódlefedettség függvényében választja ki az algoritmus a teszt függvényeket (TestChromosome).
### JSONWriter Kimenet
A minimize kikapcsolásakor a kimenet hasonló volt az előzőhöz, a tesztek száma ugyanannyi. Viszont néhol észrevehető, hogy egy-egy teszt függvény kevesebb vizsgálatot végez, a felesleges tesztelések, assertek és hibavizsgálatok ki lettek válogatva a hasznos kód közül.
### Idő
A JSONWriter tesztjeinek generálása default paraméterezéssel 1 perc 15 másodpercet vett igénybe, ebből a tesztek keresése 61 másodperc volt. A minimize letiltásával az összes idő 1 perc 13 másodperc volt. Ez az összes időhöz képest elhanyagolható különbség, ezért megpróbáltam a tesztgenerálást egy komplexebb osztályhoz.  
### Komplexebb tesztek és minimize
Másodjára a JSONObject osztállyal próbálkoztam. Az egész procedúra itt 2 perc 35 másodpercet vett igénybe, amiből 64 másodperc volt a keresés. A konzol kimenetből viszont látszik, hogy az evosuite megpróbálkozott az assert-ek minimalizálásával, annak ellenére, hogy a minimize paramétert letiltottam.

      [MASTER] 16:24:25.307 [logback-1] WARN  SimpleMutationAssertionGenerator - Assertion minimization is taking too long (0.79605% of time used, but only 15/136 tests minimized), falling back to using all assertions

Minimize paraméterre ugyanez a tesztgenerálás 4 perc 10 másodpercig futott, és többször túlfutott a megengedett időn. Ilyenkor az evosuite az adott lépést visszagörgette, és folytatta a következő lépéssel. Az lenne ez esetben előnyösebb, ha a kiszámolt lépéseket ilyenkor meg lehetne tartani, és az evosuite forráskódjában találtam is egy olyan kommentet, ami szerint tervben van egy ilyen feature.

      [MASTER] 16:30:20.183 [logback-1] WARN  TimeController - Phase SEARCH lasted too long, 7 seconds more than allowed.
      [MASTER] 16:31:26.292 [logback-1] WARN  TestSuiteMinimizer - Minimization timeout. Roll back to original test suite
      [MASTER] 16:32:19.211 [logback-1] WARN  SimpleMutationAssertionGenerator - Assertion minimization is taking too long (0.8577333333333333% of time used, but only 8/151 tests minimized), falling back to using all assertions

Ez az időtúllépés úgy tűnik, leginkább véletlenszerűen fordul elő, mivel másodjára már túllépés nélkül futott a generálás.  
Hogy a különbségek észrevehetők legyenek, a tesztkeresésnek sok időt hagytam: `-Dsearch_budget=300`. Az evosuite 7:56 ideig futott. Az előbbi generálás 70%-ához képest a lefedettség 77%-ra változott, ami az időbeli különbséghez képest annyira nem jelentős javulás. Ezt a tesztet veszem a későbbiekben összehasonlítási alapnak. Következőnek megpróbáltam minden műveletnek elegendő időt hagyni: `-Dsearch_budget=300 -Dminimization_timeout=180`. Az evosuite ezúttal több, mint 10 percig futott, amiből 5 perc 12 másodperc volt a keresés. A minimalizáció következtében viszont a teszt osztály mérete 403 kilobyte-ról 156 kilobyte-ra változott.  
Megnéztem, hogy ez a méret mekkora, hogyha egyáltalán nincs minimalizáció: ` -Dsearch_budget=300 -Dminimize=false` (6:50). Az assert minimalizáció nem tudott végig lefutni ezúttal, valószínűleg a nagyméretű kód miatt. 466 kilobyte lett a teszt osztály mérete, a default paraméterezéshez képest nincs olyan nagy (nagyságrendbeli) változás.
### JSONObject kimenet
Ebben a részben a nem minimalizált tesztet (_NM_), valamint azt a tesztet hasonlíttam össze, amin 3 perc minimalizálást engedtem meg (_M_).  
Az első szembeötlő különbség az, hogy a _NM_ változat másfélszer annyi importált osztályt tartalmaz. Ennek magyarázata az lehet, hogy a JSONObject bizonyos fügvényeinek többféle osztályt paraméterül adva ugyanaz a kódrészlet fut le, és a teszt kódlefedettsége nem növekszik. A _M_ tesztosztályban a függvényekből a felesleges assert-ek eltűntek, illetve azon részek is, amik irrelevánsak az osztály szempontjából.  
_NM_ például tartalmaz egy ilyen részletet:

      Integer integer0 = new Integer((-3842));
      assertEquals((-3842), (int)integer0);
      assertNotNull(integer0);  

A tesztek rövidebbek lettek _M_-ban, illetve valamelyest átláthatóbbak is, viszont több van belőlük. Úgy tűnik, a minimalizálás hajlamos szétbontani a teszteket több önálló részre, valószínűleg az egymástól független részek mentén.
## Assertion Strategy paraméter
A assertion_strategy paraméter az assert módját választja ki. Az evosuite alapesetben próbálja minimalizálni az összehasonlításokat, de ennek módja megváltoztatható, akár ki is kapcsolható. Lehetséges értékei: ALL, MUTATION, UNIT
### JSONWriter tesztek
Elsőként a JSONWriter osztályra generáltam teszteket. A assertion_strategy paraméternek az 'all' értéket adtam, ilyenkor az evosuite rengeteg assertet generál.

      assertSame(jSONWriter0, jSONWriter2);  
      assertSame(jSONWriter0, jSONWriter2);
      assertSame(jSONWriter0, jSONWriter3);
      assertSame(jSONWriter0, jSONWriter1);
      assertSame(jSONWriter1, jSONWriter0);
      assertSame(jSONWriter1, jSONWriter3);
      assertSame(jSONWriter1, jSONWriter2);
      assertSame(jSONWriter3, jSONWriter1);
      assertSame(jSONWriter3, jSONWriter0);
      assertSame(jSONWriter3, jSONWriter2);

Látható, hogy bennmaradtak a kódban ugyanazt jelentő sorok, sőt, előfordult karakterre megegyező sor is ugyanazon függvényben. Ez valószínűleg ennek a paraméternek és a kevés minimalizálás együttes eredménye.
### JSONObject tesztek
Másodjára a JSONObject osztályt próbáltam, mert mint kiderült, erre az osztályra sokkal szemléletesebb tesztek jönnek létre. Paraméterként végigpróbáltam mindhárom assertion_strategy opciót, valamint a `-Dsearch_budget=80 -Dminimization_timeout=180` argumentumokat, hogy csak a lényegi részek maradhassanak a tesztek kódjában.
#### Mutation testing
A teszteket mutációs stratégiával is lehet generálni. Ez azt jelenti, hogy a tesztgeneráló eszköz apró változtatásokat hajt végre, és a teszteknek az egyes változtatásokat észlelniük kell. A generált tesztekre jellemző, hogy az osztályon elvégzett egyes műveletek után ugyanazok az assert-ek szerepelnek. Ami furcsa, hogy ez olyan műveletekre is jellemző, amik elviekben getter típusú függvények, tehát az objektumnak nem szabad változnia. Talán a mutáció olyan változást hozott az osztályban, amik az objektum módosulását eredményezték.  
A mutációval generált tesztek működése nehezen érthető, mivel az evosuite sajnos nem jelzi a generált tesztekben (még kommentben sem) azt a mutációt, amik a tesztet indokolják. Viszont szerintem hasznosabbak, mint a mutáció nélkül generált, elvárt érték alapú tesztek, mivel ilyenkor az osztály működését valamennyire ismerő tesztek jönnek létre, amikre talán hibát okozó bemenetet is képes találni a tesztgenerátor.
#### Strategy unit
Az unit strategy esetében a létrejött tesztek az osztály működését az elvárt kimeneteikkel vizsgálták. Ez azért lehet hasznos, mert általában átlátható, mi miért történik, és az objektum olyan viselkedései is megfigyelhetők vele, amire egyébként lehet, hogy nem feltétlenül számítottam.

      JSONObject jSONObject0 = new JSONObject();
      Set<String> set0 = jSONObject0.keySet();
      assertNotNull(set0);
      assertEquals(0, jSONObject0.length());
      assertTrue(set0.isEmpty());
      assertEquals(0, set0.size());

Ebben a példában megfigyelhető, hogy milyen tulajdonságai vannak egy üres konstruktorú JSONObject objektumnak. Segítség a programozónak abban az esetben, ha más tulajdonságokat feltételez az osztályról, és emiatt hibákba ütközik. Habár lehet, hogy egy géppel generált hosszú tesztsorozat átpörgetése nem a leghatékonyabb módja ennek.  
Ezen a példán az is látszik, hogy a hosszas minimalizálás ellenére maradt redundáns kód: az utolsó két sor jelentése egyezik a Set helyes működése esetén, és mivel a Set nem a tesztelt osztály, ez feltételezhető.
#### Strategy all
Ez a paraméter vegyíti az előző két stratégia tesztjeit. A generált forráskód mérete ugyanolyan nagyságrendű, mint az előző kettőé, a két stratégia nagyjából felesben van jelen. A hosszúra állított minimalizálás megszüntette az egyező sorokat, tehát nem emiatt maradnak egyező értelmű assertek, a lefedettség nem indokolja. 
## Criterion paraméter
A tesztek lefedettségének ellenőrzése több szempont alapján történik. Ezzel a paraméterrel beállítható, hogy milyen szempontok legyenek figyelembe véve. Alapesetben az evosuite minden szempont lehető legjobb kielégítésére törekszik.  
Azt hasonlítottam össze, hogy az egy szempont kimenete hogyan viszonyult az összes szempontéhoz.  
### Output
Ez a szempont viszonyult a legérdekesebbnek mind közül, mert a megszokott programkód lefedettség helyett egyedül a kimenet a mérvadó.  
A kimenet egészen egyszerű tesztekből áll, és látszik rajta, hogy a tesztek mind egy sémára készültek. Nagyon sokszor szerepel ugyanaz a függvény, más-más paraméter típusokkal. 
Az evosuite 54%-os lefedettséget jelzett, az viszont érdekes kérdés, hogy mi lehet a 100%, valószínűleg az output változó összes egyszerű + a projektben létező osztály típusok.
## A tesztek összehasonlításáról
Az egyes paraméterek változtatásakor a teljes tesztgenerálás újból elkezdődött, ismét eltérő random keresés alapján. Így ugyanannak a paraméterezésnek a használatakor is egészen eltérő tesztek keletkeztek. Mivel nem tudtam beállítani, hogy a tesztgenerálás egyes fázisainak eredményei megmaradjanak, ezért igyekeztem a szembetűnő változásokat érzékeltetni, illetve az utolsó néhány tesztnél a random_seed egyező beállításával próbálkoztam.
# Források
* evosuite dokumentáció http://www.evosuite.org/documentation/