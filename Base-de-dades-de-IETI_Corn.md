

La nostra aplicació es compon d'usuaris que fan transaccions entre ells mitjançant el crèdit social com a moneda de canvi. 
Cada usuari disposarà d’una contrasenya i tindrà guardada en l’aplicació aquestes dades personals:

-Nom

-Cognoms

-Correu electrònic

-Telèfon, que de moment farem servir com a clau primària

-Contrasenya, la clau privada amb la que l’usuari accedeix al seu compte de l’aplicació.

Les transferències estaran desades a la taula, la informació que desarem de les transferències serà:

-Token, aquest actua com a identificador de la transacció, serà únic per a cadascuna i generat aleatòriament quan es fa la transacció.

-Usuari Origen o pagador, es l’identificador de l’usuari que envia la transferència

-Usuari Destí o beneficiari, es l’usuari que rep la transferència

-Quantitat, es la quantitat de crèdit social que s’envia en la transferència

-Acceptada, es una variable booleana que ens indica si la transferència s’ha pogut executar correctament o no, en cas de que no sigui acceptada aquests diners no s’hauran transferit

-Data y hora en que s’ordena la transferència, quan l’usuari confirma la transferència apretant el botó d’enviar o confirmar, aquesta es comença a processar.

-Data y hora exactes en que s’ha confirmat la transferència, si tot esta correcte, la transferència es dura a terme i serà acceptada.

Apart d’aquestes dues taules que modelen les dues entitats principal de la nostra aplicació, tindrem una tercera taula intermitja. La relació entre els usuaris i les transferències es de molts a molts, una transferència te associats mínim dos usuaris, l’usuari que fa la transferència, que anomenarem emissor i el que la rep, que anomenarem receptor. 

Aquest disseny ens dona la possibilitat d’escalar, per exemple si es dones el cas hipotètic de que en versions futures, pugui haver mes d’un receptor d’una transferència. En aquesta taula tindrem per a cada transferència mínim dos registres, un que ens associa una transferència per token a un usuari, l’emissor, i un altre registre que associa la mateixa transferència amb el mateix token a l’usuari receptor.

La taula en qüestió tindrà aquestes columnes:

-identificador del registre, serà un identificador dins de la taula intermitja, ja que en aquesta desarem registres.

-identificador d’usuari, aquest serà el numero de telèfon de l’usuari, clau forana que s’associa a la taula d’usuaris.

-Identificador de la transacció, el token d’aquesta transacció, clau forana de la taula de transaccions.

-El rol que l’usuari que esta en aquesta fila te, si es el pagador o el beneficiari respecte a la transferència.

Glossari: https://github.com/JAE-Team/NodeJS-API/wiki/Glossari-IETI_Corn
