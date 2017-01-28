To write newlines in the info boxes you need to have a string with actual
newlines in them. There are many ways to do this, but one easy way to do
this is to make a multi-line (throwaway) variable:

    declare-option -hidden str _info_data %{First line in info box.
    Lots of information.
    Some more lines...}

    info %opt{_info_data}
    
