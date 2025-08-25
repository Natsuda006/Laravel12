FROM php:8.2-fpm-alpine

# ติดตั้ง Extension ที่จำเป็นสำหรับ Laravel
RUN apk --no-cache add \
    git \
    libzip-dev \
    libpng-dev \
    mysql-client \
    oniguruma-dev \
    sqlite-dev \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd zip

# ติดตั้ง Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# กำหนดสิทธิ์การเข้าถึงไฟล์
RUN adduser -D -u 1000 laravel-dev