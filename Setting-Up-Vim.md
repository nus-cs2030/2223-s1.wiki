# Setting Up Vim

## For Docker Users

Vim is already installed and configured in the container. Nothing else to do here.

## For Windows Users

At this stage we assume you have successfully installed WSL2. If not, please refer to 

[Setting Up Unix For Windows](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Unix-For-Windows)

before proceeding.

Open up your WSL2 terminal and type the following command to install `vim`:
```
sudo apt-get install vim
```

## For Mac Users

At this stage we assume you have successfully installed homebrew. If not, please refer to 

[Setting Up Unix For Mac](https://github.com/nus-cs2030/2223-s1/wiki/Setting-Up-Unix-For-Mac)

before proceeding.

Open up your Terminal and type the following command to install `vim`:
```
brew install vim
```

## Configuring .vimrc

To configure vim, download the `.vimrc` file from our github repository.
```bash
git clone https://github.com/nus-cs2030/2122-s2.git
```
```bash
cd 2122-s2
```

Copy the `.vimrc` file to `~/.vimrc/` location:
```bash
cp .vimrc ~/.vimrc/
```