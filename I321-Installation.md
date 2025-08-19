# Webstorm
L'installation de Webstorm à été faite depuis le compte JetBrains ayant une licence étudiant, mais Webstorm peut être utilisé gratuitement.  
Durant l'installation, vous pouvez cocher l'option permettant d'avoir un raccourcis sur le bureau si vous le souhaitez, les autres options proposées durant l'installation peuvent être ignorées.  
# Git
Pour installer Git, il suffit d'accéder au site [git-scm.com](https://git-scm.com/) et d'installer la version 2.51.0. Même si une nouvelle version existe, il est préférable d'utiliser une version ultérieur. **Attention, sur le site la versions indiquer est la 2.51.0, une fois qu'on clique pour la télécharger, la version change et est 2.50.1, installez celle-ci.**  
Pour vérifier, vous pouvez utiliser la commande git -v, ce qui indiquera la version de git que vous venez d'installer.  
<img width="258" height="54" alt="Capture d'écran 2025-08-19 094732" src="https://github.com/user-attachments/assets/e88fb503-b148-4c45-a8ea-4f0a8cb1fa3a" />
# Node.js et Npm
Pour installer node il faut utiliser l'invite de commande. Avant tout il faut vérifier que nous n'aillons pas déjà node ou npm installer et à jour.  
`node -v` pour vérifier la version de node et `npm -v` pour npm.  
Maintenant que nous somme sûr nous pouvons installer node et npm en utilisant les informations disponibles sur le site [Node.js](https://nodejs.org/en/download/).  
<img width="256" height="109" alt="Capture d'écran 2025-08-19 095005" src="https://github.com/user-attachments/assets/e278bfcc-2958-4f23-8a5a-852e1ff2fae1" />

Dans cette installation, installeur Windows trouver sur le site a été utilisé, et la version étant marqué LTS étant la 22.18.0, c'est celle qui est utiliser avec les autres composants, il est donc préférable de l'installer même si une versions stable plus récente existe.  
Pour l'installation, il suffit de ne rien changer dans les options proposé par l'installeur.  
Maintenant, si nous repassons les commandes pour vérifier les versions des deux logiciels, nous devrions avoir **node v22.18.0**, ainsi que **npm 10.9.3**.