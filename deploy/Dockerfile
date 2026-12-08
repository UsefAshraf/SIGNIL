FROM nginx:1.27-alpine

COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf

# The page is served as the site's home page
COPY SIGNIL.html /usr/share/nginx/html/index.html
COPY data.json   /usr/share/nginx/html/data.json
COPY videos      /usr/share/nginx/html/videos
