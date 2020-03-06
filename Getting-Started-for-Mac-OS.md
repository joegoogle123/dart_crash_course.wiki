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
brew install git
```

For now
Execute the following command to clone the repository
```
git clone https://github.com/joegoogle123/dart_crash_course.git
```

# Learn the Command Line
Learning to use the command line ie __Bash__ is important in every novice's journey. The bash is the window into the world of computers. Its where 