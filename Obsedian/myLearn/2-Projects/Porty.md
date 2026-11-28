[[Сети для самых маленьких#^e3451a]]

 маршрутизатор cisco2811, коммутаторы cisco2960 и 2950.

| Имя устройства | Порт | Название | VLAN, Access | VLAN, Trunk |
| :--- | :--- | :--- | :--- | :--- |
| msk-arbat-gw1 | FE0/1 | UpLink |  |  |
|  | FE0/0 | msk-arbat-dsw1 |  | 2,3,101,102,103,104 |
| msk-arbat-dsw1 | FE0/24 | msk-arbat-gw1 |  | 2,3,101,102,103,104 |
|  | GE1/1 | msk-arbat-asw1 |  | 2,3 |
|  | GE1/2 | msk-arbat-asw3 |  | 2,101,102,103,104 |
|  | FE0/1 | msk-rubl-asw1 |  | 2,101,104 |
| msk-arbat-asw1 | GE1/1 | msk-arbat-dsw1 |  | 2,3 |
|  | GE1/2 | msk-arbat-asw2 |  | 2,3 |
|  | FE0/1 | Web-server | 3 |  |
|  | FE0/2 | File-server | 3 |  |
| msk-arbat-asw2 | GE1/1 | msk-arbat-asw1 |  | 2,3 |
|  | FE0/1 | Mail-Server | 3 |  |
| msk-arbat-asw3 | GE1/1 | msk-arbat-dsw1 |  | 2,101,102,103,104 |
|  | FE0/1-FE0/5 | PTO | 101 |  |
|  | FE0/6-FE0/10 | FEO | 102 |  |
|  | FE0/11-FE0/15 | Accounting | 103 |  |
|  | FE0/16-FE0/24 | Other | 104 |  |
| msk-rubl-asw1 | FE0/24 | msk-arbat-dsw1 | 1 | 2,101,104 |
|  | FE0/1-FE0/15 | PTO | 101 |  |
|  | FE0/20 | administrator | 104 |  |
