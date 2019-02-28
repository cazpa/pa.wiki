# Install Godot
1. Head to https://godotengine.org/download/
2. Depending on the OS you are using, install Godot accordingly to the instructions you are given

# Download the repo
Once you have launched Godot, the next step would be to download the repository of PA. Open the terminal and type:
```
mkdir ~/repos && cd repos
git clone git@github.com:cazpa/pa.git
git checkout developement
git pull
```

Now you are ready to work. To upload the changes to Github, you open the terminal in the parent directory of the project and type:
```
git add [path_to_changed_directory]/*
git commit -am "PA-XXXX Initial implementation"
git push --set-upstream origin developement/PA-XXX
```