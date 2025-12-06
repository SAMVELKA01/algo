Début

    Lire phrase   

    longueur ← 0
    mots ← 1          // On commence à 1 mot car il y a un point à la fin
    voyelles ← 0

    Pour i allant de 0 à longueur(phrase)-1 faire

        caractère ← phrase[i]

        longueur ← longueur + 1

        Si caractère = " " alors
            mots ← mots + 1
        FinSi

        Si caractère est dans {a, e, i, o, u, y, A, E, I, O, U, Y} alors
            voyelles ← voyelles + 1
        FinSi

    FinPour

    Afficher "Longueur : ", longueur
    Afficher "Mots : ", mots
    Afficher "Voyelles : ", voyelles

Fin
