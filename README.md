# Cyan Light для Neovim

Порт темы `cyan_light` из Helix 25.07.1. Поддерживает стандартную подсветку Neovim, группы Tree-sitter и семантические токены LSP. Для точного отображения палитры нужен терминал с поддержкой 24-битного цвета.

## Установка через `vim.pack`

Опубликуйте содержимое `v1.0.0` как корень GitHub-репозитория. В корне должны находиться `colors/`, `lua/`, `README.md` и `LICENSE`.

В Neovim 0.12 добавьте в `init.lua`, подставив адрес своего репозитория:

```lua
vim.pack.add({ "https://github.com/stasm-skypro/cyan-light.nvim" })
vim.opt.termguicolors = true
vim.cmd.colorscheme("cyan-light")
```

## Локальная установка

Для загрузки темы из локальной копии добавьте в `init.lua`:

```lua
vim.opt.runtimepath:prepend(vim.fn.expand("~/projects/color-theme/neovim/cyan/v1.0.0"))
vim.opt.termguicolors = true
vim.cmd.colorscheme("cyan-light")
```

Команда `:colorscheme cyan-light-no-italic` переключает тему на вариант без курсива для встроенных функций и выделенного курсивом текста Markdown. Чтобы загружать этот вариант при запуске, укажите его имя в `init.lua`.

Фон редактора, строки состояния и всплывающих окон белый. Команда `:set cursorline` выделяет номер текущей строки жирным. Если нужны цвета курсора из Helix по режимам, добавьте после загрузки темы:

```lua
vim.opt.guicursor:append({
  "n-c:block-Cursor",
  "v-ve:block-CyanLightSelectCursor",
  "i-ci:ver25-CyanLightInsertCursor",
})
```

## Авторы

Тему для Helix адаптировал Abderrahmane Tahri Jouti на основе Cyan Light от Olga Berdnikova. Здесь сохранены сведения об авторах и файл MIT-лицензии из поставки Helix.

- [Тема в Helix 25.07.1](https://github.com/helix-editor/helix/blob/25.07.1/runtime/themes/cyan_light.toml)
- [Исходная тема Cyan Light](https://github.com/OlyaB/CyanTheme)
