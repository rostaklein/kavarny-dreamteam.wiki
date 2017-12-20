### Diagram

![](https://lh4.googleusercontent.com/KX_K_BDxKZJhqW9lnJxzereaVljQ755NJdoHptJDW2V3IatTK47A6GqA0CP6ooTUUkh5oVhWoU5Gb6T71nA4=w3840-h1950-rw)

### Detailní use case

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Registrovat se do aplikace</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>zaregistrovat se do aplikace</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>neregistrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>načtena aplikace</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživatel je registrován</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>aktér</td><td>zadání emailu a hesla</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>sytém</td><td>provede kontrolu zadaných údajů</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>sytém</td><td>pokud není chyba, registruje uživatele</td></tr>
 <tr><td>Alternativní scénář </td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>3a1</td><td>systém</td><td>chyba zadaných údajů</td></tr>
 <tr><td>&nbsp;</td><td>3a2</td><td>systém</td><td>vyzve uživatele k zadání nového hesla</td></tr>
 <tr><td>&nbsp;</td><td>3a3</td><td>aktér</td><td>zadá nové údaje</td></tr>
 <tr><td>&nbsp;</td><td>3a4</td><td>systém</td><td>pokračuje od bodu 2 základního scénáře</td></tr>
</tbody></table></tr>
</tbody></table>
<br><br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Přihlásit se do aplikace</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC2</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>úspěšně se přihlásit do aplikace</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel provedl registraci</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživatel je přihlášen v aplikaci</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>nabídne přihlašovací formulář</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>aktér</td><td>zadá přihlašovací údaje</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>sytém</td><td>zkontroluje zda je uživatel registrovaný</td></tr>
 <tr><td>&nbsp;</td><td>4</td><td>systém</td><td>pokud je uživatel registrovaný provede kontrolu hesla</td></tr>
 <tr><td>&nbsp;</td><td>5</td><td>systém</td><td>pokud je heslo správné pak přihlásí uživatele</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>4a1</td><td>systém</td><td>uživatel není registrovaný</td></tr>
 <tr><td>&nbsp;</td><td>4a2</td><td>systém</td><td>nabídne uživateli refistrační formulář</td></tr>
 <tr><td>Alternativní scénář II.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>5a1</td><td>systém</td><td>uživatel nezadal správné heslo</td></tr>
 <tr><td>&nbsp;</td><td>5a2</td><td>systém</td><td>vyzve uživatele k zadání hesla znovu</td></tr>
 <tr><td>&nbsp;</td><td>5a3</td><td>systém</td><td>pokračuje od od bodu 4</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Odhlásit se z aplikace</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC3</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>úspěšně se odhlásit z aplikace</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel provedl registraci, uživatel je přihlášen, zadá možnost odhlásit se</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživatel je odhlášen z aplikace</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>zkontroluje, že je uživatel přihlášen</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>systém</td><td>odhlásí uživatele</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Vypsat všechy kavárny</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC4</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>uživateli se vypíše seznam všech kaváren</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel provedl registraci, uživatel je přihlášen, zadá akci vyhledat všechny kavárny</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživateli se vypíše seznam všech kaváren</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>vyhledá všechny kavárny</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>systém</td><td>vypíše uživateli všechny kavárny</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Vyfiltrování kaváren dle požadavku XYZ</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC5</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>uživateli se vypíše seznam všech kaváren dle zadaných požadavků</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel provedl registraci, uživatel je přihlášen, zadá akci vyhledat všechny kavárny dle XYZ</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživateli se vypíše seznam všech kaváren</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>provede UC4</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>systém</td><td>vyhledá kaváry dle kritéria XYZ</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>systém</td><td>vypíše uživateli kavárny dle XYZ</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Zobrazit profil kavárny</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC6</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>uživateli se zobrazí detail kavárny</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel je přihlášen, vyhledal si kavárnu, kterou chce zobrazit</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživateli se vypíše detail kavárny</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>aktér</td><td>zadá akci zobrazit profil kavárny</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>systém</td><td>zkontroluje zda je kavárna dostupná</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>systém</td><td>pokud je kavárna dotupná vypíše se její detail</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>3a1</td><td>systém</td><td>pokud není kavárna dostupná vypíše se chybová hláška, že kavárna není momentálně k dospozici</td></tr>
 <tr><td>&nbsp;</td><td>3a2</td><td>systém</td><td>vrátí uživatele zpět na seznam kaváren</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Ohodnotit kavárnu</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC7</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>uživatel zadá hodnocení kavárny</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel je přihlášen, vybral možnost zanechat hodnocení</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživatel zadal hodnocení kavárny</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>zobrazí formulář k zadání hodnocení kavárny</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>aktér</td><td>vyplní kavárnu a počet hvězdiček</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>systém</td><td>zkontroluje, že hodnocení bylo vyplněné</td></tr>
 <tr><td>&nbsp;</td><td>4</td><td>systém</td><td>pokud je zadání v pořádku uloží hodnocení</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>4a1</td><td>systém</td><td>pokud není zadání v pořádku upozorní uživatele</td></tr>
 <tr><td>&nbsp;</td><td>4a2</td><td>systém</td><td>vrátí uživatele zpět na formulář</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Zanechat vzkaz kavárníkům</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC8</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>uživatel zanechá vzkaz kavárníkovi</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>registrovaný uživatel</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>uživatel je přihlášen, vybral možnost zanechat vzkaz</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>uživatel zanechal vzkaz kavárníkovi</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>zobrazí formulář k zanechání vzkazu kavárníkovi</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>aktér</td><td>napíše vzkaz, vybere kavárnu</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>systém</td><td>zkontroluje, že vzkaz byl napsán</td></tr>
 <tr><td>&nbsp;</td><td>4</td><td>systém</td><td>pokud je zadání v pořádku uloží hodnocení</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>4a1</td><td>systém</td><td>pokud není zadání v pořádku upozorní uživatele</td></tr>
 <tr><td>&nbsp;</td><td>4a2</td><td>systém</td><td>vrátí uživatele zpět na formulář</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Přidat novou kavárnu</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC9</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>vytvořit novou kavárnu</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>správce</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>správce je přihlášen</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>kavárna je přidána</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>systém</td><td>zobrazí formulář k vytvoření</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>aktér</td><td>vyplní povinné údaje o nové kavárně</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>systém</td><td>ověří zda správce vyplnil všechny potřebné údaje</td></tr>
 <tr><td>&nbsp;</td><td>4</td><td>systém</td><td>pokud ano,vytvoří novou kavárnu</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>4a1</td><td>systém</td><td>pokud chybí informace vrátí správce zpět na krok 2</td></tr>
</tbody></table>
<br>
<br>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Název případu užití</th><th>Spravovat profil kavárny</th><th>&nbsp;</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>Identifikace Případu užití</td><td>UC10</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Cíl případa užití</td><td>editovat kavárnu</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Primární aktéři</td><td>správce</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Pomocní aktéři</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Vstupní podmínky</td><td>správce je přihlášen, kavárna je vytvořena</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Výstupní podmínky</td><td>kavárna je upravena</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Základní scénář</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>1</td><td>aktér</td><td>zobraz detail kavárny</td></tr>
 <tr><td>&nbsp;</td><td>2</td><td>systém</td><td>ověří že kavárna existuje</td></tr>
 <tr><td>&nbsp;</td><td>3</td><td>aktér</td><td>vybere možnost editovat kavárnu</td></tr>
 <tr><td>&nbsp;</td><td>4</td><td>systém</td><td>vypíše detail kavárny k úpravě</td></tr>
 <tr><td>&nbsp;</td><td>5</td><td>aktér</td><td>upraví/přidá/odstraní zvolené údaje</td></tr>
 <tr><td>&nbsp;</td><td>6</td><td>systém</td><td>zkontroluje, že jsou vyplněny povinné údaje</td></tr>
 <tr><td>&nbsp;</td><td>7</td><td>systém</td><td>pokud jsou povinné údaje vyplněny pak aktualizuje profil kavárny</td></tr>
 <tr><td>Alternativní scénář I.</td><td>Krok</td><td>Role</td><td>Akce</td></tr>
 <tr><td>&nbsp;</td><td>7a1</td><td>systém</td><td>pokud chybí povinné informace vrátí správce zpět na krok 5.</td></tr>
</tbody></table>