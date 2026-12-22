FROM node:22-alpine

WORKDIR /usr/src/app

COPY package.json index.js ./

RUN npm install

COPY . .

CMD ["npm", "start"]
