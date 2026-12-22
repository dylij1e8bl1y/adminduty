<div align="center">

<img src="kepek/fejlec.png" alt="DawnMTA AdminDuty: admin statisztika a játék logjaiból" width="100%">

<br>

Megmutatja, mennyit voltál dutyban, mennyi PP-t kaptál érte, és mit csináltál közben.<br>
Csak a játék logmappája kell hozzá.

<br>

<a href="https://github.com/dylij1e8bl1y/adminduty/raw/main/adminduty.exe"><img src="kepek/letoltes.png" alt="Letöltés Windowsra" width="288"></a>

<sub>Windows 10 vagy 11 &nbsp;·&nbsp; kb. 70 MB &nbsp;·&nbsp; nem kell telepíteni</sub>

<img src="kepek/attekintes.png" alt="A főképernyő: duty idő, offduty idő, PP, műveletek és duty szakaszok" width="100%">

<sub>A képeken kitalált nevek és adatok vannak.</sub>

</div>

## Mit tud?

<table>
<tr><td nowrap><b>Duty és offduty idő</b></td><td>Összesen, naponta és napszakonként, a kettő arányával együtt</td></tr>
<tr><td nowrap><b>Szerzett PP</b></td><td>Pontosan annyi, amennyit a szerver kiírt; az „i” gomb megmutatja, miből jön ki</td></tr>
<tr><td nowrap><b>Admin műveletek</b></td><td>Reportok, jailek, kickek, kitiltások, <code>setcarhp</code>, <code>fixveh</code>, <code>agyogyit</code>, <code>asegit</code></td></tr>
<tr><td nowrap><b>Duty szakaszok</b></td><td>Minden belépés és kilépés időtartammal, PP-vel és állapottal</td></tr>
<tr><td nowrap><b>Részletes események</b></td><td>Kereshető lista: kit, mikor és miért</td></tr>
<tr><td nowrap><b>CSV export</b></td><td>Az összesített adatok táblázatkezelőbe menthetők</td></tr>
</table>

<div align="center">
<br>
<img src="kepek/reszletek.png" alt="Napi duty, napszakok, kiemelt adatok és a kereshető eseménylista" width="100%">
</div>

## Használat

1. **Töltsd le** az `adminduty.exe` fájlt, és indítsd el. Az első indítás tovább tart, mert ilyenkor készíti elő magát.
2. **Add meg a log mappát.** Ez általában `D:\DawnMTA\DawnMTA\MTA\logs`. Ha nálad máshol van, a **Tallózás** gombbal kiválaszthatod.
3. **Válassz időszakot**, és írd be az admin nevét.
4. Nyomd meg az **Elemzés** gombot.

## Frissítés

<img src="kepek/frissites.png" alt="Értesítés az új verzióról Később és Frissítés gombbal" width="340" align="right">

Elég egyszer letölteni. Ha megjelenik egy új verzió, a program induláskor szól.

A **Frissítés** gombra kattintva letölti, közben tovább használhatod. A végén csak újra kell indítani.

Kézzel is kereshetsz frissítést: kattints jobb felül a verziószámra.

<br clear="right">

## Gyakori kérdések

<details>
<summary><b>Miért kevesebb a PP, mint amennyit a duty idő alapján várnék?</b></summary>

A szerver csak akkor írja ki a PP-t, ha rendesen kilépsz a dutyból. Ha dutyban zárod be a játékot, a kiírás elmarad, így a logban sincs nyoma. A program nem becsül, csak azt számolja, ami ki van írva. A részletek a PP melletti „i” gombon láthatók.

</details>

<details>
<summary><b>Mikortól meddig számít a duty?</b></summary>

08:00 és 02:30 között. Az éjfél utáni rész még az előző naphoz tartozik.

</details>

<details>
<summary><b>Meg tudom nézni más admin statisztikáját is?</b></summary>

A saját logodból csak részben, mert abban csak az látszik, amit a te játékod naplózott. A teljes adathoz annak az adminnak a logmappája kell.

</details>

<details>
<summary><b>A Windows figyelmeztet indításkor. Mit tegyek?</b></summary>

A programnak nincs fizetős kiadói tanúsítványa, ezért a Windows ismeretlen kiadót jelezhet. Ha innen töltötted le, a **További információ**, majd a **Futtatás mindenképpen** gombbal elindíthatod.

</details>

<details>
<summary><b>Elküldi valahova a logjaimat?</b></summary>

Nem. A logokat a saját gépeden dolgozza fel. Az internetet csak a frissítésekhez használja.

</details>

## Ünnepi díszítés

Az ünnepek körül a program is felöltözik: Mikulás, karácsony, szilveszter, Valentin-nap, húsvét, halloween és még néhány. Jobb felül egy kattintással kikapcsolható.

<div align="center">
<br>
<img src="kepek/karacsony.png" alt="A program karácsonyi díszítéssel" width="100%">
</div>
