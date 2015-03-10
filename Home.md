Welcome to the .emacs.d wiki! Below is a list of keyboard bindings for my configuration setup in Emacs:

####Basic Shortcuts
| Shortcut                                                  | Description         |
| --------------------------------------------------------- | ------------------- |
| <kbd>CTRL</kbd>-<kbd>w</kbd>                              | Cut Selection       |
| <kbd>ALT</kbd>-<kbd>w</kbd>                               | Copy Selection      |
| <kbd>CTRL</kbd>-<kbd>y</kbd>                              | Paste Clipboard     |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>h</kbd>                 | Select All          |
| <kbd>CTRL</kbd>-<kbd>/</kbd>                              | Undo                |
| <kbd>CTRL</kbd>-<kbd>?</kbd>                              | Redo (undo-tree)    |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>u</kbd>                 | Visualise Undo Tree |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>CTRL</kbd>-<kbd>s</kbd> | Save Buffer         |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>CTRL</kbd>-<kbd>w</kbd> | Save As Buffer      |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>f</kbd>                 | Find Recent File    |
| <kbd>CTRL</kbd>-<kbd>l</kbd>                              | Kill Whole Line     |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>g</kbd>                 | Grep Search         |
| <kbd>ALT</kbd>-<kbd>%</kbd>                               | String Replace      |

####Navigation Shortcuts
| Shortcut                                 | Description          |
| ---------------------------------------- | -------------------- |
| <kbd>CTRL</kbd>-<kbd>p</kbd>             | Previous Line        |
| <kbd>CTRL</kbd>-<kbd>n</kbd>             | Next Line            |
| <kbd>CTRL</kbd>-<kbd>f</kbd>             | Forward a Character  |
| <kbd>ALT</kbd>-<kbd>f</kbd>              | Forward a Word       |
| <kbd>CTRL</kbd>-<kbd>b</kbd>             | Backward a Character |
| <kbd>ALT</kbd>-<kbd>b</kbd>              | Backward a Word      |
| <kbd>CTRL</kbd>-<kbd>a</kbd>             | Start Of Line        |
| <kbd>ALT</kbd>-<kbd>a</kbd>              | Start Of Sentence    |
| <kbd>CTRL</kbd>-<kbd>e</kbd>             | End Of Line          |
| <kbd>ALT</kbd>-<kbd>e</kbd>              | End Of Sentence      |
| <kbd>ALT</kbd>-<kbd><</kbd>              | Start Of Buffer      |
| <kbd>ALT</kbd>-<kbd>></kbd>              | End Of Buffer        |
| <kbd>ALT</kbd>-<kbd>g</kbd> <kbd>g</kbd> | Go To Line           |
| <kbd>CTRL</kbd>-<kbd>v</kbd>             | Scroll Down          |
| <kbd>ALT</kbd>-<kbd>v</kbd>              | Scroll Up            |
| <kbd>CTRL</kbd>-<kbd>s</kbd>             | Search Forward       |
| <kbd>CTRL</kbd>-<kbd>r</kbd>             | Search Backward      |

####Region Shortcuts
| Shortcut                                                  | Description                     |
| --------------------------------------------------------- | ------------------------------- |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>h</kbd>                 | Select All                      |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>TAB</kbd> <kbd>→</kbd>  | Indent Region By Space          |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>TAB</kbd> <kbd>←</kbd>  | Dedent Region By Space          |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>CTRL</kbd>-<kbd>;</kbd> | Comment Region                  |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>CTRL</kbd>-<kbd>:</kbd> | Uncomment Region                |

####View Management Shortcuts
| Shortcut                                  | Description            |
| ----------------------------------------- | ---------------------- |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>o</kbd> | Switch Window          |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>0</kbd> | Close Window           |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>1</kbd> | Close Other Windows    |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>2</kbd> | Create Window Below    |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>3</kbd> | Create Window To Right |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>←</kbd> | Previous Buffer        |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>→</kbd> | Next Buffer            |

####Bookmark Shortcuts
| Shortcut                                                  | Description         |
| --------------------------------------------------------- | ------------------- |
| <kbd>CTRL</kbd>-<kbd>x</kbd><kbd>r</kbd> <kbd>m</kbd>     | Create Bookmark     |
| <kbd>CTRL</kbd>-<kbd>x</kbd><kbd>r</kbd> <kbd>b</kbd>     | Open Bookmark       |
| <kbd>CTRL</kbd>-<kbd>x</kbd><kbd>r</kbd> <kbd>l</kbd>     | List Bookmarks      |

####Misc Shortcuts
| Shortcut                                                 | Description                     |
| -------------------------------------------------------- | ------------------------------- |
| <kbd>CTRL</kbd>-<kbd>z</kbd>                             | Open New Shell                  |
| <kbd>CTRL</kbd>-<kbd>c</kbd> <kbd>ALT</kbd>-<kbd>e</kbd> | Open Buffer In Explorer         |
| <kbd>CTRL</kbd>-<kbd>c</kbd> <kbd>ALT</kbd>-<kbd>b</kbd> | Open Buffer In Browser          |
| <kbd>CTRL</kbd>-<kbd>c</kbd> <kbd>o</kbd>                | Switch to Mini-Buffer           |
| <kbd>F7</kbd>                                            | Remove Tabs In Buffer           |
| <kbd>F8</kbd>                                            | Toggle Whitespace Mode          |
| <kbd>F12</kbd>                                           | Open Emacs init.el File         |

####Sub Version Shortcuts
| Shortcut                                               | Description                            |
| ------------------------------------------------------ | -------------------------------------- |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>v</kbd> <kbd>d</kbd> | Open VC Directory Mode                 |
| <kbd>m</kbd>                                           | Mark Under Cursor                      |
| <kbd>M</kbd>                                           | Mark All Similar States Under Cursor   |
| <kbd>u</kbd>                                           | Unmark Under Cursor                    |
| <kbd>U</kbd>                                           | Unmark All Similar States Under Cursor |
| <kbd>+</kbd>                                           | Update Marked                          |
| <kbd>l</kbd>                                           | Show Log                               |
| <kbd>g</kbd>                                           | Refresh Changes                        |
| <kbd>CTRL</kbd>-<kbd>x</kbd> <kbd>v</kbd> <kbd>u</kbd> | Discard changes of marked files        |