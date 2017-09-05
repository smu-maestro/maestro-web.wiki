When using docker to develop, Caddy hosts the web application on maestro.dev:80. You will need to add maestro.dev to your list of hosts:
1. sudo vim /etc/hosts
2. add the line "127.0.0.1   maestro.dev" to the end of the file
3. save and quit
4. launch docker using 'npm run docker:up'
5. navigate to maestro.dev in a browser