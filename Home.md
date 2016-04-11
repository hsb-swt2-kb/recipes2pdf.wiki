#Deutsch/German
##Code und Kommentar Sprache ist Englisch!

##Code Layout
- Im allgemeinen gilt CamelCase

###Namensgebung 
- Es sind englische Namen zu verwenden
- Es sind sprechende Namen zu verwenden (z.B. Car.drive(), int counter, String name)
- Klassen sind mit einem Großbuchstaben zu beginnen (z.B. BaseClass)
- Abstrakte Klassen beginnen mit einem "A" (z.B. ABaseClass)
- Interfaces beginnen mit einem "I" (z.B. IBaseClass)
- Methoden sind klein zu schreiben (z.B getName())
- Variablen sind klein zu schreiben (z.B. sehrLangerVariablenName)

###Formatierungen
- Einrückung mit 4 Leerzeichen
- Offene geschweifte Klammern stehen in der gleichen Zeile wie die Operation
- Geschlossene geschweifte Klammern bekommen eine eigene Zeile und stehen in Höhe des Codeblocks, den sie schließen

Klammern Beispiel:
``````````````
if(){
    if(){
        ...
    }
}
``````````````   

-> Config-File für Einrückung ist unter https://github.com/hsb-swt2-kb/recipes2pdf/blob/master/.editorconfig bzw. im root-directory des Repos zu finden

###Kommentierung
- Kommentare sind auf Englisch zu verfassen
- Bei längeren oder komplexeren Codeabschnitten sind erklärende Kommentare einzufügen
- Was muss Kommentiert werden? Alles was nicht sofort ersichtlich ist (Sprechende Namen sparen Kommentierungsaufwand!). 
KEIN Kommentar notwendig: getName(), setName(String)
Kommentar NOTWENDIG: variable methodXYZ(variable, variable, variable)

==========================================================================================================================

#English
##Code and comments need to be in english!

##Code layout
- Use CamelCase

###Names
- All names in english
- Self explaining names must be used (i.e. Car.drive(), int counter, String name)
- Classes must start with a capital letter (i.e. BaseClass)
- Abstract classes must start with a capital "A" (i.e. ABaseClass)
- Interfaces must start with a capital "I" (i.e. IBaseClass)
- Methods must start with a lower case letter  (i.e. getName())
- Variables must start with a lower case letter (i.e. veryLongVariableName)

###Format
- 4 spaces are used as indent
- Left curly brackets are used in the same line as the operation (i.e. if(...){ , method(){ , etc )
- Right curly brackets get their own line and are placed with the same indent as the operation they belong to 

Brackets example:
``````````````
if(){  
    if(){
        ...
    }
}
``````````````

-> Config-file for the indent is found here: https://github.com/hsb-swt2-kb/recipes2pdf/blob/master/.editorconfig 
or in the root-directory of the repository

###Comments
- Comments need to be in english
- Long or complex portions of code need explaining comments
- What needs a comment? Everything not obvious (Explaining names lessen the comment effort!). 
NO comment needed: getName(), setName(String)
Comment NEEDED: variable methodXYZ(variable, variable, variable)