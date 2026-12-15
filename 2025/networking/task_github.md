hello this is the branch of the week 2 learning the github in the detailed so in this we learn about
the what the local linux ec2 git repository how to make it at the local like by running the command git init 
for the perticular folder perticular repositroy will be make 
after that wee the what are untracked stage and staged stage and the commit stage 
after that see the git status at which file will be added or tracked or untracked
and after that we will see that the what are the branches and by git checkout branch_name
to swithc that branch is not exist then git checkout -b name_of_branch this is the way 

<<<<<<<<< work on the remote github repo to share the data local to the remote repo>>>>>>>>>>>>>>>>>>>

we have the two options PAT or SSH

PAT (personal access token )
first we need to create the token on the github 
then on the local runnning the command
this is the https url method

git remote add origin url_of_the_https

git push origin master

(this is the right way but need to put the every time to put username and the password for the git hub acc)

!not good method

so we set the PAT token for the perticular repo of the local and the remote 

so runn this command
git remote set-url rigin https://_personal_acces_token@github.com/_link of the remote repo

then we can easily git push origin master

which local file is the commit so running this command goes public to the remote repo
git push origin _name_of_branch

so if we need to something at the remote and want to move at the local 
git pull origin master


