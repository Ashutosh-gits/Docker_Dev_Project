
# Step 1: Use Nginx Alpine as the base image
FROM nginx:alpine

# Step 2: Set the working directory
WORKDIR /usr/share/nginx/html

# Step 3: Copy website files into Nginx document root
COPY index.html .
COPY styles.css .
COPY script.js .

# Step 4: Expose port 80
EXPOSE 80

# Step 5: Start Nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
