# Publications
Please check out the [full list](http://libmesh.github.io/publications.html) of publications (journal articles, conference papers, technical reports, etc.) by people using LibMesh.


# Updating publications.html (Developer Instructions)

## Prerequisites

- Install bibtex2html (sample OSX instructions below)
```
curl -O https://www.lri.fr/~filliatr/ftp/bibtex2html/bibtex2html-1.96-osx-x86_64.zip
unzip bibtex2html-1.96-osx-x86_64.zip
cp bibtex2html-1.96-osx-x86_64/bibtex2html /somewhere/in/your/PATH
```

- Clone the website repo (if not already cloned) in ~/projects:
```
cd ~/projects
git clone git@github.com:libMesh/libMesh.github.io.git
```



## Regenerate the publications.html page

- Run script which generates html.
```
cd $LIBMESH_ROOT/doc/citations
./create_website.sh
```

- Commit publications.html in the main libmesh repo.
```
git ci -a -m"Regenerate publications webpage."
```

- Add the header and footer.  *In your libmesh build directory* (this will also run configure if necessary):
```
cd $LIBMESH_ROOT/build/doc/html
make publications.html
```   

- Check the diffs (make sure the header/footer is unchanged):
```
git diff ~/projects/libMesh.github.io/publications.html publications.html
```



### Update the website version

- Copy the publications.html file over
```
cp $LIBMESH_ROOT/build/doc/html/publications.html ~/projects/libMesh.github.io/publications.html
```

- You can verify that it looks OK by examining the local version:
```
cd ~/projects/libMesh.github.io
open index.html
```

- Commit and push to GitHub to update the live version
```
cd ~/projects/libMesh.github.io
git commit -a -m"Updating the publications page manually."
git push origin master
```