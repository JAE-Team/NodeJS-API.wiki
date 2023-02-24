-**Moneda/Crèdit social:** Es un element, no tangible i quantificable, utilitzat per a l’intercanvi de bens i serveis entre persones, actuant com un dipositari del valor d’aquests bens i serveis. El seu valor es fonamenta en el consens i l’acceptació de tots els usuaris.

-**Token:** El token es un identificador únic de cada transacció, esta generat aleatòriament. A mes, a partir del token es crea a l’aplicació mòbil un codi QR que serveix per confirmar transaccions entre dos dispositius.

-**Transacció:** Procediment on es mou moneda social d’un compte registrat a un altre compte registrat, com a forma de pagar per algun servei, producte o com a donació voluntària. Una transacció consta com a mínim d’un usuari que emet la moneda social des del seu moneder (usuari beneficiari), i un usuari que rep la moneda social al seu moneder (usuari pagador), les dues parts mínimes que participen.
 
Les transaccions s’enregistren totes a la base de dades i cada una es única. Les transaccions, un cop es creen per iniciativa d'un usuari passen a estar **obertes**. Un cop obertes han de ser confirmades o rebutjades per l'altre usuari que forma part de la transacció. Mentre la transacció esta oberta, s'aniran emmagatzemant dades, com les hores en que es crea i s'accepta, la quantitat que es transferirà o si es rebutjada algunes raons bàsiques. 

Un cop s'hagi efectuat la transacció o s'hagi rebutjat, aquesta passarà a estar **tancada**, es a dir finalitzada. Un cop tancada s'emmagatzemarà definitivament a la base de dades, independentment de si ha estat acceptada o rebutjada. Un cop tancada la transacció estarà emmagatzemada definitivament sense possibilitat de fer canvis.


-**Usuari Pagador:** Es qualsevol usuari de l’aplicació que en un moment donat desitja fer una transacció de moneda social a un altre usuari.

-**Usuari Beneficiari:** Es qualsevol usuari que en un moment donat desitja rebre moneda social d’una transacció.

-**Compte:** Un compte es un registre d’un usuari a la base de dades. En certa manera es pot considerar un sinònim d’usuari, entenent l’usuari com la persona real i el compte com el registre de la informació d’aquesta persona amb el seu moneder.

-**Moneder:** Es un element associat a un compte utilitzat per guardar la moneda social, on figura el saldo que te el compte. 

-**Usuari:** La persona en possessió d’un compte que associa amb el seu numero de telèfon o correu electrònic, clau publica i disposa de les credencials per entrar (clau privada).

-**Enllaçament per QR:** L'usuari pagador necessita fer algunes comprovacions abans de confirmar el pagament. Aquestes comprovacions son principalment que existeix una conta a on farà el pagament i que serà on arribarà la moneda social i que un cop s'efectuï aquest pagament, es confirmi que s'ha fet al sistema i es tanqui. La lectura del codi QR permet que l'aplicació de l'usuari faci una comprovació rapida a la base de dades i confirmi que tot esta correcte, donant la possibilitat d'acceptar la transacció i finalitzar la transacció.
