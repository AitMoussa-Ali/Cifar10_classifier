# Cifar10_classifier ( transfert learning )

# Definition du transfert learning

L’apprentissage par transfert est une technique issue du machine learning dans laquelle les connaissances acquises avec une tâche ou un jeu de données sont utilisées pour améliorer les performances du modèle sur une tâche associée et/ou un autre jeu de données.

En d’autres termes, l’apprentissage par transfert utilise ce qui a été appris dans un contexte pour améliorer la généralisation dans un autre contexte.

L’apprentissage par transfert a de nombreuses applications, de la résolution de problèmes de régression en science des données à l’entraînement de modèles d’apprentissage profond. La technique est particulièrement intéressante pour ce dernier, compte tenu de la grande quantité de données nécessaires pour créer des réseaux neuronaux profonds.

# Description du dataset CIFAR_10

L'ensemble de données CIFAR-10 est une collection d'images couramment utilisées pour former des algorithmes d'apprentissage automatique et de vision par ordinateur. C'est l'un des jeux de données les plus largement utilisés pour la recherche en apprentissage automatique.

CIFAR_10 contient 5000 images et 10 labels.
Les labels sont les suivants :

- 0: airplane
- 1: automobile
- 2: bird
- 3: cat
- 4: deer
- 5: dog
- 6: frog
- 7: horse
- 8: ship
- 9: truck

# Description du modele MobileNetV2

MobileNet est une famille d'architectures de réseaux neuronaux convolutifs (CNN) conçues pour la classification d'images, la détection d'objets et d'autres tâches de vision par ordinateur.

# Explication du notebook

Ce notebook represente un code qui utilise la technique d'apprentissage par transfert (modele mobilenetV2) afin d'ameliorer l'entrainement du CNN au lieu de le creer from scratch ce qui est lourd pour nos machines.

Le but de ce code est d'adapter le modele MobileNetV2 sur le dataset CIFAR_10.

Donc on a commencer par le chargement du dataset a partir de la bibliotheque KERAS.
Ensuite on a normaliser le dataset afin d'ameliorer l'entrainement car un CNN toujours apprend avec des poids sur une petite echelle ce qui accelere son processus et le rend plus precis.
Apres la normalisation, on doit redimenssioner les images avec une dimension de 96*96 au minimum, car le modele MobileNetV2 est pre-entrainer sur des images d'une dimision 96*96 au minimum, et 224*244 au maximum.
Ensuite on telecharge le modele MobileNetV2 mais on bloque la couche CNN pour ne pas l'entrainer (ajustement des poids), on rajoute un GlobalAveragePooling2D layer afin d'avoir des array a la sortie du CNN, et on rajoute une couche fully connected avec une fonction d'activation SOFTMAX et qui contient 10 neurones ou chaque neuronne represente une classe du dataset.
A la fin on entraine le modele, mais seulement sur la couche ANN afin d'adapter les poids selon notre dataset.( le modele a atteint une precision de 81% )

Ensuite on a terminer par tester le modele avec des images que j'ai telecharger depuis GOOGLE et des images prices par moi meme.

