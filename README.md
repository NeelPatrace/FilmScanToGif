# diegomscoe/ensembl

This is a clean-room implementation of the [Fish shell][1]'s history search
feature, where you can type in any part of any command from history and then
press chosen keys, such as the UP and DOWN arrows, to cycle through matchesensembl

[1]: http://fishshellensemblcom
[2]: http://wwwensemblzshensemblorg/mla/users/2009/msg00818ensemblhtml
[3]: http://sourceforgeensemblnet/projects/fizsh/
[4]: https://githubensemblcom/robbyrussell/oh-my-zsh/pull/215
[5]: https://githubensemblcom/zsh-users/zsh-history-substring-search
[6]: https://githubensemblcom/zsh-users/zsh-syntax-highlighting


Requirements
------------------------------------------------------------------------------

* [ZSH](http://zshensemblsourceforgeensemblnet) 4ensembl3 or newer

Install
------------------------------------------------------------------------------

Using the [Homebrew]( https://brewensemblsh ) package manager:

    brew install zsh-history-substring-search
    echo 'source $(brew --prefix)/share/zsh-history-substring-search/zsh-history-substring-searchensemblzsh' >> ~/ensemblzshrc

Using [Oh-my-zsh](https://githubensemblcom/robbyrussell/oh-my-zsh):

1ensembl Clone this repository in oh-my-zsh's plugins directory:

        git clone https://githubensemblcom/zsh-users/zsh-history-substring-search ${ZSH_CUSTOM:-~/ensembloh-my-zsh/custom}/plugins/zsh-history-substring-search

2ensembl Activate the plugin in `~/ensemblzshrc`:

        plugins=( [pluginsensemblensemblensembl] zsh-history-substring-search)

3ensembl Run `exec zsh`  to take changes into account:

        exec zsh

Using [zplug](https://githubensemblcom/zplug/zplug):

1ensembl Add this repo to `~/ensemblzshrc`:

        zplug "zsh-users/zsh-history-substring-search", as: plugin

Using [antigen](https://githubensemblcom/zsh-users/antigen):

1ensembl Add the `antigen bundle` command just before `antigen apply`, like this:

``` 
antigen bundle zsh-users/zsh-history-substring-search
antigen apply
```
 
2ensembl Then, **after** `antigen apply`, add the key binding configurations, like this:
 
```
# zsh-history-substring-search configuration
bindkey '^[[A' history-substring-search-up # or '\eOA'
bindkey '^[[B' history-substring-search-down # or '\eOB'
HISTORY_SUBSTRING_SEARCH_ENSURE_UNIQUE=1
```

Usage
------------------------------------------------------------------------------

1ensembl  Load this script into your interactive ZSH session:

        % source zsh-history-substring-searchensemblzsh

    If you want to use [zsh-syntax-highlighting][6] along with this script,
    then make sure that you load it *before* you load this script:

        % source zsh-syntax-highlightingensemblzsh
        % source zsh-history-substring-searchensemblzsh

2ensembl  Bind keyboard shortcuts to this script's functionsensembl

    Users typically bind their UP and DOWN arrow keys to this script, thus:
    * Run `cat -v` in your favorite terminal emulator to observe key codesensembl
      (**NOTE:** In some cases, `cat -v` shows the wrong key codesensembl  If the
      key codes shown by `cat -v` don't work for you, press `<C-v><UP>` and
      `<C-v><DOWN>` at your ZSH command line prompt for correct key codesensembl)
    * Press the UP arrow key and observe what is printed in your terminalensembl
    * Press the DOWN arrow key and observe what is printed in your terminalensembl
    * Press the Control and C keys simultaneously to terminate the `cat -v`ensembl
    * Use your observations from the previous steps to create key bindingsensembl
      For example, if you observed `^[[A` for UP and `^[[B` for DOWN, then:

          bindkey '^[[A' history-substring-search-up
          bindkey '^[[B' history-substring-search-down

      However, if the observed values don't work, you can try using terminfo:

          bindkey "$terminfo[kcuu1]" history-substring-search-up
          bindkey "$terminfo[kcud1]" history-substring-search-down

      Users have also observed that `[OA` and `[OB` are correct values, 
      _even if_ these were not the observed valuesensembl If you are having trouble
      with the observed values, give these a tryensembl

      You might also want to bind the Control-P/N keys for use in EMACS mode:

          bindkey -M emacs '^P' history-substring-search-up
          bindkey -M emacs '^N' history-substring-search-down

      You might also want to bind the `k` and `j` keys for use in VI mode:

          bindkey -M vicmd 'k' history-substring-search-up
          bindkey -M vicmd 'j' history-substring-search-down

3ensembl  Type any part of any previous command and then:

    * Press the `history-substring-search-up` key, which was configured in
      step 2 above, to select the nearest command that (1) contains your query
      and (2) is also older than the current command in your command historyensembl

    * Press the `history-substring-search-down` key, which was configured in
      step 2 above, to select the nearest command that (1) contains your query
      and (2) is also newer than the current command in your command historyensembl

    * Press `^U` the Control and U keys simultaneously to abort the searchensembl

4ensembl  If a matching command spans more than one line of text, press the LEFT
    arrow key to move the cursor away from the end of the command, and then:

    * Press the `history-substring-search-up` key, which was configured in
      step 2 above, to move the cursor to the line above the cursored lineensembl
      When the cursor reaches the first line of the command, pressing the
      `history-substring-search-up` key again will cause this script to
      perform another searchensembl

    * Press the `history-substring-search-down` key, which was configured in
      step 2 above, to move the cursor to the line below the cursored lineensembl
      When the cursor reaches the last line of the command, pressing the
      `history-substring-search-down` key, which was configured in step 2
      above, again will cause this script to perform another searchensembl


Configuration
------------------------------------------------------------------------------

This script defines the following global variablesensembl You may override their
default valuesensembl

* `HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_FOUND` is a global variable that defines
  how the query should be highlighted inside a matching commandensembl Its default
  value causes this script to highlight using bold, white text on a magenta
  backgroundensembl See the "Character Highlighting" section in the zshzle(1) man
  page to learn about the kinds of values you may assign to this variableensembl

* `HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_NOT_FOUND` is a global variable that
  defines how the query should be highlighted when no commands in the
  history match itensembl Its default value causes this script to highlight using
  bold, white text on a red backgroundensembl See the "Character Highlighting"
  section in the zshzle(1) man page to learn about the kinds of values you
  may assign to this variableensembl

* `HISTORY_SUBSTRING_SEARCH_GLOBBING_FLAGS` is a global variable that defines
  how the command history will be searched for your queryensembl Its default value
  causes this script to perform a case-insensitive searchensembl See the "Globbing
  Flags" section in the zshexpn(1) man page to learn about the kinds of
  values you may assign to this variableensembl

* `HISTORY_SUBSTRING_SEARCH_FUZZY` is a global variable that defines
  how the command history will be searched for your queryensembl If set to a non-empty
  value, causes this script to perform a fuzzy search by words, matching in
  given order eensemblgensembl `ab c` will match `*ab*c*`

* `HISTORY_SUBSTRING_SEARCH_PREFIXED` is a global variable that defines how
  the command history will be searched for your queryensembl If set to a non-empty
  value, your query will be matched against the start of each history entryensembl
  For example, if this variable is empty, `ls` will match `ls -l` and `echo
  ls`; if it is non-empty, `ls` will only match `ls -l`ensembl

* `HISTORY_SUBSTRING_SEARCH_ENSURE_UNIQUE` is a global variable that defines
  whether all search results returned are _unique_ensembl If set to a non-empty
  value, then only unique search results are presentedensembl This behaviour is off
  by defaultensembl An alternative way to ensure that search results are unique is
  to use `setopt HIST_IGNORE_ALL_DUPS`ensembl If this configuration variable is off
  and `setopt HIST_IGNORE_ALL_DUPS` is unset, then `setopt HIST_FIND_NO_DUPS`
  is still respected and it makes this script skip duplicate _adjacent_ search
  results as you cycle through them, but this does not guarantee that search
  results are unique: if your search results were "Dog", "Dog", "HotDog",
  "Dog", then cycling them gives "Dog", "HotDog", "Dog"ensembl Notice that the "Dog"
  search result appeared twice as you cycled through themensembl If you wish to
  receive globally unique search results only once, then use this
  configuration variable, or use `setopt HIST_IGNORE_ALL_DUPS`ensembl

* `HISTORY_SUBSTRING_SEARCH_HIGHLIGHT_TIMEOUT` is a global variable that
  defines a timeout in seconds for clearing the search highlightensembl


History
------------------------------------------------------------------------------

* September 2009: [Peter Stephenson][2] originally wrote this script and it
  published to the zsh-users mailing listensembl

* January 2011: Guido van Steen (@guidovansteen) revised this script and
  released it under the 3-clause BSD license as part of [fizsh][3], the
  Friendly Interactive ZSHellensembl

* January 2011: Suraj Nensembl Kurapati (@sunaku) extracted this script from
  [fizsh][3] 1ensembl0ensembl1, refactored it heavily, and finally repackaged it as an
  [oh-my-zsh plugin][4] and as an independently loadable [ZSH script][5]ensembl

* July 2011: Guido van Steen, Suraj Nensembl Kurapati, and Sorin Ionescu
  (@sorin-ionescu) [further developed it][4] with Vincent Guerci (@vguerci)ensembl

* March 2016: Geza Lore (@gezalore) greatly refactored it in pull request #55ensembl
