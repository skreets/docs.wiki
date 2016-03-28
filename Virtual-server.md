## Vagrant
`vagrant up` - запуск  
`vagrant halt` - остановка  
 `vagrant destroy` - убить виртуалку

## Docker

### Старт
`docker-machine start default` - старт докера  
`eval "$(docker-machine env default)"` - вход в окружение  
`docker ps` - проверка правильности работы клиента  
`docker-compose up --no-recreate` - запуск машины  
`192.168.99.100:5000` - веб вход  
`docker-machine stop default` - остановка докера

### Дополнение
`docker pull unkulunkulu/skycenter.aero` - слить образы  
`docker-compose rm -v` - удаление контейнеров  
`docker-machine regenerate-certs default` - проверка сертификата