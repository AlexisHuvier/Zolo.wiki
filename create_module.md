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
        return 0

    def handle(self,args):
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            try:
                return eval("self."+method[0]+"()")
            except:
                print("Je n'ai pas compris votre demande")
                return 0
        else:
            method,args=args.split(" ",1)
            try:
                return eval("self."+method+"("+args+")")
            except:
                print("Je n'ai pas compris votre demande")
                return 0

prefix = "<ModulePrefixe>"
moduleInstance = <Module>
```

Par convention, le nom de la classe (donc là ou il y a écris "\<Module\>") correspond au préfixe mais avec une majuscule mais, ici aussi, le nom n'aura pas d'impact sur votre module.

Sachez aussi que les fonctions handle() et help() sont obligatoires. C'est aussi le cas du return 0, signifiant que le code s'est bien exécuter. Si vous mettez un return 1, Zolo s'éteindra.

## Exemple de module
Voici un module appelé "test" stocké dans le fichier "test.py" qui est dans le dossier "modules" du répertoire de Zolo : 
```
class Test:

    def cho():
        print("colat")
        return 0

    def help():
        print("Commande :")
        print("- test cho")
        return 0

    def handle(self,args):
        test=args.split(" ")
        if len(test)==1:
            method=args.split(" ")
            try:
                return eval("self."+method[0]+"()")
            except:
                print("Je n'ai pas compris votre demande")
                return 0
        else:
            method,args=args.split(" ",1)
            try:
                return eval("self."+method+"("+args+")")
            except:
                print("Je n'ai pas compris votre demande")
                return 0

prefix = "test"
moduleInstance = Test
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