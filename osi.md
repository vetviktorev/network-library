# Модель OSI

Условная функциональная модель, не точное соответствие TCP/IP.

## 7. Прикладной

Протоколы и сервисы, которые понимают приложения. Единица: Данные / сообщения.

[HTTP](notes/01.md), [HTTPS](notes/02.md), [WebSocket](notes/03.md), [WebRTC](notes/04.md), [SIP](notes/05.md), [RTSP](notes/06.md), [RTMP](notes/07.md), [BGP](notes/12.md), [DNS](notes/14.md), [DNS over HTTPS](notes/15.md), [DNSSEC](notes/16.md), [DHCP](notes/17.md), [NTP](notes/20.md), [RADIUS](notes/25.md), [Captive Portal](notes/26.md), [SMTP](notes/27.md), [POP3](notes/28.md), [IMAP](notes/29.md), [FTP](notes/30.md), [SMB](notes/31.md), [SSH](notes/32.md), [HTTP Proxy](notes/34.md), [Reverse Proxy](notes/36.md), [Modbus](notes/39.md)

## 6. Представления

Форматы, преобразование, кодирование и шифрование данных. Единица: Данные.

[TLS/SSL](notes/33.md)

## 5. Сеансовый

Управление логическими сеансами и диалогами. Единица: Данные.

[TLS/SSL](notes/33.md), [SOCKS5](notes/35.md)

## 4. Транспортный

Доставка между конечными процессами, порты и транспортные гарантии. Единица: Сегмент / датаграмма.

[QUIC](notes/08.md), [TCP](notes/09.md), [UDP](notes/10.md)

## 3. Сетевой

Адресация, маршрутизация и пересылка IP-пакетов. Единица: Пакет.

[IP](notes/11.md), [IPv6](notes/13.md), [ICMP](notes/18.md), [IGMP](notes/19.md), [WireGuard](notes/37.md), [IPsec](notes/38.md)

## 2. Канальный

Передача кадров на локальном участке и доступ к среде. Единица: Кадр.

[Ethernet](notes/21.md), [PPPoE](notes/22.md), [Wi-Fi](notes/23.md), [WPA3](notes/24.md)

## 1. Физический

Передача битов электрическими, оптическими или радиосигналами. Единица: Биты.



