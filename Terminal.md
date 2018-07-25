### Escape sequence

ESC = `0x1b`

  * Clear screen: `ESC[2J`
  * Move cursor to the top left: `ESC[H`
  * Get cursor position: `ESC[6n` => `ESC[<col>;<row>R`
    * You can try: `echo -en '\033[6n'`
  * Get terminal window size:
    * Use `struct winsize ws; ioctl(1, TIOCGWINSZ, &ws) == 0`, or
    * move cursor to far position (e.g. `ESC[999CESC[999B`), then get cursor position

### Referece

  * [エスケープシーケンス一覧](http://nanno.dip.jp/softlib/man/rlogin/ctrlcode.html)


### termios

  * [Serial Programming/termios - Wikibooks, open books for an open world](https://en.wikibooks.org/wiki/Serial_Programming/termios)
  * [端末のエコービットを変える](https://qiita.com/hidetzu/items/553f726a72e0b76b5c70)
    * `stty --all`

.
