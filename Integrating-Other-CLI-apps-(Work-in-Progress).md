kakoune ships with a few handy integrations that launch other tools in new tmux/screen/iTerm panes.  For example, the ([`ranger` command](https://github.com/mawww/kakoune/blob/master/rc/extra/ranger.kak) opens a ranger instance in a pane on the right. Selecting a file in this explorer loads its content in the kakoune on the left pane and let the ranger instance running.

This usage works well when only one kakoune client is running but becomes cumbersome when multiple kakoune clients are displayed in tmux panes forming a complex layout. The problem is well described in this vimcast post : [Oil and vinegar - split windows and the project drawer](http://vimcasts.org/blog/2013/01/oil-and-vinegar-split-windows-and-project-drawer/)

Presented below is an alternative that allows you to background the currently focused kakoune client, launch a cli process of your choosing, and have kakoune resume automatically on exit of said process (optionally doing any follow up work afterwards).



