# **TP 4** 

## Question 1

## Question 2

## Question 3 : 
* 14h12 prédiction -> il n'y aura pas de commit de fusion car la branche main n'a pas avancé 

* Résultat git lg : 1 commit de Question et 1 commit de question 2, pas de commit de fusion

* $ git lg :
\* 6c44bc1 (HEAD -> main, feature-a) TP 4 - Question 2 : commit feature-a

\* 057ccef TP 4 - Question 1 : commit

## Question 4 : 
* Git n'a pas créé de commit de fusion car la branche feature-a a avancé mais pas la branche main

## Question 5 :

## Question 6 : 

* $ git lg

\*   48357be (HEAD -> main) Merge branch 'feature-b' Merge main feature-b

|\\

| \* 8c9e176 (feature-b) TP 4 - Question 5 : commit feature-b

\* | 0fc8fcb TP 4 - Question 5 : commit nouveau fichier sur main

|/

\* 6c44bc1 (feature-a) TP 4 - Question 2 : commit feature-a

\* 057ccef TP 4 - Question 1 : commit

* Le commit de fusion a deux parents. On peut vérifier avec la commande :

* $ git cat-file -p HEAD | grep parent

parent 0fc8fcb4c7a8e87d3b8de3656f82af6ec269475a

parent 8c9e17679a2563b8ecdef8d30c382f85b6fc7781

## Question 7 : 

* $ git lg

\*   48357be (HEAD -> main) Merge branch 'feature-b' Merge main feature-b

|\\

| \* 8c9e176 (feature-b) TP 4 - Question 5 : commit feature-b

\* | 0fc8fcb TP 4 - Question 5 : commit nouveau fichier sur main

|/

\* 6c44bc1 (feature-a) TP 4 - Question 2 : commit feature-a

\* 057ccef TP 4 - Question 1 : commit

## Question 8 : 

## Question 9 :

* 'Message d'erreur : $ git merge feature-c

Auto-merging fichier.txt

CONFLICT (content): Merge conflict in fichier.txt

Automatic merge failed; fix conflicts and then commit the result.'

* Contenu du fichier :' TP4 - Qustion 1 : Ligne 1

Ligne 2

Ligne 3

Modification ligne 2 branche feature-a

'<<<<<<< HEAD

Modification question 5 branche main

=======

Modification question 5 branche feature-b

Question 8 : modification depuis feature-c

>>>>>>> feature-c' '

## Question 10 : 

* Contenu du fichier gardé : '''
TP4 - Qustion 1 : Ligne 1

Ligne 2

Ligne 3

Modification ligne 2 branche feature-a

Question 8 : modification depuis feature-c
'''



- Pour terminer la fusion, il faut utiliser la commande git commit.

- En oubliant la commande git add, il n'y aura rien à commit et le merge ne sera pas terminé.

## Question 11 : 

$ git log --oneline --graph --all

\*   7241193 (HEAD -> main) TP 4 - Question 10 : Résolution du merge

|\\

| \* 9b266a1 (feature-c) TP 4 - Question 8 : Modification depuis la branche feature-c

\* | eb82f0a TP 4 - Question 8 : commit depuis la branche main

|/

\*   48357be Merge branch 'feature-b' Merge main feature-b

|\\

| \* 8c9e176 (feature-b) TP 4 - Question 5 : commit feature-b

\* | 0fc8fcb TP 4 - Question 5 : commit nouveau fichier sur main

|/

\* 6c44bc1 (feature-a) TP 4 - Question 2 : commit feature-a

\* 057ccef TP 4 - Question 1 : commit