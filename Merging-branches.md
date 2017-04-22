Merging branch **test** to branch **master**:

    git checkout master
    git pull origin master
    git merge test
    git push origin master

Listing files to be manually merged

    git diff --name-only --diff-filter=U

Deleting old branch locally

    git branch -d test

Deleting old branch on remote

    git push --delete origin test
