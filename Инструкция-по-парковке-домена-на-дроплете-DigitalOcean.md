1. Регистрируем доменное имя в нашем случае transnet.space на https://www.nic.ru (или у другого регистратора доменов).
2. Прописываем для доменного имени у регистратора доменов DNS адреса DigitalOcean. 
   ```
   ns1.digitalocean.com 
   ns2.digitalocean.com 
   ns3.digitalocean.com
   ```  
3. Заходим в учетку DigitalOcean и создаем новую DNS запись transnet.space выбрав необходимый IP дроплета, должно получиться как на [картинке](https://www.dropbox.com/s/2mq4ahzcdfmdk9a/1.png?dl=0). Ждем обновления доменных адресов на публичных доменных серверах.
4. Устанавливаем веб сервер Nginx на дроплет командой:
  ```
  $ sudo apt-get update
  $ sudo apt-get install nginx
  ```
5. Настраиваем конфигурационный файл Nginx. Для этого переходим в директорию 

