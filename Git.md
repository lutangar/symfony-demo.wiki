## Processus basique et sûr

### Initialisation
En supposant qu'un *repository* distant existe déjà :   
1. Cloner le repository  
`git clone repository`

2. Créer sa propre branche de travail et se placer sur cette branche :  
````
git branch my-branch`
git checkout my-branch
````

### Utilisation
1. *Commiter* ses changements  
2. Se placer sur la branche `master` et effectuer les mis à jours si besoin :  
````
git branch master
git pull --rebase orign master
````  
3. Se replacer sur votre branche de travail et la *merger* avec la branche `master`:  
````
git branch my-branch
git merge master
````  
4. Résoudre les conflits éventuels et vérifier le bon fonctionnement de l'application.  
5. *Commiter* à nouveau si besoin, puis *pusher* sur votre branche distante.  
6. Puis se placer sur la branche `master` et `merger` votre branche de travail.  
````  
git branch master
git merge my-branch
````  
7. Enfin pousser les changement sur la branche distante et replacer vous sur votre branche :  
````
git push origin master
git checkout my-branch
````