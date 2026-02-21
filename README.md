# github pushed 
# new install repository in github
#select  private OR public repo 
cd /opt/project
#new project directory
install git
git status
git init
git config --global user.name "USERNAME"
git config --global user.email "javad.nezami6931@gmail.com"
# checking 
git config --global --list | grep user
#install README
echo "# Log Rotation Script" > README.md
# Change commit
git add .
git commit -m "initial commit: add log rotation project"
 #connect to SSH project
 git remote remove origin 2>/dev/null
git remote add origin git@github.com:javadnezami6931-netizen/logrotation.git
#cheking
git remote -v
#pushed
git branch -M main
git push -u origin main
#cheking 
https://github.com/javadnezami6931-netizen/logrotation


git config --global --add safe.directory /opt/project

#done
----------------------------------------
پوشه = پروژه
git init = فعال کردن Git
git add = انتخاب فایل
git commit = ذخیره
git push = فرستادن به GitHub
