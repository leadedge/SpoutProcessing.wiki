1. Adjust build.properties and library.properties
  increment 'library.version=n' to 'library.version=n+1'
  change 'library.prettyVersion=x.y.z'
1. commit version to local repository.
1. Remove Tag 'latest' inside SourceTree
1. push to remote origin -> this removes the tag on github, too.
1. Create Tag 'latest' inside SourceTree for the current release commit.
1. push to remote origin -> this add's the tag again and the 'Latest Release' references again an existing taged commit.
1. edit 'Latest Release' on Github and add the following two files:
  rename library.properties to 'spout.txt' inside the processing spout library folder and replace it with the current one
  zip the processing spout library folder and replace it with the current one