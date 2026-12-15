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

now we need to see that how to ssh will be work to local to the remote or remote to the local repo

so first we need the public private key pair 

so these keys are the present in the .ssh folder in the local so we need to the private key in the .ssh 
folder and the public key will be set at the github account by the ssh&gcp keys 

make the ssh key setup in the github account 
after that just we need git clone and put the ssh link of the remote repo
and it will be the at the local because the repo owner we are and in the account we set the ssh key 
so we can easily chnaged in the repo modified in it and tracked and commit that but it will not apper
at the remote so wee need to git push origin _name of the branch 
so in the remote repo also reflects that changes 
easiy piesi 
we can also make the new brnach and push the file the diferent branch so in the remote also 
brnach will be chnaged
