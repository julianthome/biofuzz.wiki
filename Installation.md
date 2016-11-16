# Installation

## Components
BioFuzz consists of two parts: 
  1. the BioFuzz toolkit [biofuzz-tk](https://github.com/julianthome/biofuzz-tk) which is essentially a library that supports parsing/input-generation/mutation
  2. the BioFuzz crawljax plugin [biofuzz](https://github.com/julianthome/biofuzz) which derives a state model from a web application and makes use of biofuzz-tk for input generation/mutation

### BioFuzz Toolkit 
The BioFuzz Toolkit is a toolkit for parsing/input-generation, and parse-tree manipulation. For building the toolkit, one could clone the repository [biofuzz-tk](https://github.com/julianthome/biofuzz-tk) and run "mvn package" within the working directory. One would end up with a jar file located in <working-dir>/target/biofuzz-tk-Alpha.jar.

### BioFuzz Crawljax Plugin
Crawljax is the web crawler that I’ve used to derive a state model from a web application under test. More information is available at the [official website](http://crawljax.com/). The actual entry point of the plugin can be found [here](https://github.com/julianthome/biofuzz/blob/master/src/main/java/com/crawljax/plugins/biofuzz/core/BioFuzzPlugin.java): this class implements the Crawljax interfaces. Note that BioFuzz makes use of a database logger — For simplicity, we assumed that all actual db-statements are logged to a file (see line 153 BioFuzzPlugin.java).

## Installation walkthrough
For the installation, I would first compile biofuzz-tk by invoking "mvn package" inside the root of the cloned repository [biofuzz-tk](https://github.com/julianthome/biofuzz-tk). Furthermore, BioFuzz requires WebScarab from OWASP which can be downloaded from [here](https://sourceforge.net/projects/owasp/files/WebScarab/20070504-1631/) (please download the webscarab-selfcontained-20070504-1631.jar). Then, after cloning the [biofuzz](https://github.com/julianthome/biofuzz) repo, and after adjusting the file-paths in [pom.xml](https://github.com/julianthome/biofuzz/blob/master/pom.xml) w.r.t. to the locations (absolute paths) of biofuzz-tk and WebScarab on your filesystem (please look for the "&lt;!-- set path here --&gt;” comments in pom.xml), one could compile the biofuzz crawljax plugin with 'mvn compile'. 