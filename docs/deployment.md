# Docker, CI и подключение ritmod.ru

## Текущий публичный статус

Проверка 15.10.2026: 14 содержательных страниц доступны на `https://ritmod.ru/`,
HTTP и `https://www.ritmod.ru/` переходят на основной HTTPS origin. `noindex,nofollow`
сохранён. [Результат и пределы проверки](../../module-market-intelligence/internet-promotion/spec/public-web-contract.md#проверка-публичного-сайта-15-октября-2026).
Это подтверждает публичную доступность, но не определяет CI run, SHA образа, состояние
secrets/runner или прежних cloud routes. Ниже сохранены порядок запуска и датированные
локальные проверки подготовки; их фразы о неподтверждённом rollout относятся к тому срезу.


Статус на 9 октября 2026 года: конфигурация подготовлена локально. Публикация образа,
запуск GitHub Actions и production deployment этой задачей не выполнялись.
Владелец сборки и доставки сайта — этот документ; TLS и ingress принадлежат
[`module-cloud`](../../module-cloud/docs/project/architecture/deployment-topology.md).

## Контракт доставки

- [`Dockerfile`](../Dockerfile): Node 24 + Yarn 1.22.22, frozen lockfile, `yarn build`,
  затем только `dist/` и [`nginx.conf`](../nginx.conf) в Nginx на порту `3000`.
- [`docker-compose.yml`](../docker-compose.yml): прежний запуск `module_website`, image
  `ghcr.io/mitya-borodin/module-website:${GITHUB_SHA}`, внешняя сеть `module_cloud_network`.
  Порты host не публикуются; общим `80/443` владеет ingress облака.
- Astro формирует canonical для `https://ritmod.ru`. `www` перенаправляет на корневой домен.
  Существующие `noindex,nofollow` сохранены; Nginx также отдаёт `X-Robots-Tag`.
  Переименование текстов Module и открытие индексации — отдельная задача.
- Раздача статическая: существующие страницы и файлы доступны, неизвестные URL дают `404`
  с Astro `404.html`. SPA fallback и backend/API proxy отсутствуют.
- Относительные directory redirects сохраняют внешний HTTPS, путь и query string.

## GitHub Actions

[`main.yml`](../.github/workflows/main.yml) выполняет проверку, Docker build и публикацию в GHCR. Используется self-hosted runner с Node,
Docker/Buildx, shell и curl; pull request из чужого fork на нём не выполняется.

1. Push в `master` и PR в `master`: frozen install, `yarn build`.
2. Сборка `linux/amd64` соответствует проверенной архитектуре сервера. Образ загружается
   в локальный Docker runner и проходит [`test-container.sh`](../scripts/test-container.sh).
3. Только push в `master`: публикация проверенного SHA-tag и `latest`.
4. Отдельный release управляет только сайтом Ritmod.

После успешной сборки push в `master` автоматически запрашивает выпуск по SHA-256.
При сбое запуска или проверки готовности автоматически возвращается прежний контейнер.
Для исправления уже выпущенной версии отправьте `git revert` в `master`.
В окружении personal нужны PERSONAL_HOST, PERSONAL_KNOWN_HOSTS и отдельный
PERSONAL_DEPLOY_KEY. На хосте ключ привязан к одному сервису. Общую процедуру
устанавливает keenetic-tools (OPS-087).

## Первый запуск

Подготовить сеть personal-ritmod и общий Caddy через процедуру Personal.
Контейнер ritmod-website, сетевой псевдоним module_website, порт 3000. До смены DNS проверить сертификат обоих
имён, корень сайта, /software/, /ru/docs/, вложенную страницу и статический ресурс.
Неизвестный URL и /api/health/alive должны дать 404, www — 301. Проверить работу
остальных сайтов. Продление TLS и переключение DNS описаны в keenetic-tools,
в infrastructure/personal/README.md. Старый Compose не используется для этого выпуска.

## Локальные проверки

```sh
yarn build
docker build --platform linux/amd64 -t module-website:check .
sh scripts/test-container.sh module-website:check
GITHUB_SHA=check docker compose config --quiet
```

Smoke проверяет страницы, вложенный маршрут, asset MIME, directory redirect с query,
canonical, noindex, реальные 404, отсутствие API и `nginx -t`.
Результаты 09.10.2026:

- `yarn build`: 22 проверенных файла, 0 errors/warnings; 14 страниц, 22 HTML в search index.
- Docker image `linux/amd64` собран; контейнерный HTTP smoke и `nginx -t` прошли.
- `actionlint` проверил workflow без замечаний; обе Compose-модели валидны.
  Website без `GITHUB_SHA` ожидаемо отклоняется. Cloud проверялся с пустым временным env,
  без чтения действующего `.env`.
- Полный ingress проверен в изолированной Docker-сети с временным сертификатом для трёх
  имён и заглушками cloud upstream. Cloud `/`, `/api` и `/graphql` отвечают; website
  стартует после ingress, отдаёт static/404/redirect и восстанавливается после замены IP
  без reload ingress. Временные контейнеры/сеть удалены.
- Image cloud ingress собран. `le.sh` с подменёнными openssl/certbot/cp проверен для
  расширения SAN, уже подходящего сертификата и ошибки выпуска; запись сертификата
  при ошибке не происходит. Настоящий ACME-запрос не выполнялся.
- Первая HTTP-проверка обнаружила отсутствие canonical в коммерческом layout;
  добавлена ссылка из `Astro.site`, повторные build и HTTP checks прошли.
- Изменены build/config/metadata boundaries; cloud backend/API и пользовательские
  визуальные изменения сохранены. Проверка UI не требовалась: визуальный код не менялся.
- GitHub CI ещё не запускался; наличие secrets/runner и успешный live rollout не подтверждены.

Локальные integration проверки подтверждают конфиги и HTTP-поведение тестовых контейнеров;
они не подтверждают публичный DNS, production TLS или доступность сайта на реальном домене.

При подготовке 09.10.2026 проверены исходники webapp Dockerfile/nginx/workflow и cloud
Compose/ingress; read-only SSH подтвердил `x86_64`, Compose `v5.1.1`, существующие
cloud/webapp containers и сеть. Secrets и конфигурация работающего сервера не читались.
Семантика сверена с [Compose networking](https://docs.docker.com/compose/how-tos/networking/),
[`compose up --wait`](https://docs.docker.com/reference/cli/docker/compose/up/),
[`proxy_pass` с переменной](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)
и [Certbot domains](https://eff-certbot.readthedocs.io/en/stable/using.html#changing-a-certificate-s-domains).
