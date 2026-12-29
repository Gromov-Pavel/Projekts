# Политика конфиденциальности «IPSC тренировОчка»

Редакция от 29 декабря 2026 года для версии 0.25.0, Zepp 0.12.0 и Garmin 0.3.0.

Разработчик: Павел Громов. Контакт по вопросам приложения и данных: pavgromov@gmail.com.

## Какие данные используются

Приложение обрабатывает введённые пользователем имена стрелков, упражнения, результаты, комментарии, выбранные видео и связанные с ними отметки выстрелов. Эти сведения нужны для журнала, расчёта тренировочных результатов, графиков и видеоразбора и хранятся локально. Для видео могут создаваться локальные копии, превью и экспортированные файлы. В приложении нет собственного облачного аккаунта, рекламного профиля или сервера сбора тренировок.

При включении телефонного таймера приложение с разрешения пользователя получает звук микрофона и вычисляет отметки звуковых событий. Поток обрабатывается в памяти, отдельная аудиозапись этого режима не сохраняется. Анализ выбранного видео использует его аудиодорожку локально. Отметки могут содержать ошибки и доступны для проверки пользователем.

Bluetooth используется для поиска и подключения выбранных таймеров и часов. Имена, адреса и служебные данные устройства нужны для соединения, управления, получения результатов и переподключения. На старых версиях Android поиск Bluetooth может требовать системного разрешения местоположения; приложение не использует его для построения истории перемещений.

Приложения часов Zepp и Garmin сохраняют локальные настройки, выбранное устройство, служебные сведения о паре и последние 30 проходов с временами выстрелов. При добавлении нового прохода сверх этого количества самый старый исчезает из списка. На Zepp неотправленные записи прямого режима могут храниться отдельно до подтверждения приёма приложением Android. При подключении они передаются в локальный архив часов на телефоне. Этот архив не входит в JSON журнала. В режиме телефона полный список времён передаётся на часы через выбранный мост, в прямом режиме собирается на часах. При работе через телефон Zepp Side Service передаёт состояние и команды локальному серверу Android внутри телефона. Связь подтверждается пользователем, служебные ключи сохраняются локально. Видео через этот мост не передаются. В прямом режиме часы работают с выбранным Bluetooth-таймером без переноса истории в телефон.

При выборе Garmin официальный Connect IQ SDK обменивается командами и состоянием с выбранными часами через Garmin Connect. В приложение передаются сведения об устройстве и доставке сообщений, необходимые для связи. Платформа Garmin обрабатывает свои учётные и технические данные по собственной политике. Видео и исходный звук через Garmin не передаются.

## Разрешения и фоновые функции

В Zepp 0.10.0 сведения об устройстве читаются для получения ширины и высоты экрана и адаптации интерфейса к круглым и прямоугольным дисплеям. Эти размеры не используются для идентификации владельца или определения местоположения и не передаются на сервер разработчика.

Микрофон нужен только для соответствующих функций таймера. Bluetooth — для внешних устройств. Доступ к выбранным файлам — для импорта и видеоразбора. Уведомления и фоновые службы — для индикации и продолжения активной тренировки при сворачивании или блокировке. Начатую запись можно завершить штатной кнопкой; принудительная остановка процесса прекращает её. Отказ от разрешений ограничивает соответствующую функцию, ручной ввод результатов не требует микрофона или внешнего таймера.

## Передача данных

Экспериментальный профиль выстрела сравнивает спектр и затухание событий выбранного видео локально. Отсеянные отметки можно восстановить вручную.

Приложение не отправляет результаты, пользовательские видео или звук микрофона на сервер разработчика для обучения либо аналитики. Пользователь сам выбирает экспорт и получателя через системное меню отправки. Получившие файл приложения и сервисы обрабатывают его по своим правилам. До отправки убедитесь, что вправе передавать сведения об участниках и изображения людей.

Магазины приложений, Android и платформа Zepp могут обрабатывать свои учётные, диагностические и технические данные по собственным политикам. Это не облачное хранение тренировок, организованное разработчиком. Обращение по email передаёт разработчику адрес отправителя и содержимое письма; не прикладывайте пароли, ключи соединения и чужие личные данные. Письмо используется для ответа и устранения описанной проблемы; запросить удаление переписки можно по тому же адресу.

## Хранение и удаление

Приложение хранит на устройстве до пяти предыдущих версий журнала и до 30 удалённых проходов в корзине. В экспортируемый JSON корзина не включается. Видео и отдельный архив часов в эти копии не входят. Для переноса на другое устройство экспортируйте журнал отдельно.

По вашему запросу приложение создаёт файл MP4 в локальном хранилище и может продолжать экспорт в фоне. При разрешённых уведомлениях телефон сообщает о завершении. Удалить экспортированный файл можно в разделе «Видео» → «Готовые MP4».

Для отчёта об ошибке в памяти хранятся категории последних 20 ошибок текущего сеанса. При просмотре отчёта добавляются версия и номер сборки приложения, модель устройства и версия ОС. Имена, результаты, адреса Bluetooth, содержимое видео и пути к файлам не включаются. Автоматической отправки нет. Перед отправкой вы можете посмотреть текст и выбрать получателя.

Локальные результаты и копии файлов хранятся до удаления данных или замены старых копий новыми. Удаление строки не следует считать гарантированным уничтожением всех прежних локальных копий. Для полного удаления приватных данных Android-приложения можно очистить его хранилище системными средствами; предварительно экспортируйте нужные результаты. Отдельно удалите ранее экспортированные или переданные файлы из мест назначения. Настройки часов/Zepp удаляются средствами соответствующей платформы.

Приложение отключает системное облачное резервирование своих данных в Android. Это не исключает существования пользовательских копий, системных особенностей производителя или ранее переданных экспортов.

## Изменения и связь

При изменении обработки данных политика обновляется вместе с соответствующим выпуском. Вопросы, запросы об обработке данных и сообщения о проблемах: pavgromov@gmail.com.

## English summary for IPSC Training

Developer: Pavel Gromov. Contact: pavgromov@gmail.com.

The app stores shooter names, exercises, results, comments, selected videos and shot markers locally. Microphone audio is processed locally for shot detection; this mode does not save a separate audio recording. Video audio is analyzed on the device. Video previews and exports may be created locally. The developer does not operate a training-data collection server or use advertising or developer analytics SDKs.

Bluetooth connects the selected timer or watch. Device names, addresses and pairing data are used for connection and reconnection. Zepp Side Service exchanges commands and state with the phone app through a local loopback connection. The official Garmin Connect IQ SDK communicates with selected Garmin watches through Garmin Connect. User videos and microphone audio are not transmitted through these watch links. Zepp and Garmin handle their own account and platform data under their respective policies. Screen dimensions are read to adapt the watch layout.

Zepp and Garmin watch apps store the latest 30 runs and their shot times locally. Adding a run beyond this limit removes the oldest from the list. Zepp may keep unsent direct-mode records separately until the paired Android app acknowledges receipt. They transfer to a local watch archive on the phone, excluded from journal JSON backups. Phone mode transfers the full shot-time list through the selected watch link. Direct mode records it on the watch. The experimental video shot profile compares audio features locally and allows manual restoration of excluded markers.

Exports are shared only at the user's request using the system share menu. Local settings and files remain until removed using app or system controls. The app may retain local journal recovery copies. Clearing app storage removes its private data; separately exported files must be removed from their destinations. Watch and companion-app data can be removed using the corresponding platform controls.

For questions or data requests contact pavgromov@gmail.com. Email sends the sender address and message to the developer for support. Do not include passwords or pairing secrets.

Up to five journal snapshots and 30 deleted runs are retained on the device. Video exports can continue in the background and are stored separately. Diagnostic reports show the app version, build, device model, OS version and up to 20 error categories from the current session. You can review and share the text manually. Nothing is sent automatically.
