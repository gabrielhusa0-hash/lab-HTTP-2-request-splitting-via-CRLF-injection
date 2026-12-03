Lab: HTTP/2 request splitting via CRLF injection

📖 Studijní materiál – PortSwigger Web Security Academy

O co šlo?

V této laboratoři jsem se zaměřil na zranitelnost HTTP/2 Request Splitting pomocí CRLF Injection.

Cílem bylo využít speciální znaky pro ukončení řádku v HTTP požadavku a dostat do komunikace další HTTP požadavek.

Pomocí této chyby jsem dokázal získat administrátorskou session cookie. Tu jsem následně použil v dalším požadavku, abych se dostal k administrátorské funkci pro odstranění uživatele Carlos.

Celou laboratoř jsem řešil v Burp Suite, především v Repeateru.

Postup

1. Zachycení požadavku a první test

Nejdříve jsem otevřel Burp Suite a přešel do:

Proxy → HTTP history

Zachytil jsem běžný požadavek GET a poslal ho do Repeateru.

V prvním testu jsem změnil cestu požadavku tak, aby obsahovala /x:

GET /x HTTP/2

Po odeslání jsem dostal odpověď:

HTTP/2 404 Not Found

Tím jsem si ověřil, že požadovaná cesta neexistuje.

Potom jsem stránku znovu obnovil a pokračoval v další úpravě požadavku.

2. Vložení hodnoty foo a úprava požadavku

V Repeateru jsem začal pracovat s parametrem:

foo

Do jeho hodnoty jsem vložil původní text bar a za něj jsem přidal dva nové řádky a další HTTP požadavek.

Princip upravené hodnoty vypadal následovně:

bar\r\n\r\nGET /x HTTP/1.1\r\nHost: ADRESA-LABORATOŘE

Místo obecného označení Host jsem doplnil skutečnou hostovskou adresu své laboratorní aplikace.

Důležité bylo správné umístění nových řádků. Použil jsem CRLF, tedy speciální znaky, které označují konec řádku. Dva po sobě jdoucí konce řádků oddělují hlavičky od další části HTTP požadavku.

3. Odeslání upraveného požadavku

Po dokončení úpravy jsem požadavek odeslal pomocí Send.

Tentokrát jsem dostal odpověď:

HTTP/2 302 Found

V odpovědi se objevilo také:

Location: /my-account?id=administrator

A především hlavička:

Set-Cookie: session=...

Tohle byl zásadní moment celé laboratoře.

Server mi v odpovědi předal novou session cookie administrátorského účtu.

Cookie jsem si zkopíroval, protože jsem ji potřeboval použít v dalším kroku.

4. Výměna session cookie

Následně jsem znovu pracoval s požadavkem v Repeateru.

Našel jsem původní hlavičku Cookie a její hodnotu jsem nahradil administrátorskou session cookie, kterou jsem získal v předchozím kroku.

Tím jsem změnil přihlašovací relaci, kterou jsem při komunikaci se serverem používal.

5. Odstranění uživatele Carlos

Když jsem měl připravenou administrátorskou cookie, upravil jsem cestu požadavku GET na:

GET /admin/delete?username=carlos HTTP/2

Ostatní důležité části požadavku, včetně administrátorské cookie a Host, jsem ponechal.

Po odeslání server odpověděl:

HTTP/2 302 Found
Location: /admin

Server mě tedy přesměroval zpět do administrace.

Po provedení této akce byla laboratoř úspěšně vyřešena.

Proč to fungovalo?

Celá zranitelnost byla založena na tom, že aplikace zpracovávala HTTP/2 požadavky a následně je převáděla do HTTP/1.1.

Při tomto převodu vznikl problém se speciálními znaky CRLF.

CRLF znamená:

CR – Carriage Return

LF – Line Feed

Jednoduše řečeno, jsou to znaky, které určují konec řádku.

Normálně se používají při oddělování jednotlivých řádků HTTP požadavku. Problém nastává, když aplikace dovolí vložit tyto znaky do hodnoty, která by měla být obyčejným textem.

V mém případě jsem je vložil do hodnoty parametru foo.

Díky tomu se při převodu HTTP/2 na HTTP/1.1 podařilo vytvořit další HTTP požadavek uvnitř původní komunikace.

Tomuto principu se říká HTTP/2 Request Splitting.

Proč jsem nejdříve hledal odpověď 404?

Nejdříve jsem si ověřoval, jak server reaguje na požadavek /x. Odpověď 404 znamenala, že tato cesta neexistuje. Později jsem mohl porovnat chování serveru po vložení dalších řádků a nového požadavku.

Proč jsem používal foo a bar?

foo byl název parametru a bar jeho původní hodnota. Do této hodnoty jsem následně vložil CRLF a další HTTP požadavek.

Tím jsem využil místo, kde aplikace nesprávně zpracovávala vložené nové řádky.

Proč jsem dostal administrátorskou cookie?

Protože se podařilo rozdělit původní HTTP/2 požadavek a vytvořit další požadavek, který server zpracoval samostatně. Výsledkem byla odpověď přesměrovávající na administrátorský účet, která obsahovala také novou session cookie.

Proč jsem potom měnil cookie?

Session cookie určuje, pod jakým uživatelem aplikace požadavek zpracuje. Po nahrazení původní cookie administrátorskou hodnotou server rozpoznal požadavek jako požadavek přihlášeného administrátora.

Díky tomu jsem mohl přistoupit k administrátorské funkci pro odstranění uživatele Carlos.

Výsledek

<badge color="success">Lab Solved</badge>

Laboratoř úspěšně dokončena.