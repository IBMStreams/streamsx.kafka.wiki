The following steps can be followed to generate new SPLDocs for the toolkit. 

**NOTE:** It is recommended that a new repository be cloned in `/tmp` to isolate doc generation from development work.

0. `cd /tmp`
1. `git clone git@github.com:IBMStreams/streamsx.kafka.git`
2. `cd streamsx.kafka`
3. `./gradlew spldoc`
4. `git checkout gh-pages`
5. `cp -r docs/spldoc docs/vX.Y.Z.q` -> i.e. *v1.1.0.0*
6. `git add docs/vX.Y.Z.q` -> ***Do not*** add `docs/spldoc` to the index
7. `git commit -m "Update docs for vX.Y.Z.q`
8. `git push -u origin`
