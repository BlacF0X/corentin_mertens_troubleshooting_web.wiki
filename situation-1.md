# Detection du problème

la première chose a faire est de tester les links vers les 2 sites www et blogs

![#1](https://github.com/user-attachments/assets/8990bd97-e7a1-443d-989a-21561d4d8216)

![#2](https://github.com/user-attachments/assets/29327696-9630-424e-9fc6-639a0b84eefb)

![#3](https://github.com/user-attachments/assets/7ae61934-9b4a-4dfd-bd86-9fa2153649fa)

![#4](https://github.com/user-attachments/assets/1c0afff9-4149-4903-8551-1f6907555a59)

On peut voir ici que links http://www.woodytoys.lab renvoie bien la page www 

mais le links http://blog.woodytoys.lab renvoie aussi la page www

# recherche de l'origine du problème
tout d'abord nous allons lancer une capture wireshark entre le switch et le www et refaire un links vers blog

![#5](https://github.com/user-attachments/assets/bb075a9d-5882-4e4f-8016-c808c85a89cd)

on peut voir ici que la requete URI est bel et bien pour blog.

![#6](https://github.com/user-attachments/assets/05e8813b-1fcd-434d-9c0d-245a9b53fc1c)

cependant la reponse renvoie quand meme l'html de la page www

faisons ensuite un netstat pour voir les ecoutes

![#7](https://github.com/user-attachments/assets/f5206a09-4cc5-4c57-bfe8-2ce1265a420e)

on peut voir ici que le www n'ecoute pas seulement sur le port 80 mais aussi le 8000

on peut confirmer ca en allant voir le fichier ports.conf

![#8](https://github.com/user-attachments/assets/12ddd8ad-e868-4a53-9aa0-56bfa168ba30)

affichons la configuration d'apache2

![#14](https://github.com/user-attachments/assets/86869db0-595d-4b86-ad97-d807c6de1db8)

on peut voir ici qu'en effet la page blog n'écoute pas sur le port 80 mais sur le port 8000

# origine du problème

le problème vient donc du fichier blog-woodytoys-lab.conf

en allant voir dans ce fichier on peut effectivement voir que le port d'écoute est 8000

![#9](https://github.com/user-attachments/assets/988f77d6-cf9c-4b3f-a861-49b73436f4b7)

# explication du problème

lors d'un links, si on ne précise pas le port d'écoute avec :xxxx par défaut le port utilisé sera 80.
Dans ce cas ci, vu que le port de blog est 80, lorsque l'on va appeler blog via le links on va l'appeler avec le port 80 et il va donc renvoyer la page www

# correction du problème

pour corriger le problème on peut commencer par modifier le port d'écoute dans blog-woodytoys-lab.conf

![#11](https://github.com/user-attachments/assets/e287406d-3a8c-4081-abc7-bc104209c2e5)

ensuite on peut supprimer le liste 8000 dans le ports.conf 

![#10](https://github.com/user-attachments/assets/504ee80a-a963-4b9a-8fda-533fa7bbc519)

# preuve de fonctionnement

après avoir restart apache2 on peut reessayer les links 

![#1](https://github.com/user-attachments/assets/8990bd97-e7a1-443d-989a-21561d4d8216)

![#2](https://github.com/user-attachments/assets/29327696-9630-424e-9fc6-639a0b84eefb)

Le www fonctionne

![#3](https://github.com/user-attachments/assets/e77d0b32-65fc-4bfe-bea5-556fdb35770f)

![#12](https://github.com/user-attachments/assets/c4849e8c-70bf-431c-ba81-317bef92e868)

Et le blog aussi


