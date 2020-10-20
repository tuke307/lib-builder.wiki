Der Start über die Kommandozeile ist möglich. Die Reihenfolge der Parameterangabe sowie die Groß-und Kleinschreibung ist egal.

| Parameter (kurz) | Parameter (lang)   | Erklärung                           | Typ                     | Eingabe                 |
|------------------|--------------------|-------------------------------------|-------------------------|-------------------------|
| -w               | -Workspace         | Name oder Pfad des Workspace        | Zeichenkette            |                         | 
| -t               | -Target            | Name oder Pfad des Targets          | Zeichenkette            |                         | 
| -v               | -Version           | Powerbuilder Version des Workspace  | Enumerischer Wert       | PB105 = 105,  PB125 = 125,  PB170 = 170,  PB190 = 190  | 
| -b               | -Build             | Build der Librarys                  | Boolescher Wert	        | true oder false         | 
| -r               | -Regenerate        | Regenerate der Library Objects      | Boolescher Wert	        | true oder false         | 
| -l               | -Librarys          | Auswahl der Librarys                | Liste von Zeichenketten |                         | 
| -x               | -RebuildType       | Typ des Rebuild                     | Enumerischer Wert       | PBORCA_FULL_REBUILD = 1,  PBORCA_INCREMENTAL_REBUILD = 2,  PBORCA_MIGRATE = 3,  PBORCA_3PASS = 4         | 



**Beispiele:** 

Letzte gespeicherte Prozedur erneut ausführen;  
libbuilder.exe -w kunden.pbw

Full Build des Targets „tlfi_lokal.pbt“;  
libbuilder.exe -w kunden.pbw -t tlfi_lokal.pbt -x 1

Regenerieren aller Objekte der Librarys „client_elinv.pbl“ und „client_tlfiutils.pbl“ des Target „tlfi_lokal.pbt“: 
libbuilder.exe -w kunden.pbw -t tlfi_lokal.pbt -r true -l client_elinv.pbl;client_tlfiutils.pbl

Erstmaliges Hinzufügen eines Workspace und ausführen eines Full Build eines Targets;  
libbuilder.exe -w C:\db\Workspaces\kunden.pbw -t C:\tl_kunden\TL_13_Suedguss\fakt3_v13.pbt -v 170 –r true –b true

Anzeige der Version;  
libbuilder.exe --version

Anzeige der Hilfe;  
libbuilder.exe --help

![alt text](https://github.com/tuke307/LibBuilder/blob/master/Screenshots/cmd%20example.gif "cmd-example")