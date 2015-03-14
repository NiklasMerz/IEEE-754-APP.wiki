
de.merz.ieee\_754

Class MainActivity {.title title="Class MainActivity"}
------------------

-   java.lang.Object
-   -   Activity
    -   -   de.merz.ieee\_754.MainActivity

-   

    * * * * *

    \

        public class MainActivity
        extends Activity

    Eine App zum Anzeigen des Binaercodes eines Float/Single Wertes

    Version:
    :   1.0
    Author:
    :   Niklas Merz

-   -   ### Field Summary

          Modifier and Type                       Field and Description
          --------------------------------------- -----------------------
          `(package private) java.lang.Integer`   `bits` 
          `(package private) java.lang.String`    `charakteristik` 
          `(package private) java.lang.String`    `check` 
          `(package private) int`                 `i` 
          `(package private) java.lang.String`    `mantisse` 
          `(package private) float`               `number` 
          `(package private) java.lang.String`    `result` 
          `(package private) java.lang.String`    `show` 
          `(package private) java.lang.String`    `vorzeichen` 

          : Fields 

    -   ### Constructor Summary

          Constructor and Description
          -----------------------------
          `MainActivity()` 

          : Constructors 

    -   ### Method Summary

          -------------------------------------------------------------------------
          Modifier and Type                    Method and Description
          ------------------------------------ ------------------------------------
          `void`                               `Calculate(View view)`
                                               Hauptmethode fuer den Button zum
                                               Umwandeln.

          `boolean`                            `checkFieldEmpty(EditText field)`
                                               Funktion zum Ueberpruefen von
                                               Feldern

          `private void`                       `Delete()`
                                               Setzt alle Variablen zurueck

          `protected void`                     `onCreate(Bundle savedInstanceState)
                                               `
                                               Initialisieren

          `private void`                       `showDebuggString(TextView text,    
                                                            java.lang.Boolean showa
                                               lways,                 char[] chars)
                                               `
                                               Zeigt einen String zum Analysieren
                                               von Fehlern an
          -------------------------------------------------------------------------

          : Methods 

        -   ### Methods inherited from class java.lang.Object

            `clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait`

-   -   ### Field Detail

        -   #### i

                int i

        -   #### number

                float number

        -   #### bits

                java.lang.Integer bits

        -   #### result

                java.lang.String result

        -   #### show

                java.lang.String show

        -   #### check

                java.lang.String check

        -   #### vorzeichen

                java.lang.String vorzeichen

        -   #### charakteristik

                java.lang.String charakteristik

        -   #### mantisse

                java.lang.String mantisse

    -   ### Constructor Detail

        -   #### MainActivity

                public MainActivity()

    -   ### Method Detail

        -   #### onCreate

                protected void onCreate(Bundle savedInstanceState)

            Initialisieren

        -   #### Calculate

                public void Calculate(View view)

            Hauptmethode fuer den Button zum Umwandeln.

        -   #### Delete

                private void Delete()

            Setzt alle Variablen zurueck

        -   #### checkFieldEmpty

                public boolean checkFieldEmpty(EditText field)

            Funktion zum Ueberpruefen von Feldern

            Parameters:
            :   `field` - Feld das ueberprueft wird
            Returns:
            :   true wenn das Feld leer ist, false wenn das Feld einen
                Wert enthaelt

        -   #### showDebuggString

                private void showDebuggString(TextView text,
                                    java.lang.Boolean showalways,
                                    char[] chars)

            Zeigt einen String zum Analysieren von Fehlern an

            Parameters:
            :   `text` - Textview in die der Debugstring geschrieben
                werden soll
            :   `showalways` - true setzt den Debugstring immer, false
                nur wenn sich der zusammengesetzte Wert unterscheidet
            :   `chars[]` - Laenge des Binaercodes
