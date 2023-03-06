

La nostra aplicació es compon d'usuaris que fan transaccions entre ells mitjançant el crèdit social com a moneda de canvi. 
Cada usuari disposarà d’una contrasenya i tindrà guardada en l’aplicació aquestes dades personals (Columnes de la taula **users**):

![image](https://user-images.githubusercontent.com/92680605/223198711-2fc49073-2a63-40b8-80e3-f16d9877484a.png)


**-"id"**, identificador únic de l'usuari dins la taula i la clau primària

**-"userName"**, el nom de l'usuari

**-"userSurname", els cognoms de l'usuari

**-"userEmail"**, el correu electrònic d'aquest usuari

**-"userId"**, el Telèfon, que de moment farem servir com a identificador d'usuaris, cada usuari tindrà un únic telèfon. La raó per la qual tenim aquest segon identificador únic es perquè un usuari en un moment donat pot canviar el seu numero de telèfon, però la clau primària interna romandrà invariable.

**-userPassword**, Contrasenya, la clau privada amb la que l’usuari accedeix al seu compte de l’aplicació.

**-userBalance**, la quantitat de moneda social que te l'usuari, es calcula a combinant les transaccions on rep moneda amb les transaccions on envia moneda.

**-userStatus**, ens informa de si en aquest moment el nostre usuari esta actiu.

**-lastStatusChange**, la hora on s'ha establert l'estatus d'usuari que tenim ara.

**-sessionToken**, el token associat amb l'inici de sessió de l'usuari.

Les transferències (Taula **transactions**) estaran desades a la taula, la informació que desarem de les transferències serà:


![image](https://user-images.githubusercontent.com/92680605/223198782-6caff9c9-c830-478b-b281-abb52ebc6996.png)


**-Token**, aquest actua com a identificador de la transacció, serà únic per a cadascuna i generat aleatòriament quan es fa la transacció.

**-UserOrigin**, Usuari Origen o pagador, es l’identificador de l’usuari que envia la transferència

**-UserDestiny**, Usuari Destí o beneficiari, es l’usuari que rep la transferència

**-ammount**, Quantitat, es la quantitat de crèdit social que s’envia en la transferència

**-accepted**, es una variable de tipus enum que ens indica si la transferència esta oberta a l'espera de ser aceptada o si ha estat tancada ja sigui acceptada o rebutjada. Tenim de moment 5 estats possibles _'waitingAcceptance'_, quan esta oberta esperant a que sigui confirmada i tancada _'acceptedByUser'_ ha estat acceptada i s'ha fet el pagament, _'rejectedByUser'_ l'usuari ha decidit no fer la transferencia, _'insufficient balance'_ l'usuari ha acceptat però la base de dades ha trobat que no te saldo suficient i ha rebutjat la transferencia, _'otherError'_ per altres possibles errors.

**-timeSetup**, Data y hora en que es crea la transferència, quan un dels usuaris, normalment el que desitja rebre un pagament, crea una transferència a la base de dades.

**-timeStart**, Data y hora en que s’ordena la transferència, quan l’usuari confirma la transferència apretant el botó d’enviar o confirmar, aquesta es comença a processar.

**-timeFinish**, Data y hora en que s’ha confirmat la transferència, si tot esta correcte, la transferència es dura a terme i es modificaran els balanços de l'usuari pagador i l'usuari beneficiari.

Aquestes dues taules estan relacionades. A la taula transactions tenim userOrigin y userDestiny, que son números de telèfon (el nostre identificador únic d'usuari) que podrem enllaçar amb la columna userId. El balanç dels usuaris es calcula a partir d'aquestes transaccions, d'aquesta manera complim el principi de no duplicitat de les dades.

Glossari: https://github.com/JAE-Team/NodeJS-API/wiki/Glossari-IETI_Corn
