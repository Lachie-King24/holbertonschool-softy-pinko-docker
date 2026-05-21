# Use the latest stable Nginx image as the base
FROM nginx:latest

# Copy your cloned front-end web files to the designated path
COPY ./softy-pinko-front-end /var/www/html/softy-pinko-front-end

# Overwrite Nginx's default config with your custom port 9000 config
COPY ./softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf    