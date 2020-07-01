# L'activation de Windows 10

## Introduction
Dans cette page du wiki vous allez trouver plus de détails sur le fonctionnement interne du script.

## Déroulement
### La sélection de l'édition
Lorsque vous sélectionnez l'édition de Windows qui est installé sur votre ordinateur, le programme va stocker le chiffre correspondant dans une variable nommée WinVer. À partir de là, le programme va vérifier que le nombre rentré est entre 1 et 16, et qu'il ne s'agit pas d'une chaîne de caractères. Ensuite, on vous demande de confirmer votre choix par oui ou par non. La réponse sera enregistrée dans une variable nommée WinVerConfirm.
Si %WinVerConfirm% est égal à "o" ou à "O", alors il passe à la suite, sinon, il revient au menu.

### L'activation
Il va ensuite activer Windows en fonction du nombre entré. Si %WinVer% est égal à x, alors il assigne la variable key à la clé correspondante à votre édition de Windows sous le format XXXXX-XXXXX-XXXXX-XXXXX-XXXXX.

L'activation se fait ensuite par deux commande :

**`cscript %SYSTEMROOT%\System32\slmgr.vbs /ipk %key% > nul`** qui a pour but d'installer la nouvelle clé avec le contenu de la variable %key%

**`cscript %SYSTEMROOT%\System32\slmgr.vbs /ato > nul`** qui va activer Windows avec la clé précédemment>  installée.

### L'activation avec clé personnalisée
Si vous avez choisi d'activer Windows avec votre propre clé, le programme va alors vous demander la clé, et l'enregistrer dans la variable key.