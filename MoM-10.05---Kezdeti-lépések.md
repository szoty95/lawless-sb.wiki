MoM:
  - Megbeszéltük az rendsz. arch tervet
  - Feladatkiosztás:
    - Backend: Pacso, Szotyi, Jenő
	- Frontend: Gergő, Máté
  - TODO:
    - SDL mi a tököm, mit kell leadni a doksiba? (J)
	- Konténerbe dolgozni? utánanézni CD? overhead vagy nem? (G,P,J)
	- Github Repo (SZ)
	- Backend szkeleton (P)
	- Szerver: Pacso gépén (P,J)
    - Kérni egy CAFF és CIFF fájlt a tárgyfelelőstől. (J)

rendszerterv:
backend - Java Spring
--> API generálás Swagger
--> frontend React(typescript)

Funkcionalitás
req.:
 -back: 
  - felhasználókezelés,
    - regisztrálás
	- belépés
    - admin/user
	- JVT token felhasználásával
	- Spring security --> jogosultság kezelés, hashelt jelszó
  - CAFF kezelés
    - feltöltés --> byte Tömbként, fileként egy mappába a szerver oldalon, TBD hogy hova (mongo?postgres?)
	- letöltés --> /alma.caff octet-stream? "sima" fájlletöltés
	  - csak aki megvette, jogosultságkezelés
	     - controllerből bejön a kérés, DB-ből megnézzük, hogy vegvette -egy
		 - vagy frontend dönti el?
	- keresés --> webshop szerűen, terméklista böngészhető, keresés panelen pedig szűrni lehet pl. a nevére, ahol kijön egy böngészhető szűrt terméklista, a user pedig rá tud kattintani ami behozza a konkrét CAFF terméklapot, ahol a megjegyzések is vannak
	   - backend visszaad egy keresett listát, amit a frontend kiír
	- megjegyzésfűzés CAFFhoz --> terméklapon megjelenik, egy "thread", ahova tud írni név, plaintext-ként, ami küldés után mindenki számára elérhető
	  - Stringként kerül mentésre, DB
	-admin adatmódosítás
	  - feltöltött CAFF okat, tudja módosítani --> 
	    - keresés után, terméklapon, adminnak szerkesző gomb, db-be is módosít
	-admin adattörlés, terméklapon kuka gomb --> DB ből is kiveszi
	- CIFF előnézeti kép generálása

  - CAFF parsing
   - darabolás, DB-be mentés, CIFF parse (Cppben kell)
      - a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
Kliens oldali követelmények:
  - Webes alk.
  - React typescr.
  
Design:
  - Nyitóoldalon: - terméklista (mozaikszerű vagy lista?), login-gomb, keresés
  - login-oldalra?
  - frontendesek TODO

Tesztelési terv:
  - spotbugs?
  - sonar?
  - input bruteforce
  - sql injection
 Loginokra
 Jogosultságkezelés
   - sima userrel ne lehessen admin dolgot csinálni
 Fájlformátum vizsgálat
   - ha nem valid, akkor eldobni
	 
	DB:
	-Tables:
	  - User
	    - Email, név, jelszó, roles, loginname
	  - Vásárlások
	    - CaffID, UserID
	  - CAFF -- caff bytetömb, plusz parsolt adatok
	    - https://www.crysys.hu/downloads/vihima06/2020/CAFF.txt
		- parsolt rész is, credits, stb.
		- CIFF bytetömb?
		- CIFF előnézeti kép
	  - CAFF metaadatok
	    - CAFFID
		- feltöltés ideje
		- ki töltötte fel

	  - Megjegyzés
	    - szöveg
		- ki írta
		- mikor írta
		- melyik CAFFhoz
		


