# Publications
[Publications using libmesh](http://libmesh.github.io/publications.html)

# Presentations and Conference Talks

## 2013
 - Benjamin S. Kirk & Todd A. Oliver, _Validation of SUPG Finite Element Simulations of Shockwave/Turbulent Boundary Layer Interactions in Hypersonic Flows_, Presented at 51st AIAA Aerospace Sciences Meeting, January 2013. [[PDF|https://github.com/libMesh/libmesh/wiki/documents/presentations/2013/fins_SWTBLI.pdf]]
 - Kirk, Amar, Stogner, Oliver, & Bauman, _Recent Advancements in Stabilized Finite Element Methods for Hypersonic Reacting Flows_, Presented at the 17th International Conference on Finite Elements in Flow Problems (FEF 2013). [[PDF|https://github.com/libMesh/libmesh/wiki/documents/presentations/2013/fins_FEF2013.pdf]]
 - Kirk, Peterson, & Stogner, _The libMesh Finite Element Library_, Presented at 2013 PRACE Summer School, Ostrava, Czech Republic, June 2013. [[PDF|https://github.com/libMesh/libmesh/wiki/documents/presentations/2013/prace_shortcourse_2013.pdf]]

## 2014
  - Kirk, Peterson, & Stogner, _The libMesh Finite Element Library_, Presented at CILAMCE 2014, The XXXV Ibero-Latin American Congress on Computational Methods in Engineering, Fortaleza, Brazil, November 2014. [[PDF|https://github.com/libMesh/libmesh/wiki/documents/presentations/2014/cilamce_shortcourse_2014.pdf]]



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
cd $LIBMESH_ROOT/doc/citations && ./create_website.sh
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