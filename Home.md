# Apply tag to commit quick reference

List all git tags  
```git show-ref --tags```

## Add tag to a new commit

Add the tag  
```git tag -a v1.2 -m"v1.2"```

Push tags to remote branch  
```git push origin --tags```

##Add tag to an existing commit
Set the HEAD to the old commit that we want to tag  
```git checkout 9fceb02```

Add the tag  
```git tag -a v1.2 -m"v1.2"```

Push tags to remote branch  
```git push origin --tags```

Set HEAD back to whatever you want it to be  
```git checkout master```



## Delete a git tag
Delete the remote tag  
git push --delete origin tagname

Delete the local tag  
git tag --delete tagname