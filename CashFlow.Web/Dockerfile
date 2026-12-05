# Imagem do front-end em duas etapas: o Node gera os arquivos estáticos e o Nginx serve.

# ---------- Etapa 1: build ----------
FROM node:22-alpine AS build
WORKDIR /app

# O Vite grava o endereço da API no JavaScript na hora do build, então ele entra como argumento
ARG VITE_API_URL=http://localhost:5041/api
ENV VITE_API_URL=$VITE_API_URL

# Mesmo truque da API: instala as dependências antes de copiar o código, para aproveitar o cache
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---------- Etapa 2: servidor ----------
FROM nginx:alpine AS final
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
