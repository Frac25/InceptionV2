FROM nginx:alpine

# suppression de la configuration NGINX par defaut
RUN rm /etc/nginx/conf.d/default.conf

# creation du dossier pour les certificats
RUN mkdir p /etc/nginx/certs

# Copie de la conf NGINX
COPY nginx.conf /etc/nginx/nginx.conf

# Copie des certificats TLS
COPY certs/server.crt /etc/nginx/certs/server.crt
COPY certs/server.key /etc/nginx/certs/server.key

# Copie de la page HTML
COPY html/index.html /usr/share/nginx/html/index.html

# Exposition du port HTTPS
EXPOSE 443

# Lancement de NGINX en mode premier plan
CMD ["nginx", "-g", "daemon off;"]
