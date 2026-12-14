# Partir d'une image existante (un système minimal + PHP)
FROM php:8.4-cli


# Récupérer Composer depuis son image officielle
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer


# Dossier de travail dans l'image, puis copie du code du projet
WORKDIR /app
COPY . .


# Exécuter une commande pendant la construction
RUN composer install --no-dev


# Commande lancée au démarrage du conteneur
CMD ["php", "-S", "0.0.0.0:8080", "-t", "public"]
