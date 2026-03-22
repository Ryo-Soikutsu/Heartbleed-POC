FROM ubuntu:14.04

ENV DEBIAN_FRONTEND=noninteractive
ENV OPENSSL_VERSION=1.0.1f
ENV APACHE_VERSION=2.4.10

# Install build dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    wget \
    ca-certificates \
    libpcre3-dev \
    zlib1g-dev \
    gcc gdb \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src

COPY t1_lib.c .

# Download vulnerable OpenSSL
RUN wget https://www.openssl.org/source/old/1.0.1/openssl-${OPENSSL_VERSION}.tar.gz && \
    tar -xzf openssl-${OPENSSL_VERSION}.tar.gz

# Patch Heartbeat handler to inject private key
RUN cd openssl-${OPENSSL_VERSION} && cp /usr/src/t1_lib.c ssl/t1_lib.c

# Build patched OpenSSL
RUN cd openssl-${OPENSSL_VERSION} && \
    ./config --prefix=/usr/local/openssl --openssldir=/usr/local/openssl shared && \
    make -j1 && make install_sw

ENV LD_LIBRARY_PATH=/usr/local/openssl/lib

# Download and build Apache linked against vulnerable OpenSSL
RUN wget https://archive.apache.org/dist/httpd/httpd-${APACHE_VERSION}.tar.gz --no-check-certificate && \
    tar -xzf httpd-${APACHE_VERSION}.tar.gz && \
    cd httpd-${APACHE_VERSION} && \
    cd srclib && \
    wget https://archive.apache.org/dist/apr/apr-1.5.1.tar.gz --no-check-certificate && \
    wget https://archive.apache.org/dist/apr/apr-util-1.5.3.tar.gz --no-check-certificate && \
    tar -xzf apr-1.5.1.tar.gz && \
    tar -xzf apr-util-1.5.3.tar.gz && \
    mv apr-1.5.1 apr && \
    mv apr-util-1.5.3 apr-util && \
    cd .. && \
    ./configure \
      --prefix=/usr/local/apache2 \
      --enable-ssl \
      --enable-so \
      --with-ssl=/usr/local/openssl \
      --with-included-apr && \
    make && make install


# Generate self-signed certificate
# RUN mkdir -p /usr/local/apache2/conf/ssl && \
#     /usr/local/openssl/bin/openssl req -x509 -nodes -days 365 \
#       -newkey rsa:2048 \
#       -keyout /usr/local/apache2/conf/ssl/server.key \
#       -out /usr/local/apache2/conf/ssl/server.crt \
#       -subj "/C=SG/ST=Lab/L=Lab/O=CTF/OU=Heartbleed/CN=localhost"

# Copy server key and certificate
RUN mkdir -p /usr/local/apache2/conf/ssl
COPY server.key /usr/local/apache2/conf/ssl/server.key
COPY server.crt /usr/local/apache2/conf/ssl/server.crt

# Enable SSL in Apache config
RUN echo "LoadModule ssl_module modules/mod_ssl.so" >> /usr/local/apache2/conf/httpd.conf && \
    echo "Listen 443" >> /usr/local/apache2/conf/httpd.conf && \
    echo "<VirtualHost *:443>" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLEngine on" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLCertificateFile /usr/local/apache2/conf/ssl/server.crt" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLCertificateKeyFile /usr/local/apache2/conf/ssl/server.key" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLProtocol TLSv1 TLSv1.1 TLSv1.2" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLCipherSuite RSA" >> /usr/local/apache2/conf/httpd.conf && \
    echo "SSLHonorCipherOrder on" >> /usr/local/apache2/conf/httpd.conf && \
    echo "DocumentRoot '/usr/local/apache2/htdocs'" >> /usr/local/apache2/conf/httpd.conf && \
    echo "</VirtualHost>" >> /usr/local/apache2/conf/httpd.conf

# Copy pre-created web pages
COPY index.html /usr/local/apache2/htdocs/index.html

RUN chmod 755 /usr/local/apache2/htdocs && chmod 644 /usr/local/apache2/htdocs/*

# Insert the key-leaking helper
#COPY leakkey.c /tmp/leakkey.c

#RUN gcc -std=gnu99 -shared -fPIC /tmp/leakkey.c -o /usr/local/apache2/modules/leakkey.so
#ENV LD_PRELOAD=/usr/local/apache2/modules/leakkey.so

EXPOSE 443

CMD ["/usr/local/apache2/bin/httpd", "-D", "FOREGROUND"]
