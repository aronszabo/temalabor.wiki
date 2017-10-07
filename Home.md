# Welcome to the témalabor wiki!
## 1. hét (wiki oldal és syllabus)
## 2. hét (tesztek vizsgálata)
### Forkolás és futtatás
A tesztelhető projektek közül én a JSON in Java (https://github.com/stleary/JSON-java) - t választottam. Készítettem egy forkot a repositoryból, illetve a hozzá tartozó tesztekből, és létrehoztam köréjük egy IntelliJ IDEA projektet. Ahhoz, hogy a tesztekből az eredeti csomag forráskódja is elérhető legyen, készítettem egy symlinket az eredeti csomagra. A tesztek a JUnit keretrendszert használják, így könnyű dolgom volt, mivel az IntelliJ beépített UI-t kínál JUnit tesztek futtatásához.
### Tesztek
Az első szembeötlő dolog az volt, hogy a teszt classek közül az egyik (JSONPointerTest) nem futtatható, NoClassDefFoundError hibát dob. Ez valószínűleg a fejlesztőkörnyezet vagy a classpath hibája, megpróbáltam kijavítani, eddig nem sok sikerrel. A többi teszt sikeresen lefut, és minden tesztelt funkció megfelel az elvárásoknak.
### Tesztek felépítése
A legtöbb teszt felépítése a következő: vagy egy JSON Stringet ad át a könyvtárnak, és a kimenet Java objektumokat ellenőrzi, vagy a bemenet Java objektum JSON-ná fordítását. Hibás bemenet esetén Exception dobást vár el. A data csomag előre elkészített bemeneteket tartalmaz az egyes tesztek számára, például a MyJSONString egy string tagváltozót tartalmaz, amit a JSON könyvtár le tud fordítani. A legtöbb teszt ránézésre átlátható, és a JavaDoc-nak köszönhetően azonnal érthető a működése. Néhány helyen úgy éreztem, hogy habár a tesztmetódus a könyvtár egy függvényét teszteli, a különböző típusú bemenetekkel külön függvénybe kellett volna kerülniük (pl. JSONStringTest.valuesToString). 
## 3. hét (Új tesztek és lefedettség)
### Saját tesztek
#### Escape teszt
A JSONStringerTest tesztben nem találtam olyan tesztmetódust, ami a külöleges karakterek megfelelő escape-elését teszteli. A legelső teszt, amit írtam, egy key-value JSON objektumot hoz létre, amiben a kulcsok és értékek különleges karaktereket tartalmaznak. Az eredmény JSON stringet összehasonlítja az előre megadott, elvárt kimenettel.