# Comment créer son module ?

## Création du fichier
Pour créer un module, il faut créer un fichier .py dans le dossier "modules" du répertoire de Zolo.

Ce fichier peut avoir le nom que vous voulez mais par convention, il est conseillé de mettre comme nom le préfixe utilisé par votre module, c'est à dire le mot clé déclenchant votre module (par exemple, le module "zolo" a comme préfixe "zolo" et son fichier est "zolo.py").

Passons au code

## Code du fichier
Pour que votre module fonctionne, il y a pas mal de règles.

Afin de vous faciliter la tache voici le modèle universel d'un module : 
```
class <Module>:

    <Autre Methode>

    def help():
        print("Commande :")
        return 0, "Voici les commandes"

    def handle(self,args):
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            try:
                return eval("self."+method[0]+"()")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"
        else:
            method,arg=args.split(" ",1)
            try:
                return eval("self."+method+"("+arg+")")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"

prefix = "<ModulePrefixe>"
moduleInstance = <Module>
```

Par convention, le nom de la classe (donc là ou il y a écris "\<Module\>") correspond au préfixe mais avec une majuscule mais, ici aussi, le nom n'aura pas d'impact sur votre module.

Sachez aussi que les fonctions handle() et help() sont obligatoires. C'est aussi le cas du return 0, \<texte\>, signifiant que le code s'est bien exécuter. Si vous mettez un return 1,"" Zolo s'éteindra.

## Exemple de module
Voici un module appelé "test" stocké dans le fichier "test.py" qui est dans le dossier "modules" du répertoire de Zolo : 
```
class Test: #Création de la classe de notre module

    def cho(): #Exemple de méthode
        print("colat")
        return 0, "colat" #Ici le code s'est bien exécuté et Zolo dira "colat"

    def help(): #Méthode obligatoire
        print("Commande :")
        print("- test cho")
        return 0, "Voici la liste des commandes du modules 'test'"

    def handle(self,args): #Méthode obligatoire
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            try:
                return eval("self."+method[0]+"()")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"
        else:
            method,arg=args.split(" ",1)
            try:
                return eval("self."+method+"("+arg+")")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"

prefix = "test" #Obligatoire
moduleInstance = Test #Obligatoire
```

## Comment débugguer mon module ?
Admettons vous avez fait un module ayant comme commande "bonjour zolo".
Or, quand vous écrivez ça, Zolo vous rétorque qu'il ne comprend pas.

Vous pouvez vérifier si cela vient de votre module en remplacant la fonction handle par celle-ci : 
```
    def handle(self,args):
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            return eval("self."+method[0]+"()")
        else:
            method,args=args.split(" ",1)
            return eval("self."+method+"("+args+")")
```
En enlevant les "try/except", Zolo ne bloquera plus les erreurs et vous pourrez voir où est le problème.

Mais n'oubliez pas de le remettre car si quelqu'un utilise votre préfixe mais une commande qui est n'est pas dans le module, Zolo plantera.

## Comment faire parler Zolo sans le return ?
Admettons vous voulez que Zolo demande "Quel est ton nom ?" quand l'utilisateur écris "test nom".

Pour cela, il faudra créer un fichier "test.py" et commencé par faire un import du fichier Zolo_function contenant des fonctions utiles pour les modules.
```
import sys
sys.path.append('..')
from Zolo_function import *
```
Ensuite, vous créez votre module et dans la méthode "nom", vous allez avoir besoin de la fonction "play()" qui permet de synthétiser un texte : 
```
    def nom():
        play("Quel est votre nom ?")
        nom=input("Votre nom :")
```
Enfin, on va faire dire à Zolo le nom qu'il a enregistré avec : 
```
        return 0, "Ouvert"
```
Voici le code final de ce module : 
```
class Test:

    def nom():
        play("Quel est votre nom ?")
        nom=input("Votre nom :")
        return 0, nom

    def help():
        print("Commande :")
        print("- test nom")
        return 0, "Voici la liste des commandes du modules 'test'"

    def handle(self,args):
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            try:
                return eval("self."+method[0]+"()")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"
        else:
            method,arg=args.split(" ",1)
            try:
                return eval("self."+method+"("+arg+")")
            except:
                print("Je n'ai pas compris votre demande")
                return 0, "Je n'ai pas compris votre demande"

prefix = "test"
moduleInstance = Test
```

### ATTENTION : Il faut éviter de donner des phrases trop longues à dire à Zolo, sinon, il sera très long pour récupérer la phrase synthétisé.
### Pour pallier ça, fractionnez vos phrases avec plusieurs "play()"