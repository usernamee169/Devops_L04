# Devops_L04

П04. Деплой веб-сервера с помощью Ansible
Сделать ansible-плейбук,
который установит на целевую машину nginx и скопирует туда индексный файл
0. Отключить скрипт weather.sh из прошлой работы (crontab-e)
1. Сделать вторую виртуалку
1. Склонировать первую вм с опцией «сгенерировать новые мак-адреса»
2. Создать в virtual box– инструменты– Сеть NAT
3. Обе вм переключить в новую Сеть NAT с адресацией 10.0.2.0/24
4. (При необходимости) задать статические IP адреса на обоих вм
5. (При необходимости) Организовать проброс портов 22 на обе вм и 80 на вторую вм
2. Создать и скопировать с первой на вторую вм SSH ключ (в пользователя runner)
3. На второй вм создать юзера runner с правами sudo без пароля
4. На первой вм
1. установить ансибл
2. Написать плейбук– install nginx
3. Создать файл inventory с адресом второй вм
4. Положить шаблон index.html
5. Выполнить плейбук


# Клонирование вм с рандомизацией MAC-адресов
<img width="997" height="645" alt="Снимок" src="https://github.com/user-attachments/assets/4b27bab8-3bdc-4d88-9c26-1ae5bef1426f" />

# Настройка общей сети и проброс портов
<img width="930" height="990" alt="Снимок1" src="https://github.com/user-attachments/assets/220a9692-e72f-44d8-8c4b-046b648c3203" />
<img width="783" height="499" alt="Снимок2" src="https://github.com/user-attachments/assets/c97a3682-6cad-4a65-ab82-62981ef58a91" />
<img width="781" height="496" alt="Снимок3" src="https://github.com/user-attachments/assets/91c11dac-5be9-4115-8dfd-73b8b97ef26e" />


Настройка сети внутри вм– переключение с DHCP на статику (optional)
Можно поправить уже существующий файл yaml в этом каталоге
<img width="799" height="662" alt="Снимок4" src="https://github.com/user-attachments/assets/2c466b41-4a73-4466-b289-91269c6aa579" />
<img width="821" height="837" alt="Снимок5" src="https://github.com/user-attachments/assets/4b0eb1fe-1e04-45a4-8cf5-3125b961ccb6" />
<img width="863" height="856" alt="Снимок8" src="https://github.com/user-attachments/assets/bb920bf8-84ec-45f9-b98b-8eed5204ee5a" />


Проверка применения настроек
<img width="815" height="349" alt="Снимок6" src="https://github.com/user-attachments/assets/7645b21f-28e9-48a8-989f-0037bd6ca78e" />

На второй вм создаем пользователя runner
С первой вм копируем пользователя на вторую вм
В целевого пользователя
<img width="821" height="399" alt="Снимок9" src="https://github.com/user-attachments/assets/9301ddcb-d491-4c90-b140-a4006c7e896e" />

Если ключа нет, то его надо создать
<img width="603" height="440" alt="Снимок7" src="https://github.com/user-attachments/assets/d4d83f29-b96d-42a7-97d4-48faa8541d9d" />

# Заготовки под плейбук и инвентарь
<img width="572" height="195" alt="Снимок10" src="https://github.com/user-attachments/assets/f5cff7aa-860d-4064-99bd-e09ff896cca0" />

<img width="518" height="142" alt="Снимок11" src="https://github.com/user-attachments/assets/b2572efe-ce07-4e52-adcc-0a9011afd09a" />

<img width="545" height="344" alt="Снимок14" src="https://github.com/user-attachments/assets/0d9ba564-cf85-41a2-bbe3-e53da9c6693b" />

<img width="830" height="452" alt="Снимок13" src="https://github.com/user-attachments/assets/45192ba4-c998-4643-b10b-e807ebb4abe5" />

# Тестовый прогон плейбука
<img width="836" height="330" alt="Снимок15" src="https://github.com/user-attachments/assets/e17aba73-ef9c-45b4-9502-13906cc8a1e8" />

Боевой прогон плейбука
<img width="802" height="307" alt="Снимок16" src="https://github.com/user-attachments/assets/080743b3-7f93-4967-beba-c1b508a1396c" />


Заготовка индексного файла на первой вм
<img width="554" height="189" alt="Снимок18" src="https://github.com/user-attachments/assets/7586daa7-10a2-498f-a4a4-73e1cabe1fa7" />

Дописываем
плейбук
<img width="804" height="595" alt="Снимок17" src="https://github.com/user-attachments/assets/65fd76fc-c828-40a4-9b51-f85374747748" />

<img width="813" height="399" alt="Снимок19" src="https://github.com/user-attachments/assets/8c840753-4415-42be-aeef-a8f1c21a41ef" />

Проверка: с первой машины обращаемся к новому веб серверу на второй машине
<img width="566" height="150" alt="Снимок20" src="https://github.com/user-attachments/assets/ec8e6906-30ed-47c2-82b7-63f5a8f14c90" />
<img width="587" height="220" alt="Снимок21" src="https://github.com/user-attachments/assets/e4e06027-a42b-4feb-8bfd-2668596019a7" />
