# AAQ VPN — Privacy Policy / Политика конфиденциальности

**AAQ VPN 1.1.0 · Chrome · AAQ VPN Helper for Windows x64**  
Publisher / Издатель: [lukapamz-debug](https://github.com/lukapamz-debug) · [hxxmanager@gmail.com](mailto:hxxmanager@gmail.com)

[English](#english) · [Русский](#русский)

## English

AAQ VPN is a free Chrome proxy client for your own HTTPS subscription. It requires a separate Windows helper. This version has no AAQ account, payments, advertising or developer analytics. It does not send subscription links or browsing history to a publisher-operated backend. Your chosen providers are separate services.

### What is processed, why and by whom

- **Import and refresh.** Chrome passes your subscription URL to the local helper via Native Messaging. The helper contacts the URL directly over HTTPS, not through the AAQ browser proxy. The provider receives the request path and query (which may include an access token), source IP, client identifier, Windows version, device type and `X-HWID` for device limits. This stable ID is derived locally from the Windows MachineGuid and subscription hostname. The raw MachineGuid is not sent. **Chrome startup triggers a refresh even if auto-connect is off.** Manual refresh sends the same data. If refresh fails, the saved list remains available.
- **Connection.** The local Mihomo engine uses the selected server's credentials to route Chrome proxy traffic. The server operator can see the source IP, destinations, timing, data volume and any unencrypted traffic. Websites receive requests from the proxy exit when routed through it. HTTPS content remains encrypted between Chrome and the destination under normal TLS operation. The extension does not record a browsing history or read page contents for analytics. The provider may keep its own logs. Choose a provider you trust.
- **Chrome permissions.** Broad site access and web request permissions allow the extension to handle authentication challenges on any site. It checks the proxy address and port and supplies temporary credentials only for the active local proxy, not website logins. It changes Chrome proxy settings and limits direct WebRTC UDP while connected. It does not cover other applications or guarantee that traffic stops if the helper disconnects. Chrome may resume direct connections.
- **Clipboard.** “Paste and add” reads clipboard text and immediately imports an HTTPS URL. “Show link” displays the stored link; “Copy” writes it to the clipboard. No background clipboard monitoring. Other apps, clipboard history or sync may retain copies.
- **Other network requests.** Manual latency tests request `https://www.gstatic.com/generate_204` through each tested server. Google receives ordinary request metadata including the exit IP. During installation, the helper installer downloads Mihomo from GitHub. GitHub and its download infrastructure receive the download IP and request metadata. These services and your providers have their own privacy and retention policies.

### Storage and deletion

Chrome stores language, theme, auto-connect, selected server index and hashed identifier, and startup warnings locally. Preferences remain until changed or extension data is removed. The helper stores the subscription URL, server list and credentials in `%LOCALAPPDATA%\AAQ-Helper\subscription.dat`, protected by Windows DPAPI for the current Windows user. Other programs running as that user may still access the data. Temporary connection files are access-restricted, not encrypted, and normally deleted at startup of the proxy or on shutdown. A crash may leave files behind.

**To erase saved access, choose Subscription → Delete subscription before uninstalling.** Replacing a subscription overwrites the active saved data. Removing Chrome's extension or the Windows helper alone does not delete the subscription file. If already uninstalled, close the helper and remove the file at the path above. Clear clipboard history separately. Local deletion does not cancel the provider's service or erase its records.

### Data use and requests

AAQ VPN uses and transfers data only to provide the client functions described above, not for sale, targeted advertising, credit or lending decisions. We limit the use and transfer of data received from Chrome APIs to these purposes under the Limited Use requirements of the [Chrome Web Store Developer Program Policies](https://developer.chrome.com/docs/webstore/program-policies/policies).

For access, correction or deletion requests, contact [hxxmanager@gmail.com](mailto:hxxmanager@gmail.com). If you email support, your address and message are processed via Gmail to handle the request. Do not send subscription links, passwords or keys. Contact your provider directly about its records. Changes to this policy will be posted here with an updated date.

## Русский

AAQ VPN — бесплатный прокси-клиент для Chrome, в который вы добавляете собственную HTTPS-подписку. Для работы нужен отдельный помощник Windows. В этой версии нет аккаунтов AAQ, оплаты, рекламы и аналитики разработчика. Клиент не отправляет ссылки подписок или историю посещений на сервер издателя. Выбранные вами провайдеры — самостоятельные сервисы.

### Какие данные обрабатываются, зачем и кем

- **Импорт и обновление.** Chrome передаёт ссылку локальному помощнику через Native Messaging. Помощник обращается к ней напрямую по HTTPS, не через браузерный прокси AAQ. Провайдер получает путь и параметры запроса (в них может быть ключ доступа), IP источника, идентификатор клиента, версию Windows, тип устройства и `X-HWID` для учёта устройств. Этот стабильный идентификатор вычисляется на компьютере из Windows MachineGuid и имени хоста подписки. Исходный MachineGuid не передаётся. **При запуске Chrome подписка обновляется даже при выключенном автоподключении.** При ручном обновлении передаются те же данные. При ошибке остаётся сохранённый список.
- **Подключение.** Локальная программа Mihomo использует данные доступа к выбранному серверу и направляет через него проксируемый трафик Chrome. Оператор сервера может видеть IP источника, адреса назначения, время, объём и незашифрованный трафик. При работе через прокси сайты получают запросы с выходного IP сервера. При штатной работе TLS содержимое HTTPS зашифровано между Chrome и сайтом. Расширение не ведёт историю посещений и не читает содержимое страниц для аналитики. Провайдер может вести свои журналы. Выбирайте провайдера, которому доверяете.
- **Разрешения Chrome.** Доступ ко всем сайтам и событиям сетевых запросов нужен для обработки запросов авторизации прокси на любом сайте. Расширение сверяет адрес и порт и передаёт временные данные только активному локальному прокси, а не формам входа на сайтах. Во время подключения оно меняет настройки прокси Chrome и ограничивает прямой UDP-трафик WebRTC. Другие приложения не обслуживаются. Если помощник отключится, Chrome может возобновить прямые соединения.
- **Буфер обмена.** «Вставить и добавить» читает текст из буфера и сразу импортирует HTTPS-ссылку. «Показать ссылку» выводит сохранённую ссылку на экран, «Скопировать» записывает её в буфер. Фонового чтения буфера нет. Копии могут сохраняться в других приложениях, истории или синхронизации буфера.
- **Другие обращения.** По вашей команде проверка задержки отправляет запрос на `https://www.gstatic.com/generate_204` через каждый проверяемый сервер. Google получает обычные данные запроса, включая выходной IP. При установке помощника установщик скачивает Mihomo с GitHub. GitHub и его инфраструктура загрузки получают IP и данные запроса. У этих сервисов и провайдеров свои правила обработки и сроки хранения данных.

### Хранение и удаление

Chrome локально хранит язык, тему, автовключение, номер и хеш идентификатора выбранного сервера, предупреждения запуска. Настройки остаются до изменения или удаления данных расширения. Помощник сохраняет ссылку, список серверов и данные доступа в `%LOCALAPPDATA%\AAQ-Helper\subscription.dat`. Файл защищён Windows DPAPI для текущего пользователя. Программы под той же учётной записью могут получить доступ к данным. Доступ к временным файлам подключения ограничен, но они не зашифрованы. Обычно они удаляются при запуске прокси или завершении работы, но могут остаться после сбоя.

**Чтобы стереть сохранённый доступ, перед удалением программ выберите «Подписка» → «Удалить подписку».** При замене подписки сохранённые данные перезаписываются. Удаление расширения или помощника само по себе не удаляет файл подписки. Если программы уже удалены, закройте помощник и удалите файл по указанному пути. Историю буфера обмена очистите отдельно. Локальное удаление не отменяет услугу у провайдера и не удаляет его записи.

### Использование данных и обращения

AAQ VPN использует и передаёт данные только для описанных функций клиента, не продаёт их и не использует для таргетированной рекламы, оценки кредитоспособности или кредитования. Мы ограничиваем использование и передачу данных из API Chrome этими целями согласно требованиям Limited Use из [правил Chrome Web Store для разработчиков](https://developer.chrome.com/docs/webstore/program-policies/policies).

По вопросам доступа, исправления или удаления данных пишите на [hxxmanager@gmail.com](mailto:hxxmanager@gmail.com). При обращении в поддержку адрес и текст письма обрабатываются через Gmail для ответа на запрос. Не отправляйте ссылки подписок, пароли или ключи. По поводу данных провайдера обращайтесь к нему напрямую. Изменения этой политики будут опубликованы на этой странице с новой датой.
