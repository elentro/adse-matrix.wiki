🚀 How to Set Up & Share Our adse-matrix Jupyter Project


Part 1: One-Time Setup (Do this today)

1. Accept the GitHub Invite & Make a Token
• Go to [github.com](https://github.com/settings/tokens/new) to create a terminal password:
	• Note: type jupyter

	• Select scopes: check the repo box at the top

	• Scroll down, click Generate token, and copy the ghp_... code (save it somewhere!).

2. Download the Project into Jupyter
• Log into https://ratio-case.nl.

• Open a terminal: File -> New -> Terminal.

• Paste and run these commands one by one:bash

cd ~/work

git clone https://github.com/elentro/adse-matrix/

cd adse-matrix

git config user.name "Your Name"

git config user.email "your-github-email@example.com"

git config --global credential.helper store

Use code with caution.

• You will now see the adse-matrix folder with all our notebooks on the left sidebar!

Part 2: Daily Routine (Every time you work on it)

⚠️ Golden Rule: Only edit one person per .ipynb notebook at a time (e.g., tell the group which file you're editing) so Git doesn't get confused by notebook conflicts!
1. Before you start editing (get everyone's latest work):
Open the terminal and run:

bash

cd ~/work/adse-matrix

git pull

Use code with caution.
2. Edit your notebook & save (Ctrl + S).
3. When you're done (upload your changes for the team):

bash

git add .

git commit -m "Describe what you changed"

git push

Use code with caution.
(The first time you run git push, enter your GitHub username and paste your ghp_... token as the password—use Right-click -> Paste in the Jupyter terminal. After that, it will remember you automatically!)