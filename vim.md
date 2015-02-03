Navigation
===========

    f       search for a character
    F       search backwards for a character
    t       move to one character before a character
    T       move backwards to one character before a character
    {n}w    forward n words
    {n}b    back n words
    :m 9               move current line to after line 9
    :5,7m 21           move lines 5,6,7 to after line 21
    *                  find the next occurrence of the current word
    #                  find the previous occurrence of the current word
    %                  go to matching tag
    /searchterm        search
    /\csearchterm      case-insensitive search
    ?searchterm        search backwards
    n                  next search result
    Ctrl-o             jump back
    Ctrl-i             jump forward
    gd                 Go to Definition

Navigation Study
-------

Q>>> What is the vim command for case-sensitive search?<<< A>>> /searchterm<<<

Q>>> What is the vim command for case-insensitive search?<<< A>>> /\csearchterm (position of \c is not significant)<<<

Q>>> Command for go to definition? <<< A>>> gd <<<

Editing
=======

Inserting
------

    i     Insert
    I     insert start of line 
    a     append
    A     append at the end of the line
    ctrl-v<char>    insert char literally, eg tab

Editing
-------

    ~                     toggle case
    cw                    change word forward
    caw                   change the whole word
    cap                   change the whole paragraph
    {n}Ctrl-a             increment next number n times
    {n}Ctrl-x             decrement next number n times

Delete
------
    d$ or D            delet to end of line
    dG                 delete to end of file
    dgg                delete to start of file
    dmovement          general form of delete command
    cmovement          general form of change. Same as delete but changes to insert mode.

Yank & Put
---------
    
    yy                yank current line
    :1y               yank line 1
    y                 yank selection
    p                 put last yank or delete command
    "ky / "kp         yank or put register k
    "0p               put 0 register (last yank)
    :reg              display all registers

Substitution
------------

http://vim.wikia.com/wiki/Search_and_replace

    :s/pattern/new        replace all occurrences of 'pattern' with 'new' on the current line
    :5,8s/pattern/new
    :%s/pattern/new       replace on all lines
    :.,$s/pattern/new     replace from the current line to EOF

Indentation
-----

    >>            indent
    <<            outdent
    >movement     indent to movement

Layout
=====

    :buffers  list buffers
    :b <filename>
    :b <buffer number>
    nCtrl-^   Go to buffer n
    Ctrl-^    Go to last buffer
    ctrl+ws - Split windows
    ctrl+ww - switch between windows
    ctrl+wq - Quit a window
    ctrl+wv - Split windows vertically
    :split    horizontal split
    :vsplit   vertical split
    :res +5   resize plus 5 lines
    :vertical res -20   resize -20 horiztontal

Settings
=====

    :set <setting>=<value>       set setting to value
    :set <setting>?              print the value of setting
    :set shiftwidth
    :set cindent|smartindent|autoindent
    :set list                   show unnecessary whitespace and tabs
    :syntax on

Vim Tabs
========

http://www.linux.com/learn/tutorials/442422-vim-tips-using-tabs

http://vim.wikia.com/wiki/Using_tab_pages

    :tabnew
    :tabf foo*  
    {i}gt         go to tab in position i
    :tabclose
    :tabclose {i}
    :tabs         show tabs