# Folderul `descarcari/`

Aici stau fișierele pe care utilizatorii le descarcă din pagina `date.html`.
Pagina verifică singură dacă fiecare fișier există și îi află mărimea, deci un
set încă nepregătit apare ca „în pregătire", nu ca link rupt.

## Denumirea fișierelor

Litere mici, cratime, fără diacritice și fără spații. GitHub Pages face
diferența între majuscule și minuscule.

    patrimoniu-puncte-shp.zip
    patrimoniu-puncte.geojson
    patrimoniu-puncte.csv

Numele trebuie să coincidă exact cu cele din lista `SETURI`, la începutul
scriptului din `date.html`.

## Ce intră în arhiva shapefile

Toate fișierele cu același nume de bază, plus o notă de însoțire:

    patrimoniu-puncte.shp    geometria
    patrimoniu-puncte.shx    indexul
    patrimoniu-puncte.dbf    tabelul de atribute
    patrimoniu-puncte.prj    proiecția
    patrimoniu-puncte.cpg    codificarea caracterelor
    CITESTE.txt              nota de însoțire (model mai jos)

Fișierele `.sbn`, `.sbx` și `.shp.xml` sunt opționale și pot fi lăsate afară.
Fără `.prj`, utilizatorul nu știe proiecția. Fără `.cpg`, diacriticele pot
apărea greșit în alte programe.

Arhiva se face din fișiere, nu din folderul care le conține: selectezi
fișierele, apoi clic dreapta și comprimare. Altfel, la dezarhivare apare un
folder în plus, iar unele programe nu găsesc stratul.

## Codificarea

Exportă din ArcGIS cu UTF-8, altfel „Hârlău" și „Bârnova" ajung stricate în
QGIS. Verifică după export că `.cpg` conține textul `UTF-8`.

## Model de notă de însoțire

Salvează ca `CITESTE.txt` în arhivă, cu diacritice, codificare UTF-8:

    PUNCTE DE PATRIMONIU — JUDEȚUL IAȘI

    Sursa:        Strategia de turism a județului Iași
    Autor:        Cristian-Manuel Foșalău
    Actualizat:   2026-12-17
    Proiecție:    EPSG:4326 (WGS 84), grade zecimale
    Entități:     [număr] puncte
    Codificare:   UTF-8

    CÂMPURI
    Numele câmpurilor sunt tăiate la 10 caractere, limitare a formatului
    shapefile. Corespondența cu numele complete:

      categorie   categorie
      subcategor  subcategorie
      denumire    denumire
      UAT         unitatea administrativ-teritorială
      descriere_  descriere scurtă
      program_co  program și contact
      web         pagina oficială
      sursa       sursa informației
      [completează restul după export]

    Versiunea GeoJSON a aceluiași set păstrează numele complete.

    UTILIZARE
    Datele pot fi folosite și redistribuite liber, inclusiv modificate, cu
    citarea sursei. Datele preluate din surse publice (Lista Monumentelor
    Istorice, Natura 2000) rămân sub condițiile deținătorilor lor.

    CITARE
    Foșalău, C.-M. (2026). Puncte de patrimoniu, județul Iași.
    Strategia de turism a județului Iași.
    https://manuelfosalau.github.io/patrimoniu.iasi/date.html

## Mărimea fișierelor

GitHub avertizează peste 50 MB și refuză peste 100 MB. Pentru puncte nu e o
problemă. Pentru poligoane, simplifică geometriile înainte de export, cu
scriptul `simplifica_geojson.py` din rădăcina proiectului.
