# Apply tag to commit quick reference

list all git tags
```git show-ref --tags```

## Add tag to a new commit

add the tag
git tag -a v1.2 -m"v1.2"

# push tags to remote branch
git push origin --tags

Add tag to an existing commit
# Set the HEAD to the old commit that we want to tag
git checkout 9fceb02

# add the tag
git tag -a v1.2 -m"v1.2"

# push tags to remote branch
git push origin --tags

# set HEAD back to whatever you want it to be
git checkout master



Delete a git tag
# delete the remote tag:
git push --delete origin tagname

# delete the local tag:
git tag --delete tagname