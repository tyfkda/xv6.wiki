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

  * [ANSI escape code - Wikipedia](https://en.wikipedia.org/wiki/ANSI_escape_code)
  * [エスケープシーケンス一覧](http://nanno.dip.jp/softlib/man/rlogin/ctrlcode.html)
    * `ESC` `[` `<nn>` `n` : DSR (Device Status Report), nn='6' => Return cursor position.
  * [Linux console - Wikipedia](https://en.wikipedia.org/wiki/Linux_console)
  * [The TTY demystified](http://www.linusakesson.net/programming/tty/) ([jp](https://qiita.com/aosho235/items/24bf88462811eccbdec8))
  * [Unix/端末 - Global Wiki](http://www.betatechnology.jp/pp/index.php?Unix%2F%E7%AB%AF%E6%9C%AB)


### termios

  * [Serial Programming/termios - Wikibooks, open books for an open world](https://en.wikibooks.org/wiki/Serial_Programming/termios)
  * [c - Reading the Device Status Report ANSI escape sequence reply - Stack Overflow](https://stackoverflow.com/a/30698932/6667631)
    * `term.c_lflag &=~ICANON; term.c_lflag &=~ECHO;`
  * [端末のエコービットを変える](https://qiita.com/hidetzu/items/553f726a72e0b76b5c70)
    * `stty --all`

.
