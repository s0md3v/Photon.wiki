# Usage

```
usage: photon.py [options]

  -u --url              root url
  -c --cookie           cookie
  -r -regex             regex pattern
  -s --seeds            additional seed urls
  -l --level            levels to crawl
  -t --threads          number of threads
  -d --delay            delay between requests
  -e --export           export formatted result   
  --timeout             http requests timeout
  --ninja               ninja mode
  --update              update photon
  --dns                 dump dns data
  --only-urls           only extract urls
```

### Crawl a single website
Option: `-u` or `--url`

Crawl a single website.

`python photon.py -u "http://example.com"`

### Delay between each HTTP request
Option: `-d` or `--delay` **|** Default: `0`

It is possible to specify a number of seconds to hold between each HTTP(S) request. The valid value is a int, for instance 1 means a second.

`python photon.py -u "http://example.com" -d 2`

### Depth of crawling
Option: `-l` or `--level` **|** Default: `2`

Using this option user can set a recursion limit for crawling. For example, a depth of `2` means Photon will find all the URLs from the homepage and seeds (level 1) and then will crawl those levels as well (level 2).

`python photon.py -u "http://example.com" -l 3`

### Timeout
Option: `--timeout` **|** Default: `5`

It is possible to specify a number of seconds to wait before considering the HTTP(S) request timed out.

`python photon.py -u "http://example.com --timeout=4"

### Number of threads
Option: `-t` or `--threads` **|** Default: `2`

It is possible to make concurrent request to the target and `-t` option can be used to specify the number of concurrent requests to make.\
While threads can help to speed up crawling, they might also trigger security mechanisms. A high number of threads can also bring down small websites.

`python photon.py -u "http://example.com" -t 10`

### Cookies
Option: `-c` or `--cookies`

This option lets you add a Cookie header to each HTTP request made by Photon in non-ninja mode.\
It can be used when certain parts of the target website require authentication based on Cookies.

`python photon.py -u "http://example.com" -c "PHPSESSID=u5423d78fqbaju9a0qke25ca87"`

### Custom seed URLs
Option: `-s` or `--seeds`

You can add custom seed URLs with this option, separated by commas.

`python photon.py -u "http://example.com" --seeds "http://example.com/blog/2018,http://example.com/portals.html"`

### Custom regex pattern
Option: `-r` or `--regex`

It is possible to extract strings during crawling by specifying a regex pattern with this option.

`python photon.py -u "http://example.com" --regex "\d{10}"`

### Export formatted result
Option: `-e` or `--export`

With `-e` option you can specify a output format in which the data will be saved.

`python photon.py -u "http://example.com" --export=json`

Currently supported formats are:
- json

### Skip data extraction
Option: `--only-urls`

This option skips the extraction of data such as intel and js files. It should come in handy when your goal is to only crawl the target.

`python photon.py -u "http://example.com" --only-urls`

### Update
Option: `--update`

If this option is enabled, photon will check for updates. If a newer version will available, Photon will download and merge the updates into the current directory without overwriting other files.

`python photon.py --update`

### Ninja Mode
Option: `--ninja`

This option enables Ninja mode. In this mode, Photon uses the following websites to make requests on your behalf.

- [codebeautify.org](https://codebeautify.org)
- [photopea.com](https://www.photopea.com)
- [pixlr.com](https://pixlr.com/)

Contrary to the name, it doesn't stop you from making requests to the target.\
For more information see: [Why Photon?](https://github.com/s0md3v/Photon/wiki/Why-Photon%3F)

### Dumping DNS data
Option: `--dns`

Create an image displaying target domain's DNS data. At present, it doesn't work if the target is a subdomain.

`python photon.py -u http://example.com --dns`

Sample Output:

![dnsdumpster demo](https://image.ibb.co/bNyRjT/rocket_chat.png)