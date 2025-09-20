# yate-docs

This just preserves a copy of yate docs.

It as done by doing:
```
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent --limit-rate=100k --wait=1 --user-agent="YateWikiMirrorBot/1.0 (+https://docs.yate.ro/wiki/Main_Page)" https://docs.yate.ro/wiki/

tar -czvf yate-wiki-backup-$(date +%Y%m%d).tar.gz docs.yate.ro
```



