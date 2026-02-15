# Use the lightweight Nginx Alpine image
FROM nginx:alpine

# Copy your index.html into the Nginx server's public folder
COPY simple-login.html /usr/share/nginx/html/simple-login.html
COPY signup.html /usr/share/nginx/html/signup.html
COPY dashboard.html /usr/share/nginx/html/dashboard.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80 to the outside world
EXPOSE 80