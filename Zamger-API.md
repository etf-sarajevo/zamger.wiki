Ispod je dokumentacija za neke specifične biblioteke u lib folderu.

# dblayer.php

dblayer biblioteka pruža sloj apstrakcije nad bazom ([adapter pattern](https://en.wikipedia.org/wiki/Adapter_pattern)) koji sakriva database API koji se koristi u pozadini. Uveden je iz razloga što prastara verzija PHPa na Zamger serveru nije podržavala mysqli, a mysql_ je deprecated. Trenutno su podržani mysqli i mysql_ ali nema nikakvog razloga zašto se ne bi dodale čak i druge baze podataka dok god je SQL standardan.

## Reimplementacija funkcija mysqli / mysql_ APIja

**db_connect($host, $username, $password, $db)** vrši konekciju na bazu i podešava UTF8 charset. Parametri su: server, username, password i baza (šema). Osim toga, konekcija se drži u globalnoj varijabli što smanjuje broj parametara kod mysqli.

**db_disconnect()** diskonektuje se sa baze

**db_query($sql)** vrši upit na bazu i vraća "query resource". Pored toga ova funkcija loguje SQL greške ako do njih dođe.

**db_fetch_row($resource)** vraća red rezultata kao običan niz ili false ako nema više redova.

**db_fetch_assoc($resource)** vraća red rezultata kao asocijativni niz pri čemu je ključ naziv kolone.

**db_num_rows($resource)** broj redova u rezultatu.

**db_insert_id()** vraća id posljednjeg ubačenog reda (zgodno kod autoincrement polja).

**db_affected_rows()** vraća broj redova tabele/tabela koje su zahvaćene posljednjim UPDATE ili DELETE upitom.

**db_escape_string()** poziva mysql(i)_real_escape_string.

**db_free_result($resource)** oslobađa memoriju koju je zauzeo resurs.

**db_result($resource, $row, $col)** pristupa direktno ćeliji (redu i koloni) u tabeli rezultata - ovo je reimplementacija funkcije mysql_result koja ne postoji u mysqli APIju.

## Escaping podrška

Sljedeću funkciju je *obavezno* koristiti u kodu zamgera gdje god se string prima iz HTML upita i ubacuje u bazu:

**db_escape($string)** zaštita od SQL injection i XSS prilikom ubacivanja stringa u bazu, tako da se kod ispisa iz baze ne treba vršiti nikakav escaping.

## Novi API

Ispod su neke funkcije koje meni drastično skraćuju kod, a naravno ne moraju se koristiti:

**db_get($sql_query)** vrši upit na bazu i vraća podatak u prvom redu i prvoj koloni rezultata (zgodno kod upita koji vraćaju tačno jedan podatak npr. `SELECT MAX(id)+1 FROM table`)

**db_query_assoc($sql_query)** objedinjuje db_query i db_fetch_assoc: vrši SQL upit i vraća prvi red rezultata kao asocijativni niz (zgodno kod upita koji uvijek vraćaju tačno jedan red rezultata npr. `SELECT ime, prezime FROM osoba WHERE id=1`)

**db_query_varray($sql_query)** vrši SQL upit i vraća prvu kolonu rezultata kao običan niz (zgodno kod upita koji uvijek vraćaju samo jednu kolonu iz baze npr. `SELECT ime FROM osoba WHERE godina_rodjenja=$godina`)

**db_query_vassoc($sql_query)** vrši SQL upit i vraća asocijativni niz kod kojeg je prva kolona rezultata ključ a druga je vrijednost (primjer: `SELECT id, CONCAT(ime, prezime) FROM osoba WHERE godina_rodjenja=$godina`)

**db_query_table($sql_query)** vrši SQL upit i vraća rezultate kao niz asocijativnih nizova, pri čemu je ključ naziv kolone

**db_fetchN($resource, $a, $b...)** - niz funkcija (db_fetch1, db_fetch2... do db_fetch8). Kod svih funkcija prvi parametar je rezultat upita, a naredni parametri su promjenljive koje će biti primljene preko reference i u njih upisane kolone upita, red po red (poput db_fetch_row). Funkcija vraća false ako nema više redova. Primjer upotrebe:

    $q = db_query("SELECT id, ime, prezime FROM osoba");
    while(db_fetch3($q, $id, $ime, $prezime))
        print "<li><a href=\"?osoba=$id\">$prezime $ime</a></li>";
