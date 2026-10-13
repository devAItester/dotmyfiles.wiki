<html><body>
<!--StartFragment--><html><head></head><body><div><div></div><div><div><h2><span>1. </span><span>Почему </span><code><span>archive</span></code> <span>не </span><span>отображается </span><span>в </span><span>дереве </span><span>GitHub</span></h2><p><span>Ссылка</span></p><p><code><span>https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip</span></code></p><p><span>ведёт </span><span>не </span><span>на </span><span>папку </span><span>репозитория, </span><span>а </span><span>на </span><span><span>автоматически </span><span>формируемый </span><span>ZIP-архив </span><span>ветки </span><code><span>main</span></code></span><span>.</span></p><ul><li><div><div><p><code><span>archive/</span></code> <span>— </span><span>специальный </span><span>маршрут </span><span>GitHub </span><span>для </span><span>скачивания </span><span>архива.</span></p></div></div></li><li><div><div><p><code><span>refs/heads/main</span></code> <span>— </span><span>ссылка </span><span>на </span><span>ветку </span><code><span>main</span></code><span>.</span></p></div></div></li><li><div><div><p><code><span>main.zip</span></code> <span>— </span><span>архивное </span><span>представление </span><span>содержимого </span><span>этой </span><span>ветки.</span></p></div></div></li></ul><p><span>Поэтому </span><span>папки </span><code><span>archive</span></code> <span>нет </span><span>в </span><span>дереве </span><span>репозитория: </span><span>GitHub </span><span>формирует </span><span>архив </span><span>при </span><span>запросе, </span><span>а </span><span>не </span><span>хранит </span><span>его </span><span>как </span><span>каталог </span><span>в </span><span>Git.</span></p><p><span>Это </span><span>штатный </span><span>способ </span><span>скачивания </span><span>репозитория. </span><span>Если </span><span>нужен </span><span>архив </span><span>с </span><span>определённой </span><span>версией, </span><span>вместо </span><span>ветки </span><span>можно </span><span>использовать </span><span>тег </span><span>или </span><span>конкретный </span><span>commit.</span></p><p><span>Официальная </span><span>документация: </span><span><span><a href="https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives"><span><span>GitHub </span><span>Docs </span><span>— </span><span>Downloading </span><span>source </span><span>code </span><span>archives</span></span><span></span></a></span></span><span>.</span></p><h2><span>2. </span><span>Варианты </span><span>ссылки </span><span>на </span><code><span>apps/obsidian/obsidian.js</span></code></h2><p><span>Исходный </span><span>файл: </span><span><span><a href="https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js"><span><code><span>apps/obsidian/obsidian.js</span></code></span><span></span></a></span></span><span>.</span></p><p><span>В </span><span>Markdown </span><span>можно </span><span>оформить </span><span>ссылку </span><span>по-разному </span><span>— </span><span>выбор </span><span>зависит </span><span>от </span><span>того, </span><span>нужно </span><span>ли </span><span>открыть </span><span>код, </span><span>получить </span><span>его </span><span>напрямую </span><span>или </span><span>скачать </span><span>весь </span><span>проект.</span></p><div>
Вариант | Markdown | Результат
-- | -- | --
Просмотр кода | [Source](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js) | Страница GitHub с подсветкой синтаксиса
Raw | [Raw](https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js) | Чистый текст файла
Raw через URL GitHub | [Raw](https://github.com/devAItester/dotmyfiles/raw/refs/heads/main/apps/obsidian/obsidian.js) | Прямой доступ к содержимому файла
Скачать ZIP проекта | [Download ZIP](https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip) | Архив всего репозитория

</div><p><span>Raw-ссылка </span><span>удобна </span><span>для </span><span>чтения </span><span>файла </span><span>сторонней </span><span>программой. </span><span>Ссылка </span><code><span>blob</span></code> <span>— </span><span>для </span><span>просмотра </span><span>и </span><span>изучения </span><span>кода </span><span>человеком. </span><span>GitHub </span><span>описывает </span><span>различие </span><span>между </span><span>ссылкой </span><span>на </span><span>файл </span><span>и </span><span>постоянной </span><span>ссылкой </span><span>на </span><span>конкретный </span><span>commit </span><span>в </span><span>документации </span><span>о </span><span><span><a href="https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files"><span><span>permanent </span><span>links</span></span><span></span></a></span></span><span>. </span><span><span><span></span></span></span></p><div><div><div><img src="https://www.google.com/s2/favicons?domain=https://docs.github.com&amp;sz=32"></div></div><div><div><span><span>GitHub </span><span>Docs</span></span></div><div><span><span>+1</span></span></div></div></div><p></p><h2><span>3. </span><span>Можно </span><span>ли </span><span>сделать </span><span>кнопку, </span><span>как </span><span>у </span><span>GitHub?</span></h2><p><span><span>Да, </span><span>можно </span><span>имитировать </span><span>кнопку, </span><span>но </span><span>нельзя </span><span>встроить </span><span>в </span><span>README </span><span>настоящую </span><span>кнопку </span><span>интерфейса </span><span>GitHub.</span></span> <span>GitHub </span><span>Markdown </span><span>не </span><span>предоставляет </span><span>отдельного </span><span>синтаксиса </span><span>для </span><span>таких </span><span>кнопок.</span></p><h3><span>Вариант </span><span>A </span><span>— </span><span>HTML-ссылка</span></h3><p><span>Выглядит </span><span>как </span><span>обычная </span><span>ссылка, </span><span>но </span><span>позволяет </span><span>использовать </span><span>HTML-разметку:</span></p><div><div><pre dir="ltr"><code>&lt;a href="https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js"&gt;
  View source
&lt;/a&gt;

&lt;a href="https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js"&gt;
  Raw
&lt;/a&gt;</code></pre></div></div><h3><span>Вариант </span><span>B </span><span>— </span><span>бейдж-ссылка, </span><span>похожая </span><span>на </span><span>кнопку</span></h3><div><div><div><p><span>View </span><span>source</span></p></div><p><span>Открывает </span><span>код </span><span>на </span><span>GitHub</span></p></div><div><div><p><span>Raw </span><span>file</span></p></div><p><span>Открывает </span><span>исходный </span><span>файл</span></p></div><div><div><p><span>Download </span><span>ZIP</span></p></div><p><span>Скачивает </span><span>архив </span><span>проекта</span></p></div></div><p><span>Это </span><span>иллюстрация </span><span>внешнего </span><span>вида. </span><span>Реальные </span><span>бейджи </span><span>в </span><span>README </span><span>можно </span><span>сделать </span><span>через </span><span>SVG-сервис, </span><span>например </span><span>Shields.io:</span></p><div><div><pre dir="ltr"><code>[![View source](https://img.shields.io/badge/View-source-blue?logo=github)](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js)

[![Raw file](https://img.shields.io/badge/Raw-file-green)](https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js)

[![Download ZIP](https://img.shields.io/badge/Download-ZIP-purple?logo=github)](https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip)</code></pre></div></div><h3><span>Вариант </span><span>C </span><span>— </span><span>штатная </span><span>кнопка </span><span>Raw </span><span>на </span><span>странице </span><span>файла</span></h3><p><span>Чтобы </span><span>получить </span><span>именно </span><span>интерфейсную </span><span>кнопку </span><span>GitHub:</span></p><ol><li><div><div><p><span>Открой </span><span><span><a href="https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js"><span><span>файл </span><code><span>obsidian.js</span></code></span><span></span></a></span></span><span>.</span></p></div></div></li><li><div><div><p><span>Нажми </span><span><span>Raw</span></span> <span>в </span><span>интерфейсе </span><span>GitHub.</span></p></div></div></li></ol><p><span>Это </span><span>штатный </span><span>элемент </span><span>GitHub. </span><span>Вставить </span><span>его </span><span>в </span><span>README </span><span>как </span><span>настоящий </span><span>элемент </span><span>интерфейса </span><span>нельзя, </span><span>но </span><span>можно </span><span>сделать </span><span>ссылку </span><span>на </span><span>тот </span><span>же </span><span>Raw-адрес.</span></p><p><span><span>Для </span><code><span>dotmyfiles</span></code> <span>я </span><span>бы </span><span>оставил </span><span>обычную </span><span>ссылку </span><code><span>Download </span><span>ZIP</span></code> <span>для </span><span>всего </span><span>проекта </span><span>и </span><span>ссылки </span><code><span>Source</span></code> <span>/ </span><code><span>Raw</span></code> <span>для </span><span>отдельных </span><span>файлов.</span></span> <span>Бейджи </span><span>оправданы, </span><span>если </span><span>нужен </span><span>более </span><span>заметный </span><span>блок </span><span>действий </span><span>на </span><span>главной </span><span>странице; </span><span>иначе </span><span>они </span><span>добавляют </span><span>визуальный </span><span>шум.</span></p></div></div></div></body></html><!--EndFragment-->
</body>
</html>## 1. Почему `archive` не отображается в дереве GitHub

Ссылка

`https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip`

ведёт не на папку репозитория, а на автоматически формируемый ZIP-архив ветки `main`.

- `archive/` — специальный маршрут GitHub для скачивания архива.
- `refs/heads/main` — ссылка на ветку `main`.
- `main.zip` — архивное представление содержимого этой ветки.

Поэтому папки `archive` нет в дереве репозитория: GitHub формирует архив при запросе, а не хранит его как каталог в Git.

Это штатный способ скачивания репозитория. Если нужен архив с определённой версией, вместо ветки можно использовать тег или конкретный commit.

Официальная документация: [[GitHub Docs — Downloading source code archives](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives).

## 2. Варианты ссылки на `[apps/obsidian/obsidian.js](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js)`

Исходный файл: [`apps/obsidian/obsidian.js`](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js).

В Markdown можно оформить ссылку по-разному — выбор зависит от того, нужно ли открыть код, получить его напрямую или скачать весь проект.

| Вариант              | Markdown                                                                                         | Результат                               |
| -------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------- |
| Просмотр кода        | `[Source](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js)`        | Страница GitHub с подсветкой синтаксиса |
| Raw                  | `[Raw](https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js)` | Чистый текст файла                      |
| Raw через URL GitHub | `[Raw](https://github.com/devAItester/dotmyfiles/raw/refs/heads/main/apps/obsidian/obsidian.js)` | Прямой доступ к содержимому файла       |
| Скачать ZIP проекта  | `[Download ZIP](https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip)`          | Архив всего репозитория                 |

Raw-ссылка удобна для чтения файла сторонней программой. Ссылка `blob` — для просмотра и изучения кода человеком. GitHub описывает различие между ссылкой на файл и постоянной ссылкой на конкретный commit в документации о [[permanent links](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.github.com\&sz=32)

GitHub Docs

+1



## 3. Можно ли сделать кнопку, как у GitHub?

Да, можно имитировать кнопку, но нельзя встроить в README настоящую кнопку интерфейса GitHub. GitHub Markdown не предоставляет отдельного синтаксиса для таких кнопок.

### Вариант A — HTML-ссылка

Выглядит как обычная ссылка, но позволяет использовать HTML-разметку:

```
<a href="https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js">
  View source
</a>

<a href="https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js">
  Raw
</a>
```

### Вариант B — бейдж-ссылка, похожая на кнопку

View source

Открывает код на GitHub

Raw file

Открывает исходный файл

Download ZIP

Скачивает архив проекта

Это иллюстрация внешнего вида. Реальные бейджи в README можно сделать через SVG-сервис, например Shields.io:

```
[![View source](https://img.shields.io/badge/View-source-blue?logo=github)](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js)

[![Raw file](https://img.shields.io/badge/Raw-file-green)](https://raw.githubusercontent.com/devAItester/dotmyfiles/main/apps/obsidian/obsidian.js)

[![Download ZIP](https://img.shields.io/badge/Download-ZIP-purple?logo=github)](https://github.com/devAItester/dotmyfiles/archive/refs/heads/main.zip)
```

### Вариант C — штатная кнопка Raw на странице файла

Чтобы получить именно интерфейсную кнопку GitHub:

1. Открой [файл ](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js)[`obsidian.js`](https://github.com/devAItester/dotmyfiles/blob/main/apps/obsidian/obsidian.js).
2. Нажми Raw в интерфейсе GitHub.

Это штатный элемент GitHub. Вставить его в README как настоящий элемент интерфейса нельзя, но можно сделать ссылку на тот же Raw-адрес.

Для `dotmyfiles` я бы оставил обычную ссылку `Download ZIP` для всего проекта и ссылки `Source` / `Raw` для отдельных файлов. Бейджи оправданы, если нужен более заметный блок действий на главной странице; иначе они добавляют визуальный шум.