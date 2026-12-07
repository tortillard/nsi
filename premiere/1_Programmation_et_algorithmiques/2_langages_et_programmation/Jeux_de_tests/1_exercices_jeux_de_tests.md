# Exercice sur les tests en Python  

## Exercice 1  
> [!TIP]  
> __Question 1__  
> Ouvrez votre éditeur de code et importer le module doctest avec `import doctest`  

> [!TIP]  
> __Question 2__    
> Copier puis coller le code suivant.   

```Python  

def somme(n): 
    """
    Renvoi la somme des nombres allant de 0 à n inclus si n est positif. 
    0 sinon.

    Args : 
        n (int) : Un nombre strictement supérieur à 0  
    
    Returns : 
        (int) : La somme des n premiers nombres

    >>> somme(4)
    10
    >>> somme(0)
    0 
    >>> somme(-5)
    0
    >>> somme(11)
    66
    """
    ...

```

> [!TIP]  
> __Question 3__    
> Effacer `...` et compléter le code de la fonction `somme`   

> [!TIP]  
> __Question 4__    
> Vérifiez que tout les tests de la doctest ne fournissent pas d'erreur en ajoutant en dehors de votre fonction la ligne `print(doctest.testmod(optionflags=doctest.NORMALIZE_WHITESPACE))`.  




## Exercice 2   

> [!INFO]  
> Voici une fonction `est_palindrome`.   
> Cette fonction prend en paramètre `chaine` une chaine de caractères et renvoi `True` si chaine est un palindrome, `False` sinon.   
> Pour rappel un palindrome est un mot qui se lit de la même manière de gauche à droite ou de droite à gauche.  
 
> [!TIP]   
> __Question 1__    
> écrivez un jeu de test qui vérifie si cette fonction fait le travail correctement.  

```Python
def est_palindrome(chaine):
    """
    détermine si chaine est un palindrome en ignorant les espaces, la ponctuation les voyelles accentuées et la casse

    Args :
        chaine (str) : Une chaine de caractères 

    Returns :
        (bool) : True si chaine est un palindrome. False sinon. 

    
    """
    phrase_nettoye = ""

    for caractere in chaine :  
        if caractere != " ":

            caractere_min = caractere.lower()

            if caractere_min in "áàâ" : 
                phrase_nettoye += "a"

            elif caractere_min in "éèê" : 
                phrase_nettoye += "e"

            elif caractere_min in "íìî" : 
                phrase_nettoye += "i"

            elif caractere_min in "óòô" : 
                phrase_nettoye += "o"

            elif caractere_min in "úùû" : 
                phrase_nettoye += "u"
                        
            elif caractere_min in "ýŷ" : 
                phrase_nettoye += "y"
            
            else:
                phrase_nettoye += caractere_min
                           
    
    return phrase_nettoye == phrase_nettoye[::-1]
```

## Exercice 3   

> [!TIP]   
> Pour réaliser cet exercice vous avez besoin d'un binôme.  

> [!INFO]   
> __Question 1__   
> Le binôme A code la fonction `factorielle(x)`  
> Le binôme B code la fonction `mini_jeu(terrain, mouvement)`  
> Les informations concernant chaque fonction sont défini dans la section suivante.     

> [!TIP]   
> Pour rappel, la fonction `factorielle(x)` (en math noté `x!`), est une fonction qui renvois le produit des entiers naturels supérieur à 0 jusqu'à n inclus. Par exemple, `factorielle(4)` effectue le calcul `4*3*2*1` ce qui donne `24`.  La fonction factorielle n'admet pas de `x` négatif.  

> [!TIP]   
> La fonction `mini_jeu(terrain, mouvement)` est une fonction qui prend en paramètre :  
> - `terrain` une chaine de caractère constitué uniquement de 5 caractères `_` et également d'un seul caractère `1`. Ce qui nous donne une chaine de caractère de longueur 6 dans tout les cas.   
> - `mouvement` est une chaine de caractère de longueur 1 qui peut valoir soit `G` ou `D`.  
> Si mouvement est égal à `G` alors, on déplace le caractère `1` à gauche dans la chaine `terrain`.  
> Si mouvemnt est égal à `D` alors, on le déplace à droite.  
> Attention ! Si on souhaite déplacer le `1` en dehors du `terrain`(par exemple à gauche alors qu'il se trouve à l'indice 0) le `1` reste à la même place.   

> [!TIP]  
> Voici des exemples de renvoi pour la fonction `mini_jeu` :  
> `mini_jeu("____1_", "D")` renvoi `"_____1"`    
> `mini_jeu("____1_", "G")` renvoi `"___1__"`     
> `mini_jeu("1_____", "G")` renvoi `"1_____"`     


> [!INFO]    
> __Question 2__   
> Le binôme A écrit un jeu de test pour la fonction `mini_jeu`   
> Le binôme B écrit un jeu de test pour la fonction `factorielle`   
