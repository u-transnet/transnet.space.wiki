1. #### Регистрируем доменное имя в нашем случае transnet.space на https://www.nic.ru (или у другого регистратора доменов).
2. #### Прописываем для доменного имени у регистратора доменов DNS адреса DigitalOcean. 
   ```
   ns1.digitalocean.com 
   ns2.digitalocean.com 
   ns3.digitalocean.com
   ```  
3. #### Создание новой DNS записи
   Заходим в учетку DigitalOcean и создаем новую DNS запись transnet.space выбрав необходимый IP дроплета, должно 
   получиться как на [картинке](https://www.dropbox.com/s/2mq4ahzcdfmdk9a/1.png?dl=0). Ждем обновления доменных 
   адресов на публичных доменных серверах.
5. #### Загружаем исходники сайта на дроплет.
   ```
   rsync -r [your_local_path_site_folder] [your_user_name_in_droplet]@[droplet_ip]:/[droplet_site_path]
   rsync -r /Users/Dmitry/site/transnet.space Dmitry@188.166.90.74:/home/Dmitry/websites/
   ```
4. #### Устанавливаем веб сервер Nginx на дроплет командой:
   ```
   $ sudo apt-get update
   $ sudo apt-get install nginx
   ```
5. #### Настраиваем конфигурационный файл Nginx:
   Переходим в директорию:
   ```
   $ cd /etc/nginx/sites-enabled
   ```
   Создаем новый файл сервера:
   ```
   $ vim transnet.tech
   ```
   Генерируем ssl сертификат по [инструкции](https://github.com/u-transnet/transnet.space/wiki/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%BF%D0%BE-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D1%8E-%D0%B8-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B5-%D0%BC%D1%83%D0%BB%D1%8C%D1%82%D0%B8%D0%B4%D0%BE%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE-ssl-%D1%81%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%B0) и прописываем 
   настройки в файле сервера:
   ```
   server {
     root         /home/Dmitry/websites/transnet.space;
     listen 443;
   
     ssl on;
     ssl_certificate     /home/Dmitry/websites/cert/transnet.space.crt;
     ssl_certificate_key /home/Dmitry/websites/cert/private.nopass.key;
     ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
     ssl_ciphers         HIGH:!aNULL:!MD5;
   
     server_name  transnet.space;
 
     location / {
       index     index.html;
     }
   }
   ```
6. #### Проверяем валидность конфигурационного файла Nginx:
   ```
   $ sudo nginx -t
   ```
   На выходе должны получить сообщение если все правильно сделали:
   ```
   nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
   nginx: configuration file /etc/nginx/nginx.conf test is successful
   ```
7. #### Перезапускаем Nginx чтобы перечитать изменения в конфигурационном файле:
   ```
   $ nginx -s reload
   ```
8. #### Проверяем в браузере результат перейдя по адресу https://transnet.space.
   Если возникла ошибка можно посмотреть журнал логов Nginx командой:
   ```
   $ sudo tail -n20 /var/log/nginx/error.log
   ```

*** 
### Полезные ссылки:
[Документация Nginx на русском](https://nginx.ru/ru/docs/)
