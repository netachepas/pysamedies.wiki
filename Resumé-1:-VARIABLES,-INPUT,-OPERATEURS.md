# -*- coding: utf-8 -*-				# pour ne pas avoir des erreurs sur des caracteres speciaux
# VARIABLES, INPUT, OPERATEURS

'''
commentaire
sur plusieurs lignes
'''

# VARIABLES ET DATA TYPES
# assigner une valeur à une variable
a = "un texte"							# variable type string
a = 1.50								# variable type float
a = 56					# variable type int
a, b, c, d = 3, 4, 5, 6		        # multiples assignations (bien mettre les espaces)
a, b = b, a 				# échanger les valeurs de a et b 
print (a)				# parenthèses pour print optionels en Python 2, obligatoires en Python 3

# connaître le type d'une variable
print type(a)

# conversions entre types differents
nombreInt = int("3")
nombreFloat = float("5.3")
uneChaine = str(30.20)                             # convertir un int ou float en string

valeur_absolue = abs(-10)

# ***********************************************************$$
#input sur command line
n = input("Rentrez un nombre positif: ")    # attendre input dans la fenêtre de commande

n = int(n)			# input retourne toujours un type "string",
				# donc convertir n en type "int" ou "float" si on veut faire des calculs avec!

n = int(input("Rentrez un nombre positif: "))  # on peut aussi combiner les 2 etappes precedentes
s = raw_input("Rentrez un mot ou une phrase:")  # raw_input pour les strings !

# **************************************************************
# OPERATEURS ET ARITHMETIQUE
n = n + 1
n += 1                                      # idem, mais notation raccourcie
z = n * 2                                   # multiplication
c = n ** 2									# carré de n

# divisions: entier , float, modulo
jours = 34
mois = jours / 30                           # / arrondit le résultat de la division (ici le resultat est donc 1)
joursRestants = jours % 30                  #  % est le "modulo": retourne le reste apres la division (ici donc 4)
print "nombre de mois", mois, "  jours restants: ", joursRestants

y = float(5)/3               # pour eviter d'arrondir: on transforme un des ints en float (resultat est donc 1,666...
print y

# ********************************************************************$$
# STRINT FORMATTING
# affichage: rentrer des variables dans un string à imprimer: 3 systèmes
# systeme de formatage classique avec "placeholders", (%s %d ou %f)
print "le carre de %d vaut %d " % (n, c) 	    # %s pour un string
						# %d pour un int ("digit")
					# %f pour un float, %.4f pour un float avec 4 chiffres apres la virgule

print "la division de %d par 3 vaut %.2f" % (n, y)
					# %.2f est un placeholder pour un float avec 2 chiffres apres la virgule
# nouvelle methode:
my_name = "Michael"
print "Hello, I am {name}".format(name=my_name)
print "Hello, I am {}".format(my_name)              # idem, possible s'il n'y a qu'un seul variable

# formatage "simple": convertir tous les chiffres en string et concatener avec des virgules
print "le carre de ", str(n), "vaut ", str(c)

# ********************************************************************************$$$$$
# OPERATEURS RELATIONELS, ceux-ci test si une expression est vraie, et retournent une valeur de type Boolean.
# Deux valeurs boolean possibles: False ou True
print ("Test truth values ", 4 < 3)                 # resultat: False
print ("Test truth values ", 4 != 3)                # resultat: True
print ("Test truth values ", 4 == 3)                # == pour comparaison simple
						# = pour assignation
						# resultat: False
# autres operateurs relationels:
#       <=
#       >=


