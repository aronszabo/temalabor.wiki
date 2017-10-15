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