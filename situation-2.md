# Detection du problème

tout d'abord commencons par 3 links:
- vers www.woodytoys.lab
![#1](https://github.com/user-attachments/assets/860bc8e9-07a6-4e7e-935e-76ebe1a691bf)

![#2](https://github.com/user-attachments/assets/47a28c25-3a24-4e66-a408-1d9dc47608e3)

- vers blog.woodytoys.lab
![#7](https://github.com/user-attachments/assets/265f555a-8076-462b-83e8-bd31927d2f8c)

![#8](https://github.com/user-attachments/assets/10190cdf-80e2-4392-9d9b-fc55b2f9cdc8)

- vers www.woodytoys.lab/index.html
![#3](https://github.com/user-attachments/assets/1a17efe2-a174-4fb7-a5f0-b043c8a71d1c)

![#4](https://github.com/user-attachments/assets/75f5a7d9-0264-4cca-9826-d6f6c8396d1c)

On peut voir ici que la page blog s'affiche correctement mais pour la page www il y a une erreur 404 a moin d'ajouter un /index.html a la fin

# recherche de l'origine du problème

on peut confirmer qu'il s'agit bien d'une erreur 404 grace aux access log

![#6](https://github.com/user-attachments/assets/ec8455d5-24dc-4b78-af8e-ca9065f9cc67)

l'erreur affichée est 404 autrement dit le fichier est introuvable prcq qu'il n'existe pas 

ou bien le chemin n'est pas le bon

si on regarde la configuration de apache2 , on ne voit a priori rien d'anormal

![#5](https://github.com/user-attachments/assets/cad25e95-22a4-4c6f-9f88-0eff93d119b2)

Le fait que sans index.html le www ne marche pas pourrait venir du module dir.conf, mais le document root a l'air normal dans la conf d'apache et cela
n'expliquerait pas pourquoi le problème ne touche que www et pas blog

le problème vient donc probablement du fichier de configuration de www

# origine du problème

si on ouvre le fichier de configuration de la page

![#9](https://github.com/user-attachments/assets/bafae9ff-fee4-4d34-b3a7-34a837a04d2c)

on trouve le problème !

dans le fichier www-woodytoys-lab.conf on peut voir un DirectoryIndex qui cherche une page home.html

# explication du problème 

Le problème vient de cette directive, DirectoryIndex. Etant donné qu'elle est directement dans le fichier www-woodytoys-lab.conf elle fait autorité sur le DocumentRoot par défaut. Si on ne rajoute pas le /index.html elle va donc chercher une page home.hmtl qui n'existe pas

# correction du problème

pour corriger le problème on peut tout simplement supprimer cette ligne DocumentRoot home.html

![#10](https://github.com/user-attachments/assets/b01819fd-06a1-4311-bd48-99bc62e35d0a)

# preuve de fonctionnement 

après avoir redémarré le service apache2 on peut tester un links http://www.woodytoys.lab

![#11](https://github.com/user-attachments/assets/679e14c5-8e92-44c3-a211-9ac40f5cd57c)

et cette fois tout fonctionne
