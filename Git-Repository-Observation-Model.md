An observation entity is created from a Git Repository and provides raw data for repository analysis. Only contribution commits are considered when creating the observation entity.

* **id** _(String)_
Unquie identification of the observation.

* **date** _(int)_
Date and time the observation was created.

* **commitObj** _(String)_
Identifier of the git commit object.

* **commitDate** _(int)_
Date and time of the git commit.

* **branch** _(String)_
Name of the branch into which the commit was made.

* **contributor** _(String)_
The name of the contributor that made the commit

* **relatedTask** _(**[** String **]**)_
The resource path of any explicitly included in the commit message.

* **changedTask** _(**[** String **]**)_
The resource path to any issues closed after commit & not closed or referred by other commits.  

