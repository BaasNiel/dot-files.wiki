# iTerm2 and Zsh
1. Install iTerm2
2. Install Homebrew
    * Run this in your terminal: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
3. Install git with Homebrew
    * `brew install git`
4. Clone your repos
    * `git clone https://github.com/your-profile/the-repo.git`
5. Install zsh
    * `brew install zsh`
    * Change default shell to zsh `chsh -s $(which zsh)`
6. Install "Oh My Zsh":
    * Follow install steps on their site
7. Download [agnostercustom.zsh-theme](https://github.com/BaasNiel/dot-files/blob/master/agnostercustom.zsh-theme) from this repo
8. Symlink the theme to oh my zsh
    * `ln -s $PWD/agnostercustom.zsh-theme /Users/baasniel/.oh-my-zsh/themes/`
    * You can skip this step if you do not intend to maintain the config files as part of a repo. Instead, just copy the theme to the destination in the line above instead of making a symlink.
        * `cp  $PWD/agnostercustom.zsh-theme /Users/baasniel/.oh-my-zsh/themes/`
9. Download [font](https://github.com/BaasNiel/dot-files/blob/master/Monaco%2Bfor%2BPowerline.otf) from this repo. Find it in finder and double click to install.
10. Change iterm2 to use download font for both utf and non-utf characters
    * Open Preferences (Cmd+,), go to Profiles->Text. Change font button at the bottom.
11. Change the zsh config file to use the theme you just added
    * `nano ~/.zshrc`
    * Change `ZSH_THEME="robbyrussel"` to `ZSH_THEME="agnostercustom"`
    * Save and exit
12. Download [color scheme](https://github.com/BaasNiel/dot-files/blob/master/custom.itermcolors) and import it into iterm
    * Preferences -> Profiles -> Colors -> Color Presets -> Import
    * Be sure to select the theme after you have imported it.

# Postgres
I recommend [Postgres.app](https://postgresapp.com). It's very easy to set up and manage your Postgres install. They have very good setup instructions on their site.

You may want to run `brew install postgres`. You will still use Postgres.app for your day-to-day Postgres stuff, but Homebrew will add missing header files that you may need for certain Ruby gems.

# Ruby
1. Install [rbenv](https://github.com/rbenv/rbenv#installation). Be sure to follow all instructions here.
2. Install [ruby-build](https://github.com/rbenv/ruby-build)
3. Run `rbenv install 2.3.1`

# Rails
1. A great tutorial for many things, not just Rails, [here](http://installrails.com/steps/install_rails).
    * This links to rails install, but move back and forth in the wizard for other stuff.
2. For db setup you can run `rails db:create db:migrate db:seed db:fixtures:load`

# Go
1. `brew install go`
1. `cd ~ && mkdir -p GOPATH/src/github.com/greengain`
2. Put the following into .zshrc
    ```
    export GOPATH=$HOME/GOPATH
    # default GO Path props ~/go
    export PATH="$PATH:$GOPATH/bin"
    ```
3. New terminal session. 
4. `cd $GOPATH/src/github.com/greengain && git clone git@github.com:greengain/digidata-services-workbooks.git`
5. `go get -u github.com/golang/dep/cmd/dep`
6. `dep ensure -update`
7. To run Go: `go run main/*.go` in the repo

# Ember-Cli
1. Install Node Version Manager (nvm): `brew install nvm`
    * Be sure to read the output of Homebrew for instructions on how to get it to work with your terminal.
2. `nvm install 7` This installs npm.
3. `npm install -g ember-cli`
4. `npm install -g bower`

# Gems and other commands
* `npm install`
* `bower intall`
* `gem install bundler && bundle install`