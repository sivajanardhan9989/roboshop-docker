FROM node:20
WORKDIR /app 
RUN npm install
COPY package.json .
COPY *.js .
EXPOSE 8080
CMD ["node", "server.js"]
    
