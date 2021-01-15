https://git-scm.com/book/en/v2/Git-and-Other-Systems-Migrating-to-Git
https://stackoverflow.com/a/8199199

```
svn co https://svn.aer.com/svn/aer/project/RD/RADSUM/
cd RADSUM
svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u > authors-radsum.txt
echo "(no author) = no_author <no_author@no_author>" >> authors-radsum.txt
mv authors-radsum.txt ..

cd ..
git svn clone https://svn.aer.com/svn/aer/project/RD/radsum/ --authors-file=authors-radsum.txt --no-metadata --prefix "" -s radsum_git

...(nothing happened)...

% git svn init -s --ignore-paths="^tags|^branches/tags"  https://svn.aer.com/svn/aer/project/RD/RADSUM radsum_git
Initialized empty Git repository in /Users/rpernak/Work/RC/radsum_git/.git/
Using higher level of URL: https://svn.aer.com/svn/aer/project/RD/RADSUM => https://svn.aer.com/svn/aer
% git svn clone https://svn.aer.com/svn/aer/project/RD/RADSUM --authors-file=authors-radsum.txt --no-metadata --prefix "" -s radsum_git

cd radsum_git
for t in $(git for-each-ref --format='%(refname:short)' refs/remotes/tags); do git tag ${t/tags\//} $t && git branch -D -r $t; done
for b in $(git for-each-ref --format='%(refname:short)' refs/remotes); do git branch $b refs/remotes/$b && git branch -D -r $b; done
for p in $(git for-each-ref --format='%(refname:short)' | grep @); do git branch -D $p; done
git branch -d trunk
git remote add origin git@github.com:AER-RC/RADSUM.git
git push origin --all
git push origin --tags
```
