## How to set up a custom command line download manager

### 1- Enter the program's <u>absolute path</u> in the `Executable path` text box.

**Examples (for curl):**

```/bin/curl```

```C:\Program Files\cURL\bin\curl.exe```
__
### 2- Enter the command-line arguments in the `Command-line arguments` text box. You can use the placeholders below inside your command line.

`[URL]`: URL of grabbed link

`[REFERER]`: URL of the page the link was grabbed from

`[COOKIE]`: Cookies associated with the link, or the download page if multiple links are selected

`[FNAME]`: The file name of the grabbed link

`[POST]`: Post data in case of POST request

`[ULIST]`: Space-separated list of urls

`[OUTPUT]`: Output path selected via the save-as dialog (includes file name too)

**Examples (for curl):**

`-JL --header cookie=[COOKIE] --output [OUTPUT] [URL]`

`--output C:\Users\Grabby\Desktop\[FNAME] [URL]`
\
\
**Do not include the executable name in the `Command-line arguments` text box**

### Unsupported placeholders

The `[UFILE]` (list of URLs) and `[CFILE]` (cookie jar) placeholders that were supported by FlashGot are not supported yet.

They will be added in the future.