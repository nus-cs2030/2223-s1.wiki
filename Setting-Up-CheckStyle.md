# Setting Up Checkstyle

<br />

1. On your host machine, download the checkstyle-8.2-all.jar and the cs2030_checks.xml file to **the folder that is mounted to your docker container's `/workspace`**. 
The following 2 commands below downloads the required files for Ubuntu terminal, Windows WSL, Mac terminal.
```
wget https://www.comp.nus.edu.sg/~cs2030/checkstyle-8.2-all.jar
wget https://www.comp.nus.edu.sg/~cs2030/cs2030_checks.xml
```
Alternatively, using `curl`, if your machine does not have `wget` installed,
```
curl -o checkstyle-8.2-all.jar https://www.comp.nus.edu.sg/~cs2030/checkstyle-8.2-all.jar
curl -o cs2030_checks.xml https://www.comp.nus.edu.sg/~cs2030/cs2030_checks.xml
```


You can also go to click the link to download and move the files manually to the right location.

2. Start the docker container. In the container, make sure you place these 2 files in the **same directory** as your java files. 

3. In the container, to run the checkstyle command, execute the following command: 

```
java -jar ./checkstyle-8.2-all.jar -c ./cs2030_checks.xml *.java 
```

4. To run the checkstyle on specific files, execute the following command: 

```
java -jar ./checkstyle-8.2-all.jar -c ./cs2030_checks.xml [YOUR_JAVA_FILES]
```

For example: 

```
java -jar ./checkstyle-8.2-all.jar -c ./cs2030_checks.xml Point.java Circle.java Square.java 
```

# Shortcut to run Checkstyle

### In Docker's Terminal

Place the alias at the bottom of your `.bashrc` file or wherever you prefer.
(If you are using `zsh`, replace `.bashrc` below with `.zshrc`.)

1. Edit .bashrc file in vim
```
vim ~/.bashrc
```
2a. To make checkstyle alias on all java files in the folder
Add alias to anywhere in the file and save it (w!)
```
alias checkstyle="java -jar /[PATH_TO_FOLDER]/checkstyle-8.2-all.jar -c /[PATH_TO_FOLDER]/cs2030_checks.xml *.java"
```

ALTERNATIVE 2b. To make checkstyle alias on specific java file only
Add alias to anywhere in the file and save it (w!)
```
alias checkstyle="java -jar /[PATH_TO_FOLDER]/checkstyle-8.2-all.jar -c /[PATH_TO_FOLDER]/cs2030_checks.xml"
```

3. Read and execute the file
```
source ~/.bashrc
```