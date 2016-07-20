```
dav@LT-CLARK /u/local$ ls Caskroom/
amazon-music          github-desktop        xquartz
android-file-transfer macvim                zotero
evernote              rstudio
firefox               silverlight
```
We'll also want Chrome in the above. Before running any of this, be sure to set up .config to set the install prefix to the user directory to minimize admin permissions needed.

```
dav@LT-CLARK /u/local$ ls Cellar/
awscli          git             isl             libquvi         pixman
bash-completion git-annex       jpeg            libtasn1        quvi
cairo           glib            libffi          libtiff         r
fontconfig      gmp             libidn          lua             readline
freetype        gnutls          libmagic        mpfr            task
gcc             gsasl           libmpc          nettle          xz
gettext         hub             libpng          pcre
```

Most of the above is dependencies. I think the actual root installs were:

- awscli
- bash-completion
- git + git-annex
- hub
- r
- task

Since then, I also installed gpg2 (gnupg2).

To get R, you need to tap the science repo (brew tap homebrew/science). Not sure if I want CRAN/homebrew or MRAN. I'd lean towards CRAN and just using something like packrat (this keeps /usr/local fully managed by homebrew). May also want basictex (not mactex... for heavy TeX I'd lean towards Docker).

The above also doesn't yet include things like Java / Scala for Spark / BidMach. But it's really not clear if I'll be using those...
