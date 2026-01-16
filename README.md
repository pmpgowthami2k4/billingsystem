# LINUX WORKFLOW

1. Create a project using Linux



mkdir demo-project

cd demo-project





Check: pwd







2\. Set up project structure



mkdir src docs

touch src/app.py

touch README.md





3\.  Initialize Git repository



git init

git status

git add. 



4\. Make changes \& commit



Edit file:



nano src/app.py





Add:



python

print("Hello from main branch")



Save \& exit.



Now commit:



git add .

git commit -m "Initial project setup"





5\. Create a new branch \& make changes



git checkout -b featurebranch





Edit the same file:





nano src/app.py





Change to:



python

print("Hello from feature branch



Commit:

git add .

git commit -m "Update message in feature branch"





6\. Switch back to main \& make another change



bash

git checkout main





Edit again:



bash

nano src/app.py





Change to:



python

print("Hello from main - updated")





Commit:



bash

git add src/app.py

git commit -m "Update message in main branch"





7\. Merge branches (this will cause conflict)



bash

git merge featurebranch













8\. Solve merge conflict (IMPORTANT)



Open file:



bash

nano src/app.py









python

<<<<<<< HEAD

print("Hello from main - updated")

=======

print("Hello from feature branch")

>>>>>>> feature-branch



Fix it :



python

print("Hello from main and feature branch")





9\. Mark conflict resolved \& commit



bash

git add src/app.py

git commit -m "Resolve merge conflict in app.py"




git push -u origin main



