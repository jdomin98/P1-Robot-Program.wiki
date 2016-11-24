Welcome to the P1-Robot-Program wiki!
I want to share with you guys my git configuration so you can put it into your computers and we don't run into issues due to different machines. To change your configuration enter >> sudo gedit ~/.gitconfig in your computer (I assume you have already installed git, sudo apt install git) and then copy the following:


[user]
	name = jdomin98
	email = jacobo.domingo@yahoo.es
[color]
	ui = true
[core]
	autocrlf = input
[push]
	default = simple
[pull]
	rebase = true
[rerere]
	enabled = true
[alias]
	lg = log --oneline --decorate --all --graph

