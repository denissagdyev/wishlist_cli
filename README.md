# Social Wishlist

Мобильный клиент Social Wishlist, собранный на чистом React Native (CLI, TypeScript).  
Работает с тем же Supabase‑бэкендом и базой, что и веб‑версия.

Функциональность:

- авторизация через Supabase (email + пароль);
- экран "Мои вишлисты" (таблица `wishlists`);
- экран одного вишлиста:
  - список подарков (`items`) с названием, ссылкой, ценой, картинкой;
  - добавление, редактирование и удаление подарков владельцем;
  - резервы (`reservations`) и частичные вклады (`contributions`) с прогресс‑баром;
  - логика скрытия деталей резервов/вкладов от владельца;
- realtime‑обновления через Supabase `postgres_changes`;
- кнопка "Поделиться" с публичной веб‑ссылкой вида `/wishlist/<id>`;
- автоматическая светлая/тёмная тема по системным настройкам iOS + ручной переключатель.

Используемые пакеты:

- React Native CLI (TypeScript)
- React Navigation (`@react-navigation/native`, `@react-navigation/native-stack`)
- Supabase (`@supabase/supabase-js`)
- AsyncStorage (`@react-native-async-storage/async-storage`)
- `react-native-url-polyfill`, `react-native-get-random-values`

Клиент Supabase настроен в `src/lib/supabase.ts` (URL и anon key такие же, как в веб‑версии).


## Запуск

Перед запуском убедитесь, что среда React Native настроена по официальной инструкции:  
https://reactnative.dev/docs/environment-setup

### Установка зависимостей

```bash
npm install