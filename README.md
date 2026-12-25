# vim

minimal vim configuration using `vim-plug`.

## plugins
- `preservim/nerdtree`
- `vim-airline/vim-airline` (`base16` theme)
- `vim-airline/vim-airline-themes`
- `jiangmiao/auto-pairs`
- `etdev/vim-hexcolor`

## keybinds
`leader` = `Space`

| key | action |
| --- | --- |
| `leader + w` | save file |
| `leader + c` | clear search highlight |
| `Ctrl + h/j/k/l` | navigate splits |

## setup
```sh
cp .vimrc ~/
```
inside vim, run `:PlugInstall` to install the plugins.
