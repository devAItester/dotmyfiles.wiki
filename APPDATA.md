Нажмите `Win + R` и вставьте: <kbd>%APPDATA%\Zed\settings.json</kbd>

| Приложение | Windows | macOS |
|---|---|---|
| Zed | `%APPDATA%\Zed\settings.json` | `~/.config/zed/settings.json` |
| Micro | `%APPDATA%\micro\settings.json` | `~/.config/micro/settings.json` |
| VS Code | `%APPDATA%\Code\User\settings.json` | `~/Library/Application Support/Code/User/settings.json` |

<html><body>
<!--StartFragment--><html><head></head><body><div><div></div><div><div><p><span>Через </span><span>браузер </span><span>нельзя </span><span>напрямую </span><span>открыть </span><span>локальный </span><span>путь </span><span>вида </span><code><span>~/.config/...</span></code> <span>или </span><code><span>C:\Users\...\...</span></code><span>: </span><span>браузер </span><span>показывает </span><span>публичные </span><span>веб-страницы, </span><span>а </span><span>не </span><span>содержимое </span><span>файловой </span><span>системы </span><span>компьютера.</span></p><p><span>При </span><span>этом </span><span>надо </span><span>различать </span><span>два </span><span>случая:</span></p><ul><li><div><div><p><span>публичный </span><span>конфиг </span><span>разработчика </span><span>доступен </span><span>по </span><span>URL;</span></p></div></div></li><li><div><div><p><span>локальный </span><span>конфиг </span><span>пользователя </span><span>существует </span><span>только </span><span>на </span><span>его </span><span>компьютере </span><span>и </span><span>через </span><span>обычный </span><span>браузер </span><span>недоступен.</span></p></div></div></li></ul><p><span>Для </span><span>проверки </span><span>локальных </span><span>изменений </span><span>нужны </span><span>именно </span><span>файлы </span><span>на </span><span>Windows </span><span>и </span><span>macOS. </span><span><span>Ни </span><span>один </span><span>из </span><span>этих </span><span>локальных </span><span>путей </span><span>нельзя </span><span>открыть </span><span>как </span><span>публичный </span><span>URL </span><span>в </span><span>браузере.</span></span> <span>Их </span><span>можно </span><span>просмотреть </span><span>локально, </span><span>например </span><span>через </span><span>адрес </span><code><span>file://</span></code><span>, </span><span>но </span><span>это </span><span>не </span><span>делает </span><span>их </span><span>доступными </span><span>извне.</span></p><div>
Приложение | Windows | macOS
-- | -- | --
Zed | %APPDATA%\Zed\settings.json GitHub | ~/.config/zed/settings.json GitHub
Micro | %APPDATA%\micro\settings.json | ~/.config/micro/settings.json GitHub
VS Code | %APPDATA%\Code\User\settings.json GitHub | ~/Library/Application Support/Code/User/settings.json GitHub
Neovim | ~/AppData/Local/nvim/ Neovim docs | ~/.config/nvim/ Neovim docs
Helix | %APPDATA%\helix\config.toml docs.helix-editor.com | ~/.config/helix/config.toml docs.helix-editor.com
Yazi | %APPDATA%\yazi\config\ Yazi | ~/.config/yazi/ Yazi
Rofi | Нет стандартного нативного пути для Windows | Нет стандартного нативного пути для macOS
Niri | Нет стандартного нативного пути для Windows | Нет стандартного нативного пути для macOS

</div><p><span>У </span><span>Micro </span><span>путь </span><span>может </span><span>зависеть </span><span>от </span><span>переменных </span><code><span>MICRO_CONFIG_HOME</span></code> <span>и </span><code><span>XDG_CONFIG_HOME</span></code><span>; </span><span>перед </span><span>автоматизацией </span><span>его </span><span>лучше </span><span>проверить. </span><span><span><span></span></span></span></p><div><div><div><img src="https://www.google.com/s2/favicons?domain=https://github.com&amp;sz=32"></div></div><div><div><span><span>GitHub</span></span></div></div></div><p></p><p><span><span>Для </span><span>нашего </span><span>алгоритма:</span></span> <span>публичные </span><span>файлы </span><span>скачиваем </span><span>по </span><span>URL, </span><span>а </span><span>наличие </span><span>и </span><span>хеши </span><span>локальных </span><span>конфигов </span><span>проверяем </span><span>отдельно </span><span>на </span><span>каждой </span><span>ОС. </span><span>Путь </span><span>к </span><span>локальному </span><span>файлу </span><span>не </span><span>следует </span><span>путать </span><span>с </span><span>URL </span><span>оригинала.</span></p></div></div></div></body></html><!--EndFragment-->
</body>
</html>