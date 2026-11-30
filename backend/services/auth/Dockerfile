FROM node

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY ./services/auth/package*.json ./services/auth/
RUN cd services/auth && npm install

COPY services/auth ./services/auth
COPY shared ./shared

WORKDIR /app/services/auth

EXPOSE 8002

CMD [ "npm","start" ]