### ADayPart.java
Clase abstracta que implementa IDayPart y define el comportamiento general de los metodos. Se hace un override de los metodos que cambian segun si es dia o noche.
### AMoonPhase.java
Clase abstracta que implementa IMoonPhase y define el comportamiento general de los metodos. Se hace un override de los metodos que cambian segun la fase lunar.
### Day.java
Extiende ADayPart. Se rellenenan los metodos para que retornen cosas coherentes con respecto al dia, como sus mensajes y retornar true al preguntar si es de dia.
### DaycycleConfig.java
Esta clase contiene contiene las duraciones de los dias y las noches acorde a la dificultad. Las duraciones pueden ser modificadas. Tambien contiene los mensajes mostrados en las distintas fases del dia y de la noche. Los mensajes de noche cambian segun la fase lunar actual.
### FullMoon.java
Extiende AMoonPhase. Se rellenenan los metodos para que retornen cosas coherentes con respecto a la luna llena, como sus mensajes y retornar true al preguntar si hay luna llena.
### IDayPart.java
Interfaz que define el comportamiento del dia y la noche.
### IMoonPhase.java
Interfaz que define el comportamiento de los ciclos lunares.
### Kronos.java
Clase que controla los cambios de dia a noche y noche a dia. Tambien maneja los cambios de fase lunar. Posee una serie de metodos que permiten saber si es de dia o noche y en que fase lunar estamos. Los cambios de estado fueron logrados con State Pattern.
### NewMoon.java
Analogo a FullMoon.
### Night.java
Analogo a Day.
### OldMoon.java
Analogo a FullMoon.
### YoungMoon.java
Analogo a FullMoon