cd Cafe_IT120_Act1
touch Profile.txt
touch Education.txt
touch Background.txt
touch Readme.txt
touch Test.py
git init
git add .
git commit -m "Added Files"
git branch Cafe_B1
git branch Cafe_B2
git branch Cafe_B3
git branch Cafe_B4
git config --global user.name "aldritzcafe"
git config --global user.email "shanamichi996@gmail.com"
git branch
git checkout Cafe_B1
git add Profile.txt
git commit -m "Added Files"
git checkout Cafe_B2
git add Education.txt
git commit -m "Added Files"
git checkout Cafe_B3
git add Background.txt
git commit -m "Added Files"
git rm Test.py
git commit -m "Test.py Removed"
git checkout Cafe_B4