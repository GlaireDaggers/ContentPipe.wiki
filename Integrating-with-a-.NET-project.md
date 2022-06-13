Lets say you've got your content pipeline CLI tool but now you want to actually integrate it with your .NET game. There's a couple of ways you might consider doing this.

## Method 1: Post-build Step
One option is to invoke the tool as part of a post-build step. This means assets will be processed whenever the game project is built in Visual Studio.

For example, let's assume the CLI tool's binaries are located in a Tools/ContentPipe folder relative to the folder containing your game's SLN, and your game's *source* content is located in a Content folder relative to the folder containing your game's SLN. So your project is structured like this:

```
Project/
  Content/
    [content goes here]
  MyGameProject/
    MyGameProject.csproj
  Tools/
    ContentPipe/
      MyContentPipe.exe
  Project.sln
```

In your post build step, you might put something like this:

```
"$(SolutionDir)Tools/ContentPipe/MyContentPipe.exe" "$(SolutionDir)Content/" "$(TargetDir)Content/"
```

Now, whenever your project is built, the content files which are stored in Project/Content will be processed and the results will be written to a Content folder in the same path as the EXE file that will be produced.

## Method 2: Batch files or shell scripts

Another option is to invoke the tool from a simple batch file. This option is pretty self explanatory.
One reason to do it this way is if your game supports hot-reloading assets. Being able to invoke the asset build externally and have the assets copied into the game's build directory would allow you to iterate on assets and have your game hot-reload them without having to restart the game, which is very convenient.

This is extremely similar to the post-build step approach, but you'd put the command in a .bat or .sh file instead. For example, a BuildContent.bat file in the same directory of the SLN file could look something like:

```
".\\Tools\\ContentPipe\\MyContentPipe.exe" ".\\Content\\" ".\\bin\\Content\\"
xcopy /s /d /y ".\\bin\\Content\\" ".\\MyGameProject\\bin\\x64\\Debug\\"
xcopy /s /d /y ".\\bin\\Content\\" ".\\MyGameProject\\bin\\x64\\Release\\"
```

Now executing this batch file will build content to an intermediate folder, and then copy that folder's contents into the project's Debug|x64 and Release|x64 output directories, only updating files which are newer. Thus, iteration would involve: copy newer asset into Content folder, click the BuildContent script, and let the game pick up and reload the updated content.