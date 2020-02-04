jslint is a JavaScript function that implements the JSLint code quality tool. The jslint function is itself independent of the browser or any other platform, so it can be run in any JavaScript environment without modification. All that is required is to provide some plumbing to get source and options to jslint, and to do something interesting with its products.

These are some of the uses that are possible:

* [JSLint in a web page](https://github.com/douglascrockford/JSLint/wiki/JSLINT-in-a-web-page)
* JSLint integration is available for a variety of editors and IDEs:
  * [Atom](https://atom.io) package by tcarlsen: https://github.com/tcarlsen/atom-jslint
  * [VS Code](https://code.visualstudio.com/) package by Andrew Hyndman: https://marketplace.visualstudio.com/items?itemName=ajhyndman.jslint
* JSLint on the command line:
  * via [Grunt](http://gruntjs.com) (e.g. https://npmjs.org/package/grunt-jslint)
  * [node-jslint](https://github.com/reid/node-jslint)
  * [JSLint Reporter](https://github.com/FND/jslint-reporter) (using Node.js)
  * [JSLint Utils](https://github.com/dylon/jslint-utils) (using Node.js or Rhino)
  * [jslint4java](https://code.google.com/p/jslint4java/) (based on Rhino, also integrates with Ant and Maven)
  * [JSLint.NET](https://github.com/benquarmby/jslintnet) (using V8 for .NET, also integrates with [MSBuild](https://www.nuget.org/packages/JSLintNet.MSBuild/) and [Visual Studio](http://visualstudiogallery.msdn.microsoft.com/ede12aa8-0f80-4e6f-b15c-7a8b3499370e))
  * [jslint-sbt-plugin](https://github.com/typesafehub/jslint-sbt-plugin/) (provides an sbt plugin for high performance native-browser-based and in-jvm linting)
