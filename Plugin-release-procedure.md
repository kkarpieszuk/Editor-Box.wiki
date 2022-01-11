- Update plugin version number in `plugin.php`
- Update stable tag in `readme.txt`
- Update release date in changelog in `readme.txt`
- Push changes to `master`
- Tag new version on github
- Copy svn repository with , [handy link for the next steps](https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/)
`svn co https://plugins.svn.wordpress.org/editor-box/`
- Put github `master` into svn `trunk`
```
cd editor-box
rm -rf trunk
git clone git@github.com:kkarpieszuk/Editor-Box.git
```
- Run `composer update`
- Remove `.git`, `.gitignore`, `composer.json` and `assests`
- Copy `trunk` into `tags/{version number}`
- Upload changes to svn
 