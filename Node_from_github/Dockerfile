FROM node

WORKDIR  /developer/nodejs/app_from_github

RUN apt-get update && apt-get install -y git

RUN git clone https://github.com/HUSAINTRIVEDI52/Dockerising_node_project.git .

ENV PORT=3000

RUN npm ci

CMD ["node", "index.js"]

#docker build -t app-from-github-with-env .       
# docker run -it --init --publish 3001:3000  app-from-github-with-env:latest