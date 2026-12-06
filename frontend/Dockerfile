# Image du frontend Angular servie par nginx.
# Les fichiers sont construits avant par "npm run build" (dossier dist/frontend/browser).
FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY dist/frontend/browser/ /usr/share/nginx/html/

EXPOSE 80
