| !command | !description |
| <pre>:Gstatus</pre> |Show all outstanding edits. Use - to stage/clear edits. ^N next change & ^P previous change, Enter to edit file, C to commit |
| <pre>:Gcommit</pre> |Commit changes |
| <pre>:Gvdiff</pre> |Vertical split window diff of current buffer vs last check in|
| <pre>:Gbrowse</pre> |Open the file currently in the buffer's git location in a web browser |
| <pre>:Gmove</pre> |git mv the current file |
| <pre>:Gremove</pre> |git rm the current file and close the buffer |
| <pre>:Glog</pre> |Load previous versions of a file into the quickfix list for navigation |

## :Gstatus keys
* ^N & ^P next and previous changes
* - add or reset all changes in a file
* Enter edit file under cursor
* C commit changes

## :Gvdiff commands
* index always on the left, current file on the right
* :Gwrite send change to the other buffer
* :Gread pull change from the other buffer
* :do or :diffget pull hunk change from other buffer
* :dp or :diffput send hunk change to other buffer
* :diffu[pdate]

[[Vim Fugitive|https://github.com/tpope/vim-fugitive]]
