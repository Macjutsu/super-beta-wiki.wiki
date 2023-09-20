The best way to get started with S.U.P.E.R.M.A.N. (or just `super`) is to use it locally via command line. This allows you to try different `super` options and view the `super.log` feedback in real time.

## Run `super` Locally

1. Download the main version `super` [from here](https://github.com/Macjutsu/super/blob/main/super), or a potentially newer version from the [releases page](https://github.com/Macjutsu/super/releases).
2. Give the downloaded `super` script file the appropriate execute permissions: `sudo chmod a+x ~/Downloads/super`
3. Run `super` with root permissions. If you only want `super` to prepare itself for testing then use the `--usage` option:  
`sudo ~/Downloads/super --usage`
4. The `super` script automatically installs itself (and various other accoutrements) anytime it's ran from outside its working folder /Library/Management/super/.
5. After installation, `super` can be started from the command line (Terminal.app) with simply: `sudo super`

__Installing via Terminal__
![Installing via Terminal](https://github.com/Macjutsu/super/blob/main/Images/InstallingTerminal.png)

## Experiment With Test Mode

As a default, `super` attempts to update the system. However, you can use the `--test-mode` option to experiment with all the other `super` options without actually applying any software updates.

Detailed documentation regarding the `--test-mode` option can be [found here](https://github.com/Macjutsu/super/wiki/Testing-And-Validation).

__Test mode via Terminal__
![Test mode via Terminal](https://github.com/Macjutsu/super/blob/main/Images/TestModeTerminal.png)

## Configure `super` Settings

When `super` runs it maintains a settings file similar to a regular application. This means that many `super` options passed in via command line or script are automatically saved the first time you use them. For example, you only need to use the `--test-mode` option once. After that, every time you run `super` it remains in test mode until you disable it. To disable test mode you would then use the `--test-mode-off` option.

Detailed documentation regarding the deployment of `super` settings can be [found here](https://github.com/Macjutsu/super/wiki/Configure-Settings).

## Uninstall `super`

The [Super-Friends folder contains a `Remove-Super.sh` script](https://github.com/Macjutsu/super/blob/main/Super-Friends/Remove-super.sh) that deletes all `super` related items except for the `erase-install.sh` items used to facilitate macOS upgrade workflows.

However, if `erase-isntall.sh` was used as part of a macOS upgrade workflow it too can be easily removed by deleting the contents of the /Library/Management/erase-install/ folder.