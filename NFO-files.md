Nova Video Player supports NFO file description format that follows the [Kodi specification](https://kodi.wiki/view/NFO_files/Movies). Advanced users can manually create them or use a dedicated tool for this task.

Please note that Android is now preventing download of insecure http links in the scraping. If you have old nfo files containing http links reference, it should be manually replaced by corresponding https one in each of the files (you can do a script for this). In order to find these files, use silver-searcher ag command: `ag -G '\.nfo$' 'http[^s]' -l .`
You can manually fix the files using: `ag -G '\.nfo$' 'http[^s]' -l -0 .| xargs -0 sed -i "s/http:/https:/g"`
