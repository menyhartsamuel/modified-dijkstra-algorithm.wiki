# Biztonságos hálózatrész
## A feladat leírása
Egy kommunikációs hálózatot egy `G=(V,E)` írányított, élsúlyozott gráffal adunk meg. Minden `(u,v)` eleme `E` él rendelkezik egy `0 <=  r(u,v) <=1` kapcsolat értékkel, amely az `u` csúcsból a `v` csúcsba vezető kommunikációs csatorna megbízhatóságát fejezi ki. Az `r(u,v)`-t annak valószínűségeként értelmezhetjük, hogy az `u`-ból `v`-be vezető csatornán az adat nem sérül meg, és feltesszük, hogy ezek a valószínűségek függetlenek.

Adjuk hatékony algoritmust arra, hogy egy adott csúcsból mely csúcsok nem érhetők el egy adott biztonsági szinten, és elemezzük  a futási időt!
### Bemenet:
* A bemenetet tartalmazó állományban egymás után több hálózat adatai szerepelnek. 
* Egy hálózat estén először egy `N` érték található, ennyi csúcsunk van, a csúcsokat `1`-től, egyesével adott sorszámmal azonosítjuk, majd számhármasok következnek, melyek a kommunikációs csatorna irányát és megbízhatóságát adják meg `(honnan, hova, r(honnan,hova))`.
* A `0 0 0` számhármas jelenti a megadás végét. Majd az igények szerepelnek, számpár formájában, honnan indulunk, mi az adott biztonsági szint. 
* Az igények végét is a `0 0` jelzi.  
* Ha pedig `N=0`, akkor nincs több adat a fájlban.
### Kimenet: 
Írjuk az eredményeket a képernyőre és a `KIMENET.TXT` nevű állományba! Soroljuk fel azokat a csúcsokat nagyság szerint növekvőleg, melyek az adott csúcsból nem érhetők el a megadott biztonsági szint mellett.
## Gráf 
A gráfot éllistás reprezentációval valósítottam meg. Konstruktor hívásakor paraméterben megadott egész szám a csúcsok száma, és ennek megfelelő nagyságú tömböt foglalunk le. 
### Adattagjai:
* `verticesCount`: csúcsok száma
* `edgesCount`: élek száma
* `adjacent`: éllisták tömbje 
### Metódusai:
* `getVerticesCount()`: visszatér az csúcsok számával
* `getEdgesCount()`: visszatér az élek számával
* `getAdjacent(int i)`: visszatér a megadott csúcsindex éllistájával
* `addEdge(int i1, int i2, double w)`: felvesz egy `w` súlyú `i1`-ből `i2`-be vezető élt a gráfba
* `removeEdge(int i1, int i2, double w)`: töröl egy `w` súlyú `i1`-ből `i2`-be vezető élt a gráfból, ha van ilyen
## Él típus:
Egy célcsúcs indexet illetve egy súlyt tárol. Értelmezve van rá az egyenlő/ nem egyenlő operátor, ami az adattagok teljes egyenlőségét vizsgálja.
## Éllista:
Az éllista egy fejelemes, egyirányú, aciklikus láncolt lista, és mindegy egyes eleme egy élt tárol. 
### Metódusai:
* `addEdge(Edge e)`: A lista elejére szúr egy élt.
* `remove(Edge e)`: Megkeresi a listában a megadott élt, ha megtalálja kifűzi a listából és igazzal tér vissza, ellenkező esetben pedig hamissal.

Továbbá értelmezve van az éllista osztályra egy konstans iterátor.
## Prioritási sor:
A prioritási sort kupac adatszerkezettel reprezentáltam és template osztályként hoztam létre, hogy bármilyen típussal működőképes legyen. Konstruktor hívásakor meg kell adni a típust, a rendezés relációját és a sor méretét.
Megvalósítottam a prioritási sor ismert metódusait: `Sorból(pop)`, `Sorba(push)`, `Első(first)`, `Üres-e(empty)`, `Teli-e(full)`, `Üres(clear)`. Ezenkívül létrehoztam egy `Módosít(modify)` metódust, mely megkapja a keresendő elemet, illetve annak a módosítását. A metódus megkeresi a sorban az elemet, ha megtalálja akkor módosítja és helyreállítja a kupacot.
A kupac adatszerkezetet a következő privát metódusok tartják fent: `Felcsúsztat(increase)`, `Lecsúsztat(decrease)`, amik relációnak megfelelően rendezik a kupacot.
## Csúcs típus:
A csúcs indexét, szülőjét illetve az elérés megbízhatóságát tárolja. Értelmezve van rá a kisebb/nagyobb operátor ami az elérés megbízhatósága szerint rendez, illetve egyenlő/nem egyenlő operátor, ami az adattagok teljes egyenlőségét vizsgálja.
## A feladat megoldása:
Egy kommunikációs hálózatot egy `G=(V,E)` irányított, élsúlyozott gráffal adunk meg. Minden `(u,v)` eleme `E` él rendelkezik egy `0 <= r(u,v) <=1` kapcsolat értékkel, amely az `u` csúcsból a `v` csúcsba vezető kommunikációs csatorna megbízhatóságát fejezi ki. Az `r(u,v)`-t annak valószínűségeként értelmezhetjük, hogy az `u`-ból `v`-be vezető csatornán az adat nem sérül meg, és feltesszük, hogy ezek a valószínűségek függetlenek. 
> (A továbbiakban a Dijsktraban használt távolságra megbízhatóságként fogok hivatkozni)

A feladatot megoldásához a Dijsktra algoritmus használható, az alábbi módosításokkal: 
* A kezdő csúcs megbízhatósága 0-ról 1-re állítása 
* Az összes többi csúcs megbízhatóságát végtelenről 0-ra állítása 
* A prioritási sornál min sor helyett max sor választása és új megbízhatóság meghatározásánál ’kisebb’ helyett ’nagyobb’ reláció használata 
* Új megbízhatóság számítása összeadás helyett szorzással 
**További optimalizálási módosítás:** az algoritmus elején csak a kezdőcsúcsot rakjuk be a sorba, majd amikor egy csúcshoz érve új megbízhatóság értéket kapunk, akkor azt is berakjuk, később pedig csak módosítjuk. 
### Algoritmus és elemzése
![](https://github.com/menyhartsamuel/modified-dijkstra-algorithm/blob/master/documentation/struktogram.png)
`𝑇(𝑛)=𝑂(𝑛+1+1+𝑛∗log2𝑛+5∗𝑒+𝑒∗log2𝑛)=𝑂((𝑛+𝑒)∗log2𝑛))`

**Tehát összesen a műveletigény:** `O((𝑛+𝑒)∗log2𝑛)`
### Megjegyzés 
A helyreállítás függvényem tartalmaz egy lineáris keresést, így művelet igénye: `O(log2𝑛+𝑛)` Ez a függvény `e−n+1`-szer lesz meghívva a programban (ha `e<n` akkor pedig egyszer sem). Ez ritka gráfok esetén elenyésző, így az műveletigény számításnál kihagytam, viszont sűrű gráfok esetén `O(𝑛2∗log2𝑛)`-ről `𝑛3`-re ronthatja az algoritmust. Sűrű gráfok esetén érdemes az algoritmust rendezetlen tömb + szomszédsági mátrix reprezentációval megírni.