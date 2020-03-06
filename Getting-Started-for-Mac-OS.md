# Setting up Intellij with Dart Plugin
First download __Intellij IDEA Community Edition__ from:

https://www.jetbrains.com/idea/download/#section=mac

Please get the dart plugin inside __Intellij__ by looking at the toolbar ontop which Intellij is open and clicking the following chain:
```
Intellij IDEA -> Preferences... -> Plugins -> Marketplace
```
Type __Dart__ and it should be the first on the list. Please install the plugin and restart __IntelliJ__. 
# Getting Dart on local Machine
First, we need to get __Homebrew__ which is a Mac package manager. Open of the terminal via <kbd>⌘</kbd>+<kbd>SPACE</kbd> and typing `Terminal` into the spotlight search bar. This should open up a white screen with a blinking cursor. Enter the following text and press enter:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
As an aside, this screen is known as the __terminal__ or the __shell__ or the __Command Line__.
Once the installation is complete, you can verify in you have HomeBrew by entering
```
brew --version
```
and pressing enter. The above command should output something along the lines of
> Homebrew x.x.x

Using Homebrew we can get Dart by executing the below lines one by one
```
brew tap dart-lang/dart
brew install dart
```
Now we need to get the path to the Dart SDK.
```
brew info dart | tail -1
```
Should yield something along the lines of 
> /usr/local/opt/dart/libexec

Go back to IntelliJ and do the following:
```
Intellij IDEA -> Preferences... -> Languages & Frameworks -> Dart
```
Copy and paste the output of the previous command from the terminal into where it says "Dart SDK Path" and boom! You have set up your development environment.

# Installing Git on Mac
Now we need to get Git. You can learn more about what git is over here: https://www.vikingcodeschool.com/web-development-basics/getting-to-know-git
You may already have git and not know it try the following 
```
git --version
```
If nothing is shown we need to get it ourselves using __Xcode__. 

```
xcode-select --install
```
This will eventually prompt you in a screen to install. Once the installation is complete check if Git accessible via the terminal using the previously supplied command.
## Configure Git and setup SSH keys on Github
Set up your user data on your machine by executing the following commands:
```
git config --global user.name "<your_name>"
git config --global user.email "<your_email>"
```
Generate a new SSH key pair on your machine.
```
ssh-keygen -t rsa -b 4096 -C "<your_email>"
```
The above command should lead to the following questions
> Enter file in which to save the key (/home/ylo/.ssh/id_rsa): 

> Enter passphrase (empty for no passphrase): 

> Enter same passphrase again: 

Just press `enter` for each question to continue. To ensure you have the files `id_rsa` and `id_rsa.pub` do the 
 following 
```
ls ~/.ssh | grep id_rsa
```
If the key generation worked then you should see the files mentioned above.

Now we must add contents of `id_rsa.pub` into your GitHub account. First login into your account and go to the following link: https://github.com/settings/keys. Open up your terminal and execute the following
```
pbcopy < ~/.ssh/id_rsa.pub
```
This will copy the key into your clipboard. Now back on GitHub click on the green button `New SSH key` and paste the key into the box with the title "key".
Perform the following commands:
```
cd ~/.ssh
touch config
```
Now open the config file in your favorite editor and copy the below contents into `~/.ssh/config`
```
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa
```
Perform the following to add your private key into your `keychain access`
```
ssh-add -K ~/.ssh/id_rsa
```
Verify you can communicate with GitHub via
```
ssh -T git@github.com
```
This should output something along the lines of 
> Hi _username_! You've successfully authenticated, but GitHub does not
> provide shell access.
## Cloning Repository
Finally, execute the following commands to clone the repository
```
cd ~
mkdir repo
cd repo
git clone https://github.com/joegoogle123/dart_crash_course.git
```
## Loading first dart project into Intellij
If this is your first time opening Intellij, there should be a link `Import Project` and open 
```
${HOME}/repo/dart_crash_course/
```
Navigate through the options just keep clicking continue/yes. Then using the file tree go to:
```
dart_crash_course/lesson_1_basic_types/bin/main.dart
```
In the top Intellij, there should be a green arrow. Click on a program should print "Hello World!"
If this is not your first time opening a project then, to open a new project from existing sources do the following
```
File -> New -> Project From Existing Sources -> <folder that says dart_crash_course>
```
Then follow the steps above.
