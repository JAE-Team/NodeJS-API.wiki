-**_Moneda/Crèdit social:_** Es un element, no tangible i quantificable, utilitzat per a l’intercanvi de bens i serveis entre persones, actuant com un dipositari del valor d’aquests bens i serveis. El seu valor es fonamenta en el consens i l’acceptació de tots els usuaris.

-**_Usuari:_** La persona en possessió d’un compte que associa amb el seu numero de telèfon o correu electrònic, clau publica i disposa de les credencials per entrar (clau privada).

-**_Compte:_** Un compte es un registre d’un usuari a la base de dades. En certa manera es pot considerar un sinònim d’usuari, entenent l’usuari com la persona real i el compte com el registre de la informació d’aquesta persona amb el seu moneder.

-**_Moneder:_** Es un element associat a un compte utilitzat per guardar la moneda social, on figura el saldo que te el compte. 

-**_Transacció:_** Procediment on es mou moneda social d’un compte registrat a un altre compte registrat, com a forma de pagar per algun servei, producte o com a donació voluntària. Una transacció consta com a mínim d’un usuari que emet la moneda social des del seu moneder (usuari beneficiari), i un usuari que rep la moneda social al seu moneder (usuari pagador), les dues parts mínimes que participen.
 
Les transaccions s’enregistren totes a la base de dades i cada una es única. Les transaccions, un cop es creen per iniciativa d'un usuari passen a estar **_obertes_**. Un cop obertes han de ser confirmades o rebutjades per l'altre usuari que forma part de la transacció. Mentre la transacció esta oberta, s'aniran emmagatzemant dades, com les hores en que es crea i s'accepta, la quantitat que es transferirà o si es rebutjada algunes raons bàsiques. 

Un cop s'hagi efectuat la transacció o s'hagi rebutjat, aquesta passarà a estar **_tancada_**, es a dir finalitzada. Un cop tancada s'emmagatzemarà definitivament a la base de dades, independentment de si ha estat acceptada o rebutjada. Un cop tancada la transacció estarà emmagatzemada definitivament sense possibilitat de fer canvis.

-**_Usuari Pagador:_** Es qualsevol usuari de l’aplicació que en un moment donat desitja fer una transacció de moneda social a un altre usuari.

-**_Usuari Beneficiari:_** Es qualsevol usuari que en un moment donat desitja rebre moneda social d’una transacció.

-**_Token:_** El token es un identificador únic generat aleatoriament. En la nostra aplicació els tokens tenen dos funcions.
 
     **Token de transacció:** Com a identificadors unics de cada transacció, al inicial l'usuari una transacció, es genera un token aleatoriament. A 
       mes, a partir del token de transacció es crea a l’aplicació mòbil un codi QR que serveix per confirmar transaccions entre dos dispositius.

     **Token de sessió:** Associat a un inici de sessió per part d'un Usuari. La identificació dins del nostre sistema amb un token de sessió ens 
       permet que s'accedeixin menys cops a dades sensibles com es la contrasenya de l'usuari.

-**_Enllaçament per QR:_** L'usuari pagador necessita fer algunes comprovacions a la base de dades del sistema abans de confirmar el pagament. Principalment que existeix una conta on arribarà la moneda social i que un cop s'efectuï aquest pagament, es confirmi que s'ha fet al sistema i es tanqui. La lectura del codi QR permet a l'usuari fer aquestes comprovacions, ja que el QR esta enllaçat amb el token de la transacció.
