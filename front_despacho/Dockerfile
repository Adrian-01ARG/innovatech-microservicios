# Etapa 1: Build del frontend (React + Vite)
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Etapa 2: Servir con Nginx
FROM nginx:alpine

# Crear directorios necesarios para Nginx con permisos
RUN mkdir -p /var/cache/nginx /var/log/nginx /var/run && \
    chown -R nginx:nginx /var/cache/nginx /var/log/nginx /var/run && \
    chmod -R 755 /var/cache/nginx /var/log/nginx /var/run

# Copiar el build generado por Vite (carpeta 'dist')
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

# Ejecutar Nginx (el usuario por defecto nginx no es root)
CMD ["nginx", "-g", "daemon off;"]