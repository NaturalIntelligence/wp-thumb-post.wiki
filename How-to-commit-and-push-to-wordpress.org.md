Pushing changes to wordpress plugins SVN
```
git svn dcommit
```

It'll ask for password or username & password you use to login on wordpress.org

But if you have done some changes directly in wordpress then they need to be merged to git repo first. For that;

```
git svn rebase
```


## Trouble shooting
```
git info
```

If above commands gives "Unable to determine upstream SVN information from HEAD history" then you will have to merge to trunk. For this 

```
git rebase --onto trunk master~3 master
```

This [link](http://brandon.dimcheff.com/2009/01/04/commit-a-linear-git-history-to-subversion.html) is useful
And [this](https://gist.github.com/kasparsd/3749872) for all complete steps without troubleshooting